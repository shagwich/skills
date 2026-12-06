---
name: ownercall
description: Record the user's call. Whenever the user settles something lasting (a rule, a priority, a name, a "do it this way", shelving or picking up a project, an answer to a choice you offered), write it down everywhere it belongs, the same way every time, so no later session has to guess where decisions go. Use it when the user invokes this skill or says "write that down", "that's the rule", "from now on", "remember that", "note that" or "for the record", and by yourself whenever you notice the user has just made a lasting call during any other work. Not for passing remarks or one-off instructions for the task in hand.
---

# Record the user's call

The name is short for "the user's call": a decision only the user can
make, written down so it outlives the chat it was made in. People who
build with Claude often run several projects and many sessions, sometimes
on more than one computer. A call made in one chat is lost to every other
chat unless it is in the files. This skill is the one way to put it there,
so the next session finds the call where it looks first.

## Is it a lasting call?

Write it down when the answer to any of these is yes:

- Would a new session next week do it wrong without knowing this?
- Is it said as a rule: "always", "never", "from now on", "we're going
  with", "don't bother with", "put X on hold"?
- Is it the user's answer to a multiple-choice question you asked about
  how something should be, not just which step to do next?
- Does it name something (a product, a feature, a list, a skill) or rename
  it?
- Does it change an order of priority, or shelve or bring back a project?

Leave it out when it is:

- A one-off for the task in hand ("make this button bigger") with no rule
  behind it. If the user says why and the why is general, that part is a
  call.
- Thinking aloud ("maybe we should...", "I wonder if"). If it sounds
  close, ask one multiple-choice question, recommendation first: write it
  down as a standing call, keep it to this task, or not yet.
- Already plain from the code. Current decisions holds what the code does
  not show.

## When you notice one mid-work

Do not stop the work to make a ceremony of it. Finish the step you are on,
write the call down in the same commit as the work it belongs to, and say
one line in your reply: "Wrote down: <the call>, in <where>."

## How to write it

- **Plain words, the user's own where they help.** A short quote of what
  they said is good.
- **Dated and signed.** Every entry carries `(user, YYYY-MM-DD)` or opens
  with the date, so a later session can tell old from new. Use the name
  the project already signs calls with, if it has one.
- **Names spelled right.** Users often dictate, and voice to text mangles
  names. Check every product, business and person name against the
  project's own files before writing it, and fix the spelling inside a
  quote too. If a name could be two things, ask.
- **Money and numbers are the user's.** A price, a wage, a rate, a
  schedule: record exactly what was said, and if no number was given,
  write that the number is the user's to set and still empty. Never fill
  one in, round one, or carry one over from somewhere else.
- **Nothing is deleted.** When a call replaces an older one, keep the old
  entry and add a line to it: "replaced YYYY-MM-DD, see above". The new
  entry says what it replaces.
- **No secrets.** Name a setting, never its value. No password, key, token
  or card number in any file, note or commit.
- **No em or en dashes.** Comma, full stop, or a plain hyphen in a range.

## Where it goes

Most calls go in one or two places. Go down this list and write in each
one that fits.

1. **The project's CLAUDE.md, "Current decisions".** The main home for
   almost every call. Match the layout the file already uses (for example
   `- **YYYY-MM-DD. Title.** body`, newest first, or `- **Topic.** body`).
   If the file has no such section, add
   `## Current decisions (the user's calls, newest first)` in the
   newest-first dated form. If the section points to a fuller spec or
   design file, add the call there too, with the reason. When a project
   has more than one CLAUDE.md (one for the business, one for the app
   inside it), put the call in the one it is about; a big one may go in
   both. A call about a skill goes in that skill's `SKILL.md`.
2. **The root CLAUDE.md.** Only when the call changes the map of projects
   (a project added, renamed, moved, shelved, brought back, gone live) or
   is a rule that holds everywhere. If projects are grouped under a parent
   folder with its own table, update that row too.
3. **The user's own to-do or setup-steps file,** if the project keeps one.
   Only when the call makes a step that needs the user's own hands, or
   finishes one. Read the list's own instructions first and keep its
   format. A tick becomes done with the date; a moved item is closed on
   its old list with "moved to" and added to the new one; no line is ever
   removed. Only the user sets priorities or reorders projects; when they
   do, write their order down with the date.
4. **The changelog or build notes,** if the project has one. If the call
   comes with a build, it goes in that build's entry, along with any step
   it leaves for the user. If there is no build, there is no entry; the
   step goes on the to-do list instead.
5. **A shared notes tool,** if the user's team uses one. Only when a
   teammate, or a teammate's assistant, would act or answer wrong without
   the call. Search first and update the note that is already there
   instead of writing a second. Assign a to-do to someone else only when
   the user says it is theirs. Personal calls stay out of it, and never a
   secret there.

**One step, one place.** The same step for the user must not land twice.
If a to-do file is kept in step with a shared tool by some sync, writing
the line in both makes a twin. A step that belongs to a build goes in the
build notes only. Pick one home per step.

## The commit

Commit in whichever repo holds the file you changed, and follow that
repo's own rules (checks, push). The commit message is what the user reads
later in the log, so:

- Plain words, no file names, no dashes.
- Start with the area: `Map:`, a product, a project or a skill name.
- End with `(user, YYYY-MM-DD)` when it records the user's call. Work
  without a new call ends with just the date, or `(found YYYY-MM-DD)` for
  something Claude found.

Examples:

```
Billing: invoices go out on the first of the month (user, YYYY-MM-DD)
Map: ask before spending credits with another AI provider (YYYY-MM-DD)
Shop: the gift card page is on hold until spring (user, YYYY-MM-DD)
```

## Before you finish

1. Grep what you wrote for em and en dashes (U+2014, U+2013) and for
   anything that looks like a secret.
2. Re-read each entry as a stranger would: does it say what was decided,
   when, by whom, and what it replaces?
3. Tell the user in one or two lines what was written and where. Do not
   ask them to confirm the filing; ask only if the call itself was
   unclear.

A call kept only in an assistant's memory is lost to every other session,
computer and account, so it always goes in the files too.
