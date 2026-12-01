# Loop audit: the briefs

Copy, then fill in what is in `<angle brackets>`. Rewrite the "what happened
before you" and "already decided" parts every round; the rest stays. Write
them as you would brief a colleague who has never seen the app: the brief is
all the agent knows.

## The auditor's brief (a fresh Claude agent, or Codex)

```
You are the <Nth> independent auditor of an app that is live on the public
internet. Read-only: do not edit, create or delete any file in the repo, do
not commit or push, do not run the test suite, the type check or the build
(another session may be using the build folder and the test database), do
not touch the host, and make no requests to the live site. Trace by reading
code. You may run read-only commands (grep, git log, git show, git diff).

## The app
<path> is <name>, <one line on what it is and who uses it> (<stack>). Start
with <its CLAUDE.md or README>: <which sections hold the rules that must not
break, the map of the code, the decisions>. You may read the whole repo.
Ignore node_modules, build output, generated code.

Live on <host>: <how it is built and started, the database, volumes, the
healthcheck>. Set on the server: <setting names>. Not set yet: <setting
names>. Every unset combination must fail closed<, and an empty database
must not crash a page>.

## What happened before you
<Round 1: nothing; say the code was reviewed as it was built and where to
spend the time instead.>
<Later rounds: how many audits, by whom, the commits on top of the starting
commit, the git commands that show the newest batch, and three or four
lines on what each recent round changed, naming the files and functions.>

Fixes have broken things here before. Do two jobs:
1. Review <git diff of the newest batch> adversarially. Does each fix close
   what it meant to, and did it break or loosen anything: a guard that no
   longer runs, a conditional update that can be lost, locks taken in
   different orders or a network call made under one, a transaction that
   half-writes, a refusal with no way out, a migration that fails on the
   live database or leaves it different from the schema, a test that passes
   without testing the thing? <Name the two or three things this round's
   fixes make most worth attacking.>
2. Audit the whole app fresh, as if nobody had looked: <the app's own list:
   getting in or across, the guard on every page, route and action, tokens,
   money and records, jobs and webhooks, anything the server fetches,
   uploads, privacy, and what only shows in production (ports, proxy
   headers, cookies, body limits, migrations on start, error pages)>.

## Already decided, do not report
- <The project's standing rules that look like faults but are meant.>
- <Trade-offs taken on purpose in earlier rounds, with the one case that
  would still be worth reporting.>
- <What cannot be checked from code.>

## Actors
<Who can touch it: an anonymous visitor, a token holder, each kind of
signed-in person, a caller of the job and webhook routes, hostile input.>

## What to report
Trace each finding through the code before reporting it. No guesses, no
style notes, no "consider". For each finding: severity (MUST-FIX: someone
gets in or across, money or records are wrong, the live site breaks;
SHOULD-FIX: a real weakness or a real trap with a plausible path; OPTIONAL:
an improvement, not a defect), file and line, the concrete failure scenario
(who does what, and what goes wrong), the smallest fix specific enough to
implement, and the test that would pin it.

Then a short list of what you checked and found sound, so the next auditor
does not redo it. Finish with one line: "CLEAN" if you found no MUST-FIX or
SHOULD-FIX, otherwise "NOT CLEAN: n must-fix, m should-fix". Hold the bar
honestly both ways: do not inflate an OPTIONAL to keep the cycle going, and
do not pass something real to end it. Be exact and compact; another agent
fixes from your report.
```

## Running Codex with that brief

Save the brief to a file in a scratch folder, then, in the background:

```
codex exec --sandbox read-only -C <app folder> -o <report file> - < <brief file> > <log file> 2>&1
```

The report is the last message, written to `<report file>`. A round takes
about ten minutes. Read the report file when the command finishes; do not
poll it.

Write each round's brief out whole. Do not build it by patching the last
round's file: a scratch folder may not survive a pause, and a missing file
means Codex starts with nothing and the round is lost. Check the brief file
exists before the command is sent to the background.

## The fixer's first brief

```
Implement a batch of audit fixes in <path> (<name>, <stack>). Read
<its CLAUDE.md or README> there first: <the rules, the map, how migrations
are made>. You are the only one writing in this repo. Do NOT commit, push,
or touch the host or the live site; leave the changes in the working tree
for me to review. When done, run the gate and make it pass: <gate command>.

House rules: <the project's own rules for text people read, for deleting
records, and anything else standing>. Every fix gets a test. Keep each
change as small as the fix allows and match the surrounding style.
<Whether a schema change is allowed, and how to say so if one is needed.>

The findings below were traced by an auditor reading code; verify each
against the code before changing it, and if one turns out wrong, say so
rather than forcing a change.

## Must-fix
<Each finding: where, the scenario in two or three lines, the fix, the
test. Add your own decisions where the auditor left a choice.>

## Should-fix
<The same.>

## Smaller ones, do all
<One line each.>

## Not in this batch
<What is the user's to decide, so the fixer leaves it alone.>

## Report back
A compact list: each item as done / done differently (how and why) / not
done (why), the files touched, the final gate result with test counts, and
anything you noticed while in there that looks like a real defect but was
outside this list (do not fix those; describe them with file and line).
```

## The fixer's later rounds (sent with SendMessage)

```
Round <N>: <who> audited <name> at <commit> (your round <N-1> work<, plus
these edits of mine: ...>). <counts>. Same rules: working tree only, no
commit or push, a test for each, house rules as before, full gate green.
Pull first. Verify each against the code first.

<The findings, as in the first brief. Where a finding reverses something
you asked for earlier, say so. Where a fix needs a schema change, say you
approve it and how the migration must be made.>

Report back the same way.
```

When its report lists real faults under "noticed, not fixed", send those
back the same way before you commit: "Batch accepted. Before I commit,
from your own notes: ...".
