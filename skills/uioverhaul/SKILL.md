---
name: uioverhaul
description: UI overhaul. Take one site, app or page and get four different redesigns of it at once, one from each of four outside design skills (Taste, Impeccable, Hallmark, Pro Max), each made by its own fresh helper agent, then show the user all four side by side on one canvas so they can pick one or mix them part by part. Nothing in the app changes until they pick. Use it when the user invokes this skill, says "UI overhaul", "overhaul the look", "four designs for the UI" or "run all the design skills on it".
argument-hint: "<app, page path or URL> [pages to cover]"
---

# UI overhaul

Four design skills think differently, so four helpers each redesign the same
pages, the user looks at all four together, and they take a whole one or
mix parts ("the header from this one, the cards from that one"). Done by
hand the first time, it went like this: four mockups on one canvas, then the
user mixed the header, tiles, list and money panel from three of them, and
one commit put the mix into the app. This skill makes that the same every
time.

## The four skills it drives

They are other people's work, not part of this plugin. Install each from
its own public GitHub repo into your skills folder (`~/.claude/skills/` or
the project's `.claude/skills/`) before the first run, and update one by
copying the newer folder over it from the same repo. This skill only drives
them. Never edit their folders.

| Option | Skill | Its repo | How it is started in the helper |
|---|---|---|---|
| A | Taste | `Leonxlnx/taste-skill` | `design-taste-frontend`, redesign |
| B | Impeccable | `pbakaus/impeccable` | `impeccable`, redesign (replaces the look, keeps content and function) |
| C | Hallmark | `Nutlope/hallmark` | `hallmark redesign <path>` (it refuses an existing design unless named like this) |
| D | Pro Max | `nextlevelbuilder/ui-ux-pro-max-skill` | `ui-ux-pro-max`: run its search first, then build from what it returns |

If one is missing, say which and run with the ones that are there, or stop
and let the user install it. Three options still make a choice.

The briefs to send are in `BRIEFS.md` beside this file.

## 1. Before the helpers start

1. **What to overhaul.** The user names it, or it is the app this chat is
   in. If neither, ask one multiple-choice question (recommended option
   first) with the likely apps. A whole site is too much for one run: pick
   the 1 to 3 pages that matter most (the front page, the main working
   screen) and say which in one line.
2. **Read the app's CLAUDE.md.** Write down what is locked: the logo, the
   colors and fonts the user already chose, words that must stay, any
   recorded decision about the look. Every helper gets the same list.
   `git pull` in the app first.
3. **Capture the page as it is now,** once, for all four: a desktop
   (1440 wide) and a phone (390 wide) screenshot of each page, from the live
   site or the local dev server, plus the page's real text and the files
   that draw it. Save them in the run folder (below) under `current/`. All
   four helpers start from the same evidence. Taste's screenshot script
   does it without loading Taste:
   `node <skills dir>/design-taste-frontend/scripts/shoot.mjs --url <url>
   --w 1440 --out <run folder>/current/desktop-<page>.png --profile <run
   folder>/.chrome --no-tiles`, then the same at `--w 390`. A page behind a
   sign-in: use the local dev server with its seed data, or ask the user
   which page to show, never their real password. If a page cannot be
   captured at all, the helpers work from its source files and page text,
   and the user is told so in the first line of the results.
4. **The run folder:** `<app>/.uioverhaul/<YYYY-MM-DD>/`, with one folder
   per option: `taste/`, `impeccable/`, `hallmark/`, `promax/`. Add
   `.uioverhaul/` to the app repo's `.git/info/exclude` so it is never
   committed. Nothing else in the app is touched.
5. **Say what it costs, once, in one line:** four long helper runs at once,
   about the cost of four big builds. Then start; do not wait for a yes
   unless the user asked to be asked.

## 2. Start the four helpers

One message with four `Agent` calls, so they run side by side.
`subagent_type: "general-purpose"`, fresh (never `fork`: a fork carries this
chat and its opinions). Each gets the brief from `BRIEFS.md` with only the
option's own lines changed. The brief carries the paths, the locked list,
and none of your own taste: each helper must make its skill's design, not
yours.

Do not load the four design skills in this session. Each helper loads its
own (Skill tool, or reads its `SKILL.md` if the Skill tool is not there).
`<skills dir>` is wherever the four are installed, found at run time, never
typed from memory: the same setup can live in a different place on another
computer.

The rules every brief holds (already in `BRIEFS.md`):

- **Mockups only.** Each helper writes only inside its own option folder.
  No edits to app source, no commits, no pushes (a push to `main` may be a
  live deploy).
- **No paid AI.** Hallmark can make pictures with Together AI when
  `TOGETHER_API_KEY` is set; the helper must not, even if it is set. No
  other paid provider either. Ask the user before spending credits with any
  AI provider besides the one running this session.
- **Real content.** Keep the page's real words, names, numbers and prices.
  No invented quotes, logos, figures or prices. Pictures: the app's own, or
  the skill's own bundled library, never a download from a stock site.
- **House rules:** the app's own writing rules (no em dashes, say) and the
  locked list hold.
- **Taste's own check** may not fire inside a helper (its Stop hook belongs
  to the main session), so the Taste helper runs `scripts/gate.mjs` itself
  and reports what it said.

## 3. When they come back

A helper's report is not proof. Before showing the user anything:

1. **Open every screenshot yourself.** Is the page whole, real content on
   it, nothing broken at phone width? If one is broken and the fix is small,
   send it back to that helper with `SendMessage`. If a helper failed, the
   other three still go out, and the failure goes in the first line to the
   user.
2. **Check each against the locked list** (logo, chosen colors, kept words)
   and the app's writing rules. Note any slip on that option's card; do not
   fix it silently.
3. **Put all four side by side, two ways.**
   - **The canvas** (what they look at, on any device), if this session can
     publish Claude artifacts: ask `guide` with intent "design"; it names
     the Design type. `create_from_type`, titled "<App> UI overhaul
     <date>", and follow the instructions it returns. A canvas holds only
     its own artboard format, never a plain HTML page or a frame, so the
     canvas shows the screenshots: upload them (`upload_asset`), then one
     artboard per option (the current page first, then A to D in a row),
     each with its desktop and phone shots, the skill's name and its three
     "Look" lines. It starts private to the user.
   - **The click-through** (to feel the real pages): write `compare.html`
     in the run folder, with a tab per option that opens that option's
     page. Open it in a browser pane, or send it as a file. If artifacts
     are not available, this and the screenshots are all they get.
4. **Tell the user** briefly: the link first, then a small table, one row
   per option: the skill, its look in a few words, its best part. Then one
   multiple-choice question:
   - Mix parts (recommended when two or more have a part they will want)
   - Take one whole (A, B, C or D)
   - None, run it again with a note
   If they pick "Mix parts", the next question lists the named parts
   (header, menu, hero, cards, lists, footer) with which option each could
   come from, one part per question or one multi-select, their choice.

## 4. Putting the pick into the app

That is the next step, in the app's own stack, not a mockup:

1. Write the pick down first (with the `ownercall` skill if you have it):
   which option or which part from which option, in the user's words,
   dated, in the app's CLAUDE.md.
2. Build it into the real code, keeping data, wiring and tests. The mockups
   are the reference; the helpers' code is not pasted in.
3. The app's own checks, then push the way the app ships.
4. The run folder stays on this computer (it is excluded from git) until the
   user says it may go.

## What is the user's

Which option, which parts, and any change to the locked list (a new color,
a new font, dropping the logo). A helper that proposes one says so on its
card; it is never applied without their yes.
