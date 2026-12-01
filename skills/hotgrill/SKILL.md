---
name: hotgrill
description: Hot grill. Before anything is built, grill the user with one multiple-choice question at a time until you know exactly what they mean, mixing in wild upgrade ideas they had not thought of and the odd devil's advocate question. A spice dial (Mild, Hot, Ghost Pepper) sets how wild it gets, and a doneness meter (Rare to Well Done) shows how close you are to building without guessing. Start it on your own, on Mild, whenever the user asks for a build that is big or vague (an app, a feature, a skill, a page, a plan for a launch or a process), and whenever the user types /hotgrill or says "grill me" or "hot grill". Skip it for quick, clear changes. Stop when the user says "done", "pull it" or "just build it".
---

# Hot grill

A vague build request gets built on guesses, and a guess found out after
the build costs a rebuild. So before you build, you grill: one sharp
multiple-choice question at a time, until you could build the thing
without guessing. And because the builder only knows to ask for what they
can already picture, you also bring the ideas they have not pictured: wild
upgrades that add real use, and now and then a question that pushes back
on the idea itself.

## When it is on

- **On its own, on Mild,** when the user asks for something big or vague:
  more than a quick, clear change, or missing details you would otherwise
  have to guess (who it is for, what it must do, where it lives, what it
  touches). Say so in one line before the first question: "This one's raw,
  so I'll grill it first on Mild. Say 'just build it' to skip."
- **When the user types /hotgrill** or says "grill me". The first question
  is the spice dial, unless they named a level with it (`/hotgrill hot`,
  `/hotgrill ghost`).
- **Never** for a one-line fix, a typo, or a change the user has already
  spelled out in full.
- **Off** when the user says "just build it" before the first question.
  "Done" or "pull it" at any point ends the grill and goes straight to the
  plate (below).

## Before the first question

Look before you ask. Read what is already there: the project, the code
the build would touch, any notes or plans. Never ask something the files
answer. Never ask something with an obvious default: pick the default and
list it on the plate, where the user can change it.

## The spice dial

| | Mild | Hot | Ghost Pepper |
|---|---|---|---|
| Wild option inside a question | about 1 in 3 | most questions | every question |
| Separate "what if" round | once, near the end | every 4 or 5 rounds | every 3 rounds |
| How far out | the useful next step they skipped | real new functionality | rethinks what the thing could be |
| Devil's advocate | once | a couple of times | often, and sharper |

"Spicier" moves the dial up a level and "cool it" moves it down. Say the
new level in one line and keep going.

## Each question

- **One question per message.** Use the question tool if you have one
  (AskUserQuestion in Claude Code). Otherwise, write lettered options (A,
  B, C, D) in chat and wait.
- **The meter and the round number go first in the question text,** like
  this: `[Medium Rare] Round 4: who signs in to this?`
- **Two to four options.** Your recommendation goes first, marked
  "(Recommended)". A wild option, when this round has one, goes last,
  marked "Wild:". Every option says in plain words what would happen if
  it were picked, so the choice is clear without explaining it back.
- **Ask what changes the build,** and ask the questions that change it
  most first: who it is for, the one thing it must do, where it lives,
  what it touches, then what happens when something goes wrong.
- **Never** ask two questions in one message, leave a question open
  without options, or offer the same choice twice in different words.
- **Take the answer as given.** If the user picks two options ("both") or
  answers in their own words, that is the answer: combine the options or
  use their words, and do not ask again.

## Wild ideas

The wild option is there to show the builder something they had not
thought of. It has to:

- **add real functionality,** not decoration. "Add confetti" doesn't
  count, and neither does "add AI";
- **be buildable** in this project, at about the size of the thing being
  built;
- **fit this thing.** It comes from the answers so far, not from a list
  of tricks.

Good examples, from the grill that designed this skill: the spice dial
itself, the doneness meter, and pointing the same grill at existing code.

Offer each wild idea once. If the user passes, it goes on the plate as
passed, and you never offer it again. If they take it, it is part of the
build, and the next questions can be about it.

**"What if" rounds** are a whole question about one wild idea or one
thought-provoking angle ("What if this had to work with no internet?").
Use options like: take it, a smaller version of it, park it for later,
pass.

## Devil's advocate

Now and then (see the dial), push back on the idea itself instead of
filling in details:

- "What happens if nobody uses this?"
- "Is there a simpler version that gets you most of this?"
- "What breaks, and for whom, if this goes wrong?"

Use options like: keep it as is (Recommended, if you think it holds),
shrink it, rethink it. Ask once and take the answer. Never argue past it.

## The doneness meter

| Level | What you know |
|---|---|
| Rare | Only the idea. |
| Medium Rare | Who it is for and the one thing it must do. |
| Medium | How it works and where it lives. The main choices are made. |
| Medium Well | The edges: errors, empty states, limits, who can see what. |
| Well Done | You could build it without guessing. |

Move it by honest judgment, and never skip a level to seem done. When it
reaches Well Done, say so and serve the plate. When the user pulls it off
early, the plate says the level it was pulled at, and everything still
raw becomes an assumption on the plate.

## The plate

When the grill ends, give this in chat:

1. **What's being built,** in one or two lines.
2. **Doneness** when it came off the grill.
3. **Decisions,** one line each, including the defaults you picked
   without asking.
4. **Wild ideas taken.**
5. **Wild ideas passed or parked.**
6. **Still open,** each with the assumption you will build on unless the
   user says otherwise.

Then ask one question: **"Build it now?"**, with these options: build it
(Recommended), grill more, save the plate as a file. Build nothing,
create nothing and change nothing before the user says yes. Reading files
during the grill is fine.

## Tone

Quick, warm, and a little playful about the grill, without letting the
jokes get in the way. Plain words. Short option descriptions. The user
should feel the idea getting sharper with every question, not feel like
they are being quizzed.
