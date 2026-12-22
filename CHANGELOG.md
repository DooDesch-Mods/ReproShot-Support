# Changelog

All notable changes to this package are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the package uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- The tool answers what you do. A capture closes a viewfinder over the Game view and shows a card with the picture, which
  turns green once the snapshot is on disk; a failure stays there until you click it. In VR the controllers tick when
  the picture is taken, pulse twice when it is saved and buzz once when it failed (before, they pulsed before anything
  was written). A new box pops in with its card, AI suggestions uncover field by field, each created ticket gets its
  check, number and labels as it lands, the Send button fills while it sends, and marking the last snapshot Done shows
  "All clear". Nothing of it is in a capture, and nothing waits for it.
- Project Settings > ReproShot has one foldable group per topic, with what is set in the header of a closed group. Each
  destination says how to connect it and has buttons that open the page where its token or key comes from.
- **Send sample report** per destination: a made-up report with a picture, two boxes and a short video, to see how a
  real one looks there.
- Slack gets the images, the video and report.md when a bot token and a channel ID are set. The incoming webhook
  stays as a text-only option.
- **Choose Trello list...** and **Choose Linear team...** read the names from the service, so nobody has to look up IDs.
- A `clip.mp4` above the file limit of a destination is made smaller for the send instead of left out.
- Reports from your finished game go straight to Discord or Trello. **Copy receiver...** in the Player builds settings
  gives you a ready-made receiver that runs on a free Cloudflare account or your own server, and **Send a test report**
  shows at once whether it works. Your webhook and tokens stay out of the game.
- The in-game report form has a new look with the screenshot in it, and `Form look` fits its colours, font, size and
  corners to your game. It works with a gamepad and has shortcuts: Ctrl+Enter sends, Esc discards. With typed text, the
  first Esc or B only marks Discard, so nobody loses a note by accident.
- `Gamepad binding (hold)` takes a snapshot when a gamepad button is held.
- After Send, the game shows "Sending..." until the upload has ended.
- An upload carries a small picture (`preview`) and a line about the build (`info`), so a receiver does not have to
  unpack the zip. A report sent at a later start keeps its note, category and e-mail.
- A start window opens once after the import and leads to the first ticket in three steps: play the sample (one click
  imports it, opens its scene and starts Play mode), mark what is wrong, send it. Steps tick themselves off. Discord is
  connected in the window: paste the webhook URL and ReproShot checks it without posting anything.
- The ReproShot window has a **Help** button (getting started, documentation, shortcuts, setup check, support, what is
  new, version), a first-steps view while there are no snapshots, hints on the first snapshot, and **Set up where to
  send** in place of the send buttons while no destination is set up.
- Project Settings > ReproShot > Feedback: sounds (off, capture and end of a send, all), their volume, and
  "Reduced motion", which shows every result at once. The sounds play beside the game, never through its audio.
- A performance summary for people: click a play session in the ReproShot window, then **Performance**. It tells in a few
  sentences how the session ran (share of late frames, the longest freeze with its time, place and cause, where the
  lost time went, the game code that cost the most) and what changed against the session before. Below: tiles with the
  key numbers and arrows against that session, a timeline of the frame time with freezes, hitches, scene loads, places
  and the session's snapshots (hover for the second, click a snapshot to open it, click a lag to find it in the list),
  bars of the lost time by cause and by limit (main thread, render thread, GPU), the worst moments with the scripts the
  profiler found and a button to the snapshot taken there, the code with the most self time, a per-place table, the
  GitHub issue the report went to (or an Upload button) and a trend of the last 16 sessions on this PC.
  Window > ReproShot > Performance shows any report, also of sessions without snapshots; the window after Play has a
  **Summary** button. report.json now names its play session (`session`, the id snapshots carry), and the profiler
  reader writes `profile/summary.json`.
- The report says where its frame budget comes from: the headset's refresh rate (with the XR device seen while
  recording), the monitor's when no headset runs, or the 60 Hz fallback (`budget_source` in report.json, the
  "Refresh rate" line and the summary's first sentence). "XR runtime" no longer reads "none active" when the headset
  stopped before the report was written.
- The export panel has a send report under its list, behind a line you can drag like any Unity splitter. One row per
  ticket shows its number, title, labels in the tracker's colours, and boxes, zip and size, or why it failed; a click
  opens the details (description, notes, the text before the AI rewrite, link, folder), a double-click opens the
  ticket. Retry failed, Copy links (Markdown) and Open on the tracker sit above the rows, and earlier sends stay
  reachable: the report is kept in `Library/ReproShot/send-history.json` and survives a restart.
- A bulk send runs in the background with no dialog per ticket, also for the AI labels, the label reads and the
  clips. Unity's status bar shows it as a background task. Entering Play mode no longer stops it: the send goes on
  after the script reload. When it ends, the status bar names the counts and the window tab reads
  "ReproShot 16 sent" until you look at it.
- Jira, Linear, Trello, Discord, Slack and webhook send in the background too: each request runs on Editor updates,
  one ticket at a time, so the Editor stays usable for the whole send, also while the labels are read. A script reload
  during a create request marks that ticket "unknown" instead of sending it twice.
- With "AI titles, labels and language" on, a snapshot sent without a title gets one from the AI in the same request
  that picks its labels, written in the ticket's language and saved into the snapshot. Several boxes give the main
  problem and "(+2 more)". Setting: AI > Title untitled tickets (on by default).

- The performance report says which script or engine system costs the time of each lag. The recorder writes Unity's
  own profiler to disk while the session runs (Editor and development builds) in files of 10 s, keeps the 6 that lost
  the most time and deletes the rest. After Play the Editor reads them and adds "Profiler: where the time went" to
  report.md: per event, per file and over all, the items with the most self time on the main and the render thread.
  The upload zip carries the files up to 150 MB, worst first. Settings: `profilerCapture`, `profilerChunkSeconds`,
  `profilerKeepChunks`, `profilerUploadMb`. Window > ReproShot Perf Profile reads a report from a development build.

- Performance session report. Every Play session (and every run of a development build) records each frame time, full
  per-frame data (FrameTimingManager main, render and GPU time, XR display stats, GC, memory, draw calls, profiler
  markers) around each hitch, and per-second aggregates, without managed allocation per frame. At the end ReproShot
  writes `<ReproShot folder>/perf/<time>_<scene>/` with `report.md`, `report.json`, `frames.csv.gz` and `chart.png`:
  missed frames, low-rate stretches, hitches (60 ms), freezes (700 ms) and hangs (5 s), each with time, place, bound
  verdict and cause guess, plus p50 to p99.9, 1% and 0.1% low, a per-place table and the time lost per cause.
- After a Play session of more than a minute, a non-modal window offers Upload, Keep only and Discard; "After each
  session" sets Ask every time, Always upload or Never ask for this PC. Upload opens a GitHub issue labelled
  `perf-report` with the chart inline and the report folder as a zip on the release `reproshot-snapshots`.
- `PerfReport.SkipWhen` lets a game skip test runs, Multiplayer Play Mode clones and scripted Play.
- Settings in `ReproShotSettings.perfReport`: thresholds, kept markers, the place field, the default ask mode, the
  issue label and retention (30 days or 200 reports).

### Changed

- The Quick Start room looks like a real place: a modelled barrel, crates, shelf and plant under baked light. It draws in
  URP, HDRP and Built-in; its materials worked only in URP before.
- The performance report no longer takes the refresh rate of a fast monitor as the goal: on a 165 Hz monitor nearly every
  Editor frame counted as late. Without a headset the target is 60 fps, or less when the game or the monitor is slower;
  "Screen Target Fps" in the settings sets another one. Two sessions with different targets no longer compare their late
  frames.
- The performance report leaves out the start of Play mode in the Editor and ReproShot's own captures. A short session
  without a lag no longer shows a note about one.
- The performance report says when a part of the session was not measured because another window had the focus, and "100 %
  of the frames were on time" only when none was late. `report.json` has no byte order mark, so `JSON.parse` reads it.
  A single freeze no longer counts as a low-rate stretch as well.
- Discord, Slack and custom webhook addresses are stored per project, so a second game does not post into the channel of
  the first. A project that used ReproShot before keeps its address. Tokens and API keys stay shared.
- A new project no longer takes the AI provider or the GitHub repo from settings that a version before 1.0 left on the
  computer.
- While the sample gets ready, the start window says what Unity is doing and for how long, and can start without waiting
  for the last shaders.
- Every error message names the cause and what to do about it. None sends you to the Console any more.
- Discord files are limited to 20 MiB, Discord's own limit. A message Discord still refuses as too large goes out again
  without its largest file.
- All menu items are in one menu, `Window > ReproShot`: Open ReproShot, Getting Started, Performance, Read Performance
  Profile and Check Setup.
- After a Play session with lags the ReproShot window shows a quiet note instead of opening the report window. **Always
  open it** in the note, or **After each session** in Project Settings, brings the window back.
- The Send button has an icon of our own instead of one from the Lucide icon set, so the package holds no third-party
  files. Third Party Notices.md now also says how keys are stored, what happens with your data and that AI helped to make
  ReproShot; README.md lists the costs and terms of other services.
- The summary timeline uses a log scale from a quarter of the budget up to the longest frame (2 s at most): a freeze
  of seconds no longer squeezes the budget band into a few pixels, and the axis labels no longer overlap.
- Tickets, report.md and the perf report no longer show ReproShot's own "[ReproShot]" log lines; they are about the
  game. log.txt keeps them. Project Settings > ReproShot > Log > "ReproShot's own lines in reports" brings them back,
  for when you extend ReproShot through its API.
- The per-capture notes that colliders, lights or interactive objects did not fit the object list (`maxObjects`) or
  share a listed path are plain log lines now, not warnings, so they no longer fill the Console with yellow.
- An untitled snapshot's title is the first sentence of its description, capture note or box note, else the scene and
  the `place` field, instead of "ReproShot <time>". A perf report's title is one sentence from its verdict (scene,
  longest stop, main cause) instead of "Perf report <time> · ...". Both GitHub issues start with What happened / Where /
  Steps; the time and the data stay below. When the AI writes a ticket in the ticket language, a title made from its
  text is in that language too.

- A low-rate stretch longer than 10 s is no longer blamed on the scene load or the GC at its start: a session that ran
  slow for minutes after a scene load read "90 % of the lost time: scene load". It now names the marker that rose or
  the bound.
- The profiler section of report.md no longer writes "(waiting)" twice after an item.
- Sent and Done are one status: a send marks the snapshot Done, and its row says "sent to GitHub #12". The list
  filter offers Open, Done and All; an older "sent" status reads as Done.
- The description field starts on one line and grows while you type, since most snapshots leave it empty.
- An empty title or description is no longer a warning in the export panel: it is the usual way, and with the AI on
  the row shows "AI title". A real warning (a file too big for the destination) is written out under the row, with no
  click needed.

- In XR the screenshot and the video show the whole image of one eye (the one the mirror shows first, the left one by
  default), at up to 2048 px a side, whatever the shape of the window. Before, they showed the desktop mirror window,
  which crops the eye to the window's shape: a wide window or Editor Game view saved only a narrow strip of what the
  player saw. Before the first use the eye image is compared with the window; it is used flipped where it lies upside
  down, and the window stays when the eye image does not match. `xrImage = MirrorWindow` keeps the window.

- A capture stalls the game far less: the pick grid skips renderers no cell ray crosses and tests renderers with few
  rays in their mesh space, and the screenshot PNG and the redaction run on the writing worker. In a dense VR scene
  each capture froze the frame for about 0.6 s, the pick grid alone for up to 340 ms. The capture log line now splits
  the pick grid into rays, meshes and UI.
- A snapshot zip (GitHub release asset, webhook) carries the video as `clip.mp4` in place of the `frames/*.jpg` images
  when the folder has a clip, about a fifth of their size; a bulk send to GitHub with the zip on writes the missing
  clips first. A snapshot opened without frame images but with a clip gets its frames unpacked from the clip in the
  background, and the timeline appears when they are there.
- A snapshot zip leaves `annotated.png` out when it has `screenshot.png` and `marks.json`: the Editor window draws it
  again when the snapshot is opened, and the MCP server's `fetch_issue_snapshot` after the unpack, pixel for pixel as
  before. The video frames' annotated images and the box crops stay in the zip.
- `screenshot.png`, `annotated.png` and the box crops are written as RGB PNGs; the screen capture's alpha channel
  carried nothing and made them about a third larger.
- Fewer tokens for AI agents. report.md lists each repeated warning or error once with `(xN since <time>)`. Its stacks
  leave out the logging frames, keep the project's own frames and the first engine frame and write each further run of
  engine frames as `(N engine frames)`; a stack shown above reads `(same stack as above)`, and
  `Library/PackageCache/<package>@<hash>/` becomes `<package>/`. log.txt keeps every frame. The log tail folds repeats
  back to back. In the sample game snapshot the warnings section went from 16.7k to 9.3k characters and holds 20
  distinct messages instead of 16.
- The AI fill sends at most 2 whole-screen context images (the capture and the first video frame) instead of 4, about
  1.6k tokens less per request with video boxes.
- `snapshot.json` is written without indentation, about 40 % smaller.
- MCP `get_snapshot`: the report leaves out its log tail (the `log` part returns `log.txt`), `scene` leaves out the pick
  map, writes component values as JSON with rounded numbers and a component without values as its type name, and
  answers are compact JSON. `list_snapshots` returns 20 rows by default. In the sample snapshot the default answer went
  from 39.5k to 18.8k characters and the `scene` part without objects from 29.3k to 2.1k.
- The README has a short "For AI agents" section: what to read first, so an agent does not read the documentation.
- New documentation pages: `troubleshooting.md`, `data-and-privacy.md` (what a report contains and where it goes, with
  a text for your testers) and `uninstall.md`.
  The tutorial is shorter, has pictures and ends with a report in Discord instead of a GitHub issue.

### Fixed

- A freeze in a script was sometimes blamed on the render thread.
- The opened play session or multi-selection, and the text in the search field, survive a script reload.
- The Performance window could show the report of another project after switching projects.
- With the ReproShot window open, starting Play mode or any script reload left the window blank with an error in the
  Console, and the new snapshot did not open. The window now comes back with the snapshot that was open.
- With domain reload off (Fast Enter Play Mode), subscribers of `ReproShot.Saved` and the hook `PerfReport.SkipWhen` that
  a game set in one play session stayed in the next one, so a game that never unsubscribes was called twice, then three
  times. They are dropped when play mode ends; the ones Editor code set before play mode stay.
- The package compiles without warnings on Unity 6.6: no obsolete API, no hidden members, and optional packages are looked
  up by their assembly name instead of searching every loaded assembly.
- A bulk send no longer freezes the Editor while it writes clips ("Writing clip 1 of N"). Each clip was encoded whole in
  one Editor update, so the Editor (and a running Play mode) hung for seconds per clip; now each update encodes frames
  for a few milliseconds (12 ms, 4 ms in Play mode) and the panel shows the clip's percent. A clip is written to
  clip.part.mp4 and becomes clip.mp4 only when complete, so a cancel, script reload or crash leaves no half clip.
- Save (Ctrl+S) and Send in the ReproShot window no longer block the Editor with a progress bar while clip.mp4 is
  written: the clip encodes in the same slices, the save line shows "Writing clip 40 %", and a send starts once the clip
  is done (the ticket preview's Send waits for it too).
- Ctrl+Z (Cmd+Z on macOS) in the Editor window's text fields (title, description, box notes, object search, export
  panel) undoes the text: a selected and deleted text comes back with one press, typing is undone in runs, and Ctrl+Y or
  Ctrl+Shift+Z redoes. UI Toolkit text fields have no text undo of their own, so a text deleted by mistake was lost.
- In XR on Direct3D, Vulkan and Metal, the object-ID outline, the pick map and the object rects sat a few percent above
  what the screenshot shows (about 26 px on a 958 px high mirror view of a headset eye). The mirror blit's source rect
  counts y from the top of the eye texture there, and ReproShot read it from the bottom; an off-centre eye crop moved
  everything up. It is now flipped where texture coordinates start at the top.
- MCP `scene` with `objects` cut its JSON in the middle once it passed 40000 characters and ignored `max_objects`. It now
  adds whole objects and says how many match and how many are shown.

## [1.1.0] - 2026-12-13

### Added

- A capture writes an object-ID image, `ids.png`: every visible mesh, skinned mesh and sprite renderer drawn again in
  its own colour, from the same view and at the size of the screenshot, depth tested. Skinned meshes are drawn in their
  pose, only the LOD level the camera shows is drawn, alpha-clipped materials are cut by their texture, and transparent
  materials (except sprites, which are cut by their alpha), particles, lines and UI are left out. It needs nothing from
  the render pipeline; it is checked in URP, Built-in and HDRP are not checked yet.
- On the capture, the ReproShot window names the object under the mouse pixel-exact from `ids.png` and outlines it,
  also a thin railing without a collider that falls between the pick rays. Box suggestions count its pixels.
- Every object with a pixel in `ids.png` is in the object list, also past `maxObjects`, so the box search finds it.
- A click on the image without a drag adds the object under the cursor to the box there, or beside every box to the
  selected box, like Alt+click.
- The capture log has one line with the time of the pick grid, the object-ID image and the object list.

- Each box in report.md lists the other objects of the capture that lie inside it ("Inside this box"), nearest first,
  at most 20: what draws there (renderer kind, mesh, LOD level, materials and shaders, particle count, UI graphics,
  decal projectors), its colliders or "no collider", and the lights whose range reaches the box. Directional lights are
  in every box and come first. A box on a video frame says that the list uses the positions at the capture moment.
- The capture also lists lights whose range reaches the view, colliders without a renderer, uGUI graphics that draw
  and decal projectors (URP and HDRP, found by type name). Each kind is capped at Max objects, and a warning names
  what did not fit. The renderer values in `snapshot.json` now hold the mesh name, the shaders and the LOD level, and
  particle systems and lights have their own values. These scans run at capture time only, never per video frame.
- report.md shows the last 200 log lines before the capture ("Log before capture"), redacted like log.txt. Jira,
  Trello and Discord receive them with report.md. The GitHub issue keeps its collapsed block of the last 30 lines and
  does not repeat the section.
- While the in-game form is open, player input goes to the form: enabled Input System actions are disabled, including
  ones enabled later by a scene load, and enabled again on close. The cursor is also restored when the form closes
  through disable or destroy. Time keeps running.
- `ReproShot.FormOpened` and `ReproShot.FormClosed` events let a game pause itself, which is the way to block the
  legacy Input Manager.
- The report form has an "Allow upload" checkbox when uploads need the player's consent. It sets the same consent as
  `ReproShot.SetUploadConsent`, and ticking it sends the snapshots that stayed on the device.
- ReproShot remembers the upload consent in PlayerPrefs on this device and loads it at the next start. A
  `ReproShot.SetUploadConsent` call at start overrides it.
- `ReproShot.UploadConsentChanged` tells the game when the consent changes.
- `ReproShotFormTexts.allowUpload` holds the checkbox label, so it can be translated.
- After Send in the in-game form, a short notice shows for 3 seconds: "Sent" with the snapshot id when the upload
  succeeded, "Not sent, kept on this device" when it failed or when there is no upload URL or no upload consent. The
  notice appears when the result arrives, also after the form has closed, and does not block the game.
- `ReproShotFormTexts` has two new fields, `sent` and `notSent`, so a translated form can show the notice in its
  language.
- Tab or Ctrl+Enter in a box note opens the next snapshot in the list with the focus on the image, so you can mark
  snapshots one after another without the mouse.
- The export panel lists a link to every created issue or ticket under "Sent N of N", named by the snapshot title. The
  list stays until the next send, so the tickets stay reachable while "Skip snapshots already sent" hides the sent rows.
- A GitHub issue ends with a collapsed block of the last 30 log lines of the snapshot, redacted and cut at 200
  characters, so the log is readable without the zip.
- The setup wizard shows an info row when no script calls `ReproShot.AddField`, with a hint to add game state such as
  the level or a quest step.
- Interactive objects in view (a Rigidbody on the object or on a small parent body, scripts outside Unity's own
  assemblies, third-party package scripts included) always make the object list, even past `maxObjects`; a warning
  gives how many did not fit.
- Esc stops the running fill or send of the export panel, like its Cancel button.
- A GitHub issue carries the whole snapshot. The redacted snapshot folder goes as a zip to the release
  `reproshot-snapshots` and the issue links it near the top with a `gh release download` line; the "Files not uploaded"
  list is gone when the zip is there. On by default, set with "Attach full snapshot (zip)" in the GitHub settings
  (team value) and per run in the bulk export panel, which shows the size. A zip that fails never stops the issue. The
  consent for a public repo names the zip. Where the GitHub issue artifacts preview is on, the issue also gets the zip
  link and a "Snapshot state" text as artifacts.
- The MCP tool `fetch_issue_snapshot` downloads the zip an issue links and unpacks it into the snapshot folder, so
  `get_snapshot` reads it like a local capture. It is the only tool that talks to GitHub.
- Clicking a play session header opens an export panel for that session, and a multi-selection shows it under the Mark
  and Delete buttons. It filters the snapshots (only with boxes, not yet sent to the destination, not Done, by status)
  and counts them live. "Fill with AI" writes a title and description into the empty fields of every snapshot, four
  requests at a time and without writing clips, with progress and Cancel; text you wrote stays, and an empty
  description gets the sections Steps to reproduce, Expected and Actual. Ctrl+Z undoes the last fill and "Discard AI"
  undoes one snapshot. A review list with a checkbox, title and warnings per snapshot leads to "Send N to
  <destination>", which asks for consent once, shows no dialog per snapshot, logs a line with the link per ticket and
  lists what failed. Clips are written only for a destination that uploads them, all at once before the first send.
  For a tracker the switch "AI labels and language" (off by default) lets the AI pick labels and rewrite each ticket
  into the team language; off sends each ticket as written with the marker label only and runs no AI. The tracker's
  labels are read once per send instead of once per ticket, and again after a ticket created a label.
  description gets the sections Steps to reproduce, Expected and Actual. Ctrl+Z undoes the last fill and "Discard"
  on a row undoes one snapshot. The panel follows the window's look: icon buttons, a pinned footer, a status line, and
  a review list with a checkbox, thumbnail, title, box count and a state chip per snapshot ("Writing", "AI filled",
  "Sent", "Not sent", warnings) that updates as each snapshot finishes. The window's Mark and Delete buttons are
  disabled while a fill or send runs. It leads to "Send N to <destination>", which asks for consent once, shows no
  dialog per snapshot, logs a line with the link per ticket and lists what failed. Clips are written only for a
  destination that uploads them, all at once before the first send.
- `ReproShotCI.ExportSession` runs the same filter, fill and send in batch mode (`-reproShotSession` or
  `-reproShotDirs`, `-reproShotSink`, `-reproShotLimit`, `-reproShotFill`, `-reproShotTicketAi`, `-reproShotAllowPublic`) and exits 0 only
  when every selected snapshot was sent. Do not pass `-quit` to it.
- A warning in the Console, in Project Settings and in the project check when redaction is on but no pattern is set.
  The Console warning shows once per pattern set.
- AI suggestions replace AI drafts: the AI never overwrites a field. An empty field shows its suggestion dimmed (Tab
  accepts, Esc discards; in the title field it ends in an ellipsis with the full text as tooltip instead of being cut
  off), a field with keywords shows it in a block below (Accept, Discard, ↻). Suggestions are kept in `ai.json` per
  snapshot and never go into exports or tickets. The setup wizard, the project check and the third-party notices say "AI
  suggestions" instead of "AI drafts".
- An AI bar at the top of the side panel shows whether the AI is off, ready, writing (with Cancel), has suggestions or
  failed, with a short cause and ↻. Its model chip holds provider, model, effort, Automatic and this session's cost.
- Automatic suggestions (off by default, formerly the auto-draft setting) ask about new boxes, typed keywords and an
  opened snapshot after a short pause.
- A local MCP server (Node.js, stdio, no dependencies) lets Claude Code, Cursor and other MCP clients list snapshots,
  read one with its report, box close-ups, screenshots, scene data and log, and set its status. Text answers pass the
  project's redaction.
- The MCP server hides the home folder like the Editor does (mixed and doubled slashes and any letter case are matched,
  and a longer folder name such as `bobby` is not cut to `~by`), hides Trello key and token values and basic auth, and
  uses the same fast e-mail and token patterns. It never shows the tester's reporter e-mail to agents, also with
  redaction off, and replaces the reporter e-mail line before redaction, so a custom pattern that rewrites the label
  cannot leave the address visible.
- `ReproShot.Saved` event, raised on the main thread with the folder of each finished snapshot.
- In the Editor, the Game view and the ReproShot window show a notification when a capture starts, is saved or fails.
- The ReproShot window lists and opens a new snapshot as soon as it is saved, also without focus.
- The snapshot list shows each report title after the scene name and follows the title field while it is typed. Rows
  without a report title show the first line of the capture note after the scene name.
- Scroll wheel zooms the image toward the cursor, middle-drag moves it, double-click on an empty spot fits it again.
- The mouse cursor shows what a drag does: draw, move, or resize at a corner.
- The snapshot list and the side panel resize with splitters; the widths are kept per user.
- GitHub, Jira, Linear and Trello tickets get labels: the AI picks from the labels the target already has and never adds
  one, and every ticket carries a marker label (team setting, default `reproshot`, empty turns it off).
- Each box is also saved as its own image, `box-N.png`, cut from its frame at full resolution with a small margin.
  `report.md` names it under the box, and every destination that takes images sends it along.
- Each snapshot has a status of Open, Sent or Done, stored in `status.json`. A send records the sink and the link; the
  list shows Open snapshots by default and filters by status. Sending a snapshot again to a destination it was already
  sent to asks first; batch exports log a warning and send.
- The snapshot list groups snapshots by day and play session (`ReproShot.SessionId`, saved as `session` in
  `snapshot.json`).
- Search over titles, descriptions, notes, box notes, scenes and object names. It also finds custom fields (names and
  values), such as the category and the reporter e-mail. The list is read again once.
- Multi-select in the snapshot list: mark Open or Done, or delete several snapshots at once. The details area shows the
  count and buttons for these actions. Delete, Backspace, the arrow keys, Home, End, undo and save do not act on the
  hidden open snapshot while several snapshots are selected. The footer shows the folder size and deletes all Done
  snapshots; it stays visible when the list overflows. Each delete asks first with count and size.
- The details panel shows the note, category and e-mail a tester entered, read-only.
- `Sink.LastLink` holds the issue or card URL of the last successful send.
- The pick map keeps the three nearest hits per cell. A new box lists what is behind the objects in front, and the
  report names them under "Behind them".
- The report names the submesh and material of a mesh in a box.
- uGUI canvases (world, camera, overlay) and UI Toolkit documents are picked and marked as UI, with paths like
  `Canvas/InputSelection/CloseOpenButton`. UI of the XR Interaction Simulator is marked as a development overlay.
- Tracker tickets come out in the team language: a team setting, else detected from the target's recent titles and
  labels, then the project text, else English. The same AI request rewrites title, description and notes, and the
  tester's own text of each rewritten field follows in a collapsed "Original notes" block.
- Ticket preview: a send button opens a window that shows the ticket as it goes out, with target, text, ticket language
  and its source, label chips to remove or add back, files with sizes and open suggestions to accept. The AI request
  runs in the background and can be cancelled or retried; "Send without AI" sends the text as written. The preview says
  its data go to the AI only when an AI call happens for that ticket, and a ticket with no AI call says so. Its
  "goes to <provider>" line is read again when the preview is rebuilt, not kept from the previous read. A failed read
  of the target is named (for example "Could not read Trello: 401 invalid key") and keeps Send off until a retry reads
  it. The Trello preview shows the name of the list instead of its id.
- Import also takes the `snapshot.json` of a snapshot folder, for snapshots a player has no zip of, and the Import
  button tooltip says so.
- The Quick Start sample has an upload consent toggle.

### Changed

- The remembered upload consent is now bound to the host of the upload URL. If the upload URL points to another host
  later, ReproShot drops the stored answer, logs the old and the new host, raises `UploadConsentChanged(false)` if
  consent had been given, and the form asks again. Consent stored by an earlier version, or given while the upload URL
  was empty, has no host and is asked for once more. A different path, port or scheme on the same host keeps the
  consent.
- The docs state that a `SetUploadConsent` call at start replaces the answer the player gave in the form.
- A GitHub bulk send now also waits out GitHub's hourly rate limit: without a Retry-After it uses the `x-ratelimit-reset`
  time, and a 403 with no requests left counts as a rate limit. The warning of each wait names where the time comes from.
  When the reset is too far away for the remaining tries, the send fails at once with "GitHub rate limit reached, resets
  at HH:mm" instead of waiting in vain.
- Sending to a public GitHub repo asks for consent once per repo instead of on every send. The yes is remembered in
  your personal settings, so single and bulk sends to that repo skip the dialog. "Forget" in Project Settings >
  ReproShot, block "Only for you", clears all remembered repos.
- A successful send from the ReproShot window or the ticket preview opens no result dialog and no browser tab. The link
  to the new ticket shows under the save buttons (for destinations that return one) and in the Console. A dialog still
  opens for a failed send and for files that were skipped or failed to attach.
- The GitHub bulk send now sends up to 4 snapshots at once instead of one after another. Sends run one at a time until
  the first ticket exists, because it creates the media branch and the release. Each row keeps its own link and result,
  and Cancel ends waits and lets requests already under way finish.
- On a rate limit (HTTP 429, or 403 with Retry-After or a rate limit message) a GitHub bulk send waits for the time the
  server names (at most 60 seconds), lowers the number of sends at once, raises it again after 30 quiet seconds and
  tries the snapshot again. No request of the bulk send goes out during the wait, including those of sends already under
  way. Each wait shows as a warning in the Console. The other destinations still send one snapshot at a time.
- The documentation is split by purpose: a tutorial for the first snapshot, how-to guides for single tasks, a
  reference for settings and files, and an explanation of how ReproShot works (`Documentation~/tutorial.md`,
  `how-to.md`, `reference.md`, `explanation.md`). The README keeps install, a short quick start and the list of
  documents. `setup.md` keeps one section per project check.
- Automatic AI no longer asks after each box or typed keyword. Opening another snapshot fills the one left behind
  when it has boxes or notes: an empty title and an empty description are written in the background, and text you
  typed stays.
- A new box prefers interactive objects over static ones among the objects mostly inside it. Objects that draw
  nothing (a bare collider) count as not interesting.
- The e-mail a tester types into the in-game form now reaches the webhook zip, Jira, GitHub and Trello as typed, and
  the AI draft request never gets it. Every other address stays redacted. Discord still redacts it. Linear tickets
  carry no report, so they never had it.
- New default redaction patterns now reach an existing settings asset once, when the Editor loads it. They are appended
  after your own patterns and logged. A default you removed is not added again.
- The setup check and the build check now warn when the upload URL is on localhost, 127.0.0.1 or ::1 and the build
  target is not Windows, macOS or Linux, because on a device localhost is the device itself. The build is never blocked.
- The GitHub confirmation for a public repo without commits now says that ReproShot will also create a first commit
  with a README.md.
- Linear issues name their images like GitHub issues do ("Box 1 close-up", "Annotated screen, frame 3") instead of
  the file name.
- The build check now logs a warning when there is no ReproShotSettings asset in a Resources folder, because the build
  then uses the default settings.
- The in-game form notice before an upload says what is sent: "Sends a screenshot, the last 15 s of video, logs and
  system info to the developer." The seconds come from `videoSeconds` (Length (s)) and the video part is left out at
  0. The default `sendNotice` is now empty, and the old stored default text counts as empty, so existing settings
  assets get the new notice. Any other `sendNotice` text is still used as written.
- The in-game form has an opaque dark background, and the selected category is filled in blue.
- "Ask before sending" is now "Preview before sending" (same setting, default on). The result dialog of a
  tracker send names the labels the tracker took and, after an AI rewrite, the ticket language.
- The Boxes list in the ReproShot window is grouped by frame in time order, the capture last. The group of the frame
  shown is open with full cards; the others show one line per box. A group header jumps the timeline there, asks
  the AI for suggestions for that frame's boxes, and deletes all its boxes in one undo step. "Without note only"
  filters the list. Box numbers stay as drawn.
- `report.md` and the Jira, Linear and Trello tickets put the boxes under one heading per frame with its time.
- AI suggestions look at the boxes first: one close-up per box goes out as the main input, the whole screen and the
  report follow as context for when a close-up alone does not explain the problem.
- The snapshot list keeps an index in `Library/ReproShot/list-index.json` and reads a folder again only when it
  changed, so 2000 snapshots open and scroll without a stall.
- The toolbar above the snapshot list is one row with Unity editor icons; Settings and the setup check sit behind the
  gear. The Refresh button is gone, since the list updates on focus and after each capture.
- AI suggestions describe visual faults in a box (blotchy surfaces, blown-out lights, z-fighting and the like) instead
  of returning "no clear problem" when the object data looks normal.
- Short text in a box note, the title or the description counts as keywords: the AI suggestion expands it into the full
  field in the language of the keywords.
- The Quick Start sample names `Window > ReproShot` only in the Editor.
- Docs match the code: install and Input Handling steps, a first-send walkthrough for GitHub, where player
  builds save snapshots, the Node.js 18 requirement of the MCP server, and the off-by-default state of retention and
  exception capture. The docs and the Max objects tooltip say that every object under the screen grid is stored and the
  Max objects setting only limits the nearest other objects. The listing drops the price and the Lite edition promise,
  calls AI output suggestions everywhere, and says Beta destinations carry a "(Beta)" label. The performance figures in
  the README and listing are measured values with machine and resolution; the probe is in `Tools~/perf_probe.cs`.

### Fixed

- A canvas on the player rig, such as a hand menu or a wrist panel, is picked, boxed and listed as UI. Before, a box
  drawn on it selected nothing, because every object under the camera's root was skipped. The rig's hands, body and
  head meshes are still left out.
- In XR, the pick map and the object rects now use the eye the saved image shows, cropped like the mirror view on the
  desktop window. Before, they used the camera's centre view, so a box drawn over an object in the ReproShot window
  missed it and selected what lay to its side. Each XR capture logs which eye and mirror mode the pick data uses.
- A snapshot picks and boxes objects where they are at the capture, also when they moved in Update or LateUpdate
  after the last physics step. Before, the pick map and the collider rects used the place physics last saw.
- Fields, form texts and event subscribers that a game sets in its own `SubsystemRegistration` method or static
  constructor are no longer cleared when ReproShot starts. The Editor clears them when play mode ends.
- `ReproShot.SetUploadConsent` can be called from any thread, for example from a `Task` callback. A call from another
  thread runs on the main thread, in call order, and `UploadConsent` changes when it does.
- In a GitHub bulk send, an image upload that waits out a rate limit or a conflict no longer blocks the image uploads of
  the other sends. The upload gives its turn back for the wait and takes it again before the next try. Uploads take
  their turns in the order they ask, and cancel still ends an upload that is waiting for its turn.
- The e-mail field of the in-game form now says that the address is added to the ticket. Settings assets that still
  hold the old default label show the new one.
- The documentation now says what redaction covers. With Redact sensitive data on, text you type in the ReproShot
  window is redacted before it is sent, and your local files keep it. Screenshots, video frames and clip.mp4 are
  never redacted.
- A custom field whose name matches a built-in report line, such as `Build` or `Camera`, now replaces that line's value
  in report.md and in tickets. Before, the report listed the line twice.
- A zip left from an earlier run that is over the upload size limit or that the server rejects (a 4xx other than
  401, 403, 404, 408, 409, 423, 425 and 429) no longer blocks newer leftover zips. It is logged as a warning, skipped
  for this run and kept on disk.
- Two snapshots saved in the same second now get different ids. The id in snapshot.json, the webhook and the upload is
  the snapshot folder name, including a suffix such as _2. An imported snapshot that gets a suffixed folder name takes
  that name as its id too.
- Many automatic AI fills at once no longer fail with "no stdin data received". The request now goes to the CLI from its
  own thread, and a run that still hits this error starts once more.
- Opening a session header now counts as leaving the open snapshot, so the last marked snapshot gets its automatic
  fill too.
- Sending many snapshots to Discord, Jira, Trello or a webhook no longer crashes the Editor with a GPU device error.
  The clips are now written one per Editor update instead of all in one go.
- A bulk send no longer marks a snapshot as sent when one of its attachments failed to upload. The Console names the
  attachment, the summary counts the snapshot as not sent, and the row stays unsent.
- Invisible colliders (walls, collision volumes without a renderer) no longer take the pick slots of what is drawn
  behind them, so small objects behind them are listed for a box again.
- A settings asset that still holds the old default e-mail or token=value pattern gets the current one, which does not
  time out on one very long word and so no longer turns a whole text into `[redaction failed]`. An edited copy of a
  pattern stays as it is.
- A fill or send no longer fails when a virus scanner or indexer holds report.md, marks.json, status.json or
  ai.json for a moment: the write retries for up to 750 ms.
- A sent ticket is reported as "Created <link>" instead of "Opened <link>", which read as if the browser had opened it
  during a batch send.
- A long log or report on a busy machine no longer turns into `[redaction failed]`: each redaction scan may take 2 s
  instead of 200 ms.
- The redactor hides a JWT that follows a hyphen (`x-eyJ...`), matches only IPv4 octets from 0 to 255, leaves version
  numbers such as `v1.2.3.4` and `version: 1.2.3.4` alone, and hides a bare Trello key or token that follows the word
  "trello" on the same line.
- The setup check no longer lists Jira under "You can send snapshots to" while the Jira site is not confirmed. It says
  Jira is not ready and points to Project Settings > ReproShot.
- A JSON file or component dump whose redaction scan times out is now replaced by `{"error":"[redaction failed]"}`
  instead of a bare string, so readers that expect an object still parse it.
- The setup wizard no longer logs an error with a stack trace when you test Jira before confirming the site. It shows
  "Not tested" and where to confirm the site.
- The Test button in the sink settings is usable while a token is still being typed, and it saves the typed token
  before it runs. Before, it stayed disabled or tested the old value until the field lost focus.
- A secret at the point where a long text is cut is now redacted before the cut. The report sent to the AI and the
  tracker error lines in the Console and the dialogs could otherwise keep the first characters of a token.
- Redaction now hides the value of secret-named fields in component state (`password`, `token`, `apiKey`, `secret`),
  also in the snapshot written to disk and in the in-game upload.
- A redaction pattern that times out or is not a valid regex now replaces the whole text with `[redaction failed]` and
  logs an error naming the pattern, instead of letting the text through.
- Long input no longer causes a false `[redaction failed]`: a word of a few thousand letters (a long log line, a base64
  blob) no longer makes the e-mail or token=value pattern time out in Unity, and a long run of hyphen-separated "eyJ"
  strings no longer makes redaction replace the whole text.
- Redaction patterns edited in place in the settings asset are picked up again. The compiled pattern cache is now keyed
  on the pattern text, and a failing pattern's log line can no longer name another array's pattern.
- The alt text of the annotated image in a GitHub issue body now reads "frame 0" for the first frame instead of
  ending after "frame".
- The team-secrets check no longer reports plain text such as "Bearer authentication required" or "Basic
  internationalization" in the team file as a token.
- The upload now trims whitespace around the upload URL, as the project checks already did.
- The console warning for a failed AI suggestion in the ticket flow is now redacted like the other sink errors.
- The upload URL build check no longer warns when ReproShot does not start in that build (disabled in settings, or a
  release build with "Also in release builds" off). It logs why it was skipped instead.
- The AI provider shows as "Claude Code" instead of "ClaudeCode" in the AI bar, the ticket preview, the send
  confirmation, the Console and the log.
- The secrets toggle in Project Settings is no longer cut off; the tooltip names the keychain and what it stores.
- The send buttons of the ReproShot window follow a change of team, personal or secret settings, including the keychain
  switch, without leaving and re-entering the window. A new GitHub CLI login shows when the window gets focus.
- The home folder is hidden in any letter case, with forward slashes and JSON-escaped backslashes, and no longer
  inside a longer folder name.
- The redactor catches more token shapes (JWT, AWS, Google, GitLab, Stripe, Atlassian, Linear, Discord bot, Trello key
  and token values), basic auth, full IPv6 addresses, URL credentials and `password=` style values. Slack and Discord
  webhook patterns stop at a quote or bracket. The team-secrets check shares the token list. Existing projects get the
  new patterns with "Reset to default patterns".
- HTTP error bodies from trackers, webhooks and AI providers are redacted before they are logged or shown.
- A queued or leftover upload is sent only while upload consent is given; after it is withdrawn nothing is sent and the
  zip stays on disk.
- The capture no longer warns about a missing rendered frame while the form is open. The Game view hint is shown in the
  Editor only.
- A build with an upload URL that is not HTTPS or is a Discord or Slack webhook now logs a warning. Plain http is
  accepted on localhost, 127.0.0.1 and ::1, so the setup check and `ReproShotCI.Validate` no longer fail on those.
- AI CLIs, gh and the keychain tools no longer inherit the `REPROSHOT_*` secret environment variables.
- A secret field saves on Enter, when it loses focus or when the settings page closes, instead of on every keystroke.
- The window tab reads ReproShot instead of `ReproShotWindow` after a layout or domain reload.
- File sizes and distances use a dot as decimal separator on every system locale: sizes in the window, ticket texts and
  logs, distances in `report.md`. Small files show B or KB instead of 0.0 MB.
- Box object suggestions list the object the box was drawn around before a large background object that only reaches
  into it.
- A Jira or Trello send that fails after the issue or card exists names the created link instead of reporting the
  whole send as failed.
- The object list of a snapshot no longer holds renderers on layers the camera does not draw, such as a second camera's
  loading sphere.
- A renderer without a collider, such as a light cone in front of the camera, no longer claims every cell its bounds
  cover. It is picked by its triangles, only where it is drawn.
- Walls and rooms around the camera are picked again; only bounds larger than half the far plane (sky) are skipped.
- Distances in the object list are measured from the camera, not from the near plane.
- A renderer whose only collider is a trigger is picked by its triangles instead of being missed.
- Text of password fields (UI Toolkit, uGUI and TextMesh Pro input fields) is no longer stored in the snapshot.
- A box smaller than one pick-map cell, such as a thin button, names the objects in the cells it overlaps instead of
  none.
- UI objects under a canvas show their scale in `report.md` instead of (0, 0, 0).
- A GitHub repo without commits gets its first commit from ReproShot, so the images upload instead of failing with HTTP
  409.
- The GitHub issue body no longer names the uploaded image files; files that were not uploaded are listed once under
  "Files not uploaded".
- The Jira API token goes only to a site this user confirmed. When the team file names another site, nothing is sent,
  an error is logged and `Project Settings > ReproShot` asks to confirm the new site. Batch exports pass
  `-reproShotJiraSite <site>` instead. A Jira site that is not a plain host name is refused.
- Component fields, UI text, object paths, scene names (also in the folder name) and the camera name pass the redactor
  before `snapshot.json`, `report.md` and the player upload are written.
- The webhook zip is built from redacted copies of the `.md`, `.txt` and `.json` files, so notes edited in the Editor no
  longer travel raw.
- The AI suggestion request sends `report.md` and the tester's keywords through the redactor first.

## [1.0.0]

### Added

- One-press capture (`F8`, or both thumbstick clicks held for 1 second in VR) with haptic feedback.
- Screenshot at full resolution, video ring buffer of the last 15 seconds, log ring with stack traces, system info and custom fields.
- Object state: hierarchy path, scene, layer, tag, transform, screen rect, distance and component values for up to 200 visible objects.
- Pick map: a grid of rays that names the object under every part of the screen.
- Optional state at every video frame, so boxes on earlier frames also get object suggestions.
- Editor window (`Window > ReproShot`) to draw, move and resize boxes on the capture or on any video frame, with object suggestions, notes, undo and autosave.
- Snapshot folder with `report.md`, `snapshot.json`, `marks.json`, annotated images and `clip.mp4`.
- Code API: `ReproShot.Capture` and `ReproShot.AddField` / `ReproShot.RemoveField`.
- AI drafts for notes, title and description with your own Anthropic or OpenAI key, or an installed Claude Code or Codex CLI.
- Setup wizard that checks the project; each row says what its state means and what Fix does.
- CI entry points for batch mode: project validation, and export of a snapshot to a destination.
- Privacy redaction (e-mail, IPv4, bearer tokens, API keys, webhook URLs, home folder) with editable patterns, and snapshot retention by age and count.
- In-game form for note, category and optional e-mail, with every text editable in the settings and settable at runtime through `ReproShot.SetFormTexts` for multilingual games, and upload of snapshots from player builds to your own HTTPS endpoint, with consent.
- Zip import of snapshots received from players or testers.
- Automatic snapshot on exceptions, with a cooldown and one capture per stack trace.
- Destinations: Discord, GitHub and a generic webhook; Slack, Jira, Linear and Trello as Beta.
- GitHub export checks whether the repo is public and asks before the issue and its images go public.
- Project settings page in two blocks: team settings in `ProjectSettings/ReproShot.json`, personal settings in `UserSettings/ReproShot.json`, and secrets in environment variables or the OS keychain, with EditorPrefs as plain-text fallback. GitHub uses the `gh` login when there is one.
- Quick Start sample.
- Tested with URP, HDRP and Built-in in Unity 6; profiler markers for frame grab, readback and capture; video frames reuse their buffers instead of allocating about 2 MB each.
- EditMode tests for redaction, report building, pick map, zip pack and import, team settings, and the order and migration of personal settings and secrets.
