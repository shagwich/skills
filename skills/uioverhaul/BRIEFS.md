# UI overhaul briefs

One brief, sent four times in one message. Fill the `<...>` parts the same
way for all four; only the "Your skill" block changes per option. Add
nothing of your own taste: the point is four different designs.

## The brief

```
You are one of four designers redesigning the same pages at the same time.
Each of you uses a different design skill. Yours is <SKILL NAME>. Make the
design your skill would make, fully committed. Do not aim for the middle and
do not guess what the others will do.

The app: <app name>, at <absolute app path>. What it is, in two lines:
<who uses it and for what>.

The pages to redesign:
<page 1: route or file, and what it is for>
<page 2 ...>

What they look like now (same for all four designers):
<run folder>/current/  (desktop and phone screenshots, the page text, and
the list of files that draw each page)

Locked, keep exactly (from the app's CLAUDE.md):
<logo file and how it is used>
<colors and fonts the user already chose, with values>
<words that must stay>
<any other recorded decision about the look>

Your skill:
<the block for this option, below>

Your output goes ONLY in: <run folder>/<option folder>/
Work with that folder as your current folder (cd into it first), so any
state your skill keeps (.taste-skill/, .hallmark/, .impeccable/) lands there
and not in the app.
- index.html (one self-contained page per redesigned page if more than one:
  <page-name>.html), opening straight from the folder with no server and no
  build step.
- shot-desktop-<page>.png at 1440 wide and shot-phone-<page>.png at 390 wide.
- notes.md, as below.

Hard rules:
1. Mockups only. Do not edit any file outside your output folder. No git
   commits, no pushes, no package installs into the app. A push to the
   app's main may be a live deploy.
2. No paid AI. Do not generate images with Together AI or any other
   provider, even if a key is set. No calls to ElevenLabs or any AI API.
3. Real content only. Keep the page's real words, names, numbers and
   prices. Invent no quotes, logos, prices, figures or customers. Pictures
   come from the app itself or your skill's own bundled library; never a
   stock-site URL.
4. Follow the app's own writing rules for the page's words:
   <the app's writing rules, or "none">.
5. The locked list holds. If you think something locked should change, say
   so in notes.md under "Your call"; do not change it.
6. Look at your own screenshots before you finish, desktop and phone, and
   fix what is broken.
7. Screenshots: your skill's own tool if it has one; if not, or if it
   fails, the shared one:
   node <skills dir>/design-taste-frontend/scripts/shoot.mjs --url <your
   page> --w 1440 --out <your folder>/shot-desktop-<page>.png --profile
   <your folder>/.chrome --no-tiles
   and the same with --w 390 for shot-phone-<page>.png. Never port 3000.

notes.md, short:
- Look: three lines on the idea of the design (type, color, layout).
- Parts: a list of the named parts of the page (header, menu, hero, cards,
  lists, forms, footer), one line each on what yours does with it, so the
  user can take single parts from different designers.
- Your call: anything you would change on the locked list, or "none".
- Could not do: anything your skill wanted that the rules stopped, or
  "nothing".

Your final message: the paths of your files, then the notes.md text.
```

## The "Your skill" blocks

Put `<skills dir>` as the folder the four design skills are installed in,
found at run time.

**A, Taste**
```
Load the design-taste-frontend skill with the Skill tool (if you have no
Skill tool, read <skills dir>/design-taste-frontend/SKILL.md and follow it).
This is a redesign of an existing page. Build in plain HTML and CSS in your
output folder, from its starter, even if the app uses a framework. Its check
normally runs by itself when a session stops; inside a helper it may not,
so run it yourself: node <skills dir>/design-taste-frontend/scripts/gate.mjs
<your index.html>, fix what it raises, and put its last verdict in notes.md.
Its rules are made for marketing pages; on an app screen some may never
pass. Stop after 3 rounds and list in notes.md what still fails and why.
Never run it with --done to skip a failing check.
```

**B, Impeccable**
```
Load the impeccable skill with the Skill tool (if you have no Skill tool,
read <skills dir>/impeccable/SKILL.md and follow it). This is a redesign:
replace the look, keep the product's content, function and the locked list.
Screenshots with its own tool: <skills dir>/impeccable/scripts/impeccable
shot <page>. If its helper program has to be fetched the first time, it is
checked against the checksums in its folder; if that check fails, stop and
say so.
```

**C, Hallmark**
```
The user names Hallmark for this: run it as "hallmark redesign <page
path>". Load the hallmark skill with the Skill tool (if you have no Skill
tool, read <skills dir>/hallmark/SKILL.md and follow it), and read its
references/redesign.md first. Skip its comp step and its imagegen script
entirely, even if TOGETHER_API_KEY is set: that spends paid credits. Its
capture script may screenshot the current app; library photographs only
through its own theme.mjs photos command, credited in the footer as it asks.
Do not write to the app's .hallmark/ folder; keep its log in your output
folder.
```

**D, Pro Max**
```
Load the ui-ux-pro-max skill with the Skill tool (if you have no Skill tool,
read <skills dir>/ui-ux-pro-max/SKILL.md and follow it). It is a search tool,
not a builder: first run its searches for this kind of product (style,
palette, font pairing, the UX rules for these pages), write what you chose
and why at the top of notes.md, then build the page yourself from what it
returned, and check it against its "Before Delivering App UI" list. It has
no screenshot tool: use the shared one (Hard rule 7).
```
