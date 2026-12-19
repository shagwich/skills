# shagwich skills

Ten skills for building apps with Claude Code.

| Skill | What it does |
|---|---|
| **kindergarden** | Walks you through technical setup (a hosting dashboard, DNS, API keys, any settings screen) one small step at a time, as if it were your first time on a computer. Type D for done. Say "grow up" to turn it off. |
| **loopaudit** | Audits an app in rounds: a fresh Claude agent and OpenAI's Codex take turns reading the code, every finding is fixed with a test, and it stops only when both find nothing on the same commit. Uses a lot of model usage. |
| **jevmind** | Jev mind. A recipe for making an app's records findable by its AI assistant, built on Jev, TypeSafe's fast decision model: every record gets a one-line card, tags, ties and other words, and a gate sorts each question first (find it, find then think, just think, or "nothing on the map called X"). |
| **hotgrill** | Grills you before anything is built: one multiple-choice question at a time until Claude knows exactly what you mean, with wild upgrade ideas you had not thought of and the odd "are you sure?" question. A spice dial (Mild, Hot, Ghost Pepper) sets how wild, and a doneness meter (Rare to Well Done) shows how close it is. Starts on its own, on Mild, for big or vague builds. Say "just build it" to skip. |
| **grillcode** | The same grill pointed at code that already exists: "This page does X. Did you mean it to?" It changes nothing while grilling. At the end it lists the gaps between what you meant and what got built, offers to fix them, and can write an intent file so later work keeps to what you meant. |
| **golive** | Puts an app online for the first time, on a host for apps with a server and database or on a static host. It checks the build for the usual traps before anything goes up, and it does not call the app live until a full check passes, including a test push that deploys by itself. |
| **testflight** | Sends an iPhone build out to TestFlight: build number, signing, upload, the right tester group, plain "what to test" notes, and a record of the build. It does not call a build shipped until Apple has processed it. |
| **ownercall** | Writes down a lasting call of yours (a rule, a name, a priority, "from now on") in every place a later session will look, dated, never deleting the older call it replaces. |
| **newproject** | Puts a new project into a workspace that keeps many projects under one folder: its own repo, its row on the map, its CLAUDE.md, its setup and ignore lines, and a launch config. Ends by offering hotgrill or golive. |
| **uioverhaul** | Four redesigns of the same page at once, one from each of four outside design skills (Taste, Impeccable, Hallmark, Pro Max), each made by its own helper agent as a mockup. All four go side by side on one canvas, and you take one whole or mix them part by part. Nothing in the app changes until you pick. |

## Install

In Claude Code, type:

```
/plugin marketplace add shagwich/skills
```

```
/plugin install shagwich@shagwich-skills
```

Or the same from a terminal:

```
claude plugin marketplace add shagwich/skills
claude plugin install shagwich@shagwich-skills
```

Then restart Claude Code. The skills show up as `shagwich:kindergarden`,
`shagwich:loopaudit`, `shagwich:jevmind`, `shagwich:hotgrill`,
`shagwich:grillcode`, `shagwich:golive`, `shagwich:testflight`,
`shagwich:ownercall`, `shagwich:newproject` and `shagwich:uioverhaul`. Claude also picks them up
on its own when what you are doing matches.

To get updates later:

```
/plugin marketplace update shagwich-skills
```

## Without the plugin system

Copy the folders under `skills/` into `~/.claude/skills/` on your computer.
It works in every project, but you will not get updates. Copy loopaudit
and jevmind together, since each points to the other. golive works best
with kindergarden and loopaudit beside it, testflight with kindergarden,
newproject with hotgrill and golive, and uioverhaul with ownercall.
hotgrill, grillcode and ownercall each work on their own.

## Notes

- loopaudit needs the Codex CLI installed and signed in for its second
  auditor.
- testflight needs a Mac with Xcode and an Apple Developer account, with
  an App Store Connect API key on that Mac.
- newproject uses the GitHub CLI (`gh`), signed in, to make each new repo.
- uioverhaul drives four design skills made by other people, which are not
  in this plugin. Install each from its own GitHub repo first:
  `Leonxlnx/taste-skill`, `pbakaus/impeccable`, `Nutlope/hallmark` and
  `nextlevelbuilder/ui-ux-pro-max-skill`. It runs four long helper agents at
  once, so it uses a lot of model usage. It never makes paid AI images.
- jevmind is a recipe, not a library: Claude reads it and builds the pieces
  in your app's own language and database. Jev needs a TypeSafe API key
  (docs at https://docs.typesafe.ai); without one it still works on plain
  word search.

MIT licensed.
