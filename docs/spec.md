# ReproShot spec (v1)

ReproShot captures a playtest moment in one press: screenshot, the last seconds as video frames, logs, system info,
custom fields and the state of the visible objects (all objects under the screen grid, then the nearest others up to
`maxObjects`, default 200). Afterwards, in an Editor window, the developer draws boxes on the screenshot and writes a
short note per box. Each snapshot is one folder that a human or an AI agent reads directly.

Target: Unity 6 (6000.0+), URP, HDRP and Built-in. Older versions down to 2022.3 are not tested. Sold on the Unity Asset
Store as a studio-grade tool. Package: `com.doodesch.reproshot`, depends only on `com.unity.inputsystem` and built-in modules.

## Capture (runtime assembly `DooDesch.ReproShot`)

- Starts by itself on play (`RuntimeInitializeOnLoadMethod`), in the Editor and in development builds. Release builds
  only when the settings allow it.
- Triggers, both Input System bindings, editable in the settings asset:
  - desktop: `F8`
  - VR: both thumbstick clicks held together for 1 s (`<XRController>{LeftHand}/{Primary2DAxisClick}` and right hand)
- Feedback: in VR a tick on both controllers when the picture is taken, two pulses when it is saved and one long buzz when it failed; in the Editor a card in the Game view with the picture; one log line `[ReproShot] saved <folder>` everywhere.
- Code API: `ReproShot.Capture(note)`, `ReproShot.AddField(key, () => value)`, `ReproShot.SetUploadConsent(bool)`,
  `ReproShot.SetFormTexts(texts)`.
- Ring buffer: the screen at 10 fps, 960 px wide, JPG encoded on a worker thread, last 15 s kept (about 10 MB RAM).
- Log ring: the last 500 log lines with stack traces of warnings and errors.
- Pick map: a 64 x 36 grid of rays from the camera. Each cell holds the three nearest objects it hits, the first one
  in front:
  - physics colliders, with the submesh of a mesh collider hit; a collider that draws nothing (no enabled renderer on
    it, below it, on its direct parent or below its rigidbody) sorts behind every drawn hit, so it only fills a cell
    when nothing drawn is there;
  - renderers without a collider of their own, by their mesh triangles, so a light cone or glass only claims the cells
    it covers on screen;
  - renderers without mesh data (lines, sprites) by their bounds, only in cells nothing else covers;
  - uGUI graphics on world, camera and overlay canvases, and UI Toolkit elements of a `UIDocument`, marked as UI.
    UI of the XR Interaction Simulator is marked as a development overlay.

  Skipped: objects in the camera's root hierarchy (the player rig: hands, head-mounted parts) except what lies under a
  canvas there (a hand menu, a wrist panel), which is picked as UI; bounds
  around the camera larger than half the far plane (sky) and particle systems. This is what box suggestions and
  Alt+click use. A box counts the cells whose centre it contains; a box that contains no centre counts the cells it
  overlaps.
- Object-ID image (`ids.png`), at capture time only: every enabled mesh, skinned mesh and sprite renderer the camera
  draws, in the LOD level its group shows, is drawn again into a hidden image of the screenshot's size, each in its own
  flat colour, depth tested, from the same view (in XR the eye image the capture saves, or the eyes and crop of the mirror view). A pixel's RGB value (R the
  low byte) is 1 + the index into the object list, 0 for none. Skinned meshes are drawn in their current pose, and
  alpha-clipped materials are cut by the alpha of their main texture. Transparent materials (render queue above 2500),
  particles, lines, trails and UI are not drawn, so a pixel names the solid object seen through glass or a light cone;
  the pick grid still holds them. Sprites are drawn whatever their queue and cut where their alpha is below 0.1. The
  player rig hides what is behind it and gets no ID. It is drawn with `CommandBuffer.DrawRenderer` and its own hidden
  shader (`Resources/ReproShotObjectId.shader`) outside the pipeline's render loop, so it needs nothing from Built-in,
  URP or HDRP; it is checked in URP, Built-in and HDRP are not checked yet. Without a graphics device it is skipped. One log line per capture gives the time of the
  pick grid, the ID image and the object list.
- Object state: every object in the pick map, then every other object with a pixel in the object-ID image (uncapped,
  nearest first, its screen rect from its pixels), then the other renderers in the frustum. Interactive ones come first
  (a 3D Rigidbody on the object or on a small parent body, or a script outside Unity's own assemblies, third-party
  package scripts included) and are listed even past `maxObjects`; a warning gives how many did not fit. The nearest
  others follow until the list holds `maxObjects` (default 200). Then, at capture time only: lights whose range
  reaches the view (directional lights cover the screen), colliders without a renderer, uGUI graphics that draw and
  decal projectors (found by type name, no pipeline reference), each kind up to `maxObjects` with a warning for the
  rest. A parent body with more than 16 renderers does not
  count, and an object that draws nothing (no enabled renderer, colliders that draw nothing) is 0. Per object:
  `interest` (2 interactive, 1 not static, 0 static, UI or drawing nothing; the static flag is only set in the
  Editor, so a player build gives 1 for every other object), hierarchy path, scene, layer, tag, transform, screen
  rect, distance, and per
  component its serialized fields (`JsonUtility` for MonoBehaviours; velocity, kinematic flag, trigger flag, animator
  state, material names for the common built-in components).
- Optional, off by default: "state at every video frame" stores the pick map and the transforms of the picked objects
  for every video frame (`frames/NNNN.json`), so boxes on earlier frames get suggestions too.
- Folder: `ReproShots/<yyyy-MM-dd_HH-mm-ss>_<scene>/` at the project root in the Editor,
  `Application.persistentDataPath/ReproShots/` in builds.
  - `snapshot.json`: time, scenes, camera pose and projection, system info, custom fields, objects
  - `screenshot.png`: full resolution
  - `ids.png`: the object-ID image, same size as the screenshot
  - `frames/0000.jpg ...`: the last seconds
  - `log.txt`
  - `report.md`: written at capture, rewritten after marking
- Retention, applied at start on a worker thread: delete snapshots older than `keepDays`, keep at most `maxSnapshots`
  (0 = off for both).
- Optional: a snapshot by itself when an exception is logged, each stack trace once per run, at least
  `exceptionCooldownSeconds` apart.

## Privacy

- The redactor runs at capture, before anything is written, on log lines, the capture note, custom fields (keys and values)
  and the object dump (component json, object paths, layers, tags, scene and camera names). Default
  patterns: e-mail, IPv4 and IPv6, URL credentials, `token=`/`password=` values, bearer tokens, common key shapes
  (`sk-`, `gh*_`, `github_pat_`, `xox*`, AWS, Google, GitLab, Stripe, JWT and others), Discord and Slack webhook URLs.
  When the Editor loads an existing settings asset, defaults it was not offered yet are appended once and logged;
  patterns the user removed stay removed. An old default still in its original form is replaced by the current one;
  an edited copy stays.
  The user's home folder becomes `~` in any case. Patterns are editable regular expressions with a 2 s timeout per text.
  A pattern that times out or is not a valid regex replaces the whole text with `[redaction failed]` and logs an error.
  JSON text becomes `{"error":"[redaction failed]"}` instead, so it stays valid JSON.
  With redaction on and no pattern set, only the home folder is hidden: this logs a warning once per pattern set and
  shows a notice in Project Settings and in the project check.
- Text typed in the ReproShot window (title, description, box notes) is written to `marks.json` and `report.md` as typed.
  With redaction on, every destination, the AI request and the MCP server clean it before sending; local files keep it.
  Screenshots, video frames and `clip.mp4` are never redacted.
- Every destination cleans its texts and its `.md`, `.txt` and `.json` attachments again. The one exception is the
  tester's own e-mail (`reporter e-mail`): the webhook zip, Jira, GitHub and Trello deliver it as typed, Discord
  redacts it. The AI draft request never gets that line, also with redaction off.
- Secrets (webhooks, tokens, AI keys) come from an environment variable first, then from the OS keychain (Windows
  Credential Manager, macOS Keychain, Secret Service), then from EditorPrefs. A secret found in EditorPrefs moves into
  the keychain on the first read. With the keychain off or missing, EditorPrefs is the plain-text fallback and the
  settings page and the setup check warn. GitHub takes `gh auth token` before a stored token and never logs or stores
  it. Secrets are never written into the project or a build.
- Team values (repo names, Jira project, Linear team, default AI provider and model, ticket marker label, ticket
  language) live in
  `ProjectSettings/ReproShot.json`, which a team commits. Personal values (AI provider, model per provider, effort,
  automatic suggestions, preview before sending, Jira e-mail) live in `UserSettings/ReproShot.json`. Read order: built-in default,
  team value, personal value. Each project copies the old EditorPrefs values once into its personal file.

## Player builds

- Optional form after a capture (IMGUI, any render pipeline): the screenshot, note, category, optional e-mail, Send or
  Discard. Mouse, keyboard (Ctrl+Enter, Esc) and gamepad (D-pad or stick, A, B, LB and RB). `formStyle` in the settings
  asset holds its colours, font, size and corner radius. Not shown while an XR device is active. Send reads Save, and the form says the snapshot stays on the device, when there
  is no upload URL or no upload consent. After Send, a notice shows "Sending..." while the upload runs, then for 3 seconds: "Sent" with the snapshot id when the
  upload succeeded, "Not sent, kept on this device" when it failed or no upload is possible. It appears when the result
  arrives, also if the form is closed by then, and does not block the game. Both outcomes are logged.
- While the form is open, input goes to the form. All enabled Input System actions (not ReproShot's own) are disabled on
  open, actions enabled later are disabled on the next frame, and exactly those are enabled again on close, except
  actions whose asset was destroyed (also on disable or destroy of the recorder); `Time.timeScale` is not touched. The
  cursor is unlocked and shown, and the old state is restored on close. The legacy Input Manager has no global lock:
  `ReproShot.FormOpened` and `ReproShot.FormClosed` (both `Action`, main thread) let the game pause itself.
- Every form text is a field of the settings asset (`formTexts`, English defaults, optional category labels shown
  instead of the stored category values). A multilingual game calls `ReproShot.SetFormTexts(texts)` on each language
  change; null goes back to the asset texts.
- Optional upload to the game's own HTTPS endpoint: the snapshot as one zip, multipart POST with the fields `id`,
  `note`, `category`, `email`, `info` and the files `preview` (the screenshot as a JPG, at most 1280 px wide) and
  `snapshot`. A report left from an earlier run takes note, category and e-mail from its snapshot folder. Over `maxUploadMb` the zip goes without the video frames and `clip.mp4`. Three
  attempts with backoff on 429, 5xx and network errors; a zip that failed stays and goes at the next start.
  A leftover zip over `maxUploadMb` or rejected by the server (4xx other than 401, 403, 404, 408, 409, 423, 425, 429) is logged, skipped and kept,
  and newer leftovers still go.
- `Relay~` is a ready-made receiver for that endpoint (Cloudflare Worker or Node.js server, no packages). It posts to
  Discord, Trello or both and keeps their secrets out of the build. A zip over the destination's file limit goes without
  the video, else without the file. It answers 2xx when at least one destination took the report, 429 or 5xx when the
  game should try again. The settings page copies it to a folder and sends a test report to the upload URL.
- With `uploadNeedsConsent` (default) nothing is sent before the game calls `ReproShot.SetUploadConsent(true)` or the
  player ticks "Allow upload" in the form (shown with an upload URL). Both set the same value; ReproShot keeps
  it in PlayerPrefs ("ReproShot.UploadConsent") with the lower-case host of the upload URL ("ReproShot.UploadConsentHost")
  and loads it at the next start; `UploadConsentChanged` tells the game. Before the first scene loads, a stored answer
  whose host differs from the host of the upload URL, or that has no host (stored by an older version), is removed,
  logged with both hosts, and reported as `UploadConsentChanged(false)` when it was given; scheme, port and path do
  not count. An empty or unparsable upload URL skips the check and keeps the answer. A `SetUploadConsent` call of the
  game wins over the stored answer. Giving consent sends the leftover zips; unticking stops further uploads.
  Withdrawing it holds queued and leftover uploads and stops started ones before their next attempt; the zip stays on disk.
  `SetUploadConsent` can be called from any thread. A call from another thread is posted to the main thread, which is
  captured at start; the value, the stored answer, the event and the uploads then change together, in call order. Before
  the main thread is known the call runs on the calling thread and is logged.
- Game state survives the start of play: fields, form texts and the subscribers of `UploadConsentChanged`,
  `FormOpened` and `FormClosed` set before ReproShot's start are kept. The Editor clears them when play mode ends.
- The Editor imports such a zip through Import in the window's toolbar; entries outside the snapshot folder stop the
  import. Import also takes the snapshot.json of a snapshot folder and copies that folder, without ai.json.

## Setup wizard and CI

- `Window > ReproShot > Getting Started` opens once per user and project on first load. Its three steps (snapshot, mark,
  send) follow what really happened; the state is in EditorPrefs (`ReproShot.Start.*`). It opens no web page by itself.
- `Window > ReproShot > Check Setup` runs the project checks (settings
  asset, input handler, render pipeline, WebGL video, XR trigger, trigger set, release builds, .gitignore, upload URL,
  Android memory, destinations, privacy, game state fields), each Required, Recommended or Info, with Fix, Ignore and
  Docs, and one Test button per configured destination. It installs no package and opens no web page.
- `ReproShotCI.Validate` runs the checks in batch mode and exits 1 when a Required check fails.
- `ReproShotCI.ExportSession -reproShotSink <id> (-reproShotSession <session id> | -reproShotDirs <a;b;c>)
  [-reproShotLimit <n>] [-reproShotFill] [-reproShotTicketAi] [-reproShotAllowPublic]` runs the export panel's filters, the AI fill with
  `-reproShotFill` and the send over a play session or a list of folders. It exits 0 only when every selected snapshot
  was sent, 1 otherwise (also when none qualifies, a snapshot changed since the filter and was skipped, or it runs
  longer than ten minutes), 2 on a wrong argument. The fill and the send run on Editor updates after the method
  returns, so `-quit` must not be passed (Unity would exit with 0 and send nothing); it logs a warning when it is. A
  snapshot whose AI fill failed is not sent, it is named in the log and the exit code is 1. `-reproShotTicketAi` is
  the panel's "AI titles, labels and language" switch; without it tracker tickets go out as written. Without an AI provider
  it exits 1 before anything is sent.
- `ReproShotCI.Export -reproShotSink <id> [-reproShotDir <folder>]` sends a snapshot (default: the newest) and exits 0,
  1 on a failed send, a declined resend or a send that status.json did not record, 2 on a wrong argument. A snapshot already sent to that sink is sent again
  with a warning in the log and recorded in status.json; the window asks first instead. Jira needs
  `-reproShotJiraSite <site>` equal to the team file's site, as a batch machine has no confirmed site.

## Marking (Editor assembly `DooDesch.ReproShot.Editor`)

`Window > ReproShot > Open ReproShot`, UI Toolkit, three columns:

- Left: snapshots, newest first, grouped under a header per day and play session (`ReproShot.SessionId`, new on each
  entry to play mode; older snapshots without one group by day). A row shows scene, report title, time, status and
  size; the title follows the title field while it is typed, a long one is cut, the tooltip holds all of it and the
  folder name. A row without a title shows the first line of the capture note.
- Status per snapshot in `status.json`: Open (no file) or Done, with each send's sink, link and time. A send marks the
  snapshot Done; an older "sent" reads as Done. A row of a sent snapshot says "sent to GitHub #12". The list
  shows Open by default; the filter menu picks Done or All. The side panel names the last send, a click opens its link.
- Send report (`SendReportView`, `SendHistory`): a pane under the export panel's list behind a vertical splitter
  (`TwoPaneSplitView`, size kept per user), one row per ticket of the last send that holds a snapshot of the panel:
  state icon, thumbnail, number (opens the ticket), title with "AI title" or "rewritten", label chips in the tracker's
  colours, boxes, zip and size or the error. A click expands the details (error, warning, description, notes, the text
  before the AI rewrite, link, folder), a double-click opens the ticket; a row menu has Retry, Open, Copy link, Show
  in folder. The bar filters All/Created/Failed/Skipped and has Retry failed, Copy links (Markdown) and Open on the
  tracker; a dropdown picks earlier runs. Runs live in `Library/ReproShot/send-history.json` (last 60).
- Background send: the send runs from `EditorApplication.update` with no modal dialog (AI request, label and title
  reads and clip encoding included) and shows as a Unity background task. A domain reload (Play mode) stores the
  unsent rest in `SessionState` and the send resumes after the reload; a ticket created in flight is recorded, one
  whose create request was cut off is marked unknown. When it ends the Editor status bar names the counts, and the
  window tab reads "ReproShot N sent" until the window gets focus. Every destination runs its requests as routines
  (GitHub up to 4 sends at once, the others one at a time); only the settings test and a single send from the preview
  block.
- The search field matches every word against folder name, scenes, capture note, object paths, title, description and
  box notes, plus custom field names and values.
- Shift and Ctrl select several rows. Right-click on a selected row acts on the whole selection: Mark Open, Mark Done,
  delete; on a single row also Open link and Show in folder. Every delete asks first and names the count and size.
  While several rows are selected, the side panel shows "N selected" with the buttons Mark Open, Mark Done and Delete.
- Export panel: a click on a play session header, or a multi-selection (under its Mark and Delete buttons), opens the
  panel for that session's snapshots, built from all snapshots of the day and session whatever the list filter shows.
  Filters: only snapshots with boxes, skip snapshots already sent to the chosen destination and skip Done are on by
  default, the status defaults to All (or Open, which is not Done, or Done); "N of M snapshots" counts live and the
  filters run again when the destination changes. "Fill with AI" writes a title and a description from each
  snapshot's boxes and notes, four requests at a time, with a footer progress bar ("Filling k of N", shown only while
  a job runs), the seconds elapsed and Cancel, which aborts every running
  request. Before each request it brings `marks.json`, the box images and `report.md` up to date but writes no clip,
  since the AI does not read it. A rate limit fails only the snapshots it hits; a second fill picks them up. The
  Console logs the fill's wall time. An empty description is asked
  for as three short sections, "Steps to reproduce", "Expected" and "Actual", each a heading line and its text; an
  answer without the three headings in that order is written as it is and logs a warning. It writes only into empty
  fields (white space counts as empty): text the user wrote, keywords included, stays. A fill that is cancelled, also
  by moving to another group, keeps what it wrote and Ctrl+Z still undoes it. The result goes into marks.json and
  report.md and is recorded
  in `ai.json` like an accepted suggestion. Ctrl+Z in the panel puts the last fill back, and "Discard" on a row puts
  that snapshot back; a field the user changed since stays as it is and a warning names it. The open snapshot reloads
  after a fill unless it has unsaved edits, then it is skipped. A snapshot that fails shows its cause on its row and the
  others continue. The review list has per snapshot a checkbox, a 48x32 thumbnail (the annotated image, else the
  screenshot; hidden in a narrow pane), its title (or the title the destination would use), the time, box count, state
  and size, and one state chip: "Sending", "Writing", "Not sent", "Sent" (a click opens the link), "AI failed", "AI
  filled", "AI title" (no title of its own and the send will write one) or the warnings (files over the destination's
  limit, spelled out under the row's line, no click needed); an empty title or description is no warning; the rows
  change while a job runs.
  Ticks and the row's discard button, and the window's Mark and Delete buttons, are disabled while a job runs, and Fill
  is disabled while nothing is ticked. A status line shows the running job, the last result or a missing AI provider,
  and a footer below the list holds the progress bar, the send summary and the Send button. A click on a row opens it.
  "Send N to <destination>" (GitHub first, then the other configured ones) sends with
  progress and Cancel: GitHub up to 4 snapshots at once (`FillJob.MaxRequests`, one at a time until a ticket exists), every other
  destination one snapshot per Editor update. In a GitHub bulk send a rate limit (429, or 403 with Retry-After,
  `x-ratelimit-remaining: 0` or a rate limit message) halves the number of sends at once (at least 1, once per wait), holds
  new sends for the wait (Retry-After; else, with `x-ratelimit-remaining: 0`, the seconds until `x-ratelimit-reset` plus 1;
  else 15 s times the try; at most 60 s each) and retries the request up to 5 times. A reset further away than the remaining
  tries times 60 s fails the request at once (`Exporters.RateLimitWait` sets `GiveUp`; error "GitHub rate limit reached,
  resets at HH:mm" in local time) and still holds the other sends. Each wait is logged as a warning with its source, and
  30 s without a limit raise the number by one. Until the wait ends no request of the bulk send goes out
  (`Exporters.Hold`): a running send's next request waits too and logs one line. The hold is at most 60 s, also for a
  farther reset; with no try left any known reset fails the request with "resets at". A request that blocks the Editor
  (`Exporters.Request`) never waits out a limit and keeps the short retry. Image uploads to the media branch take turns in the order they ask (`Exporters.TurnLock`); an upload gives its turn
  back while it waits out a rate limit, the hold or a 409 conflict and takes it again before the next try. Cancel starts
  no new send, ends waits, including the wait for a turn, and lets requests already in flight end. For a destination that uploads `clip.mp4` (Discord, Jira, Trello, webhook) the missing clips are written
  before the first send, one clip per Editor update under one progress bar; a snapshot whose clip cannot be written is
  not sent. A snapshot with an attachment that failed to upload is not marked Sent and counts as not sent. GitHub,
  Linear and a Slack webhook get no clip and skip the encoding. The Console logs the send's wall time.
  For a tracker (GitHub, Jira, Linear, Trello) the switch "AI titles, labels and language" sits above the send button, off by
  default, with a line under it that names the state. Off: no AI runs on the send, each ticket goes out with its title
  and description as written and only the marker label. On: the AI picks labels and rewrites each ticket into the team
  language, one request per ticket. The tracker's labels are read once per send, and again after a ticket created the
  marker or a read failed; with the switch on, the ticket language is looked up once. Without an AI provider the
  switch is disabled and the send runs no AI. The AI and label flow of a single send from the side panel is unchanged.
  Consent the destination needs (GitHub public repo, Jira site) is asked once before the first send (skipped for a GitHub repo
  confirmed before), no result
  dialog appears per snapshot and no browser tab opens; the Console gets one line per sent snapshot with its link, and
  the panel and one Console line list what failed. Under the result line the panel lists a link per sent snapshot (title
  as the label, only for sinks that return a link) in a scroll list of at most 96 px; it stays until the next send, a
  dismissed result line or another group. A sent snapshot is marked sent like a single send. With "skip already
  sent" off, one confirm covers the snapshots that were sent before. Right before each send the snapshot is read
  again: one that lost its boxes (with "only snapshots with boxes" on) or was sent elsewhere meanwhile (with "skip
  already sent" on) is not sent and shows as failed with that reason. A click on a row does nothing while a fill or
  send runs, so the progress and Cancel stay in view. Esc outside a text field works as Cancel.
- The footer shows the snapshot count and folder size; "Delete Done" deletes all Done snapshots after the same confirm.
- The list is virtualized. An index in `Library/ReproShot/list-index.json` keeps what each row needs; a folder is read
  again only when a file in it was added, removed or rewritten (write time and length of each file). A folder change,
  a capture and a save update it.
- Toolbar: Import (a snapshot zip, or the snapshot.json of a folder), Folder, and a gear with Project Settings and the setup check. The list reads the
  folder on focus and selects each new snapshot when `ReproShot.Saved` fires, clearing a filter or search that hides
  it. Splitters resize the list and the side panel; the widths are kept per user in the window's view data.
- In play mode in the Editor, each Game view shows a card with the picture that says "Captured", then "Saved" or "Not saved"; a failure stays until it is clicked. It lies on the Editor window, so no capture contains it.
- Centre: the image as large as the window allows. Below it a timeline over the video frames; its right end is the
  capture. Ticks in box colours show frames that have boxes. Arrow keys step frames, Home and End jump.
- Drag on the image draws a box on the frame shown; a box belongs to its frame. The selected box moves by dragging and
  resizes at its corner handles. Delete removes it, Escape deselects, Ctrl+Z undoes box changes. The cursor shows
  the drag under it: draw, move, or the diagonal resize of a corner.
- The scroll wheel zooms toward the cursor (up to 800%), middle-drag moves the zoomed image, and a double-click on an
  empty spot fits it again. Boxes stay in image coordinates.
- A new box gets up to three objects from the pick map: those in front that lie mostly inside it come first, then
  those in front that only reach into it, then what is behind them; each group by most covered cells, and within the
  mostly-inside group interactive objects come first (a Rigidbody on the object or a small parent body, game scripts;
  objects that draw nothing do not count; on the capture only, video frames keep no interest). On the capture the
  object-ID image counts pixels instead of cells first; the pick grid then adds UI and what the image does not draw.
- Hovering names the object under the cursor. On the capture the object-ID image names it pixel-exact and outlines it
  (a light ring about 2 points wide and a dark edge, the same width at every zoom); UI, which draws over the world, and
  pixels without an ID come from the pick grid and get no outline. A click without a drag adds the object under the
  cursor to the box there, or, beside every box, to the box that was selected; a click on a box that holds the object
  already selects it. Alt+click does the same.
- Right: title and description with placeholders, then the boxes grouped by frame in time order (video frames by
  index, the capture last). A group header shows the frame time and box count; a click jumps the timeline there, its
  AI button asks for suggestions for that frame's boxes, its delete button removes them in one undo step. The group of the
  frame shown is open with one card per box: colour, number, note, objects as chips with a remove button, and a search
  field to add any captured object. Other groups show one line per box (colour, number, start of the note). Scrubbing
  or selecting a box opens its group and scrolls to it. "Without note only" hides boxes that have a note. Box numbers
  stay as drawn, so a list can show them out of order.
- Saves by itself shortly after each change: `marks.json` and `report.md`, plus the annotated images when boxes
  changed (`annotated.png` for the capture, `annotated-NNNN.png` per video frame with boxes, `box-N.png` per box: the
  box cut from its frame at full resolution, a tenth of its size but at least 8 px added on each side). The Save button and the
  export buttons also write `clip.mp4` (`UnityEditor.Media.MediaEncoder`) when it is missing.
- `report.md`: title, description, the boxes under one heading per frame (time order, capture last), each with its
  image, note and the full state of its objects, "Inside this box" (every other captured object whose screen rect
  overlaps the box and that is not listed under it or behind it: directional lights first, then nearest first with objects around the camera and UI after the rest, at most 20
  and a count of the rest; one line each with renderer kind, mesh, LOD level, materials and shaders, particles, UI,
  decal, colliders or "no collider", light type, intensity and range; a box on a video frame says that the rects are
  from the capture moment), custom fields, the last log errors, "Log before capture (last 200 lines)" (physical
  lines of every level, cut at 200 characters, fence longer than any backtick run), file list. "## Files" stays the
  last section. The GitHub body, the AI request and the issue artifact leave the log section out.

## AI suggestions (optional)

- Providers: Anthropic API or OpenAI API with the user's own key, or an installed Claude Code (`claude -p`) or Codex
  CLI (`codex exec`) with its own login. Defaults are the cheapest models that read images: `claude-haiku-5-5`,
  `gpt-6-luna`, `haiku` (Claude Code), `gpt-6-luna` (Codex); effort `low`. Model and effort are settings.
- The AI never writes into a field. It suggests, the tester accepts. A field is open for a suggestion when it is empty
  or holds keywords: a note, title or description under 40 characters, or a longer note or description that does not
  end with a sentence end. Accepted text counts as written out, not as keywords. The AI expands keywords into the full
  field in their language; the Console logs which rule each field met.
- The AI bar at the top of the side panel shows one state: AI off (with Set up), AI ready or "AI ready · automatic" (Get suggestions), Writing
  with the asked fields and the seconds (Cancel), the open suggestions (Accept all, Discard all) or a short failure
  cause (Settings, ↻ retries). Its model chip opens provider and model, effort, Automatic and this session's requests,
  cost and tokens; they write the same personal values as Project Settings.
- An empty field shows its suggestion dimmed in the field: Tab accepts, Esc discards, typing discards it. A field with
  keywords shows the suggestion in a block below with Accept, Discard and ↻. While a field is asked it shows a
  shimmer. "No clear problem seen here" marks a box the AI found nothing in. Accept is one undo step; undoing it shows
  the suggestion again. One request runs at a time; fields asked meanwhile wait for the next one.
- Suggestions are stored per field and per text the field held when asked in `ai.json` next to `marks.json`, so they
  survive closing the window. Once the field reads differently, the suggestion no longer shows. `ai.json` never goes
  into `report.md`, a zip export or a ticket.
- With Automatic on (off by default), opening another snapshot or the session header fills the one left behind when it
  has boxes, a box note, a title or a description. The fill runs in the background, like the export panel's Fill: it
  writes only into an empty title and an empty description, and text typed meanwhile stays. Box notes are left as they
  are.
- Sent, the close-ups first as the main input: one per box, cut like `box-N.png` and scaled to a longer side of 512 px
  (small boxes up to 4x), asked boxes first, at most 8. Then the context: the annotated capture and the annotated
  video frames of the sent boxes (longer side 1024 px, at most 2 images) and `report.md` (cut at 14000 characters).
  The prompt tells the model to find the fault inside each box and to use the context only when the close-up alone
  does not explain it, and to compare a close-up that looks normal with the whole screen before it returns an empty note. Structured output returns title, description and one note per box.
- Notes are one or two sentences, the description two to four. Where the model sees no clear problem it returns the
  field empty, and the window names those boxes ("No clear problem found in box 2").
- The answer fills only fields that are still empty, or still hold the keywords that went out, when it arrives; edits
  made meanwhile stay. Ctrl+Z undoes it and waits while a request runs. Requests run in the background;
  boxes asked for meanwhile go out together afterwards.
- Keys come from `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` first, then the keychain, then EditorPrefs. The Test button lists the provider's
  models (no tokens) or runs `<cli> --version`.

## Destinations (optional buttons in the window)

One footer button per configured destination. Slack, Jira, Linear and Trello say "(Beta)" on
their button and settings section. The window checks again when it gets focus.
With "Preview before sending" (default on, personal) a send button opens a preview window instead: the target
(repo, project, team, list or host), the AI provider the ticket text goes to, title, description and box notes as they go out ("Show original" once the AI rewrote them), the ticket language and
where it came from, label chips (the marker fixed, each AI label removable with ×, a removed one struck and added back
by a click), every file with its size and the skipped ones (Webhook names the zip, Slack says when it sends no images), and
"N open suggestions are not included" with Accept. The send gate runs before the AI request, so a public GitHub repo
asks first, and again at Send when more files go out than it named. The AI request runs in the background with a seconds counter and retries on 429 and 5xx (Anthropic and OpenAI; Claude Code and Codex run once); Send waits until it is done or failed, a failure shows
its cause and ↻, and "Send without AI" sends the text as written with the marker label only. Editing the snapshot
while the preview is open builds it again, and Send picks the files again after the last save. Cancel or closing stops the request. Discord, Slack and Webhook show the
same preview without language and labels.
Each send tries up to 3 times on 429 and 5xx and ends in the Console with the link of the created ticket.
A single send opens no browser tab. Its window shows the link under the save buttons when the destination returns one. Only skipped or failed files open one dialog that names them.

- Images sent by every destination that takes files: `annotated.png`, then `box-N.png` in box order, then the annotated
  video frames; box N matches "Box N" in the notes and in `report.md`.
- Discord: webhook; title, description, box notes, up to 8 images (the last ones are left out and logged), `clip.mp4` and
  `report.md`, 20 MiB per file; on HTTP 413 the message goes again without its largest file.
- GitHub: token per user, repo in the team config; images to the branch `reproshot-media` under
  `<id>/<send time>/`, then an issue with the images and the report text. Before sending it reads the repo; for a public
  repo a dialog says the issue and images will be public and sends only on "Send" (batch mode: `-reproShotAllowPublic`). "Send" is remembered per repo (`owner/repo`, case-insensitive)
  in the personal key `github.publicConsent` of `UserSettings/ReproShot.json`; a remembered repo skips the dialog for
  single and bulk sends. The personal settings have a Forget button that clears the key. The Console logs when consent
  is remembered, used and forgotten.
  Full snapshot zip (team key `github.zip`, on unless the value is `0`; per run `ExportOptions.zip`, `Batch.zip`,
  `Payload.AttachZip`, null follows the sink): after the images, `Payload.CleanedZip` (redacted copy, no `ai.json`, up
  to 1900 MiB) is uploaded as an asset `<folder>-<yyyyMMdd-HHmmss-fff UTC>.zip` of the release `reproshot-snapshots`
  (read by tag, created as a pre-release on a 404, read again once if the create fails), streamed from the file. A repo
  with commits needs no media branch for it; an empty repo gets the first commit. A failed upload is looked up by name
  on the release before it counts as failed. Any zip failure is logged as an error and listed in `Payload.Failed`; the
  issue still goes out without the link and with its "Files not uploaded" list. With the zip, the body starts with the
  link and a `gh release download` line and has no files list; images that failed are named. After the issue, two issue
  artifacts (`X-GitHub-Api-Version: 2026-03-10`, a link and a redacted "Snapshot state" text) are added best effort:
  a refusal is a warning and never changes the result. The body ends with a collapsed block "Log, last N lines" (up to 30)
  (physical lines of every level, cleaned again, cut at 200 characters, fence longer than any backtick run, no block
  without log lines, GitHub only), after the report and before the "Original notes"; a cut only shortens the report.
  Report and block use one helper for the lines, the cut and the fence.
  The consent text names the zip for a public repo.
- Slack (Beta): with a bot token and a channel ID one message with text, up to 8 images, `clip.mp4` and `report.md`
  (`files.getUploadURLExternal`, `files.completeUploadExternal`); with only an incoming webhook, text only.
- `clip.mp4` above a sink's limit is encoded again from the frame images with a bit rate that fits (`Sink.FitClipAsync`).
- Jira Cloud (Beta): issue with the report, attachments up to 10 MB. The site must be a bare host name, and the token
  goes only to a site this user confirmed in Project Settings (`jira.siteConfirmed` in `UserSettings/ReproShot.json`).
- Linear (Beta): issue through GraphQL, uploads up to 25 MB.
- Trello (Beta): card on a list, attachments up to 10 MB.
- Webhook: one multipart POST with the parts `id`, `title`, `description`, `notes` (empty parts are left out) and the file `snapshot` (the snapshot zip, up to 50 MB; above that the zip goes without the video frames and `clip.mp4`). The `snapshot` part has the same name and format as in the player upload.

Ticket labels (GitHub, Jira, Linear, Trello): before the ticket goes out, the sink reads the labels the target already
has (GitHub repo labels, Jira labels, Linear team and workspace labels, Trello board labels). With an AI provider set, one
text-only request at low effort sends title, description, box notes and the label names with descriptions; the answer
counts only for names on that list, so the AI never adds a label. No fitting label means none. Every ticket also gets
the marker label from the team config (`labels.marker`, default `reproshot`; clearing the field turns it off), created on
the target when it is missing. A failed label read is a warning and the ticket goes out without AI labels: GitHub and Jira
still get the marker by name, Linear and Trello skip it, since creating it blind could duplicate one that exists. Each
attempt waits at most 60 s; with the preview off it waits behind a progress bar that a CLI provider makes cancelable
(cancel sends without AI labels). The Console line of a sent ticket names the labels the tracker took and, after an AI rewrite, the
ticket language. Jira takes labels only
when Labels is on the project's create screen; otherwise the issue goes out again without them, with a warning.

Ticket language (same four trackers, only with an AI provider set): the team setting `ticket.language` wins when it is
set ("English", "Deutsch", "de", "de-AT" all work). Otherwise the language is detected without an AI call by counting
function words of English, German, French, Spanish, Italian, Portuguese, Dutch and Polish: first in the target's 10 most
recent ticket titles (GitHub: issues among the last 20, pull requests skipped; Trello: the first 10 cards of the list),
then in its label names and descriptions, then in scene names, object names and the project README, else English. Only
these eight languages are recognised; a team in another language sets it. A titles result is cached per target (repo,
Jira project, Linear team, Trello list) for the Editor session; labels, a project guess or the fallback are tried again
on the next send. When the report itself is clearly in that language, nothing changes. Otherwise the label request above also
returns title, description and each box note in the ticket language (one request for both, names, paths, numbers and
code kept as written, text already in that language returned unchanged). Only fields the tester wrote are rewritten; a
blank answer keeps the field as written, and a wrong note count keeps all notes. The tester's text of each changed field
is then appended by code, never through the AI, as a collapsed "Original notes" block: `<details>` on GitHub, an expand
node on Jira, a `+++` section on Linear, a quote on Trello, which has no collapsible block. The block is cut on its own
(GitHub 15000, Trello 5000, Jira and Linear 8000 characters), so a long report never cuts into it. A failed or cancelled request sends the ticket as written. "Note at capture" stays
as written. report.md in the snapshot folder stays as the tester wrote it; the GitHub body swaps the rewritten pieces in
at the title line, the description paragraph and each box note, and logs a piece it does not find there. Attached
files (report.md, snapshot.json) keep the tester's text.

## MCP server (optional)

`Mcp~/reproshot-mcp.mjs`, a Node.js 18+ script without dependencies that speaks MCP over stdio (newline-delimited
JSON-RPC, protocol 2024-11-05 to 2025-06-18). It opens no port. Only `fetch_issue_snapshot` talks to GitHub; every
other tool stays on this computer. On each domain reload, and
when the settings asset is saved, the Editor copies it to `Library/ReproShot/reproshot-mcp.mjs` and writes
`Library/ReproShot/mcp.json` with the snapshot folder name, the redaction switch and the patterns. The server finds the
project from its own path when run from `Library/ReproShot` (`--project <dir>` or `REPROSHOT_PROJECT` override it).
Without mcp.json it uses `ReproShots/` and the default patterns; an mcp.json that does not parse withholds the output.
A snapshot folder outside the project is not read.

- `list_snapshots`: newest first, with folder, time, scene, play session, title, note, status, box count and the last
  destination. Filters: `status` (all, open, sent, done; default all), `session` (an id or `latest`), `search` (words
  that must all be in the folder name, title, description, notes, scenes or object paths; unlike the window, custom
  fields are not searched), `limit` (default 50).
- `get_snapshot`: `folder` plus `include` (report, crops, annotated, screenshot, scene, log; default report and crops).
  Crops are the box-N.png close-ups in box order, sent as images like the screenshots; a PNG over 3.5 MB, or past
  10 MB of images in one answer, is named instead. `scene` is snapshot.json with its object list replaced by
  `objectCount` and the objects whose path holds every word of `objects` (at most `max_objects`, default 50). Report,
  scene and log are cut at 60000, 40000 and 20000 characters, after redaction. File paths are relative to the project
  folder. The `reporter e-mail` field is left out of `snapshot.json` and replaced in `report.md`
  before any redaction, so agents never see it, whatever the redaction settings.
- `set_status`: `folder` and `status` (open, sent, done), written to status.json like the window does (temp file, then
  replace; an unreadable file is kept as status.json.bad). The send history stays.
- `fetch_issue_snapshot`: `issue` as `https://github.com/o/r/issues/N` (also `/pull/N`, with a fragment or query) or
  `o/r#N`. Reads the issue, takes the link `https://github.com/o/r/releases/download/reproshot-snapshots/<name>.zip` of
  the same repo, finds the asset on the release (all asset pages), and downloads it through the asset API with
  `Accept: application/octet-stream`. Redirects are followed by hand: the token goes only to the API origin and never to
  the blob host. The token comes from `REPROSHOT_GITHUB_TOKEN`, `GH_TOKEN`, `GITHUB_TOKEN` or `gh auth token` and is
  never logged or returned; `REPROSHOT_GITHUB_API` overrides the API base (https or loopback only). The zip is streamed
  to a hidden temp file (up to 2 GB, 120 s without data stops it), its central directory is read, and each entry
  (stored or deflate, no encryption or Zip64) is unpacked one at a time into a hidden temp folder, checked against its
  size and CRC-32, and the folder is renamed into place. Every path segment must be free of `..`, empty names, `:`,
  backslashes, trailing dots or spaces and device names, and the top folder must not start with a dot; the unpacked size
  is capped at 4 GB. A folder that exists is never overwritten, and is reported before the download when the asset name
  shows it. Two calls for one issue share one fetch. Temp leftovers over a day old are removed on the next fetch, and
  `list_snapshots` skips dot folders.

A folder name must be a direct child of the snapshot folder; anything else is refused. Files that are links or hard
links are not read or written. Every text in a response goes through the redactor with the project's settings, and the
home folder becomes `~`; search and object filters match the redacted text. Patterns run as JavaScript regexes with
the `u` flag; one that JavaScript cannot run the .NET way (an atomic group, `\A`, `(?s)`) withholds the output with an
error instead of being skipped. Images go out as captured. Tokens, keys and webhook URLs are never read.
`node Mcp~/test.mjs` runs the server's self-check.

## Settings

`ReproShotSettings` asset, shown under `Project Settings > ReproShot` in sections with plain labels and tooltips:
capture on/off, release builds and auto-capture on exceptions; triggers with the Input System control picker, hold time and haptics; replay buffer
length, fps, width and quality with a memory estimate; object count and object state per video frame; log lines;
storage (folder and retention); privacy (redaction and patterns); player builds (form, categories, e-mail, form texts,
upload URL, consent, size limit). Destinations, each with a Test button, and "Preview before sending". AI suggestions: provider, key
or CLI test, model, effort, Automatic suggestions.

## Out of scope for v1

Audio, in-headset marking, a hosted dashboard, custom render pipelines (untested, not blocked).

## Repos

- Public: `DooDesch-Mods/ReproShot-Support` with README, all documentation pages, changelog, license and the issue tracker
  (support.doodesch.de/reproshot-support). The files are copied there from the source repo.
