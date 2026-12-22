# How ReproShot works

This page explains how ReproShot works and why. It contains no steps. For tasks, see [how-to.md](how-to.md). For the
meaning of each setup check, see [setup.md](setup.md).

## Terms

These words have one meaning each on this page.

- snapshot: the saved folder of one capture.
- box: a marked rectangle on an image.
- note: the text of one box.
- title and description: the two texts of a snapshot.
- play session: all snapshots of one play mode run or one app start.
- destination: GitHub, Jira, Linear, Trello, Discord, Slack or a webhook.
- ticket: what a destination receives: an issue, a card or a message.

These names are menu paths.

- ReproShot window: `Window > ReproShot > Open ReproShot`.
- setup window: `Window > ReproShot > Check Setup`.
- Project Settings page: `Edit > Project Settings > ReproShot`.

Two more words appear. A capture is one recording, started by F8, by the VR buttons or by `ReproShot.Capture`. The
capture text is the text typed in the in-game form or passed to `ReproShot.Capture`. report.md shows it as "Note at
capture".

## What a capture records

### Before a capture: two buffers

ReproShot starts when play mode starts. It keeps two buffers in memory until a capture happens.

The replay buffer holds the last 15 seconds of the screen. ReproShot takes one frame every 1/10 second at the end of a
rendered frame. It scales the frame to 960 pixels wide and reads it from the GPU without stopping the game. A worker
thread encodes it as JPG at quality 75. The defaults give 150 frames. All four values are settings.

The log buffer holds the last 500 log entries. Every entry except a plain log message keeps its stack trace.

ReproShot also deletes old snapshots at start, on a worker thread. It deletes snapshots older than `keepDays` and
keeps at most `maxSnapshots`. Both are 0 by default, which turns the deletion off.

### During a capture: the order

The list shows the order inside ReproShot. These are not steps for you.

1. ReproShot waits for the end of the current rendered frame.
2. It takes the screenshot at full resolution and encodes it as PNG.
3. It calls each function that you registered with `ReproShot.AddField` and stores the returned text.
4. It builds the object state and the screen grid (next section).
5. It copies the replay buffer and the log buffer.
6. It shows the in-game form when the form is on, a person pressed the trigger and no XR headset is active.
7. It redacts the texts (see "Privacy and redaction").

Steps 2 to 5 run on the main thread. The screenshot is taken before the form opens, so the form is not in the image.
A second trigger during a capture is ignored and logs a warning. The replay buffer takes no new frame while a capture
or the form is running.

While the form is open, the game does not get player input: ReproShot disables the enabled Input System actions and
enables the same ones again on close. It does not stop time, so a multiplayer game keeps running. The legacy Input
Manager cannot be switched off from outside; a game that uses it listens to `ReproShot.FormOpened` and
`ReproShot.FormClosed`.

After the redaction, a worker thread writes the files and the zip for the upload URL. ReproShot then raises
`ReproShot.Saved` on the main thread and logs `[ReproShot] saved <folder>`.

`ReproShot.AddField(key, function)` stores the function. ReproShot calls it once per capture, at step 3, on the main
thread. A second call with the same key replaces the first function. `ReproShot.RemoveField(key)` removes it. A
function that throws is logged as a warning, and the field value becomes `error: <message>`.

### Files that exist after a capture

The snapshot folder is `ReproShots/<yyyy-MM-dd_HH-mm-ss>_<scene>/` in the folder that contains `Assets`. In a player build it is the same
name inside `Application.persistentDataPath`.

A capture writes these files.

- `snapshot.json`: time, scenes, camera, system information, custom fields, the screen grid and the object state.
- `screenshot.png`: the screen at full resolution.
- `ids.png`: the object-ID image, which names the object drawn at each pixel of the screenshot.
- `frames/0000.jpg` and the following frames: the replay buffer, oldest first.
- `frames/0000.json` and the following files: object state per frame, only when "Object state per video frame" is on.
- `log.txt`: the log buffer.
- `report.md`: a summary that a person or an AI agent reads first.

The ReproShot window adds files later.

- `marks.json`: title, description, boxes and notes.
- `annotated.png` and `annotated-NNNN.png`: images with the boxes drawn in.
- `box-N.png`: box N cut from its frame at full resolution, with a margin of at least 8 pixels.
- `ai.json`: AI suggestions that you have not accepted.
- `status.json`: Open or Done, with the send history. A send marks the snapshot Done; an older file that says Sent reads as Done.
- `clip.mp4`: the replay buffer as video, written on Save or when a destination needs it.

The window saves `marks.json` and `report.md` 0.7 seconds after each change. It rewrites the annotated images and the box
crops when a box changed.

### Object state and the screen grid

ReproShot draws a grid of 64 columns and 36 rows over the screen. That is 2304 cells. It casts one ray from the camera
through the center of each cell. The camera is `Camera.main`. When there is none, it is the camera with the highest
depth that renders to the screen.

Each cell stores up to three objects: the nearest object that the ray reaches and two objects behind it. ReproShot
finds objects in four ways.

- Physics colliders. For a mesh collider, ReproShot also stores the submesh that the ray hit.
- Renderers without a collider of their own, by their mesh triangles. A light cone or a window glass claims only the
  cells that it covers on screen.
- Renderers without mesh data, such as lines and sprites, by their bounds. They claim only cells that nothing else
  covers.
- uGUI graphics on world, camera and overlay canvases, and UI Toolkit elements of a `UIDocument`. They are marked as UI.

The rays ignore trigger colliders and objects on the layer Ignore Raycast. A collider that draws nothing sorts behind
every drawn object, so it fills a cell only when nothing drawn is there.

ReproShot skips three kinds of objects.

- Objects in the root hierarchy of the camera (the player rig). A canvas on the rig, such as a hand menu, is still
  picked and marked as UI.
- Sky: objects whose bounds contain the camera and reach at least half of the far plane.
- Particle systems.

The grid is stored in `snapshot.json` under `pick`.

The object list contains every object of the grid first, even when that is more than `maxObjects`. It then adds the
other renderers inside the camera frustum, interactive objects first. An object is interactive when it has a 3D
Rigidbody, or a parent body with at most 16 renderers has one, or it has a script outside Unity's own assemblies.

Interactive objects do not count against `maxObjects`, but only `maxObjects` of them are added. A warning says how many
did not fit. The nearest other objects follow until the whole list contains `maxObjects` objects (default 200).

Objects that the grid and the renderers do not cover are added last, each kind with its own limit of `maxObjects`, and
a warning says how many did not fit.

- Lights whose range reaches into the view and whose culling mask meets the camera's. A point or spot light has the
  screen area of the bounds of its range sphere, so the area can be larger than the lit part. A directional light covers
  the whole screen. Area lights and lights under the camera's root, such as a head lamp, are left out.
- Colliders on objects without a renderer, such as invisible walls and trigger volumes.
- uGUI graphics that draw but that no grid cell holds.
- Decal projectors of URP and HDRP. ReproShot finds them by type name and needs no reference to either pipeline.

All of this runs at capture time. The state per video frame does not scan for them.

`report.md` uses these screen areas to list what lies inside each box.

Each object has these values.

- `interest`: 2 for interactive, 1 for not static, 0 for static, UI or an object that draws nothing.
- hierarchy path, scene, layer, tag, transform, screen rectangle and distance.
- for each component, its serialized fields (`JsonUtility` for MonoBehaviours), and velocity, kinematic flag, trigger
  flag, animator state, mesh, material and shader names, LOD level, particle count and light values for common built-in
  components.

The static flag exists only in the Editor. In a player build, every non-UI object that draws something has `interest` 1
or 2.

The grid is why a box can name objects. The ReproShot window counts the cells whose center lies inside the box. A box
that contains no cell center counts the cells that it overlaps. The window suggests up to three objects for each box.
Objects that lie mostly inside the box come first, and interactive objects come first among them. A click or Alt+click
adds the object under the cursor.

The grid misses what lies between its rays, such as a thin railing. So the capture also draws every visible renderer a
second time into a hidden image, `ids.png`, each object in its own colour and from the same view as the screenshot.
On the capture, the window reads the object under the mouse from this image, outlines it, and counts its pixels for box
suggestions. Every object with a pixel in it is in the object list, also past `maxObjects`, so the search finds it too.
The image leaves out transparent materials, particles, lines and UI; for them the grid answers. Video frames keep the
grid only.

When "Object state per video frame" is on, ReproShot also stores a grid and the transforms of the picked objects for
every video frame. Boxes on earlier frames then get object suggestions too.

### Why the Game view must be visible

ReproShot takes the screenshot and the video frames at the end of a rendered frame. In the Editor, a hidden Game view
renders no frame, so that event does not occur.

After 3 seconds without a rendered frame, ReproShot logs a warning that names the Game view. The video recording
pauses. A capture that you started waits for the next rendered frame and logs a second warning after 3 seconds.

When the Game view is visible again, ReproShot logs `rendered frames again, video recording resumed` or `rendered frame
arrived, capture continues`. A player build has no Game view, so this applies only to the Editor.

## What leaves the machine, and when

### A capture writes only to disk

A capture writes the snapshot folder and nothing else. Data leaves the machine only through the paths below. Each path
starts from an action of a person, from a setting that you turned on, or from the upload URL.

### Destinations

You send a snapshot to a destination with a button in the ReproShot window, with the export panel or with the batch
methods `ReproShotCI.Export` and `ReproShotCI.ExportSession`. The table shows what each destination receives.

| Destination | Host | Receives |
|---|---|---|
| GitHub | `api.github.com`, `uploads.github.com` | Images on the branch `reproshot-media`, an issue with the report text, the snapshot zip as an asset of the release `reproshot-snapshots` |
| Jira Cloud (Beta) | your site | An issue with the report text, attachments up to 10 MB each: images, `clip.mp4`, `report.md` |
| Linear (Beta) | `api.linear.app` | An issue through GraphQL, image uploads up to 25 MB each, no clip |
| Trello (Beta) | `api.trello.com` | A card on a list, attachments up to 10 MB each: images, `clip.mp4`, `report.md` |
| Discord | `discord.com` | Title, description, notes, up to 8 images, `clip.mp4`, `report.md`, up to 20 MiB each |
| Slack (Beta) | `slack.com` with a bot token, `hooks.slack.com` with a webhook | Bot token: title, description, notes, up to 8 images, `clip.mp4`, `report.md`, up to 100 MiB each. Webhook: text only |
| Webhook | the host of your URL | Fields id, title, description and notes, and the snapshot zip up to 50 MB |

The images are `annotated.png`, then `box-N.png` in box order, then the annotated video frames. Every tracker ticket
(GitHub, Jira, Linear, Trello) and a Slack message by webhook ends with a line "Local folder" and the path of the snapshot
folder. ReproShot replaces your home folder in that path with `~`.

The webhook zip contains the whole snapshot folder except `ai.json`. Above 50 MB, ReproShot packs it again without the
video frames. The text files in the zip pass the redactor first (see "What is redacted, and where").

Each request to a destination is tried up to 3 times when the server answers 429 or 5xx. The wait is the server's
Retry-After value, or 2 seconds and then 4 seconds, at most 10 seconds.

A request of the GitHub bulk send treats a rate limit differently (429, or 403 with Retry-After,
`x-ratelimit-remaining: 0` or a rate limit message). It waits for the time the server names, at most 60 seconds per wait,
and is tried up to 5 more times. The time is the Retry-After value; else, when `x-ratelimit-remaining` is 0, the seconds
until `x-ratelimit-reset` plus one; else 15 seconds times the try. If the reset lies further away than the remaining tries
can wait (60 seconds each), the request fails at once with "GitHub rate limit reached, resets at HH:mm" (local time) and
the other sends stop for the wait. The warning of each wait names its source. During that wait no request of the bulk
send goes out, not even from sends already under way; each one that waits logs a line in the Console. The hold is at most
60 seconds, also for a farther reset; with no try left, any known reset fails the request with "resets at". Every
other request, every request that blocks the Editor and every other destination keeps the retry above.

### GitHub in detail

The GitHub destination reads the repo before it sends. For a public repo, a dialog states that the issue and the images
become public, and ReproShot sends only after you confirm. The confirmation is asked once per repo and remembered in `UserSettings/ReproShot.json`, because it is your consent and not the team's. If the repo has no commits yet, the dialog also says that ReproShot creates a first commit with a README.md. In batch mode the argument `-reproShotAllowPublic` replaces
the dialog.

The snapshot zip is on by default. It is a team value (`github.zip` in `ProjectSettings/ReproShot.json`). Any value
except `0` keeps it on. ReproShot packs a copy of the snapshot folder in which `.md`, `.txt` and `.json` files passed
the redactor, and leaves out `ai.json`. Binary files are copied as they are: the screenshot, the frames, the annotated
images, the box crops and `clip.mp4` when it exists.

ReproShot uploads the zip as an asset of the release `reproshot-snapshots` and creates that release as a pre-release
when it does not exist. The asset name is the folder name and the UTC time. The issue body starts with the link to the
zip. In a public repo the zip is public too, and the consent dialog says so.

Creating the release also creates a git tag, which can start release or tag workflows of the repo. A zip over 1900 MiB
is packed again without the video frames and `clip.mp4`. A failed zip upload never stops the issue. The issue is created without the
link, and it lists the files that were not uploaded.

After the issue exists, ReproShot adds two issue artifacts, the zip link and a "Snapshot state" text. A refusal by
GitHub is logged as a warning and does not change the result.

After the report text, the issue body has a collapsed block with the last 30 lines of `log.txt`. The lines are cleaned
again and cut at 200 characters each. The report text in the issue leaves out the section "Log before capture" that
`report.md` has, so the lines are not there twice. When the AI rewrote the ticket, the block "Original notes" follows it.

### Other paths

The AI provider receives data in these cases.

- You ask for suggestions.
- The export panel fills snapshots.
- Automatic is on and you open another snapshot or a session header.
- A send to GitHub, Jira, Linear or Trello picks labels and the ticket language (see "Ticket preview and ticket
  language").

For the request content, see "What an AI request contains" below.

The upload URL receives each snapshot of a player build as one zip. The request is a multipart POST with the file
`snapshot`, the file `preview` and the fields `id`, `note`, `category`, `email` and `info`. ReproShot leaves out an empty
field.

- `preview` is the screenshot as a JPG, at most 1280 pixels wide.
- `info` is one line with the game and version, platform, scene, frame rate and graphics card.

- `note` is the capture text after redaction.
- `category` and `email` are sent as typed.
- A zip larger than `maxUploadMb` (25 by default) is packed again without the video frames and `clip.mp4`.
- A failed request is tried up to 3 times.

With "Require player consent" on (the default), nothing is sent before the game calls `ReproShot.SetUploadConsent(true)`
or the player ticks "Allow upload" in the form. Ticking it also sends the zips that stayed on the device. ReproShot remembers the answer in PlayerPrefs on this device, bound to the host of the upload URL.
If the build uses another host later, or the answer was stored without a host, ReproShot drops it and the form asks again.
Scheme, port and path do not count.
Withdrawing the consent holds the queued zips. A zip that failed stays on disk and is sent at the next start. The URL is
part of the build, so anyone with the build can post to it.

ReproShot sends to an address of yours and not to Discord or Trello directly, because a webhook or token inside a build
can be read by anyone who has the build. The ready-made receiver (`Relay~` in the package, `Copy receiver...` in the
settings) keeps them on your side. It passes the note, the category, the e-mail address, the info line, the picture and
the zip on to Discord or Trello and stores nothing itself.

The MCP server runs on your computer and opens no port. It returns text and images to the MCP client that started it.
What the client does with them is outside ReproShot. Only `fetch_issue_snapshot` contacts a server: it downloads a zip
from GitHub. It sends the GitHub token only to the API origin, never to the host that serves the file.

The Test buttons contact the destination or the AI provider. A test of an API key lists the provider's models and uses
no tokens. The setup window installs no package and opens no web page.

### What an AI request contains

A suggestion request or a fill request sends these items.

- Close-ups: one image per box, cut like `box-N.png`, scaled to a longer side of 512 pixels (small boxes up to 4 times
  larger). At most 8 images. The boxes that you asked for come first.
- Context images: the annotated capture and the annotated video frames of the sent boxes, longer side 1024 pixels. At
  most 2 images: the capture and the first video frame.
- `report.md` after redaction, without the file list, the log section, the image lines and the line "reporter e-mail". Cut at 14000
  characters.
- The title, description and notes that you typed as keywords, after redaction.

The request does not contain `snapshot.json`, `log.txt` (except the last warnings and errors that `report.md` quotes),
the clip or the video frames without boxes.

The images are not redacted. A name, a chat message or an e-mail address that is visible on screen reaches the provider.

A request for ticket labels or the ticket language sends text only: title, description and notes after redaction, and
the names and descriptions of the labels of the tracker. It sends no image.

The four providers send data differently.

- Anthropic API and OpenAI API: ReproShot sends the request with your key to the provider's API over HTTPS.
- Claude Code and Codex: ReproShot writes the images into the temporary folder `ReproShot/<snapshot>-<id>` in the
  system temp folder.
  - It starts `claude -p` or `codex exec` in that folder and deletes the folder after the request.
  - The command line tool sends the data with its own login.
  - Claude Code runs with the Read tool only, local settings only and no MCP servers.
  - Codex runs in a read-only sandbox.
  - Ticket requests run in an empty folder, and Claude Code gets no tools there.

### What you see before a send

"Preview before sending" is a personal setting and is on by default. With it on, a send button opens a preview window
instead of sending. The preview shows the destination and host, the AI provider that receives the ticket text, the
title, description and notes as they are sent, the labels, every file with its size, and the files that are skipped.

With the preview off, ReproShot sends at once. For a tracker, the AI request for labels and language still runs when a
provider is set. While it runs, a progress bar shows and you can cancel it, and the Console shows the link of the new ticket. No browser tab opens and no dialog opens unless files were skipped or failed to attach; the window shows the link under the save buttons when the destination returns one.

## Privacy and redaction

### What the redactor does

The redactor replaces text. It does not change images.

The redactor always replaces your home folder with `~`. This happens when redaction is off too. The match ignores case,
and it accepts forward slashes, backslashes and JSON-escaped backslashes.

When redaction is on, the redactor then applies each pattern of the settings to the text. Each match becomes
`[redacted]`. Patterns are regular expressions, and you can edit them on the Project Settings page.

The default patterns match these secrets.

- Credentials in a URL (`user:password@host`).
- Bearer tokens and basic authentication values.
- API key and token shapes: `sk-`, `gh*_`, `github_pat_`, `xox*`, Atlassian, Linear, GitLab, Stripe live keys, AWS,
  Google and JWT.
- Discord bot tokens, and Discord and Slack webhook URLs.
- `key=` and `token=` followed by 32 to 64 hexadecimal characters, and Trello keys and tokens.
- A value after `password`, `token`, `secret` or `api key`, written as `name=value` or `name: value`.

The default patterns also match these personal items.

- E-mail addresses.
- IPv4 addresses.
- IPv6 addresses written with all eight groups. A shortened form with `::` does not match.

A pattern matches the shape of a text, not its meaning. A player name, a chat message or a street name does not match
any default pattern.

JSON text is cleaned string by string, so the result stays valid JSON. The value of a key whose name contains
`password`, `token`, `secret` or `api key` is replaced as a whole when it has 6 or more characters.

A pattern that is not a valid regular expression, or that needs more than 2 seconds for one text, replaces the whole
text with `[redaction failed]` and logs an error. For JSON text the result is `{"error":"[redaction failed]"}`. With
redaction on and no pattern set, only the home folder is hidden. ReproShot logs a warning and shows a notice on the
Project Settings page and in the setup window.

When the Editor loads a settings asset, it appends default patterns that it has not offered before and logs them.
Patterns that you removed stay removed.

### What is redacted, and where

Redaction runs in four places.

| Place | When | What passes the redactor |
|---|---|---|
| Capture | Before anything is written | Capture text, custom field keys and values, log lines, object paths, scene names, layer, tag, component JSON, camera name, and the same paths in `frames/NNNN.json` |
| Send | Before each destination receives the ticket | Title, description, notes, the folder path, `report.md`, every `.txt` and `.json` file, the zip text files, the log block, server error messages |
| AI request | Before each request | `report.md` and the keywords that you typed |
| MCP | In each answer | Every text that the server returns |

The capture text also goes through the redactor before it is placed in the upload form of a player build.

### What is not redacted

These items are never redacted.

- The screenshot `screenshot.png`, the frames `frames/*.jpg` and `clip.mp4`.
- The annotated images and the box crops. They are pieces of the screenshot and the frames.
- The images in every destination, in the GitHub zip, in the webhook zip, in the AI request and in the MCP answer. The
  MCP server sends images as captured.
- The system information in `snapshot.json`: product name, app version, Unity version, platform, operating system,
  CPU, GPU and screen.
- The category from the in-game form.
- The e-mail from the in-game form (next section).

ReproShot has no function to blur, crop or remove a part of an image before a send. The preview and the public-repo
dialog show which files are sent, but not what is on them.

### Notes: where they are redacted and where not

Where a note is redacted depends on where it was typed.

A note typed in the in-game form is the capture text. It is redacted at capture, before the first write.

A title, a description or a note typed in the ReproShot window is not redacted when it is written. The window writes
`marks.json` and `report.md` exactly as typed. This holds for text that you accept from an AI suggestion too. The same
applies to a snapshot that you import.

The redactor cleans these texts at the moments in the table above. They are redacted when a destination receives them,
when they go into an AI request and when the MCP server returns them. They are not redacted in these cases.

- You read `marks.json` or `report.md` in the folder.
- You commit the folder to a repository.
- You pack the folder into a zip yourself.
- You send the folder to someone by another route.

A secret typed into a note therefore remains in `marks.json` and `report.md` on disk. The setup check
[gitignore](setup.md#gitignore) warns when the snapshot folder is not ignored by git.

### The e-mail from the in-game form

`report.md` holds the last 200 log lines before the capture, in the section "Log before capture". They are redacted
like `log.txt`. Jira, Trello and Discord receive them with `report.md`; the GitHub issue shows the collapsed block of
the last 30 lines instead.

ReproShot adds the e-mail after the redaction, so the team can read it. The field is named `reporter e-mail`. The
destinations handle it in different ways.

- The webhook zip, Jira, GitHub and Trello deliver it as typed. In a public GitHub repo, the issue text and the zip
  contain the address.
- Discord and Slack apply the redaction patterns to it.
- The AI request and the MCP server never receive it. This holds with redaction off too.
- Linear receives no `report.md`, so it does not receive it.
- The upload URL receives it in the field `email`.

Every other e-mail address in a text passes the redactor as usual.

### Secrets

ReproShot reads webhook URLs, tokens and API keys from an environment variable first. It then reads the OS keychain
(Windows Credential Manager, macOS Keychain or Secret Service). It reads EditorPrefs last.

A secret found in EditorPrefs moves into the keychain on the first read. With the keychain turned off or not available,
EditorPrefs stores the secret as plain text, and any program of your user account can read it. The Project Settings page
and the setup check [secret-storage](setup.md#secret-storage) show a warning in that case.

Tokens and API keys belong to you, so all your projects use the same ones. A webhook address is different: it names the
place a report goes to. Discord, Slack and custom webhook addresses are therefore stored per project, and a second game
never posts into the channel of the first.

GitHub uses `gh auth token` before a stored token. ReproShot keeps that token in memory for at most one minute and never
logs or stores it. Secrets are never written into the project or into a build. The setup check
[team-secrets](setup.md#team-secrets) fails when a value in `ProjectSettings/ReproShot.json` looks like a secret.

## Where settings live

Settings live in three places, and secrets have their own storage. Each store has its own readers.

| Store | File | Committed to git | Read by |
|---|---|---|---|
| Settings asset | `ReproShotSettings.asset` in a `Resources` folder | Yes, it is an asset | The Editor and player builds |
| Team file | `ProjectSettings/ReproShot.json` | Yes | Every user of the project |
| Personal file | `UserSettings/ReproShot.json` | No | One user |
| Secret storage | Environment variable, OS keychain or EditorPrefs | Never | One user |

The settings asset holds the capture options: triggers, replay buffer, object state, log, storage, privacy, the
in-game form and the upload URL. It sits in a `Resources` folder so that a player build can read it. The values are
visible in the build.

The team file holds values that every user needs and that contain no secret: repo names, the Jira project, the Linear
team, the default AI provider and model, the ticket marker label, the ticket language and the setup checks that the
team ignores.

The personal file holds the choices of one user: AI provider, model per provider, effort, Automatic, "Preview before
sending", the Jira e-mail and the keychain switch. It is not committed, so one user's choice does not change another
user's choice. The setup check [usersettings-gitignore](setup.md#usersettings-gitignore) fails when git does not ignore
the folder `UserSettings`.

A value is read in this order: the built-in default, then the team value, then the personal value. The last value that
exists wins. The Project Settings page shows the team block and the personal block under separate headings.

The secret storage holds tokens, keys and webhook URLs. A secret must stay out of a committed file, so it has its own
store.

Nothing of this comes from another project on the same computer: a new project starts with the built-in defaults and the
team values. Only tokens and API keys are shared, see [Secrets](#secrets).

## How AI suggestions are designed

The AI provider is optional. Without one, the AI bar shows "AI off" and no request is sent.

### Principles

- The AI never writes into a field. It suggests, and you accept. Accepting is a normal edit with one undo step.
- A running request shows where its result will appear, and you can cancel every request.
- One place shows the AI state and holds its settings: the AI bar.
- Whatever leaves the machine is shown first, unless you turned the preview off.

### The AI bar

The AI bar is one row at the top of the side panel, above the title. It shows one state at a time.

| State | Buttons |
|---|---|
| AI off: no provider is set | Set up, which opens the Project Settings page |
| AI ready | Get suggestions, model chip |
| Writing: names the asked fields and counts seconds | Cancel, model chip |
| Open suggestions | Accept all, Discard all, model chip |
| Failed: a short cause, such as an API key rejected, a rate limit or a command line tool not found | Settings, retry |

The full error stays in the Console. "Get suggestions" asks about every open field of every box, and about the title and
the description.

The model chip opens a popover. It holds provider, model, effort, Automatic, and the requests, cost and tokens of this
Editor session. These are the same personal values as on the Project Settings page.

### Which fields a suggestion can fill

A field is open for a suggestion when it is empty or contains keywords. Text under 40 characters counts as keywords. A
note or description of 40 characters or more counts as keywords when it does not end with a sentence end. A title of 40
characters or more is final. Text that is written out gets no suggestion, and accepted AI text counts as written out.

The AI expands keywords into the full field in the language of the keywords. The Console logs which rule each field met.

### How a suggestion looks

- An empty field shows the suggestion as dimmed text inside the field. Tab accepts it. Esc discards it. Typing a
  character discards it and keeps the character.
- A field with keywords keeps the keywords. The suggestion appears in a tinted block below the field with Accept,
  Discard and a retry button. Accept replaces the keywords.
- A box where the AI found no problem shows the line "No clear problem seen here" instead of a suggestion.
- A suggestion whose keywords you edited is dropped. The field then shows a retry button.
- While a field is asked, it shows a moving line in place of the suggestion.

The retry button asks again for this field only. There is no free-text instruction. To change the angle, type different
keywords.

### Storage of suggestions

ReproShot stores each suggestion in `ai.json` next to `marks.json`. The entry contains the text on which the suggestion
is based, the model and the time. A discarded suggestion is stored as discarded for that text. Reopening a snapshot
shows the open suggestions again without a request.

`ai.json` never goes into `report.md`, a zip or a ticket.

### When a request starts

- "Get suggestions" in the AI bar, the AI button in the header of a frame group in the boxes list, and the retry button
  of a suggestion or of a failed state start a request. The frame button asks for the boxes of that frame only.
- Automatic (named Automatic fill in Project Settings) is a personal setting and is off by default. With it on,
  opening another snapshot or a session header fills the snapshot that you left. That snapshot needs a box, a box note, a title or a description. The fill
  writes only into an empty title and an empty description, and it does not touch box notes. It runs in the
  background, and nothing is asked while you draw or type.
- The export panel has "Fill with AI". It writes a title and a description into the empty fields of every selected
  snapshot, four requests at a time.

Manual requests run one at a time. Fields that you ask for during a running request wait and are sent together in the next
request. You can edit boxes and undo during a request. An answer for a field that is no longer empty, or that no longer
contains the same keywords, is dropped and logged.

### Ticket preview and ticket language

For GitHub, Jira, Linear and Trello, a send from the ReproShot window runs one AI request per ticket when an AI
provider is set. The request picks labels from the labels that the tracker already has and rewrites the text into the
team language. The AI cannot add a label that the tracker does not have. Without a provider, no AI request runs, and the
ticket carries only the marker label (default `reproshot`).

The export panel has the switch "AI titles, labels and language". It is off by default. With it off, the tickets of the export
are sent as written with the marker label only. The batch method `ReproShotCI.ExportSession` has the same switch as the
argument `-reproShotTicketAi`.

The language comes from the team setting `ticket.language` when it is set. Otherwise ReproShot detects it without an AI
request. It counts function words in this order and takes the first clear result.

1. The recent ticket titles of the tracker.
2. The label names of the tracker.
3. The project text.

It recognizes English, German, French, Spanish, Italian, Portuguese, Dutch and Polish. The fallback is English.

When the AI rewrites a ticket, the text that you wrote follows in a collapsed block "Original notes". Trello has no
collapsible block, so it uses a quote. `report.md` in the snapshot folder stays as you wrote it.

The preview shows the result before it is sent. The labels appear as chips. The marker label is fixed. You remove an AI
label with the x on its chip, and the removed chip stays visible as struck through, and a click adds it back. "Show
original" compares the rewritten text with your text. You correct text in the snapshot's own fields, and the preview
builds again. The preview does not edit the rewritten text.

Open suggestions are not part of the ticket. The preview says how many there are and offers Accept.

The AI request of the preview runs in the background with a seconds counter. Send waits until the request has ended. A
failure shows its cause and a retry button. "Send without AI" sends the text as written with the marker label only.
Cancel stops the request. Discord, Slack and the webhook show the same preview without language and labels.

## Cost and performance

### While the replay buffer records

The values below were measured in a development build: Unity 6000.6.8f1, URP, Windows 11, a Ryzen 5 5600H with an RTX
3070 Laptop, 1280x720, about 519 fps without a frame limit. The probe is `Tools~/perf_probe.cs`.

| Item | Average | Maximum |
|---|---|---|
| `ReproShot.GrabFrame` per frame | under 0.01 ms | 0.04 ms |
| `ReproShot.FrameReadback` per frame | 0.004 ms | 0.43 ms |
| Player loop with / without ReproShot | 1.92 ms / 2.09 ms (within noise) | not measured |
| Garbage per frame | about 350 B above the baseline | 25 KB (absolute) |

ReproShot adds the profiler markers `ReproShot.GrabFrame`, `ReproShot.FrameReadback` and `ReproShot.Capture`.

The JPG encoding runs on a worker thread. Each readback starts one encoding task, and the number of tasks has no limit.
When the machine encodes slower than it grabs frames, the raw frame buffers wait in memory. Each buffer is width times
height times 4 bytes, for example about 2 MB at 960x540.

### During a capture

One capture takes 85 ms inside the marker `ReproShot.Capture`. The longest frame around it is 87 ms. The marker covers
the screenshot, the PNG encoding, your field functions and the object state. It does not cover the wait for the form,
the redaction or the writing.

The redaction runs on the main thread after the marker ends. Its duration grows with the number of objects and
components, and it is not measured. The writing of the files and the zip runs on a worker thread.

"Object state per video frame" costs about 2300 raycasts per video frame. At 10 fps this is about 23,000 raycasts per
second.

### Memory and disk

The replay buffer needs memory for its frames. The Project Settings page prints an estimate. The formula is width times
(width times 9 / 16) times (0.05 + 0.15 times quality / 100) times the number of frames. It assumes a 16:9 screen. The
defaults give about 12 MB.

The same frames are written to the snapshot folder. A snapshot is therefore about as large as the estimate. The
screenshot, the annotated images, the box crops and `clip.mp4` add to it. At the default values, 100 snapshots need about
1.2 GB for the frames alone. Retention is off by default, so ReproShot deletes nothing until you delete it or set
`keepDays` or `maxSnapshots`.

On Android, the setup check [memory](setup.md#memory) fails when the estimate is over 40 MB. WebGL cannot read frames
back from the GPU, so the video stays empty there, and the setup check [webgl-video](setup.md#webgl-video) sets the
video length to 0.

### AI cost

A request costs tokens at the provider. The defaults are the cheapest models that read images: `claude-haiku-5-5`,
`gpt-6-luna`, `haiku` for Claude Code and `gpt-6-luna` for Codex. The default effort is low.

The Project Settings page states about 0.1 cent per request for an API provider with the default model. This is an
estimate that depends on the provider's prices and on the image sizes. The popover of the model chip shows the real
count of your session: requests, the cost in USD and tokens. The providers report different values.

- Anthropic API and OpenAI API report tokens and no price.
- Claude Code reports a list price in USD and no tokens.
- Codex reports neither, so its requests add only to the request count.

A cancelled request reports nothing. The cost and the tokens are therefore lower bounds.

The request size is bounded: at most 8 close-ups, 4 context images and 14000 characters of `report.md`. A web request
stops after 120 seconds, a command line request after 180 seconds and a ticket request after 60 seconds.

### Work in the Editor

The list in the ReproShot window is virtualized. An index in `Library/ReproShot/list-index.json` stores what each row
needs. ReproShot reads a folder again only when a file in it was added, removed or rewritten.

A send to a destination runs on the main thread of the Editor. A progress bar shows the request, and the Editor does not
respond until it ends. The export panel sends one snapshot per Editor update. The GitHub bulk send is the exception: up to
4 sends overlap, each advanced from the Editor update while its request waits, so no request leaves the main thread and
the Editor stays responsive. The AI requests of the preview and of the fill run in the background.
