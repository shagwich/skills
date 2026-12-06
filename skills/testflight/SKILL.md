---
name: testflight
description: TestFlight. Send an iPhone build of an app to TestFlight and do not call it shipped until Apple has processed it, it sits in the right tester group with plain "what to test" notes, and its build number is written where the app keeps it. Covers the build number, signing and archiving with an App Store Connect API key, the upload, waiting for processing, internal and external groups, Beta App Review, the iCloud schema, build expiry, and the list of what only the user can do. Use it when the user invokes this skill or says "send a build", "TestFlight", "new iPhone build", "push it to my phone" or "get it to the testers", when a change touches an app's native side (Swift, a widget, a plugin, Info.plist, entitlements, an iCloud schema), and when an app's newest TestFlight build is close to 90 days old.
---

# TestFlight

An iPhone build is not a push. A web change goes live when the host
deploys it; a phone build has to be numbered, signed on a Mac that holds
the keys, uploaded, processed by Apple, put in a group, and sometimes
reviewed by Apple, and every one of those steps can fail on its own. This
skill is the one path, with the usual failures turned into checks.

The app's own scripts and notes are the source of truth for how it builds;
this file says what to check, never a copy of the scripts.

## When it is on

- The user invokes this skill or says "send a build", "TestFlight", "new
  iPhone build", "push it to my phone" or "get it to the testers".
- A change you just made touches the native side and the user wants it on
  a phone.
- An app's newest TestFlight build is 80 days old or more (see "Builds
  expire").
- Not for a web change in an app whose phone app only opens a website (a
  thin shell around a hosted page): the web deploy is the release and
  every phone sees it at once. Say so instead of building.

## Find the app's own way first

Every app that has shipped to TestFlight before has its own way of doing
it. Before running anything, look for it:

- **Scripts:** a build and upload script (often in `scripts/`), an App
  Store Connect helper that talks to the API, a script that makes the
  Store provisioning profiles, and a script that adds a build to groups
  and sets its notes.
- **Notes:** a TestFlight section in the app's README or Claude notes
  file: the app id, the group names, the version rule, where the last
  build number is written, and anything waiting (a review still pending,
  a hold the user put on the public link).
- **The export plist** and the signing settings the scripts expect.

Use what is there. Where a step has no script, do it by hand with the
same API calls the other scripts use (or with `xcodebuild` and
`xcrun altool` directly), and when the build is done, offer to save
those calls as the app's own script so the next build is one command.
If the app has no TestFlight notes at all, write them as part of this
build (see "Record the build").

## Look first

Before building anything:

1. **Which app, and which Mac.** Only a Mac with the App Store Connect
   API key (commonly kept under `~/.appstoreconnect/`, with the key id and
   issuer in a settings file beside it) and the signing certificate can
   sign. Check the folder exists with `ls`; never print or open what is
   inside it. On a Mac without the keys, stop and say the build has to run
   on the build Mac.
2. **`git pull`** in the app, and the tree is clean. A build carries
   whatever is on disk, so a half-finished change goes out with it.
3. **Read the app's TestFlight notes** for its groups, its version rule
   and anything waiting.
4. **Run the app's checks** (tests, a simulator build) and stop on red.
5. **Is a review still waiting?** Apple will not take a second build of
   an app for Beta App Review while an earlier one is still waiting. The
   new build can still go to the internal group; say that the external
   group keeps the old build until the first review is done, and write it
   down.
6. **Local files that must ride inside the app.** Git-ignored settings
   files (a local plist with a server address, say) are per Mac. The build
   should refuse to run without them and check they made it into the
   archive; if the app's script does not, add those two checks.
7. **Capabilities.** If the change adds one (iCloud, Push, App Groups,
   WeatherKit, Associated Domains, Live Activities), it must be ticked on
   the App ID first and the Store profile remade, or the export fails to
   sign. Some, such as App Groups and WeatherKit, cannot be ticked through
   the API: that is a step for the user on developer.apple.com.

## 1. The build number

- Every upload needs a build number higher than any before it. The date
  and minute works well, `$(date +%Y%m%d%H%M)`, passed as
  `CURRENT_PROJECT_VERSION` on the `xcodebuild archive` line. Do not edit
  the project file for it and do not commit a bump.
- Keep the marketing version (`MARKETING_VERSION`) as it is. A new
  version number sends the first build of it back through a full Beta App
  Review, which can take a day or two and stops an external group getting
  anything meanwhile. Changing it is the user's call: ask, recommending to
  keep it.
- Write the number down the moment the upload succeeds, in a file the
  app keeps for it. Every later step works on that exact number, never on
  "the newest build", which can be an older upload still being processed.

## 2. Sign and archive

- Sign with the App Store Connect API key, not with an Apple ID signed in
  to Xcode; the key works headless and the same way every time. If the
  scripts unlock a build keychain by reading a password file, never echo,
  print or paste that file, the `.p8` key or the settings file.
- Manual signing with the "Apple Distribution" certificate and the app's
  Store profile(s). An app with extensions (widgets, a share or camera
  extension) needs one Store profile per bundle id, all named in the
  export plist.
- The export plist: method `app-store-connect`, signing `manual`, the
  team, and each bundle id mapped to its Store profile. It holds no
  secret; if it is missing, write it and keep it in the repo.
- `ITSAppUsesNonExemptEncryption` is `false` in Info.plist for apps that
  only use HTTPS, so Apple does not ask the export question on every
  build. A new app needs it.
- Entitlements may say `aps-environment` development; the App Store
  export switches it to production. Do not hand-edit it to production.
- Apps built with a web wrapper tool that rewrites the Xcode project on
  sync: `git diff` the project before archiving. A sync can quietly change
  deployment targets, and a raised or lowered target breaks an extension.
  Keep a target that must not move in an `.xcconfig` file.
- A profile has expired or lost a capability: remake it, then archive
  again.

## 3. Upload and wait

- `xcrun altool --upload-app` with the key id and issuer read from the
  settings file by the script, never shown in the chat.
- Apple then processes the build for a few minutes to half an hour. Wait
  for the processing state `VALID` on that exact build number, polling
  the API. `INVALID` or `FAILED`: read Apple's email or the build's
  errors, fix, and upload again with a new number.

## 4. The right group

- **Internal group.** No review; testers must be App Store Connect users
  on the team. It gets every build, so the user tries a build on their
  own phone before anyone else does. When in doubt, a build goes here
  only.
- **External group.** Testers join by a public link or an email. The
  first build of each version needs Beta App Review; later builds of an
  approved version usually pass in minutes. Add the build to the group,
  then submit it for review if its external state is
  `READY_FOR_BETA_SUBMISSION`. The public link only lets people in once a
  build is approved.
- Adding the build to the app's standing groups is part of "send a
  build". A new external group, a public link switched on, or a new
  audience is the user's call: ask first.

## 5. "What to test" notes

- One short paragraph per build in the build's `whatsNew`. It is what a
  tester reads in the TestFlight app before installing.
- Written from what changed since the last build (the commits or the
  app's change notes), in plain words, no file names. Say what to tap to
  try it.
- Match the reader: a relative trying a home app reads it differently
  from a work team using a tool every day. Nothing a tester should not
  see: no money, no other people's names, no internal notes.
- For an external group, show the text in the chat in the same message
  you send the build with, so the user sees what testers read.

## 6. Record the build

The build is not shipped until it is written down where the app keeps
it, in the same session:

- The build number, which group has it, and its review state (not
  needed, waiting, or approved), in the app's TestFlight notes and the
  build number file.
- Anything in the app's notes or to-do list that said "coming with the
  next iPhone build" is now true: update its wording in the same commit.
- **A new app:** add a TestFlight section to its notes with the same
  facts (app id, groups, version rule, where the number lives) before the
  first build is called shipped.
- Commit and push, as for any work.

## Builds expire

A TestFlight build stops opening 90 days after its upload. For any app
with testers who depend on it, upload at least every 80 days even with no
change. When this skill runs, check the newest build's upload date for
the app; if it is past 80 days on any other app you know of, say so in
one line.

## iCloud (CloudKit) apps

- A TestFlight build talks to the **Production** iCloud environment; an
  Xcode build talks to Development. Anything tested from Xcode proves
  nothing about TestFlight, and a two-phone test needs TestFlight builds
  on both phones.
- Schema changes: edit the app's schema file, import it to Development
  with `xcrun cktool import-schema`, then the **user** presses Deploy
  Schema Changes in the CloudKit Console. A build whose code needs a field
  or record type that is not in Production fails for every tester.
- If the app shares records, the share record type `"cloudkit.share"`
  must be in the schema and deployed, or Production refuses every invite.
- A deployed field can never be removed or retyped. Add fields; never
  change one.
- Before uploading a build that needs a schema change, ask whether the
  user has deployed it to Production. If not, the build still goes to the
  internal group, and the user's step comes first in the reply.

## What only the user does

Claude never types a password, a token or a key, and never signs in to
Apple as the user. When the two of you do these together, walk them one
small step at a time (the `kindergarden` skill in this plugin does
exactly that); do not repeat its steps here.

- **App Store Connect clicks:** making a new app's page (the API cannot),
  Test Information (description, feedback email, privacy page address,
  contact details), and anything under Users and Access.
- **Reviewer account:** an external group's first review needs a sign-in
  for Apple's reviewer if the app has one. Claude can prepare the account
  on the app's side; the user chooses the password and types it into App
  Store Connect. It is never in a file or the chat. Remove the account
  once no review is pending.
- **Public link:** switching it on, and sending it to people. Before the
  link goes to a new audience, remind the user once that TestFlight shows
  testers the developer account's name: their own legal name on a
  personal account, the company's on an organization account.
- **Internal testers:** inviting a person to App Store Connect (role,
  which apps), and the person accepting the email on their phone. The
  invite expires after a few days. Once they have accepted, Claude can add
  them to the internal group through the API; they show as Invited until
  they install.
- **developer.apple.com:** capabilities the API cannot tick.
- **iCloud schema deploy to Production** in the CloudKit Console.
- **New keys:** an API key with a narrower role for a server that only
  reads TestFlight data, rather than reusing the Admin key.
- **The developer membership:** moving it to a company, renewing it, and
  anything that costs money.
- **On the tester's phone:** TestFlight, the app, Automatic Updates on.

## A new phone app

The first build of a new app goes through all of the above once, plus:

1. The user makes the app's page in App Store Connect; Claude registers
   the bundle id(s) and makes the Store profile(s) through the API.
2. If another app in the same workspace already ships to TestFlight, copy
   the shape, not the contents, of its build script, API helper, export
   plist and group script, with the new app's own bundle id, profile names
   and app id. Keep the checks: the local settings file present and inside
   the archive, the build number written to a file, the group script
   working only on that number.
3. `ITSAppUsesNonExemptEncryption` false if HTTPS only, and an app icon.
4. Internal group first. An external group and its review come when the
   user asks for them.
5. Add the TestFlight section to the app's notes.

## Asking the user

One question at a time, multiple choice, the recommended option first.
The usual ones:

- Which group: internal only (recommended for a first try of a change),
  internal and the external group, or external only.
- The version number: keep it (recommended) or raise it, saying that
  raising it means a full review.
- A pending review blocks the external group: ship to internal now and
  send the external one after the review (recommended), or wait.

Do not ask about anything the app's notes already settle.

## Before saying it shipped

- The upload succeeded and that exact build number is `VALID` at Apple.
- It is in the group(s) agreed, with notes, and the review state is known
  (not needed, waiting, or approved).
- It is written where the app keeps it, committed and pushed.
- The reply says, in a few lines: the build number, what is in it, which
  group has it, whether a review is waiting, and the user's steps still
  open, one line each.
