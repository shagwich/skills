# shagwich skills

Five skills for building apps with Claude Code.

| Skill | What it does |
|---|---|
| **kindergarden** | Walks you through technical setup (a hosting dashboard, DNS, API keys, any settings screen) one small step at a time, as if it were your first time on a computer. Type D for done. Say "grow up" to turn it off. |
| **loopaudit** | Audits an app in rounds: a fresh Claude agent and OpenAI's Codex take turns reading the code, every finding is fixed with a test, and it stops only when both find nothing on the same commit. Uses a lot of model usage. |
| **jevmind** | Jev mind. A recipe for making an app's records findable by its AI assistant, built on Jev, TypeSafe's fast decision model: every record gets a one-line card, tags, ties and other words, and a gate sorts each question first (find it, find then think, just think, or "nothing on the map called X"). |
| **hotgrill** | Grills you before anything is built: one multiple-choice question at a time until Claude knows exactly what you mean, with wild upgrade ideas you had not thought of and the odd "are you sure?" question. A spice dial (Mild, Hot, Ghost Pepper) sets how wild, and a doneness meter (Rare to Well Done) shows how close it is. Starts on its own, on Mild, for big or vague builds. Say "just build it" to skip. |
| **grillcode** | The same grill pointed at code that already exists: "This page does X. Did you mean it to?" It changes nothing while grilling. At the end it lists the gaps between what you meant and what got built, offers to fix them, and can write an intent file so later work keeps to what you meant. |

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
`shagwich:loopaudit`, `shagwich:jevmind`, `shagwich:hotgrill` and
`shagwich:grillcode`. Claude also picks them up on
its own when what you are doing matches.

To get updates later:

```
/plugin marketplace update shagwich-skills
```

## Without the plugin system

Copy the folders under `skills/` into `~/.claude/skills/` on your computer.
It works in every project, but you will not get updates. Copy loopaudit
and jevmind together, since each points to the other. hotgrill and
grillcode each work on their own.

## Notes

- loopaudit needs the Codex CLI installed and signed in for its second
  auditor.
- jevmind is a recipe, not a library: Claude reads it and builds the pieces
  in your app's own language and database. Jev needs a TypeSafe API key
  (docs at https://docs.typesafe.ai); without one it still works on plain
  word search.

MIT licensed.
