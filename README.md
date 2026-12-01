# shagwich skills

Three skills for building apps with Claude Code.

| Skill | What it does |
|---|---|
| **kindergarden** | Walks you through technical setup (a hosting dashboard, DNS, API keys, any settings screen) one small step at a time, as if it were your first time on a computer. Type D for done. Say "grow up" to turn it off. |
| **loopaudit** | Audits an app in rounds: a fresh Claude agent and OpenAI's Codex take turns reading the code, every finding is fixed with a test, and it stops only when both find nothing on the same commit. Uses a lot of model usage. |
| **jevmind** | Jev mind. A recipe for making an app's records findable by its AI assistant, built on Jev, TypeSafe's fast decision model: every record gets a one-line card, tags, ties and other words, and a gate sorts each question first (find it, find then think, just think, or "nothing on the map called X"). |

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
`shagwich:loopaudit` and `shagwich:jevmind`. Claude also picks them up on
its own when what you are doing matches.

To get updates later:

```
/plugin marketplace update shagwich-skills
```

## Without the plugin system

Copy the folders under `skills/` into `~/.claude/skills/` on your computer.
It works in every project, but you will not get updates. Copy all three:
loopaudit and jevmind point to the others.

## Notes

- loopaudit needs the Codex CLI installed and signed in for its second
  auditor.
- jevmind is a recipe, not a library: Claude reads it and builds the pieces
  in your app's own language and database. Jev needs a TypeSafe API key
  (docs at https://docs.typesafe.ai); without one it still works on plain
  word search.

MIT licensed.
