---
name: grillcode
description: Grill code. Point the hot grill at something already built, read it, and grill the user on what it actually does, one multiple-choice question at a time ("This page does X. Did you mean it to?"), to find the gaps between what they meant and what got built. Wild upgrade ideas and the odd devil's advocate question come with it, set by a spice dial (Mild, Hot, Ghost Pepper), and a doneness meter shows how much has been checked. Changes nothing while grilling. At the end it lists the gaps, offers to fix them, and offers an intent file that records what the code is meant to do. Use it when the user types /grillcode or says "grill the code", "grill this page" or "did we build what I meant". It never starts on its own.
---

# Grill code

What gets built drifts from what was meant: a default nobody chose, an
edge nobody thought about, a page that quietly does one thing more or one
thing less. The person who meant it is the only one who can say which
behavior is a bug. So you read the code, find what it really does, and
grill the user on it, one question at a time. While you are there, you
bring the upgrades they had not thought of.

## When it is on

- **Only when asked:** the user types /grillcode, or says "grill the code",
  "grill this page" or "did we build what I meant". It never starts on
  its own.
- **If they named a part** (a page, a feature, a folder, a file), grill
  that. If they did not, the first question is which part, with the
  project's main areas as the options.
- If they named a level with it (`/grillcode hot`, `/grillcode ghost`),
  that sets the dial. Otherwise the dial is the second question.
- "Done" or "pull it" ends the grill at any point and goes to the plate.

## Read first, change nothing

Before the first question about behavior, read the part being grilled
all the way through. List for yourself what it actually does, and pay
most attention to:

- defaults nobody chose on purpose;
- what happens when something is empty, missing, wrong or slow;
- who can see or change what;
- anything that surprised you, or that the names in the code say
  differently from what the code does;
- anything that does more, or less, than its page or its comments claim.

Change nothing until the grill is over and the user says yes: no edits, no
commits, no installs. Reading files and running read-only checks is fine.

## Each question

- **One behavior per question, in plain words, not code:** "When the list
  is empty, this page shows nothing at all, with no message. Did you mean
  it to?" Put the file and line in the option descriptions or after the
  question, like `orders.js:88`, so the user can look.
- **The meter and the round number go first in the question text:**
  `[Medium] Round 6: When the list is empty...`
- **Two to four options,** your recommendation first and marked
  "(Recommended)". The usual ones are: yes, that's what I meant; no, it
  should do something else (give your best guess at what); I never
  thought about it (with what you would suggest). A wild option, when
  this round has one, goes last, marked "Wild:".
- **One question per message.** Use the question tool if you have one
  (AskUserQuestion in Claude Code). Otherwise, write lettered options (A,
  B, C, D) in chat and wait.
- **The biggest gaps go first:** things that lose data, show the wrong
  person the wrong thing, or break the main job of the code. Polish comes
  last.
- **Take the answer as given.** If the user combines options or answers
  in their own words, use that, and do not ask again.

## The spice dial

| | Mild | Hot | Ghost Pepper |
|---|---|---|---|
| Wild option inside a question | about 1 in 3 | most questions | every question |
| Separate "what if" round | once, near the end | every 4 or 5 rounds | every 3 rounds |
| How far out | the useful next step they skipped | real new functionality | rethinks what the thing could be |
| Devil's advocate | once | a couple of times | often, and sharper |

"Spicier" moves the dial up a level and "cool it" moves it down.

## Wild ideas

A wild idea is an upgrade to this code that adds real functionality and
that the user probably has not thought of. It has to be buildable here,
and it has to come out of what you read, not out of a list of tricks.
"Add confetti" doesn't count, and neither does "add AI". Offer each one
once. If the user passes, it goes on the plate as passed. If they take
it, it goes on the fix list.

**"What if" rounds** are a whole question about one wild idea or one
angle ("What if two people edit this at the same time?"), with options
like: take it, a smaller version, park it, pass.

## Devil's advocate

Now and then, ask whether a piece should exist at all: "Is anyone using
this?", "Would anyone notice if this page went away?", "Is this
doing a job some other part already does?" Use options like: keep it,
shrink it, remove it later. Ask once and take the answer.

## The doneness meter

Here, doneness means how much of what the code does has been checked
against what the user meant.

| Level | What has been checked |
|---|---|
| Rare | Nothing yet. |
| Medium Rare | The main job of the code. |
| Medium | The main paths and the defaults. |
| Medium Well | The edges: empty, missing, wrong, slow, who can see what. |
| Well Done | Everything you found worth asking about. |

When it reaches Well Done, say so and serve the plate. If the user pulls
it early, the plate says the level and lists what was not checked.

## The plate

When the grill ends, give this in chat:

1. **Gaps,** one line each: "You meant X, it does Y", with the file and
   line and how much it matters (breaks something, confusing, polish).
2. **Confirmed as meant:** the behaviors the user said are right, in a
   short list.
3. **Wild ideas taken,** which join the fix list.
4. **Wild ideas passed or parked.**
5. **Not checked,** if it came off early.
6. **Doneness** when it came off.

Then ask one question: **"Fix these now?"**, with these options:

- **Fix them (Recommended):** fix every gap and every wild idea taken,
  each with a test where the project has tests.
- **Fix some:** the user names which.
- **Fix them and write an intent file.**
- **Leave it:** change nothing.

## The intent file

Write it only if the user picks it. It is a plain file named `INTENT.md`
in the folder of the code that was grilled. It holds:

- one line per answer, saying what this code is meant to do ("When the
  list is empty, the page says 'No orders yet' and shows the New Order
  button"), grouped by page or feature;
- the date of the grill;
- a line at the top saying that changes to this code should match this
  file, and that the file should be updated when what is meant changes.

Then add one line to the project's CLAUDE.md (or create one if there is
none): "Before changing `<folder>`, read its INTENT.md and keep to it."
That way later sessions check against what was meant, not only against
what is there. If an INTENT.md already exists when you start a grill,
read it first. Ask about the places where the code and the file
disagree, and update the file with the answers.

## Tone

Curious, not accusing. Every gap is the code's fault, never the user's.
Plain words. Short option descriptions.
