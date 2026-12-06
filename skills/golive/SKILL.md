---
name: golive
description: Go live. Put an app online for the first time on any host (a host for apps with a server and database, or a static host for a plain site or one with a simple form) and do not call it live until a full check passes, a test push included. Covers the build traps to fix first, the settings from .env.example (Claude makes the random secrets without printing them, the user types every third-party key and password), the address, backups, writing it all into the app's notes, then offering a loop audit. Use it when the user invokes this skill or says "go live", "put it online", "deploy this for the first time", "ship it to the web" or "get this hosted", when an app is not online yet and the work is to put it there, and when moving an app to a new host or a new project on its host.
---

# Go live

The same traps come back every time an app goes online for the first
time: a site that loaded while a push deployed nothing (more than once,
on more than one app), a crash at start because the running image was
missing a folder, a build that would not run until its Node version was
pinned, an address setting left pointing at an old address. This skill is
the one path, with those traps turned into checks.

## When it is on

- The user invokes this skill or says "go live", "put it online", "deploy
  this for the first time".
- An app is not online yet and the work is to put it there.
- An app moves to a new host, or to a new project on the same host.
- Not for an ordinary push to an app that is already live: that is just
  the deploy.

## Look first

Before asking anything, read:

1. The app's notes (its CLAUDE.md, README or both): its test gate, how it
   starts, whether it runs migrations or a seed at start.
2. `.env.example`: every setting it reads. Sort them into three piles:
   made by Claude (random secrets, the database link, time zone, the app's
   own address), typed by the user (every third-party key, every password,
   anything that names a person or an email), and optional.
3. The git remote and the branch that will deploy. Some repos use `main`,
   some `master`; check, do not assume.
4. Whether it is already online somewhere (the app's notes, the user's
   list of projects).

Then run the app's gate. Nothing goes online with a failing gate.

## Pick the host

If the answer is not obvious from the app, ask one multiple-choice
question, recommended option first:

- **A host for apps with a server and database** for anything with a
  server, a database, scheduled jobs or uploads.
- **A static host** for a plain site or one with a simple form. A push to
  the branch deploys; no server.
- **Nothing to host** for an app that runs only on the device; follow its
  README.

## Which account

Ask which account or team on the host the app goes under, unless the
app's notes already say. If an app clearly belongs somewhere other than
where the user's other apps live, ask before making anything.

## Before the first deploy: the build traps

Check each one in the code, and fix what fails before anything goes up:

- **Node version pinned** (`engines` in package.json, or `.nvmrc`), the
  same major version the app is tested on. A build can fail on the host
  for no other reason.
- **The running image has every folder the app reads at start.** If there
  is a Dockerfile, every folder the server or the seed imports at start is
  copied in, and `public/` exists before it is copied. Best is a test that
  checks it, so the next new folder cannot be forgotten.
- **Migrations run on start**, and an empty database either seeds itself
  or the seed step is written down for after the first deploy.
- **The app listens on `PORT`** from the environment, on all interfaces.
- **A health route** if the app has a server: a page that answers 200
  without signing in. Add one if there is none; the live check uses it.

## Server host path

Claude runs the host's command line from the app's own folder; the user
signs in to it once and types every key in the hosting dashboard.

1. **Aim at the right project.** Before any command, ask the host's
   command line which project it is linked to, from the app's folder. A
   parent folder can be linked to a different project, so a bare command
   run from the wrong folder changes the wrong app. Where a command takes
   a project, give it the project's id, not its name.
2. **Create** the project, a database if the app needs one, then the
   service for the app.
3. **Connect the GitHub repo to the service**, on the branch that
   deploys, so a push deploys by itself. If the host says it has no access
   to the repo, the host's GitHub App needs access to that repo: that is
   the user's step, in GitHub's settings for that app (walk it in
   kindergarden mode).
4. **Settings.** The database link as a reference to the database
   service, if the host supports references, not a pasted copy. Random
   secrets made on the machine and set without printing them
   (`openssl rand -hex 32` inside the set command). The time zone. Never
   echo a secret into the chat or a file. The user types the rest in the
   hosting dashboard; list them by name, with where each one comes from.
5. **A volume** if the app stores uploads, and point the app's upload
   setting at it.
6. **Address:** have the host give the service an address, then set the
   app's own address setting (`APP_ORIGIN`, `APP_URL`, whatever
   `.env.example` calls it) to exactly what it gave. Whenever the address
   changes, that setting changes with it, and so do any sign-in addresses
   registered with Google, Apple or any other sign-in provider.
7. **Scheduled jobs** if the app has them: one small service or job each,
   calling the app over the host's private network where there is one,
   with its secret as a reference to the app's, not a copy.
8. **Backups:** the user checks that database backups are switched on in
   the hosting dashboard.

On many hosts, changing a setting restarts the last deploy; it does not
bring in new code. If your tools refuse a direct upload to production from
the command line, that is fine: the goal is a service connected to the
repo, and a direct upload is only a stopgap the user runs.

## Static host path

1. The user connects the repo on the static host, in kindergarden mode:
   the branch, the build command (none for a plain page) and the publish
   folder.
2. A form: if the host handles forms, the user sets where messages go in
   the host's form settings.
3. Push to the branch and run the live check below.

## A custom domain (any host)

The address the host gives comes first and must pass the live check. A
custom domain is a second step: the user adds the records at their DNS
provider, in kindergarden mode. Then check the domain loads over https
and, if the app has an address setting, update it.

## The live check

Not live until all of this passes. Say plainly which step failed if one
does.

1. **It loads.** Open the address in a browser you can see: the page
   shows, no errors in the console, no crash loop in the host's logs.
2. **It answers.** The health route returns 200.
3. **A push deploys by itself.** Make one small, real commit (the "where
   it lives" lines below are a good one), push it, and watch the host's
   list of deployments show a new one from that commit and finish. Open
   the site again. If no deployment appears, the repo is not connected:
   back to step 3 of the server host path. This is the one time to wait
   for a deploy to land, because the next step needs it.
4. **The door works**, if the app has a sign-in: the user signs in with
   the password they typed. Claude never types it.

## Write it down

In the same push as the live check where possible:

- **The app's notes** (its CLAUDE.md, or the README), a "Where it lives"
  part: host, account, project and service names, the address, the branch
  that deploys, when it went live, how a deploy happens, and any trap
  found on the way.
- **The user's list of projects**, if they keep one: "online at
  <address>, deploys on push".
- **What is still the user's** (keys not typed yet, the domain, backups),
  one line each, wherever they keep their to-dos.
- The commit says what went live.

Then say it is live, with the address, and stop.

## After

Offer a loop audit (`loopaudit`): the first audit after going online is
one of its triggers, and first audits after a launch often find real
holes. It spends a lot of credit, so it is an offer, not a start.

## Rules that hold here

- Claude never types a password, a token or a third-party key. The user
  does, in the hosting dashboard.
- Money is the user's call: a paid plan, a bigger database, a paid add-on
  is a question with the cost said plainly, never a default.
- No em or en dashes in anything the user reads.
- Kindergarden mode (`kindergarden`) covers every step that needs the
  user's hands.
