---
name: jevmind
description: Jev mind. Turn an app's records into a mind map that Jev, TypeSafe's fast decision model, can find its way around for the app's assistant, with a gate in front that sorts every question before anything is searched. Every record becomes a thing with a one-line card, tags by kind of detail (who, where, when, which part of the business), ties to the things it belongs with, and a growing list of other words people use for it, plus a rulebook that names every table and fails the build when one is added without a decision. The gate decides whether a question is about something findable (answer from the map, no model), needs records and thinking (find, then hand to a writing model), or is pure thinking (skip the map), and says "nothing on the map called X" at once when the thing does not exist. Use it when the user says "Jev mind", "filing map", "tag system" or "make this searchable for Jev" or for the assistant, or invokes this skill; when adding search or an assistant to an app; when deciding which model answers an app's thinking questions; and whenever a build adds a new kind of record to an app that already has a Jev mind.
---

# Jev mind

The picture: a mind map, where every record has identifying details (a
name, a date, a type of file, a place), each detail can be said in many
different words, and every record is tied to the things it belongs to: a
client to the invoice, the invoice to the job, the job to its place. As
dynamic as possible.

And a **gate** in front, so anything using the Jev mind does not waste
time looking for things it does not know about or that do not exist.
Questions that need reasoning go to a writing model instead of a search;
questions about something that is not there are told so at once.

## Jev, and the writer

The whole thing is built around **Jev**, the System One model from
TypeSafe. Jev does not read or search, and it does not write. It takes the
app's state and typed questions and answers each with a judgment and a
probability. Two of its primitives do all the work here:

- **Choice:** pick one option from a list of one-line descriptions. Its
  confidence says how sure it is.
- **Noul:** the probability that a statement is true ("this reply answers
  the question without guessing").

Before building, read TypeSafe's docs: start at the index,
https://docs.typesafe.ai/llms.txt, then the pages for Choice, Noul,
Confidence, and the HTTP API or the SDK for the app's language. Check
there how many options one Choice may hold; the cards below are sized to
fit. Jev needs a TypeSafe API key, kept in the app's settings, never in
code. Everything here also works, more slowly and with fewer answers
coming straight from the map, with no key at all (see "Works with no Jev
key").

The other model is **the writer**: whatever model the app already uses to
write answers in words.

So "easy for Jev" means four things: every thing has a card short enough
to be one option, there is always a way to cut the choice down to a list
that fits, the words a person uses can be matched to the words a record
uses before Jev is asked, and Jev is told up front what kind of question
it is looking at, so it never hunts the map for an answer the map cannot
hold.

Code does the filing from the record's own fields. Jev only sorts and
finds. No model writes a tag, a tie or a card, so the map costs nothing to
keep and is never wrong in a way nobody can explain. (The one thing a
model wrote that may sit on the map is a kept thought, saved by a person's
tap and marked as an AI's answer; see the extras.)

The overall shape is: **state, then Jev decides, then a model writes only
if words are needed, then code disposes.** Code always has the last word
on what is shown or done.

## The five parts

Build all five. They are small, and the map does not work with one missing.

1. **Things.** One row per record a person might look for: its kind, its
   id, a title, the words worth searching, a link that opens it, a date,
   plus a **card** (one line, at most 160 characters: the title, then the
   details the title does not already say) and an **area** (the three to
   six drawers the app's own menu already has).
2. **Tags.** One row per identifying detail of a thing, under a **facet**.
   Start from these and change them to fit the app: business or team, who,
   where, when, stage, number, kind, file type. Store the value as written
   and a normalised copy for comparing (lower case, no accents or
   punctuation, single spaces). Things that share a tag meet at it; that
   is what makes it a map and not a list.
3. **Ties.** One row per direct link between two things, stored once, from
   the thing that names the other (its foreign key), and read both ways.
4. **Other words.** Pairs a person adds: what people say, what the records
   say. Read them **when the question is asked**, never baked into the
   index, so a new one works at once. Both directions. One live pair of the
   same two words. Taken out by a stamp, never deleted.
5. **The rulebook.** One list in code naming **every table or collection
   in the app** with exactly one of: filed as a kind of thing; part of
   another kind's card; it is a tag; not filed yet (and what it would
   take); never (and why). A test reads the schema and fails when a table
   has no line. This is the part that keeps "every aspect is on the map"
   true after the day it is built. The gate reads it too: a question about
   a kind on the "not yet" or "never" list is answered "that is not on the
   map" without a search.

## The gate

Every question is sorted into one of three kinds before the map is walked:

- **Find it.** A thing on the map answers it: "where's the invoice for Oak
  Street", "when is the next inspection". The map finds it, and if opening
  it answers by itself, the link (or the card, spoken) is the reply and no
  model writes.
- **Find, then think.** It needs records and a judgment: "should we raise
  the price on the Oak Street job", "is Sam ahead on his jobs this week".
  The map finds the records, and they go to the writer with the question.
- **Just think.** Nothing on the map bears on it: "how do I word a polite
  reminder", "what's a fair way to split a weekend shift". The map is
  skipped: no tie walk, no drawer browse, no cards in the brief. It goes
  straight to the writer.

Plus one answer that is not a kind: **not there.** The question is a find
about a specific thing, and the map has nothing by that name. The reply is
plain and immediate, "Nothing on the map called Smith", with the two or
three closest names when one is near. No model writes, nothing is invented.

### How the gate decides, cheapest first

1. **Code, before Jev.** Take the question's meaningful words and
   put the other words beside them (as in "How a question is answered").
   - If the question names a kind of thing the rulebook marks "not yet" or
     "never", reply that it is not on the map yet (or not kept here), in
     plain words. Done.
   - Find the **specific words**: words that are not common words, not a
     kind's name, not an area's name. For each, look for it among titles,
     tag values and other words, also by near spelling (voice dictation
     turns "Smith" into "Smyth", "Smith's" and "Smit", and all must reach
     Smith). Note any specific word that matches nothing.
   - Run the cheap word search for candidate cards. It is code and costs
     no model, so it runs for every question.
2. **One Jev call** with every question in it (ask independent
   questions over the same state together, never one call each).
   Alongside what the app already asks (which card, and whether it answers
   by itself):
   - `kind`: a choice over find it, find then think, just think, and
     none/other. Each option is one plain line with an example.
   - `weight`: only in apps that let Jev pick the writer (below):
     a choice over light, reasoning, judgment.
   - In apps that browse a drawer when the words find nothing, the drawer
     and business questions ride in the same call instead of a second one.
   Jev sees the candidate cards, so it knows whether something
   matching is there.
3. **Code disposes.**
   - Find it, and a card answers by itself: the card is the reply.
   - Find it, and a specific word matched nothing and no candidate covers
     it: **not there**. A find that names no specific thing (just a kind
     or a drawer, "my last invoice") still gets the drawer browse.
   - Find it, but nothing answers by itself: show the short list. If the
     person asked a question rather than "show me", it becomes find then
     think.
   - Find then think: the found records, live-checked, go in the writer's
     brief with the question.
   - Just think: the writer gets the question and the app's own rules, and
     no records.
   - **Unsure** (kind confidence under the app's threshold, the none/other
     answer, Jev timed out, or no Jev key): **find, then
     think**. A quick search runs; a record that answers by itself is shown
     without the model; otherwise whatever was found goes to the writer. It
     never misses a record and costs one model call at most.
   - With no Jev key, the "not there" reply still fires when the question
     names a kind on the map plus a specific word that matches nothing
     ("the invoice for Smith"). Everything else is find, then think.

### What the gate is not

- **It does not take actions or small talk.** An app that already sorts
  intents (call someone, add to a list, chat) keeps doing that in the same
  Jev call. The gate applies only when the intent is a question.
- **It does not loosen what code allows.** Find then think and just think
  are advice. No model sets a price, a wage or a schedule; an action the
  answer suggests is a draft a person confirms.
- **It is not a second search system.** It is a few questions in the call
  the app already makes, and a few lines of code around the search the app
  already has.

## The writer

The model that writes when a question needs thinking is chosen **per app,
when that app is built**. Ask the user which, as one multiple-choice
question, with the default first, and write the answer down in the app's
notes.

- **The app's usual writer (default).** Whatever already writes in that
  app gets every thinking question.
- **Jev picks how hard.** The gate's `weight` question rates each
  one light, reasoning or judgment, and the user names the model that fills
  each. Keep the three names in the app's settings, not in code, so one
  can be swapped without a build.
- **Escalate on doubt.** Start with the cheapest model. One Jev noul on
  its reply ("this reply answers the question from what it was given,
  without guessing", high means yes). Under the threshold, the same
  question and brief go one rung up (for example a small model, then a
  mid-size one, then the largest), at most to the top rung. The person sees
  only the last answer, with a small line when it went up.
- **Battle mode.** An optional button, not the default path: the same
  question and brief go to two or three models at once and their answers
  are shown side by side. Jev referees in one call: a noul, "these
  answers agree on the main point", and a choice, "which answer best uses
  the records it was given". Agreement shows as one line on top; disagreement says "they
  disagree" in plain words. Jev's pick is marked, never used to
  hide the others. It costs two or three model calls per press, so it is a
  button, and limited to admins unless the user says otherwise.

A model or provider the app does not already use needs the user's yes
first: that is new spending. Every mode keeps the fallback: if the chosen
model fails, the app's usual writer answers; if that fails, the found card
or a plain "no answer right now".

## Extras

Each is a piece an app turns on when it is built. Ask which ones, as one
multiple-choice question with all of them ticked by default, and write the
answer in the app's notes.

- **Ghost list.** Every "not there" reply is logged: the specific words
  that matched nothing, the kind asked about, which side asked, and when.
  Never the whole question. The page shows them ranked by how often they
  come up, each with one tap: "add as another word for..." (which opens the
  other-word form) or "dismiss" (a stamp, not a delete). It shows what
  people look for that is not on the map. A word that looks like a
  password, PIN, card number or key is never logged.
- **Thoughts get filed.** Under a find-then-think or just-think answer, a
  small "keep this" button. A tap saves the answer as its own kind of
  thing, **thought**, with its own rulebook line:
  - its card begins "An AI's answer, <date>:" and it is never called a
    record;
  - it passes the same secrets test as every other thing;
  - it is seen only on the side that asked (an admin's thought never
    reaches a staff member's assistant);
  - it is tied to the things that were in its brief, and when any of them
    is indexed again with a change, the thought is marked **stale** and
    every reply that uses it says "may be out of date";
  - when the gate later finds it, it may answer by itself only with the
    "An AI's answer, <date>" line spoken or shown first;
  - only an admin may keep one unless the user says otherwise; taken out
    by a stamp, never deleted.
  The same question next time is a fast find, no model.
- **Speed badge.** A small line under every answer, from the trace:
  "found, 0.2 s, no model", "thought by <model>, 3.1 s", "nothing on the
  map", "Battle: 3 models, 4.0 s". It shows the gate working and which
  apps lean on models too much. In a spoken app it is on the screen only,
  never read aloud.
- **Wrong-turn button.** A small "that's not what I meant" under each
  answer. A tap runs the question again as the next kind (a find becomes
  find then think; a just think becomes find then think; a "not there"
  becomes find then think with the closest names), and logs the miss: the
  kind Jev picked, its confidence, the kind the person wanted, the
  side, the date, and the question's meaningful words after the secret
  refusal. The page shows the misses so the kind question's wording and
  threshold can be tuned.

The ghost list and the wrong-turn log hold what people typed, so they keep
the same side rule as everything else, never go in the trace line, and are
stamped out, never deleted.

## Before writing anything

1. Read the app's own notes and its rules about what must never be stored
   or shown.
2. Look for what is already there. If the app already has a search index,
   grow the map out of it rather than beside it. Never leave two search
   systems in one app.
3. List every table. Sort each into the rulebook's five answers. Say the
   "never" list out loud to the user if anything on it is a close call.
4. Ask the user, one multiple-choice question at a time:
   - what it should do first (the assistant finds things; other assistants
     read it; new things file themselves; a page to browse). That sets the
     order;
   - which writer (the usual one first, as the default);
   - which extras (all four ticked by default).
   Everything else has a sensible default: choose it, build it, and write
   it down as "my own choice, yours to change".

## Rules that hold in every app

- **Field by field.** What goes in the index is chosen one field at a
  time, never a whole row. Never a phone number, an email address, a link
  token, a payment id, a password, a key, or a pay rate. A test seeds each
  of those and asserts none appears in any thing, tag, tie or card.
- **Every road out is checked live.** Before anything read from the index
  is shown or handed to a model, its own record is read again and must
  still be one that person may see. The index is a copy and copies go
  stale. This covers search hits, tied things, everything under a tag, any
  list Jev browses, the records in a find-then-think brief, and the
  closest names in a "not there" reply. One function, used everywhere.
- **Each to their own side.** Decide who may read the map in the caller,
  from the live session, and test it. If staff and admins have different
  assistants, a staff assistant never reads an admin-only record, not even
  a row. A "not there" reply never tells one side that the other side has
  something by that name.
- **Rewrite whole.** When a thing is indexed again, its tags and ties are
  replaced in the same transaction, so a detail it no longer has does not
  outlive the change. When a thing leaves, they leave with it.
- **Safe twice.** The job that keeps the index fresh must be safe to run
  twice at once: upserts, and inserts that skip duplicates.
- **Never remove on a time stamp alone.** If a clean-up pass removes "what
  this pass did not see", it must read each candidate's own record again
  first and remove only what is really gone. Two overlapping passes with
  different clocks otherwise empty the index.
- **Hear the whole question.** Look for other words, named kinds and
  specific words across the full question, not only its first few words
  or characters: spoken questions put the thing that matters last.
- **A narrowing step must not hide the untagged.** When Jev is sure
  of a business (or any tag), put those things first and then the rest of
  the drawer. Many things carry no such tag at all.
- **Nothing deleted** from what a person added (an other word, a kept
  thought, a ghost or a wrong turn is stamped as taken out, with who and
  when). The index itself is a copy and may be rebuilt freely.
- **An other word is not a secret's hiding place.** Refuse a pair that
  names a password, a PIN, a card number or a key, and a pair made only of
  words every question contains.
- **Works with no Jev key.** With no Jev key, everything still
  works on words, other words and ties alone, and every thinking question
  is find then think. Log one trace line per question with no personal
  content:
  `ai <touchpoint> gate=<find|find_think|think|not_there|unsure> decide=<jev|fallback|none> <ms> write=<model|none> <ms>`.

## How a question is answered

1. Take the question's meaningful words. Put each other word beside the
   one it stands for, as a group. A group counts once: a thing carrying any
   phrase of a group carries that part of the question.
2. The gate's code step: the rulebook check, the specific words and their
   near spellings, the cheap word search. Lift the things whose kind the
   question names ("the invoice for...").
3. Walk one step along the ties from the best few, and add what is found a
   step behind its source, with a line saying what it goes with. This is
   what answers "the invoice for the job on Oak Street" when the invoice
   never mentions the street. (Cheap code; it runs before Jev so
   the cards are there for the kind question. A "just think" verdict
   throws them away unused.)
4. Give Jev a wide list (about two dozen cards), show the person a
   short one (about five). One call: which kind of question, which card,
   and does opening it answer the question by itself (plus weight, drawer
   and business where the app uses them). If it answers by itself, the
   link is the reply and no model writes.
5. When the words found nothing and the question is a find that names no
   specific thing, let Jev pick among every card in the drawer it
   picked in the same call. Unsure of the drawer, fall back to the newest
   of everything. When the words found nothing and the question named a
   specific thing, the answer is "not there".
6. Find then think, and just think: build the writer's brief (the
   question, the live-checked records for find then think, the app's
   rules), and send it to the writer the app chose.

## The page

Give the admin one page to look at the map and tune it: find a thing; see
it drawn in the middle with its tags on one side and its tied things on
the other, every box a link; open a tag to see everything that shares it;
add and take out other words; see how much is on the map and the
rulebook's "not yet" list in plain words. With the extras on, the same page
holds the ghost list, the wrong turns, and the kept thoughts (stale ones
marked). Draw the picture on the server in the page's own colours so it is
right in light and dark mode with no script.

## Tests to write, and break on purpose

Against a real database, not a double:

- a thing's tags, card and area are what its record says;
- no secret in any thing, tag, tie or card;
- the ties exist, and a tied thing is found by a question that names it
  only by way of the other;
- an other word works the moment it is added, both ways, is refused twice,
  stops working when taken out and is kept;
- several people adding the same pair at the same instant leave one;
- a changed record loses its old tag; a hidden record loses everything;
- two index runs at once leave one of each row;
- a thing hidden a moment ago is not shown by any road, before the index
  has caught up;
- Jev, with a stand-in, is handed the wide list and the kind
  question in one call; the drawer browse happens only when the words find
  nothing and no specific thing was named; the other side's assistant is
  never narrowed and never sees a record;
- the gate, with a stand-in Jev: a "just think" never puts a record in
  the brief and never browses; a find naming "Smith" when there is none
  says "not there" and calls no model; "Smyth" reaches Smith; a kind on
  the "not yet" list is answered without a search; low confidence,
  none/other, a timeout and no Jev key all land on find then think; a "not
  there" never names the other side's thing;
- the writer: each mode the app turned on calls the model it names, falls
  back to the usual writer on failure, and battle mode shows every answer
  even when Jev picks one;
- the extras the app turned on: a ghost and a wrong turn never hold a
  secret or the whole question and never cross sides; a kept thought is
  marked stale when a tied thing changes and is never shown without its
  "An AI's answer" line;
- the rulebook names every table, and only tables that exist.

Then mutation-check the guards: remove the tag rewrite, the live check,
the same-pair guard, the near-spelling match and the unsure fallback one at
a time and confirm a test fails each time. Run the app's own checks before
pushing, and a `loopaudit` (in this plugin) before it is relied on for
anything touching money or sign-in.

## Order of work

1. The rulebook and its test (pure; no database change).
2. The migration: card and area on things, the tag, tie and other-word
   tables. Additive. Make existing things re-read on the next run.
3. Each kind returns its tags and ties; the writer stores them whole.
4. Search takes word groups; the walk along ties; the live check on both.
5. Jev: the wide list, with the gate's kind question in the same
   call.
6. The gate's code step and dispose: specific words, near spellings, "not
   there", the unsure fallback.
7. The writer the user chose for this app.
8. The page.
9. The extras the user turned on.
10. The app's own bookkeeping: its docs, roadmap, decisions (writer,
    extras), changelog.
11. Later stages, in the order the user chose: other assistants read the
    same map through the app's API or MCP connector; new things file
    themselves (rules first, Jev only when the rules find nothing,
    a person's one tap when Jev is unsure); the rulebook's "not
    yet" list, a few kinds at a time; the assistant offering an other word
    when one question finds nothing and the next one does (the ghost list
    is where to start).

## Adding the gate to an app that already has a map

Adding it is steps 5 to 7 and 9 of the order above, on the map that is
already there: the kind question joins the existing Jev call, the code
step goes in front of the existing search, and nothing about the things,
tags or ties changes. Ask the writer and extras questions first.

## Adapting to another app

- **No database** (an app that reads markdown files or an API): the
  things, tags and ties are built in memory or in one JSON file at start
  and on change; the other words live in a small file in the repo. The
  rulebook lists the files and sources instead of tables.
- **On the phone:** the phone builds the cards and sends them; a small
  server asks Jev. The gate's code step can run on the phone, so a
  "not there" needs no network at all.
- **A public app:** the live check is per account. A thing is shown only
  to the account that owns it or to everyone if it is public, decided from
  the live session, never from the index. Other words, ghosts and kept
  thoughts are per account unless the user says they are shared.
- **Another database or language:** Postgres full-text search is a good
  default because it is free and often already there. Anything that can
  match words and rank will do. Do not add a search service or an
  embedding provider without asking the user: that is new spending.
- **Across apps:** each app keeps its own map. Do not copy records between
  apps to index them. If one assistant should search several, it asks each
  app's map and merges the cards.

## Saying what was built

End by telling the user, in plain words: how many kinds of thing are on
the map, what is on the "not yet" list, which writer and extras the app
has, what was tested against a real database, what was not tried (usually
the real Jev and the real models), and what comes next in the order
they chose.
