---
name: loopaudit
description: Loop audit. Audit an app in rounds until two different auditors agree there is nothing left to fix. A fresh Claude agent and OpenAI's Codex CLI take turns reading the code, every finding is fixed with a test, the app's checks are run, the fix is pushed, and the next auditor reads the result. Use it when the user says "loop audit", "audit cycle", "audit until clean" or "full audit", or invokes this skill; after an app goes online for the first time; and before switching on something that touches money or sign-in. It spends a lot of model usage, so say so before starting.
---

# Loop audit

One audit finds the loud problems. The quiet ones show up only when a
second reader, who thinks differently, reads the code after the first round
of fixes, because fixes make new faults. So this runs in rounds and does
not stop at the first quiet report. It stops when a Codex round and a fresh
Claude round have each read the same commit and both found nothing to fix.

It was worked out on real apps. On a small one it took nine rounds: the
first round found private data readable without signing in, and the last
two found nothing. Half of what the later rounds found had been put there
by the fixes of the round before.

The briefs to copy from are in `BRIEFS.md` beside this file.

## Before the first round

1. **Which app.** The user names it, or it is the one this chat is in. One
   loop per app; two apps can run side by side, never two loops on one app.
2. **Read the app's own notes** (its CLAUDE.md or README) for its rules, its
   checks (the "gate": tests, type check, build) and how it deploys. Pull,
   and the working tree must be clean. Write down the commit you start
   from: every later brief points back to it.
3. **Check Codex is there:** `codex login status`. If it is not installed or
   signed in, say so and ask the user to set it up. Do not run the loop
   with one kind of auditor and call it the same thing. (No Codex at all?
   Two fresh Claude agents with different briefs are second best; say so.)
4. **Say what it costs, once, in two lines.** Each round is an auditor and
   a fixer, each a long agent run. Nine rounds on one app can use most of a
   day's allowance and hit usage limits. Codex rounds run on the user's own
   OpenAI sign-in, so they cost no Claude usage to run, only to fix. Then
   start; do not wait for a yes unless the user asked to be asked.

## One round

1. **Audit.** Odd rounds: a fresh Claude agent (a general-purpose
   subagent), never one that audited before. Even rounds: Codex, read-only,
   in the background. Both get the same brief (`BRIEFS.md`), rewritten each
   round with what the earlier rounds changed.
2. **Weigh the report.** Read every finding. Most are right; a few are the
   user's to decide (see "What is the user's"). Decide which optional ones
   to do: do the cheap ones that are plainly right, leave the rest.
3. **Fix.** One fixer agent per app, started in round one and continued
   with `SendMessage` every round after, so it keeps the code in its head.
   It works in the tree only and never commits. Every fix gets a test. It
   checks each finding against the code before changing anything.
4. **Read the fixer's own "noticed, not fixed" list.** If something on it
   is a real fault, send it straight back before committing. It would only
   come back as a finding next round, a full round later.
5. **Review the risky part of the diff yourself:** sign-in and sessions,
   anything that takes a lock, and every migration's SQL, line by line.
6. **Gate, commit, push,** chained with `&&` so a red gate stops the push.
   One commit per round, named `Audit round N: ...`, saying in plain words
   what was found and what changed. If a push deploys the app, look at the
   live site afterwards only when the round carried a migration. If the
   project wants pull requests instead of direct pushes, follow its rule.
7. **Tell the user in a few lines:** the count this round, the two or three
   findings that matter in plain words, and a small table of the rounds so
   far. Then start the next round without waiting.

## What makes it converge

Left alone, auditors will find something every round for ever. These keep
the rounds getting smaller:

- **Two jobs in every brief.** First, attack the newest diff: did each fix
  close what it meant to, and what did it break. Second, audit the whole
  app as if nobody had looked. The first job is where most late findings
  come from.
- **An "already decided, do not report" list** that grows each round: the
  project's standing rules, trade-offs taken on purpose, things that cannot
  be checked from code. Without it the same three arguments come back every
  round.
- **Three grades, defined in the brief.** Must-fix: someone gets in or
  across, money or records are wrong, the live site breaks. Should-fix: a
  real weakness or a real trap with a plausible path. Optional: an
  improvement. The report ends with one line, `CLEAN` or `NOT CLEAN: n
  must-fix, m should-fix`. Only must and should keep the loop going.
- **"Hold the bar honestly both ways"** in every brief: do not inflate an
  optional to keep the cycle going, and do not pass something real to end
  it. Later rounds are told plainly that the question is whether this is
  finished.
- **Races graded by what they take.** From about round six the findings
  turn into timing gaps between two requests. Tell the auditor to grade a
  race by what it takes to hit and what it costs when it does: a window of
  milliseconds that needs two deliberate people and ends in a message is
  not a must-fix. Without that line every gap is reported as must-fix and
  the count stops meaning anything.
- **Fix the class, not the instance.** On a large app the same few
  patterns come back each round in a new place: an action that commits
  money from a stale screen, an outside answer that could not be read
  treated as a good one, a slow request that finishes on the authority it
  started with, a public route that reads a body before it knows who is
  asking, a page that narrows a choice the action accepts unnarrowed. From
  the round where a pattern shows up twice, name the class in the fixer's
  brief and have it sweep the whole app for every instance, reporting where
  it looked. One instance per round never ends.
- **Every finding traced.** File and line, who does what and what goes
  wrong, the smallest fix, the test that would pin it. No "consider".
- **Read-only auditors.** They run no gate, no build and no request to the
  live site, so two can read while the fixer works elsewhere.

## When it is finished

- A Codex round and a fresh Claude round have **both read the same commit**
  and both ended `CLEAN`. One clean report is not the end: run the other
  kind of auditor on that exact commit.
- Between the first clean report and the confirming one, **change no
  code**, not even the optional notes. Write the notes down instead. A
  commit in between means the two did not read the same thing.
- If the confirming round finds something, fix it and carry on; the next
  two rounds have to agree again.

## When the rounds stop shrinking

A small app shrinks round by round (one real run: 7, 4, 3, 2, 2, 1, 1, 0,
0). A large one does not: one large app's eighth round found more than its
seventh, because each auditor reaches older code the others had not read.
That is the loop working, and it is also where the usage goes. So when a
round comes back larger than the one before it, or at about round six on a
big app, fix the batch and at the same time ask the user once how far to
go, multiple choice, recommendation first:

1. Keep going until both find nothing.
2. Fix this batch, save one last Codex pass as a report, and stop.
3. Fix this batch and stop.

Say what is true about the risk of stopping: often nothing found can be
reached while the features it needs (email, payments, sign-up) are off, so
stopping is safe as long as they stay off until the loop is finished. Carry
on with the first choice while waiting for an answer.

## What is the user's

The loop runs without stopping to ask, so when a fix would mean deciding
something that is the user's, take the safe side, say so, and write it down
as an open decision. Never settle these by yourself:

- Money, a price, a wage, a schedule. If the audit finds the app offering a
  placeholder price, the fix is to switch the service off until the user
  prices it, never to pick a number.
- Deleting records. If the project keeps records rather than deleting them,
  a fix that would delete rows stamps them removed and keeps them (for
  example a `removedAt` column), even when the fixer's first version
  deletes and even when the row is an attacker's. The row is what a later
  look for misuse needs. If the project has no such rule, ask before any
  fix that deletes data.
- What the product does for a customer: who may see what, how strict a
  sign-in rule is, which services are offered. Take the side that cannot
  hurt anyone, tell the person on screen what happened, and list the
  gentler choice for the user.

At the end these go on the user's to-do list as decisions, one line each,
with what the app does today and what the other choice is.

## Holding and picking up

The user may say hold at any time, and a usage limit can stop the agents
mid-round. Either way:

1. Finish the fix batch that is in flight, gate it, push it. Start nothing
   new.
2. Write where it stopped in the app's own notes and on the user's to-do
   list: the last commit audited, what is known to be open, and that no
   clean round has been reached. Say it plainly in the chat too. An app
   that stopped at round five is not "audited".
3. A Codex pass costs no Claude usage to run. If the user agrees, run one
   and save its report beside their to-do list (for example
   `AUDIT-ROUND-N-CODEX.md`), with a header saying it has not been acted on
   and what must stay switched off until it is.
4. To pick up: pull, see what changed since, and continue the same fixer
   with `SendMessage` if it is still there. If it is gone, start a new
   fixer from the saved report and the app's notes.

## What to leave behind

- **The app's notes** (CLAUDE.md or similar): "what the audit changed, so
  nobody undoes it by accident", a few plain lines per round, and how the
  audit ran and ended.
- **The user's to-do list:** what is now theirs to do, anything the audit
  changed about how they use the app, and the open decisions.
- **What nobody could check from code,** by name. For example, whether the
  host's edge proxy overwrites a visitor's own `X-Real-IP` or
  `X-Forwarded-For` header, and anything that needs a key the user has not
  added yet.
- **The optional notes** the last auditors left, so they are not lost.

## Things that went wrong, so they do not again

- A doc saying "the command line was refused" was a month stale. Check the
  live thing before believing a to-do.
- A shell on the live server is not yours to open. A seed or a one-off
  command on the live database is the user's step; walk them through it
  (the `kindergarden` skill in this plugin does exactly that).
- Two agents must not run the gate in one app at once: they share the build
  folder and the test database. Auditors never run it; only the fixer and
  you do, one at a time.
- A fixer told "nothing is deleted" still reached for `deleteMany` twice.
  Grep each diff for `delete` before the gate.
- A "do it the small way" fix (treat a missing payment page as gone) was
  reversed by the next auditor, rightly. When a fix trades one failure for
  another, say which one in the brief so the next auditor weighs it and
  does not just flip it back.
- New features added to fix a finding (an "add an email" form, a sign-in
  field under a form) were where the next round's findings came from. Keep
  fixes as small as the finding.
