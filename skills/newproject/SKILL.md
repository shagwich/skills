---
name: newproject
description: New project. Put a new project on the map the same way every time, whether it is an app, a site or a docs-only project, in a workspace that keeps several projects under one folder with a root CLAUDE.md that maps them. Works out which group or company it belongs to (when there is more than one) and so which folder, then makes its row in the right map table, its own private GitHub repo with the setup script and ignore lines, its own CLAUDE.md, its to-do or setup-steps file, a launch config if it runs locally, and checks what any dashboard that reads the map will show. Use it when the user says "new project", "start a project for X" or "make a new app", or invokes this skill, and by yourself whenever a build is about to create a new app folder or a new repo in the workspace. Ends by offering hotgrill when the idea is still vague and golive when it should go online.
---

# New project

When projects are added to a map by hand, each time a different piece gets
forgotten: one gets no to-do list, a list of projects in the root table
falls behind, a repo name is wrong in the map and in the setup script and
needs a second commit. If a dashboard draws the map from these files, a
missed piece is a project the user cannot see. This skill is the
checklist, so every project lands the same way.

It fits a workspace shaped like this: one parent folder that is its own
git repo (the map), a root `CLAUDE.md` with a table of every project, and
each app in its own folder, often its own repo, which the parent repo
ignores. Read the workspace first and follow its own layout wherever it
differs from what is written here.

## When it is on

- The user invokes this skill, or says "new project", "start a project
  for X", "make a new app for X".
- By itself when a build is about to make a new app folder or a new repo
  anywhere in the workspace. Stop and do this first, then build.
- Not for a feature inside an app that already exists, and not for
  something that is only a new section inside an existing app (a row in
  that app's notes and code in that app, no new repo). If it is not clear
  which, that is the first question.

## Before anything

1. `git pull` in the map folder. Read the root `CLAUDE.md`, and the
   `CLAUDE.md` of any group folder the project may go in.
2. Check the name is not already on the map: a row, a folder, a repo
   (`gh repo view <account>/<name>` answers "not found" when it is free).
3. If the idea is still a sentence or two, offer the hot grill first (see
   the end). Putting it on the map takes ten minutes; building the wrong
   thing takes a day.

## The questions

One at a time, multiple choice, the recommended option first. Skip any the
user already answered. Never put a price, a wage or a schedule in an
option.

1. **Which group, and so which folder.** Ask only if the workspace has
   more than one group (companies, clients, a personal folder). Recommend
   from the user's own words and from what already sits in each folder
   today, not from a rule of your own. List each group with a few of the
   projects already in it, so the choice is easy to see. A brand or trade
   name that belongs to a company goes in that company's folder.
2. **What kind.** An app with a server or database, a static site, a
   phone app, or docs only (notes, a seed script, a plan).
3. **Its name.** A working name is fine; say so in the row ("working
   name"). Use the folder name the map and any dashboard will show.
4. **Where the code lives.** Three common layouts. Recommend by kind:
   - **The folder is the repo.** Default for any app or site. Its notes
     and its code are one repo.
   - **Notes on the map, code in `<Folder>/app`.** For a project whose
     framework and decisions are long and come before the code. The map
     holds `<Folder>/CLAUDE.md`; the repo holds `<Folder>/app/CLAUDE.md`.
   - **In the map repo, no repo of its own.** For docs only, or something
     tiny that never deploys from a push.
   If the workspace already uses only one of these, recommend that one.
5. **Private or public.** Private is the default and the recommendation.
   Public only when the user says it is for sharing, and then it is kept
   free of private names.

Do not ask about priority. If the workspace keeps a priority list, it is
the user's to change, and a project not on it sorts after the others by
itself.

## The pieces, in order

### 1. The repo (skip for "in the map repo")

- `gh auth status` must show the user's own GitHub account as active. If
  not, the user signs in (`gh auth login`); Claude never types a password
  or token.
- Make the folder, `git init -b main`, write the first files (at least
  its CLAUDE.md, written as in step 4, and a README.md), first commit,
  then `gh repo create <account>/<repo> --private --source . --push`.
  Branch `main`, unless the workspace's other repos all use something
  else.
- Repo names are lower case with hyphens (`my-new-app`), even when the
  folder has spaces or capitals. Leave older repos that break this as
  they are.

### 2. The map repo: ignore first, then setup

- **The `.gitignore` line first**, before any `git add` in the map
  folder, or the map swallows the new repo as a nested one. Put it beside
  the other project lines, with a trailing slash: `<Group>/<Folder>/`, or
  `<Group>/<Folder>/app/` for the notes-and-app layout.
- **The setup script line**, if the workspace has a script that clones
  every repo into place on a new machine. Add the new repo to its list in
  exactly the shape of the lines already there, the path the same as in
  the ignore line without the slash, for example:
  ```
    "<Group>/<Folder>"          "<the repo's https clone address, ending .git>"
  ```
  A dashboard or another script may read these lines by their exact
  shape, so copy it and do not change it.
- Neither line for the "in the map repo" layout.

### 3. The row in the map table

Where the row goes: in the table of the group folder's own `CLAUDE.md`
if the group keeps one, otherwise in the root `CLAUDE.md` table beside
the rows of the same group. If the root table's row for a group lists
that group's projects by name, add the new one there too; those lists
drift when nobody does.

How it reads (copy the rows around it, column for column):

- One line. The first cell is the folder in backticks with a trailing
  slash. No `|` inside any cell.
- What it is: the name in quotes if it is a working name, the user's own
  words where there are some, who it is for or the first user, and which
  group it belongs to when that is not obvious.
- Code: the stack, `git, remote <account>/<repo> (private, branch main)`,
  where it runs ("runs locally, not online yet" until it goes live), and
  "read `<Folder>/CLAUDE.md`".

### 4. The project's own CLAUDE.md

A dashboard that reads the map usually picks up the `# Title`, the first
paragraph as the summary, and sections named "Where things stand" (or
"Status") and "Current decisions". So write it in that shape:

```
# <Name>

<One paragraph: what it is, who it is for, which group, and that the
name is a working name if it is.>

## Where things stand

<Built, running locally, online or not, what is next.>

## Current decisions

- <Each call the user made that is not obvious from the code.>

## The gate

<The one command that must pass before any push, for example
`npm run gate` (type check, tests, build). Push only after it passes,
chained with &&.>

## Where things are

- <The file map: the few files a new session needs, one line each.>

## Rules

<The workspace rules that hold here, or a line saying the root
CLAUDE.md rules hold: for example no secrets in files or chat.>

## Settings (names only, values live in the host)

<Setting names from .env.example. Never a value.>
```

For the notes-and-app layout, the map's `<Folder>/CLAUDE.md` takes the
first three sections and the user's open questions, and `app/CLAUDE.md`
takes the stack, how to run it, the gate, the file map and the settings.
Each points at the other.

Also in the repo: `.env.example` with names only, and a `.gitignore` that
ignores `.env` and `node_modules/`.

If the workspace keeps a list of where AI is used in each app, add the
new project's touchpoints to it. If the project keeps records an
assistant will search, offer the `jevmind` skill.

### 5. The to-do or setup-steps file (if the workspace keeps those)

- Follow the workspace's own place for them, for example a to-do folder
  with one subfolder per project, named exactly like the project's
  folder. A dashboard that hangs a list on a project usually matches it
  by name, so any other name loses it.
- A short `TODO.md`, or a setup-steps file when there are steps with
  detail. A shape that is easy for people and code to read:
  ```
  # <Name>, to-do

  <Where the detailed list is, if anywhere.>

  ## Open
  - [ ] <one thing only the user can do>
  ```
  `## ` sections, one `- [ ]` per item, continuation lines indented. Copy
  the header style of the lists already there.
- A group that shares one list for all its projects gets a `## ` section
  or prefixed lines in that list instead, unless the project will have
  more than a handful of steps.
- Only what needs the user's hands or the user's decision. No line for
  Claude's own work.

### 6. A local preview (only if it runs on this machine)

If the workspace has a `.claude/launch.json`, add an entry beside the
others:

```
{
  "name": "<short-name>",
  "runtimeExecutable": "sh",
  "runtimeArgs": ["-c", "cd '<Folder path>' && npm run dev -- -p <port>"],
  "port": <port>
}
```

Pick the next free port, in the same steps the file already uses, that
no other entry takes. Quote a path with spaces. No real or fake keys in
it; anything secret comes from the project's own `.env`.

### 7. Commit the map and push

One commit in the map repo with the row, the ignore and setup lines, the
to-do list and the launch entry, in the style of the map's recent commit
messages, for example:

```
Map: <Name>, <what it is in a few words>
```

Then push the map (it is notes, not an app, so it has no gate of its
own). Push the new repo too. Paths in every note are relative to the map
folder, never a full path from one machine, so they hold on any machine.

## What a dashboard will show

If the user has a dashboard that reads the map (from the files or from
GitHub), read its code before saying what it will show; do not edit it
for a new project. Things to check and tell the user:

- **Where the project appears.** Some dashboards draw only certain
  groups or tables, so a row in another table may get a card but no
  place on the map. Changing that is a dashboard build, the user's call.
- **Which notes hang off it.** Usually the project's CLAUDE.md, README.md
  and any `docs/*.md`.
- **Repo and commits.** A dashboard may find repos from the setup script
  lines, so a line in a different shape is a repo it cannot see. It may
  look for git state in the folder itself, or in `<folder>/app/`, and not
  always both.
- **The token.** If the dashboard reads GitHub with a token made for
  chosen repos only, the new repo is not in it: the project still shows,
  but its commits stay empty. The fix is the user's: add the repo to the
  token on GitHub. Walk it with the `kindergarden` skill.

## Then offer the next skill

One question, multiple choice, recommendation first:

- **Hot grill** (the `hotgrill` skill) when the idea is still vague: what
  it does, for whom, what is first. Recommend this unless the user has
  already said exactly what to build.
- **Build it** when it is clear, following the new CLAUDE.md and its
  gate.
- **Go live** (the `golive` skill) when it is built and should be online,
  on whichever host fits: one for a server or database, a static host for
  a static site.

## What is the user's

- The group, the name, public or private, and priority.
- Any password, token or key, and any account on a new service.
- Money, a price, a wage, a schedule. A project that will charge for
  something says "price: the user's to set" in its open questions.

Claude makes the repo with the signed-in `gh` and does the rest.

## Style

- One question at a time, multiple choice, recommendation first.
- No secrets in any file or message.
- Plain words in everything a person reads.
