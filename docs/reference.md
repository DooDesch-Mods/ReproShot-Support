# ReproShot reference

Every file, setting, command, key and limit, to look things up. Steps are in [how-to.md](how-to.md), the rows of `Check Setup` in [setup.md](setup.md), and how it works inside in [explanation.md](explanation.md).

- [1. Snapshot folder](#1-snapshot-folder)
- [2. C# API of `DooDesch.Repro`](#2-c-api-of-doodeschrepro)
- [3. Project Settings page](#3-project-settings-page)
- [4. Where each value is stored](#4-where-each-value-is-stored)
- [5. Command line methods of `ReproShotCI`](#5-command-line-methods-of-reproshotci)
- [6. MCP tools](#6-mcp-tools)
- [7. Input in the ReproShot window](#7-input-in-the-reproshot-window)
- [8. Profiler markers and cost](#8-profiler-markers-and-cost)
- [9. Supported platforms and limits](#9-supported-platforms-and-limits)
- [10. Glossary](#10-glossary)

## 1. Snapshot folder

A snapshot is one folder. In the Editor it is `ReproShots/<yyyy-MM-dd_HH-mm-ss>_<scene>/` in the folder that contains `Assets`. In a player build it is a folder of the same name inside `Application.persistentDataPath`. The folder name `ReproShots` is the setting Snapshot folder. When the name exists, ReproShot appends `_2`, `_3` and so on. The `id` in `snapshot.json` is the folder name with that suffix.

### Files written at capture

| File | Content |
|---|---|
| `snapshot.json` | Time, scenes, camera pose and projection, system info, custom fields, the visible objects with their component values, and the pick map |
| `screenshot.png` | The full screenshot at screen resolution |
| `ids.png` | Object-ID image, same size as the screenshot: each pixel's RGB value (R the low byte) is 1 + the index into the object list of `snapshot.json`, 0 where no object is drawn. Missing without a graphics device |
| `log.txt` | The last log lines, with stack traces on warnings and errors |
| `report.md` | Summary: context, boxes with the objects under them and their component values, what else lies inside each box, last warnings and errors, the last 200 log lines |
| `frames/NNNN.jpg` | The video frames, oldest first, numbered from `0000`. Written only when Length (s) is above 0 |
| `frames/NNNN.json` | Pick map and object positions of one video frame. Written only when Object state per video frame is on |

### Files written by the ReproShot window

| File | Content |
|---|---|
| `marks.json` | Title, description, and the boxes with frame, rectangle, note and object names |
| `annotated.png` | The screenshot with its boxes drawn in |
| `annotated-NNNN.png` | A video frame that has boxes, with the boxes drawn in |
| `box-N.png` | Box N cut from its frame at full resolution, with a margin of a tenth of its size and at least 8 px on each side |
| `clip.mp4` | The video frames as a clip. Written on Save or on export, when it is missing |
| `status.json` | Status (`open`, `sent`, `done`) and the list of sends with destination, link and time. No file means Open |
| `ai.json` | AI suggestions per field. It never goes into `report.md`, a zip or a ticket |

`status.json.bad` is a copy of a `status.json` that could not be read.

### Files outside the snapshot folder

| File | Content |
|---|---|
| `Library/ReproShot/reproshot-mcp.mjs` | Copy of the MCP server, written by the Editor |
| `Library/ReproShot/mcp.json` | Snapshot folder name, redaction switch and patterns for the MCP server |
| `Library/ReproShot/list-index.json` | Cache of what each row of the snapshot list needs |
| `Library/ReproShot/send-history.json` | The reports of earlier sends of several snapshots |

### Keys of snapshot.json

| Key | Content |
|---|---|
| `id`, `session`, `time`, `note` | Folder name, play session id, capture time, note given at capture |
| `product`, `appVersion`, `unityVersion` | Application and Unity version |
| `platform`, `os`, `cpu`, `gpu`, `ramMb`, `screen`, `fps` | System info at capture |
| `scenes`, `camera` | Loaded scene names; camera name, position, rotation, field of view, XR flag |
| `fields` | Custom fields as `key` and `value`. The in-game form adds `category` and `reporter e-mail` |
| `objects` | Per object: path, scene, layer, tag, position, rotation, scale, screen rectangle, distance, `ui`, `devOverlay`, `interest`, components |
| `frameCount`, `frameRate`, `pick` | Number and rate of video frames; the pick map (grid of 64 x 36 cells) |

### Component fields of snapshot.json

| Component | Fields |
|---|---|
| Renderer | `enabled`, `mesh` (name, empty without a mesh), `materials`, `shaders` (one per material), `lod` and `lods` (level from 0 and number of levels, only inside a LODGroup) |
| ParticleSystem | `playing`, `particles` |
| Light | `enabled`, `type`, `intensity`, `range`, `color` (`#RRGGBB`), `shadows` |
| Collider | `enabled`, `isTrigger` |

### Sections of report.md

| Section | Content |
|---|---|
| `## Context` | Time, scenes, build, system, camera and custom fields |
| `## Boxes` | One heading per frame, then per box: image, note, the objects under it, "Behind them" and "Inside this box" |
| `## Last warnings and errors` | The last 20 distinct warnings and errors of the log. An entry that repeats (same text and stack at another time) is listed once, as its last occurrence with `(xN since <first time>)`. The first line is cut at 200 characters, the logging frames at the top are left out, then the project's own frames, the first engine frame and each further run of engine frames as `(N engine frames)`, at most 12 lines, and a stack that an entry above already showed reads `(same stack as above)` |
| `## Log before capture (last N lines)` | The last 200 physical lines of the log, each cut at 200 characters. Stacks are cut like those of the warnings, entries repeated back to back are folded into the last one, marked `(xN since <first time>)`. `log.txt` keeps every frame |
| `## Files` | The files of the snapshot. Always the last section |

"Inside this box" lists the captured objects that overlap the box and that are not listed under it or in "Behind them", nearest first, at most 20, then the directional lights. Objects around the camera and UI graphics come after the rest. A line gives the distance and a summary: renderer kind, mesh, LOD level, materials and shaders, particle count, UI graphic, decal projector, the colliders or "no collider", and for a light its type, intensity, range, color and shadows. Directional lights are inside every box and come first, outside the limit of 20. A line "and N more in snapshot.json" counts the rest. The positions are from the capture, so a box on a video frame says that objects may have moved.

`interest` is 2 for an interactive object: an object with a Rigidbody, an object on a parent body of at most 16 renderers, or an object with a game script (a MonoBehaviour outside the Unity assemblies). `interest` is 0 for an object that draws nothing, a static object or a UI element. `interest` is 1 for every other object. The static flag exists only in the Editor, so in a player build a static object gets 1.

## 2. C# API of `DooDesch.Repro`

Namespace: `DooDesch.Repro`. Assembly: `DooDesch.ReproShot`. Assemblies that call the API reference `DooDesch.ReproShot`. Code in the default `Assembly-CSharp` sees it without a reference.

### Class `ReproShot` (static)

| Member | Signature | Meaning |
|---|---|---|
| `Capture` | `static bool Capture(string note = null)` | Saves a snapshot now. The note is stored in the snapshot. Returns `false` and logs a warning when the recorder is not running |
| `Saved` | `static event Action<string> Saved` | Raised on the main thread when a snapshot folder is complete. The argument is the full path of the folder |
| `AddField` | `static void AddField(string key, Func<string> value)` | Adds a custom field to every snapshot. The function is called at capture time on the main thread. The same key replaces the earlier function. A function that throws gives the value `error: <message>` and logs a warning |
| `RemoveField` | `static void RemoveField(string key)` | Removes a field added with `AddField` |
| `SetUploadConsent` | `static void SetUploadConsent(bool allowed)` | Allows or stops uploads to the upload URL. ReproShot keeps the answer in PlayerPrefs on this device, bound to the host of the upload URL, and loads it at the next start. An answer for another host, or one given while the upload URL had no readable host, is dropped. A call at start overrides the stored answer, also one the player gave in the form, so a game that calls it at start with its own copy updates that copy from `UploadConsentChanged` or stops calling it at start. Can be called from any thread: a call from another thread is posted to the main thread, and `UploadConsent`, the stored answer, `UploadConsentChanged` and the uploads change when the post runs, usually in the next frame. Calls apply in the order they were made. Before ReproShot has started, or while no synchronization context exists, a call runs on the calling thread, and the start then loads the stored answer over it |
| `UploadConsent` | `static bool UploadConsent { get; }` | `true` after `SetUploadConsent(true)` or after the player ticks the form checkbox. Starts from the answer remembered on this device |
| `UploadConsentChanged` | `static event Action<bool>` | Raised when the consent changes, from `SetUploadConsent`, from the form checkbox, or when a stored answer is dropped because the upload host changed. ReproShot has already remembered the value |
| `FormOpened` | `static event Action` | Raised when the in-game form opens. Enabled Input System actions are disabled until `FormClosed`; time keeps running. A game on the legacy Input Manager uses this event to ignore its own input |
| `FormClosed` | `static event Action` | Raised when the form closes, also when ReproShot is disabled or destroyed while the form is open. Not raised when the application quits. The disabled actions are enabled again before it is raised |
| `SessionId` | `static string SessionId { get; }` | Id of this play session, stored in each snapshot. New on each start of play mode or of the application |
| `FormTexts` | `static ReproShotFormTexts FormTexts { get; }` | The texts set with `SetFormTexts`, or `null` for the texts of the settings asset |
| `SetFormTexts` | `static void SetFormTexts(ReproShotFormTexts texts)` | Sets the texts of the in-game form. `null` uses the texts of the settings asset again. Empty fields show the English default |

`AddField` keys and values are redacted before they are written, in the same way as notes and logs. Fields, form texts and the subscribers of `UploadConsentChanged`, `FormOpened` and `FormClosed` stay from the moment the game sets them, also in a `SubsystemRegistration` method or a static constructor. They are cleared when play mode ends in the Editor, so a play session with domain reload off starts without those of the last one. Subscribers of `Saved` and the hook `PerfReport.SkipWhen` that were set during play mode are dropped then too; those that Editor code set before play mode stay. The consent starts from the answer remembered on this device.

### Class `ReproShotRecorder` (MonoBehaviour)

| Member | Signature | Meaning |
|---|---|---|
| `Instance` | `static ReproShotRecorder Instance { get; }` | The running recorder, or `null` when ReproShot is off |
| `RequestCapture` | `void RequestCapture(string note)` | Starts a capture. Ignored with a warning while one runs. `ReproShot.Capture` calls it |

### Class `ReproShotFormTexts` (serializable)

Every field is a `string` unless the table says otherwise. An empty field shows the English default.

| Field | Default |
|---|---|
| `title` | `Report a problem` |
| `prompt` | `What happened, and what did you expect?` |
| `category` | `Category` |
| `categoryLabels` (`string[]`) | Empty. Shown instead of the categories, in the same order. The snapshot stores the category as written in the settings |
| `email` | `E-mail for questions, added to the ticket (optional)`. A translated label should say the same |
| `sendNotice` | Empty. Shown when the snapshot will be uploaded. Empty shows a line that lists what is sent, with the video length |
| `saveNotice` | `Stays on this device.` Shown over `Save` when there is no upload URL or no upload consent |
| `saved` | Empty. Shown for 3 seconds after `Save`. Empty shows your own `saveNotice`, or `Saved on this device` when you did not change that |
| `saveFailed` | `The report could not be saved`. Shown for 7 seconds when the disk did not take the report |
| `allowUpload` | `Allow upload`. Label of the form checkbox that gives or withdraws the upload consent. Shown only with an upload URL and `Require player consent` on |
| `send` | `Send` |
| `save` | `Save`. Replaces Send when the snapshot stays on the device |
| `discard` | `Discard` |
| `sending` | `Sending...`. Shown after Send until the upload has ended |
| `sent` | `Sent`. Shown for 3 seconds after a successful upload, followed by a colon and the snapshot id |
| `notSent` | `Not sent, kept on this device`. Shown for 7 seconds when the upload failed |

### Class `ReproShotFormStyle` (serializable)

The look of the in-game form, a field of the settings asset.

| Field | Default | Meaning |
|---|---|---|
| `accent` | Blue | Send button, selected category, checkbox and focus ring |
| `background`, `text` | Dark grey, near white | Panel and text. Fields and other buttons are mixed from the two |
| `font` | None | A dynamic font. None: Unity's built-in font |
| `scale` | `1` | 0.6 to 2. The form also grows with the screen height |
| `cornerRadius` | `12` | 0 to 24 |
| `showScreenshot` | `true` | Shows the picture that is about to be sent |

### Class `ReproShotSettings` (ScriptableObject)

The asset lives in a Resources folder. The resource name is `ReproShotSettings` (`ReproShotSettings.ResourceName`). Without the asset, ReproShot uses the defaults in this table.

| Field | Type | Default |
|---|---|---|
| `enabled` | `bool` | `true` |
| `enableInReleaseBuilds` | `bool` | `false` |
| `captureOnException` | `bool` | `false` |
| `exceptionCooldownSeconds` | `float` | `30` |
| `desktopBinding` | `string` | `<Keyboard>/f8` |
| `gamepadBinding` | `string` | Empty |
| `gamepadHoldSeconds` | `float` | `0.8` |
| `vrLeftBinding` | `string` | `<XRController>{LeftHand}/{Primary2DAxisClick}` |
| `vrRightBinding` | `string` | `<XRController>{RightHand}/{Primary2DAxisClick}` |
| `vrHoldSeconds` | `float` | `1` |
| `hapticFeedback` | `bool` | `true` |
| `xrImage` | `XrImage` | `WholeEye`: in XR the screenshot and video show the whole image of the eye the mirror shows first. `MirrorWindow`: the desktop window, which crops the eye to its shape |
| `videoSeconds` | `float` | `15` |
| `videoFps` | `int` (1 to 60) | `10` |
| `videoWidth` | `int` (at least 64) | `960` |
| `videoJpgQuality` | `int` (1 to 100) | `75` |
| `maxObjects` | `int` (at least 1) | `200` |
| `stateEveryFrame` | `bool` | `false` |
| `logLines` | `int` | `500` |
| `ownLogsInReports` | `bool` | `false` |
| `folderName` | `string` | `ReproShots` |
| `keepDays` | `int` | `0` (keep all) |
| `maxSnapshots` | `int` | `0` (no limit) |
| `redact` | `bool` | `true` |
| `redactPatterns` | `string[]` | `Redactor.DefaultPatterns` |
| `offeredPatterns` | `string[]` | Empty. The Editor stores here the default patterns it already offered |
| `showForm` | `bool` | `false` |
| `categories` | `string[]` | `Bug`, `Visual`, `Performance`, `Suggestion` |
| `askEmail` | `bool` | `false` |
| `formTexts` | `ReproShotFormTexts` | The defaults of the previous table |
| `formStyle` | `ReproShotFormStyle` | The defaults of the class `ReproShotFormStyle` |
| `uploadUrl` | `string` | Empty |
| `uploadNeedsConsent` | `bool` | `true` |
| `maxUploadMb` | `int` | `25` |

| Member | Signature | Meaning |
|---|---|---|
| `ResourceName` | `const string` | `"ReproShotSettings"` |
| `RootFolder` | `string RootFolder { get; }` | Full path of the snapshot folder root. In the Editor it is in the folder that contains `Assets`. In a build it is inside `Application.persistentDataPath` |
| `Load` | `static ReproShotSettings Load()` | Loads the asset from Resources, or creates an instance with the defaults and logs a line |

### Other public types

These types hold the data of `snapshot.json` and `marks.json`. Their fields have the names of the keys.

| Type | Meaning |
|---|---|
| `SnapshotData`, `CameraState`, `Field`, `ObjectState`, `ComponentState` | Content of `snapshot.json` |
| `PickMap`, `FrameState`, `FrameObject` | The pick map and the per-frame state |
| `Marks`, `Box` | Content of `marks.json`. `Box.frame` is -1 for the screenshot, else the video frame index |
| `Redactor` | `Clean(string text, ReproShotSettings s = null)` and `CleanJson(string json, ReproShotSettings s = null)` apply the redaction. `HasPatterns(string[])` tells whether a list holds a pattern. `DefaultPatterns`, `SecretPatterns`, `Mark` (`[redacted]`) and `FailMark` (`[redaction failed]`) are constants |
| `ReportBuilder`, `SnapshotZip`, `StateDump`, `Picked` | Build `report.md`, pack and unpack snapshot zips, build the object state |

## 3. Project Settings page

Open it with `Edit > Project Settings > ReproShot`. It has one foldable group per topic: Destinations, AI suggestions, Feedback, Capture, Video replay, Privacy, Performance report, Player builds, Storage and Advanced. A closed group shows what is set in one line. Inside Destinations each service has its own fold. The page remembers which groups are open, and a search in the settings window opens all of them.

Where a group holds both kinds of values, the heading For the team (committed) marks what everyone gets with the project, and Only for you (stays on this computer) marks your own values. All other groups are team values.

The default of a field is its value when no one changed it. Fields named in code are the fields of `ReproShotSettings`.

### Capture

| Entry | Default | Meaning |
|---|---|---|
| Capture enabled | On | Off: triggers do nothing and no video is buffered |
| Also in release builds | Off | The Editor and development builds always capture |
| Auto-capture on exceptions | Off | Saves a snapshot when an exception is logged. Each stack trace once per run |
| Auto-capture cooldown (s) | 30 | Least time between two automatic snapshots. Active only with auto-capture on |

#### Triggers

| Entry | Default | Meaning |
|---|---|---|
| Capture binding | `<Keyboard>/f8` | Any Input System control. Empty: off |
| Gamepad binding (hold) | Empty | Captures when this gamepad button is held. Empty: off |
| Gamepad hold time (s) | 0.8 | How long the gamepad button is held |
| VR binding, left hand | `<XRController>{LeftHand}/{Primary2DAxisClick}` | Held together with the right hand. Empty: VR trigger off |
| VR binding, right hand | `<XRController>{RightHand}/{Primary2DAxisClick}` | Held together with the left hand. Empty: VR trigger off |
| VR hold time (s) | 1 | How long both VR bindings are held |
| VR haptic confirmation | On | On all controllers: a tick when the picture is taken, two pulses when the snapshot is saved, one long buzz when it failed |

### Video replay and Advanced

| Entry | Default | Meaning |
|---|---|---|
| Length (s) | 15 | Seconds of video kept. 0: no video |
| Frame rate (fps) | 10 | 1 to 60. A higher value uses more memory |
| Frame width (px) | 960 | The height follows the screen |
| JPG quality | 75 | 1 to 100 |
| Max objects | 200 | All objects under the screen grid and all objects visible in the object-ID image are listed. Then interactive objects in view are added, at most this number. Then the nearest other objects are added until the list holds this number |
| Object state per video frame | Off | Boxes on earlier video frames get object suggestions and Alt+click. Costs about 2300 raycasts per video frame |
| Log lines kept | 500 | Warnings and errors keep their stack trace |
| ReproShot lines in reports | off | "[ReproShot]" lines stay in log.txt but out of report.md, tickets and the perf report |

Video replay holds the first four entries, Advanced the others. Video replay shows a memory estimate: the video RAM in MB, and the same size on disk per snapshot.

### Storage

| Entry | Default | Meaning |
|---|---|---|
| Snapshot folder | `ReproShots` | Editor: in the folder that contains `Assets`. Build: inside `Application.persistentDataPath` |
| Auto-delete after (days) | 0 | Older snapshots are deleted at start. 0: keep all |
| Max snapshots kept | 0 | The oldest snapshots go first. 0: no limit |

### Privacy and Player builds

| Entry | Default | Meaning |
|---|---|---|
| Redact sensitive data | On | Each match of a pattern becomes `[redacted]` in logs, notes and custom fields. Text only, screenshots and video are not redacted. See the list of limits after this table |
| Patterns (regular expressions) | The default patterns | E-mail, IP addresses, URL credentials, passwords, bearer tokens, API key shapes, Discord and Slack webhooks. The home folder becomes `~` in any case. A button resets the list |
| In-game report form | Off | Note, category and optional e-mail after a capture. Not shown while an XR headset is active |
| Categories | `Bug`, `Visual`, `Performance`, `Suggestion` | Stored in the snapshot as written. Empty: no category row |
| Ask for an e-mail address | Off | The tester may leave it empty |
| Form texts | English defaults | See `ReproShotFormTexts` |
| Form look | Dark, blue accent | Colours, font, size, corner radius and whether the form shows the screenshot. See `ReproShotFormStyle` |
| Upload URL | Empty | HTTPS, or http on localhost. Each snapshot goes there as a zip by multipart POST with the parts `id`, `note`, `category`, `email`, `info` and the files `preview` (JPG) and `snapshot`. Empty parts are left out. Empty URL: snapshots stay on the device |
| Receiver | Buttons | `Copy receiver...` copies the ready-made receiver for Discord and Trello to a folder. `Send a test report` posts a sample report to the upload URL |
| Require player consent | On | Uploads start after `ReproShot.SetUploadConsent(true)` or after the player ticks `Allow upload` in the form |
| Max upload size (MB) | 25 | A larger zip is packed again without the video frames and `clip.mp4` |

What the redaction covers:

- The redaction runs at capture, before anything is written, on log lines, the note given at capture, custom fields (keys and values) and the object dump (component json, object paths, layers, tags, scene and camera names).
- Screenshots, video frames and `clip.mp4` are not redacted. Every destination, the AI request and the MCP server get them as captured.
- A title, a description or a box note typed in the ReproShot window is written to `marks.json` and `report.md` as typed. The redaction cleans it before a destination sends it, before it goes into an AI request and when the MCP server returns it. Local files keep your text.
- A pattern that is not a valid regular expression, or that needs more than 2 seconds for one text, replaces the whole text with `[redaction failed]` and logs an error.
- With redaction on and no pattern set, only the home folder is hidden.
- The e-mail typed in the in-game form is delivered as typed to the webhook zip, Jira, GitHub and Trello, and to the upload URL. Discord and Slack redact it. Linear does not send it. The MCP server and the AI request never get it.

### Destinations

Each service has a short text on how to connect it, buttons that open the pages where you get its token or key, its fields, and two checks:

- `Test connection` sends one small request and names the cause when it fails.
- `Send sample report` sends a made-up report with a picture, two boxes and a short video, so you see how a real one looks there. It creates a real message or ticket titled `ReproShot sample report (you can delete this)`, uses no AI and is not listed as sent.

Destinations with Beta in their name are Slack, Jira, Linear and Trello. Their window button also says Beta.

| Entry | Default | Meaning |
|---|---|---|
| Ticket marker label | `reproshot` | Added to every GitHub, Jira, Linear and Trello ticket, also when the target does not have it yet. Empty: no marker |
| Ticket language | Empty | Language of AI-written tickets, for example `English`, `Deutsch`, `de`, `de-AT`. Empty: detected from the tracker, then the project text, else English |
| GitHub repo (owner/name) | Empty | The repo that receives issues |
| Attach full snapshot (zip) | On | The redacted snapshot folder goes as a zip to the release `reproshot-snapshots`, and the issue links it |
| Jira site | Empty | A bare host name, for example `studio.atlassian.net` |
| Jira project key | Empty | The short key in issue names, for example `GAME` |
| Jira issue type | `Bug` | Name of the issue type as in the Jira project |
| Linear team ID | Empty | `Choose Linear team...` lists the teams of your account once the API key is set |
| Slack channel ID | Empty | The channel that gets the reports. In Slack, click the name of the channel; the ID is at the bottom of the window |
| Trello list ID | Empty | `Choose Trello list...` lists the open lists of your boards once the API key and the token are set |

Discord and the generic webhook have no team entries.

### AI suggestions, for the team

| Entry | Default | Meaning |
|---|---|---|
| Default provider | Off | The provider everyone uses unless a person picks another. Values: Off, Anthropic API, OpenAI API, Claude Code, Codex CLI |
| Default model | Empty | Empty uses the built-in model of the provider. Shown only when a provider is set |

### Destinations, only for you: secrets

| Entry | Default | Meaning |
|---|---|---|
| Secrets in the keychain | On | On: tokens, keys and webhook URLs go to the keychain of your operating system. Off: they stay in EditorPrefs as plain text |

### Destinations, only for you: fields

A field shows no input when its environment variable is set. The table lists the labels of the fields (see section 4 for storage).

| Destination | Fields |
|---|---|
| Discord | Discord webhook URL |
| GitHub | GitHub token. Not shown when the GitHub CLI (`gh`) is logged in |
| Slack (Beta) | Slack bot token (text, images and video), or Slack webhook (text only). The bot token wins when both are set |
| Jira (Beta) | Jira account e-mail, Jira API token, and a Confirm button for the site |
| Linear (Beta) | Linear API key |
| Trello (Beta) | Trello API key, Trello token |
| Webhook | Webhook URL, Authorization (optional) |

| Entry | Default | Meaning |
|---|---|---|
| Preview before sending | On | Opens a preview of the ticket (text, labels, language, files, host) before each send |
| Webhooks as a file | - | `Export...` writes the Discord, Slack and own webhook of this project into a `.env` file outside of the project. `Import...` stores the webhooks of such a file on this computer. See [how-to.md](how-to.md#give-your-team-the-webhooks) |
| Public GitHub repos remembered | None | The repos you confirmed with `Send`. `Forget` clears them, so the next send to a public repo asks again |

The Jira API token is sent only to a site that you confirmed with the Confirm button.

### AI suggestions, only for you

| Entry | Default | Meaning |
|---|---|---|
| Provider | Team default | One of the team default, Off, Anthropic API, OpenAI API, Claude Code, Codex CLI |
| API key | Empty | Shown for Anthropic API and OpenAI API. The environment variable wins when set |
| Test | - | Lists the models of the provider (no tokens), or runs `<cli> --version` |
| Model | Team model, else the built-in model | `claude-haiku-5-5` (Anthropic API), `gpt-6-luna` (OpenAI API), `haiku` (Claude Code), `gpt-6-luna` (Codex CLI) |
| Effort | `low` | `low`, `medium` or `high` |
| Automatic fill | Off | Fills an empty title and description of a snapshot with boxes or notes when you open another snapshot or a session header |

### Feedback, only for you

| Entry | Default | Meaning |
|---|---|---|
| Sounds | Capture and end of a send | Off, Capture and end of a send, or All. The system plays them, not the game's audio, so they are never in the game's mix. The Game view's Mute Audio silences them |
| Volume | 50 | 0 to 100 |
| Reduced motion | Off | The windows show each result at once, without movement |

## 4. Where each value is stored

| Kind | Location | Commit it |
|---|---|---|
| Settings asset (the groups Capture, Video replay, Privacy, Performance report, Player builds, Storage and Advanced) | `Assets/ReproShot/Resources/ReproShotSettings.asset` | Yes |
| Team values | `ProjectSettings/ReproShot.json` | Yes |
| Personal values | `UserSettings/ReproShot.json` | No |
| Secrets | Environment variable, else the operating system keychain, else EditorPrefs | No |

A value is read in this order: built-in default, team value, personal value. The last one set wins.

### Keys in `ProjectSettings/ReproShot.json`

| Key | Entry |
|---|---|
| `github.repo` | GitHub repo |
| `github.zip` | Attach full snapshot (zip). Empty or missing is on, `0` is off |
| `jira.site`, `jira.project`, `jira.issueType` | Jira site, project key, issue type |
| `linear.team` | Linear team ID |
| `trello.list` | Trello list ID |
| `slack.channel` | Slack channel ID |
| `labels.marker`, `labels.markerOff` | Ticket marker label. `labels.markerOff` is `1` when the field was cleared |
| `ticket.language` | Ticket language |
| `ai.provider`, `ai.model.<provider>` | Default provider and model of the team. `<provider>` is `Anthropic`, `OpenAI`, `ClaudeCode` or `Codex` |
| `ignore.<check id>` | An ignored setup check. See [setup.md](setup.md) |

The setup check `team-secrets` fails when a value in this file looks like a token or a webhook URL.

### Keys in `UserSettings/ReproShot.json`

| Key | Entry |
|---|---|
| `ai.provider`, `ai.model.<provider>`, `ai.effort`, `ai.auto` | Provider, model per provider, effort, Automatic fill |
| `send.ask` | Preview before sending |
| `feedback.sounds`, `feedback.volume`, `feedback.reducedMotion` | Sounds (`Off`, `Important` or `All`), volume, Reduced motion |
| `perf.profilerFolder` | Folder for the profiler files of a running session |
| `jira.email`, `jira.siteConfirmed` | Jira account e-mail, and the Jira site you confirmed |
| `secrets.keychain` | Secrets in the keychain |
| `project.id` | Made-up name of this project, part of the names of its webhook addresses in the keychain |

### Secrets: environment variables and keychain names

An environment variable wins over the keychain. The keychain entry is named `ReproShot:<name>` on Windows. On macOS and Linux the service is `ReproShot` and the account is the name. The names in the table are the keychain names. `<project>` is `project.id` in `UserSettings/ReproShot.json`: each project has its own webhook addresses, the other secrets serve all projects of your user account.

| Secret | Environment variable | Keychain name |
|---|---|---|
| Discord webhook URL | `REPROSHOT_DISCORD_WEBHOOK` | `ReproShot.DiscordWebhook.<project>` |
| GitHub token | `REPROSHOT_GITHUB_TOKEN` | `ReproShot.GitHubToken` |
| Slack bot token | `REPROSHOT_SLACK_TOKEN` | `ReproShot.SlackToken` |
| Slack webhook URL | `REPROSHOT_SLACK_WEBHOOK` | `ReproShot.SlackWebhook.<project>` |
| Jira API token | `REPROSHOT_JIRA_TOKEN` | `ReproShot.JiraToken` |
| Linear API key | `REPROSHOT_LINEAR_KEY` | `ReproShot.LinearKey` |
| Trello API key | `REPROSHOT_TRELLO_KEY` | `ReproShot.TrelloKey` |
| Trello token | `REPROSHOT_TRELLO_TOKEN` | `ReproShot.TrelloToken` |

| Secret | Environment variable | Keychain name |
|---|---|---|
| Webhook URL | `REPROSHOT_WEBHOOK_URL` | `ReproShot.WebhookUrl.<project>` |
| Webhook Authorization header | `REPROSHOT_WEBHOOK_AUTH` | `ReproShot.WebhookAuth.<project>` |
| Anthropic API key | `ANTHROPIC_API_KEY` | `ReproShot.AnthropicKey` |
| OpenAI API key | `OPENAI_API_KEY` | `ReproShot.OpenAIKey` |

GitHub reads the token in this order: `REPROSHOT_GITHUB_TOKEN`, the login of the GitHub CLI (`gh auth token`), the stored token. ReproShot keeps the `gh` token in memory for at most one minute and never writes it.

The operating system keychain is the Windows Credential Manager, the macOS Keychain (`security`) or the Secret Service on Linux (`secret-tool`). When the keychain is off or not available, the secret goes to EditorPrefs as plain text, and any program of your user account can read it. A secret found in EditorPrefs moves into the keychain the next time ReproShot reads it.

## 5. Command line methods of `ReproShotCI`

Class: `DooDesch.Repro.Editor.ReproShotCI`. Call a method with `-batchmode -projectPath <path> -executeMethod <method>`. Every argument is a separate word on the command line.

### Methods

| Method | Purpose | Exit code |
|---|---|---|
| `ReproShotCI.Validate` | Runs the setup checks. Logs one line `[ReproShot] check <id>: ok\|FAIL\|ignored - <state>` per check | 1 when a Required check fails and is not ignored, else 0 |
| `ReproShotCI.Export` | Sends one snapshot to one destination | 0 sent and recorded in `status.json`. 1 sending failed, the send was declined, or it was not recorded. 2 an argument is wrong or no snapshot folder was found |
| `ReproShotCI.ExportSession` | Sends the snapshots of one play session or of a list of folders | 0 only when every selected snapshot was sent. 1 when one was not sent, none qualified, or it ran longer than 10 minutes. 2 an argument is wrong |

`Validate` and `Export` end the Editor with their exit code. `ExportSession` works on Editor updates after the method returns, so do not pass `-quit` to it. With `-quit`, Unity exits when the method returns, before anything is sent, and the method logs a warning.

Outside batch mode, the methods log the exit code and do not close the Editor.

### Arguments of `Export`

| Argument | Meaning |
|---|---|
| `-reproShotSink <id>` | Required. The destination id: `discord`, `github`, `slack`, `jira`, `linear`, `trello` or `webhook` |
| `-reproShotDir <folder>` | The snapshot folder. Without it the newest snapshot is sent |
| `-reproShotAllowPublic` | Allows sending to a public GitHub repo that was not confirmed before |
| `-reproShotJiraSite <site>` | Required for Jira. It must equal `jira.site` in the team file, because a build machine has no confirmed site |

A snapshot that was already sent to the destination is sent again. A warning is logged, and the send is recorded in `status.json`.

### Arguments of `ExportSession`

| Argument | Meaning |
|---|---|
| `-reproShotSink <id>` | Required. Same ids as `Export` |
| `-reproShotSession <session id>` | The snapshots of this play session. Give this or `-reproShotDirs` |
| `-reproShotDirs <a;b;c>` | Folders separated by `;`. A name that is not a full path counts from the snapshot root |
| `-reproShotLimit <n>` | Sends only the first n snapshots. n is at least 1 |
| `-reproShotFill` | Fills the empty title and description of each snapshot with the AI first. A snapshot whose fill failed is not sent |
| `-reproShotTicketAi` | Lets the AI pick labels and the ticket language per ticket. Without it, tickets are sent as written with the marker label only |
| `-reproShotAllowPublic` | Allows sending to a public GitHub repo that was not confirmed before |

`ExportSession` applies the filters of the export panel: only snapshots with boxes, not Done, not yet sent to the destination. `-reproShotFill` and `-reproShotTicketAi` need an AI provider. Without one, `ExportSession` exits with 1 before it sends anything.

## 6. MCP tools

The server is `Mcp~/reproshot-mcp.mjs`. It needs Node.js 18 or newer and no npm packages. It speaks MCP over stdio as newline-delimited JSON-RPC and opens no port. It supports the protocol versions 2025-06-18, 2025-03-26 and 2024-11-05.

The Editor copies the server to `Library/ReproShot/reproshot-mcp.mjs` on each domain reload and when the settings asset is saved. The server picks the project folder in this order: the argument `--project <dir>`, the environment variable `REPROSHOT_PROJECT`, the project that holds the server file when it runs from `Library/ReproShot`, else the current working directory. `node Mcp~/test.mjs` runs the self-check of the server.

### Tools

| Tool | Purpose |
|---|---|
| `list_snapshots` | Lists snapshots, newest first |
| `get_snapshot` | Reads one snapshot |
| `set_status` | Sets the status of a snapshot |
| `fetch_issue_snapshot` | Downloads the snapshot zip that a ReproShot GitHub issue links |

### `list_snapshots`

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `status` | `all`, `open`, `sent`, `done` | `all` | Status filter. The ReproShot window opens on Open, the tool defaults to all |
| `session` | string | none | A play session id, or `latest` |
| `search` | string | none | Words that must all be in the folder name, title, description, box notes, note given at capture, scenes or object paths. Custom fields are not searched |
| `limit` | integer, 1 to 500 | 20 | Most rows returned |

Each row has folder, time, scene, play session, title, note, status, box count and the last destination.

### `get_snapshot`

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `folder` | string, required | - | Folder name from `list_snapshots` |
| `include` | list of `report`, `crops`, `annotated`, `screenshot`, `scene`, `log` | `report`, `crops` | The parts to return |
| `objects` | string | none | With `scene`: words of an object path. Matching objects are returned |
| `max_objects` | integer, 0 to 500 | 50 | With `scene` and `objects`: most objects returned |

`report` is `report.md` without its "Log before capture" section; `log` returns `log.txt`. `crops` are the `box-N.png` close-ups in box order. `scene` is `snapshot.json` without the pick map and with the object list replaced by the count and the matching objects. In those objects a component without values is its type name, the component values are JSON, not a JSON string, and numbers are rounded to 6 significant digits. Objects are added whole, up to `max_objects` and 40000 characters, and `objectsNote` says how many match and how many are shown. The answer starts with the folder name, its project-relative path, status, send history and file names. The answer cuts the report at 60000 and the log at 20000 characters. A PNG over 3.5 MB, or images past 10 MB in one answer, are named and not sent. JSON in answers is compact.

### `set_status`

| Parameter | Type | Meaning |
|---|---|---|
| `folder` | string, required | Folder name from `list_snapshots` |
| `status` | `open`, `sent`, `done`, required | The new status. The send history stays |

This is the only tool that changes an existing snapshot.

### `fetch_issue_snapshot`

| Parameter | Type | Meaning |
|---|---|---|
| `issue` | string, required | `https://github.com/owner/repo/issues/N` or `owner/repo#N` |

The tool reads the issue, finds the link to the zip on the release `reproshot-snapshots` of the same repo, downloads it and unpacks it into the snapshot folder. Then `get_snapshot` reads it like a local capture. A folder that exists is never overwritten. The zip is at most 2 GB. This is the only tool that talks to GitHub.

The token comes from `REPROSHOT_GITHUB_TOKEN`, `GH_TOKEN`, `GITHUB_TOKEN` or `gh auth token`, in that order. A private repo needs read access. The variable `REPROSHOT_GITHUB_API` replaces the API address and accepts only `https` or a loopback address.

### Output rules

- Every text passes the redaction of the project. The home folder becomes `~`.
- Images are sent as captured.
- The `reporter e-mail` field is never returned.
- The server reads only direct child folders of the snapshot folder. It does not read or write files that are links.

## 7. Input in the ReproShot window

Open the window with `Window > ReproShot > Open ReproShot`. Ctrl means Cmd on macOS.

### Capture in play mode

These inputs work in the Game view, not in the ReproShot window.

| Input | Action |
|---|---|
| `F8` | Saves a snapshot. The binding is the setting Capture binding |
| Both thumbstick clicks, held 1 second | Saves a snapshot in VR. The bindings and the hold time are settings |

### Image and timeline

The keys of this section and of the next one do not act while a text field has focus.

| Input | Action |
|---|---|
| Drag on empty image | Draws a box on the frame shown |
| Drag inside a box | Moves the box |
| Drag a corner of the selected box | Resizes the box |
| Hover over the capture | Names the object under the cursor and outlines it |
| Click, or Alt+click | Adds the object under the cursor to the box there or to the selected box |
| Mouse wheel | Zooms toward the cursor, up to 800 percent |
| Middle mouse button, drag | Moves the zoomed image |
| Double-click on empty image, while zoomed | Resets the zoom to fit the image |
| Space, or the play button | Plays or pauses the video |
| Left arrow, Right arrow | Steps one video frame back or forward |
| Home, End | Jumps to the first video frame, or to the capture |

### Boxes and saving

| Input | Action |
|---|---|
| Delete, Backspace | Deletes the selected box. Not active while a text field has focus |
| Esc | During a drag: puts the box back. Else: deselects the box |
| Ctrl+Z | Undoes the last change to the boxes or texts |
| Ctrl+Y, Ctrl+Shift+Z | Redoes it |
| Ctrl+S | Saves now and writes `clip.mp4` when it is missing |
| Enter in the Add object field | Adds the first matching object to the box |

The window also saves 700 ms after each change, without a key press.

### Snapshot list

| Input | Action |
|---|---|
| Click | Opens the snapshot |
| Shift+click, Ctrl+click | Selects several rows |
| Delete, while the list has the focus | Deletes the selected snapshots, after a question |
| Ctrl+F | Puts the cursor into the search field |
| Drop a zip or a snapshot folder on the window | Imports it |
| Right-click on a row | Menu: Mark Open, Mark Done, Delete snapshot. For a single row also Open link and Show in folder |
| Click on a play session header | Opens the export panel for that session |

### Next snapshot from a box note

These keys act only while a box note has focus, unlike the keys above.

| Input | Action |
|---|---|
| Tab, Ctrl+Enter | Saves and opens the next snapshot in the list like a click on its row, with the focus on the image. On the last snapshot nothing happens. In an empty note with a dimmed suggestion, Tab accepts the suggestion instead. Shift+Tab moves the focus as usual |

### AI suggestions and export panel

| Input | Action |
|---|---|
| Tab in an empty field with a dimmed suggestion | Accepts the suggestion. This wins over the next-snapshot key |
| Esc in an empty field with a dimmed suggestion | Discards the suggestion |
| Ctrl+Z after an accepted suggestion | Undoes the accept |
| Esc in the export panel, outside a text field | Cancels the running fill or send |
| Ctrl+Z in the export panel, outside a text field | Undoes the last fill |

## 8. Profiler markers and cost

### Markers

| Marker | Measures |
|---|---|
| `ReproShot.GrabFrame` | Copy of the screen into the video buffer, once per video frame |
| `ReproShot.FrameReadback` | Reading the copy back from the GPU |
| `ReproShot.Capture` | One capture on the main thread: screenshot, custom field functions and the object state |

`ReproShot.Capture` ends before the in-game form. The redaction and the PNG and JPG encoding run on worker threads and are not in the marker.

### Measured cost

Machine: development build, Unity 6000.6.8f1, URP, Windows 11, Ryzen 5 5600H with RTX 3070 Laptop, 1280x720, about 519 fps uncapped. The values are per frame while the video records.

| Item | Average | Maximum |
|---|---|---|
| `ReproShot.GrabFrame` | under 0.01 ms | 0.04 ms |
| `ReproShot.FrameReadback` | 0.004 ms | 0.43 ms |
| Player loop with ReproShot / without ReproShot | 1.92 ms / 2.09 ms (within noise) | - |
| Garbage per frame | about 350 B over the baseline | 25 KB (absolute) |

One capture takes 85 ms (`ReproShot.Capture`). The longest frame around it is 87 ms. The probe is `Tools~/perf_probe.cs`.

### Performance session report

`PerfRecorder` runs from the start of Play mode (or of a development build) to its end, unless `PerfReport.SkipWhen`
returns a reason. At the end a worker writes `<ReproShot folder>/perf/<yyyyMMdd-HHmmss>_<scene>/`:

| File | Content |
|---|---|
| `report.md` | Verdict, frame time table, worst 15 events, per place, time lost per cause, chart, details of the worst 5 events, system, limits |
| `report.json` | Everything: stats, thresholds, all events with fields and logs, places, marks, per-second means and maxima of every column |
| `frames.csv.gz` | One row per frame (`frame,start_s,excluded,frame_ms,...`); the other columns are filled inside event windows |
| `chart.png` | Frame time per second (median and max), budget line, event marks, place bands |
| `profile/chunk_NNN.raw` | Unity profiler files of the stretches that lost the most time (Editor and development builds); open one in Window > Analysis > Profiler > Load |
| `profile/index.json` | The files, the profiler clock of each frame with its sample, and the events, for the reader |
| `profile/summary.json` | The top items of the main and the render thread and the top game items of each event, written with the profiler section |
| `issue.txt` | The issue link, after an upload |

| Event | Rule |
|---|---|
| Missed frame | Over `missedFactor` (1.5) times the budget, 1000 / target rate, or a frame the XR runtime counts as dropped |
| Low-rate stretch | More than `lowRateShare` (10%) missed frames in a rolling 1 s window, and more of them than a full second at the target rate may have |
| Hitch, freeze, hang | One frame of at least `hitchMs` (60), `freezeMs` (700), `hangMs` (5000) |

The target rate is read every second. `budget_source` in `report.json` names where it comes from, the first that applies:

| `budget_source` | Target rate |
|---|---|
| `headset` | The refresh rate of the running headset |
| `setting` | `screenTargetFps` in the settings, when it is not 0 |
| `game` | `Application.targetFrameRate`, when it is set below 60 and below the monitor's rate |
| `monitor` | The monitor's refresh rate, when it is below 60 Hz |
| `default` | 60 Hz. A faster monitor does not raise it: set `screenTargetFps` when your game aims for 120 or 144 fps |

Events closer than `mergeSeconds` (1) merge. These frames are left out of all numbers and events:

- Frames without focus (outside XR) or while paused.
- The start of Play mode in the Editor, until one second passed without a hitch (10 s at most). The section Limits of
  `report.md` says how long it took and names its longest frame. A build has no such stretch, so nothing is left out there.
- The three frames from a ReproShot capture on, and the three from the moment its snapshot is saved.
- The three frames after the profiler capture starts a new file.

The bound is main thread, render thread, GPU, mixed or "Editor, not the game". That last one is a lag of Play mode in the Editor in
which the game took less than about a third of the time: a build would not have it. Scripts, physics and
loading that fill two thirds of a frame make it "main thread", whatever the render thread reports, because its time
includes the wait for the main thread. The cause is the
marker with the largest rise over its session median, else a scene load in the second before, else the bound. Garbage
collection is one of the markers (`GC.Collect`): it is named only when its time explains the lag. A slow stretch
(`low-rate stretch` in `report.json`) longer than 10 s takes no scene load as its cause.

`report.json` names its play session in `session` (the `SnapshotData.session` of the snapshots taken in it). The
summary view (**Performance** on a play session in the window, or Window > ReproShot > Performance) finds a session's
report by that id, else by the time of its first snapshot; it compares with the newest earlier report of the same
first scene, else the newest earlier one. Its grade: Smooth under 5% missed frames and no freeze or hang, Rough over
20% missed frames or a hang, else Some lags. Without a single counted frame it is Not measured, with no numbers, timeline or causes.

`PerfReport.SkipWhen` (`Func<string>`): return a reason to skip the session, or null to record. It is read when
recording starts and at the end.

**Profiler capture** (`profilerCapture`, on): the recorder writes Unity's own profiler to disk while the session runs
(`Profiler.logFile`, `enableBinaryLog`; no Profiler window needed), in files of `profilerChunkSeconds` (10). It keeps
the `profilerKeepChunks` (6) files with the most time over budget and deletes the others at once. Starting a new file
takes about 10 ms, on a slow disk up to seconds. That frame and the two after it are left out, because with a headset
Unity reports a long frame one or two frames late. Release builds have no capture.
Only the profiler's CPU area is on while the capture runs, and the areas you had chosen come back at the end. With the
others on, Unity keeps their data in memory until Play ends, which can fill the memory in a long session.

**Profiler folder** (`perf.profilerFolder`, only for you, empty) names a folder on a fast disk for these files, in the Editor. They grow
there in `ReproShot-capture` while the session runs, and the kept ones move into the report at the end. Empty, or a folder
that this computer does not have: they grow in the report folder.

After Play the Editor reads the kept files and writes the section "Profiler: where the time went" into report.md: for each event the items
with the most self time on the main and the render thread (a script method shows as `Class.Method()`, a wait for
another thread or the GPU is marked "waiting"), the same for each file over every n-th frame, and the top 15 over all.
The worst file stays loaded in the Profiler window. A report from a development build is read with Window > ReproShot >
Read Performance Profile. The upload zip carries the files worst first up to `profilerUploadMb` (150 MB); `profile/left-out.txt`
lists the rest. The hierarchy stops at the first script method (no deep profiling), and GPU time per render pass is
not in the report yet.

Measured in Editor Play mode on the machine above, at 15 to 20 fps while other Unity jobs ran: recorder cost per frame
mean 0.031 ms, p99 0.094 ms (the `Recorder cost` line of the report; game field reads are counted apart). 1000 recorder
frames without an event window allocated 0 bytes (`GC.GetAllocatedBytesForCurrentThread`); an event window allocates
its copy of the ring when it opens.

## 9. Supported platforms and limits

### Platforms

| Item | Support |
|---|---|
| Unity | Unity 6000.0 or newer, as set in `package.json`. Tested in Unity 6.6 and 6.7 |
| Render pipelines | URP, HDRP and Built-in, tested in Unity 6. A custom pipeline is expected to work and is not tested |
| Packages | Input System 1.11.0 or newer, installed as a dependency |
| Input | Active Input Handling must be `Input System Package (New)` or `Both` |
| Editor | Windows, macOS and Linux. The Game view must be visible, or video and capture wait and log a warning |
| WebGL | Capture works. The video does not, because WebGL has no AsyncGPUReadback |
| VR | PC VR (OpenXR) is tested. Quest standalone (Android) is not tested. The cost in VR is not measured |
| In-game form | IMGUI, so it draws in any render pipeline. It is not shown while an XR headset is active. Mouse and keyboard are tested, a real gamepad is not |
| Release builds | Off, unless Also in release builds is on |

### Limits

| Limit | Value |
|---|---|
| Objects in `snapshot.json` | The objects under the pick map, then every other object visible in `ids.png` (no limit), then interactive objects up to Max objects, then other objects until the list holds Max objects. A warning gives the number of interactive objects that did not fit. After them come lights whose range reaches the view, colliders without a renderer, UI graphics and decal projectors, each kind up to Max objects, with a warning for the ones that did not fit |
| Pick map | 64 x 36 cells, the three nearest objects per cell |
| Video buffer | Length x frame rate frames. The estimate is shown on the Project Settings page |
| Zoom | 100 to 800 percent |
| Upload zip | `maxUploadMb`. Larger zips go without video frames and `clip.mp4`. Three attempts on 429, 5xx and network errors. A zip that failed stays. At the next start up to 5 such zips are sent. A leftover over the limit or rejected by the server (4xx other than 401, 403, 404, 408, 409, 423, 425, 429) is logged, skipped and kept, and the next ones are sent |
| Android build | The setup check `memory` fails when the video buffer estimate is above 40 MB |

### Limits per destination

| Destination | Content sent | File limit |
|---|---|---|
| Discord | Title, description, box notes, up to 8 images, `clip.mp4`, `report.md` | 20 MiB per file |
| GitHub | Issue with images and report text. With the zip setting on: the snapshot zip as a release asset | 25 MB per image. Zip up to 1900 MiB |
| Slack (Beta), bot token | Title, description, box notes (up to 3800 characters), up to 8 images, `clip.mp4`, `report.md` | 100 MiB per file |
| Slack (Beta), webhook | Text only, up to 3800 characters, and the local folder path | No files |
| Jira (Beta) | Issue with report text. Attachments: images, `clip.mp4`, `report.md` | 10 MB per file |
| Linear (Beta) | Issue with images | 25 MB per file |
| Trello (Beta) | Card. Attachments: images, `clip.mp4`, `report.md` | 10 MB per file |
| Webhook | The snapshot zip as multipart POST with `id`, `title`, `description`, `notes`, `snapshot` | 50 MB. Video frames are left out above it |

A `clip.mp4` above the limit is encoded again with a lower bit rate before the send, so the ticket keeps its video. The clip in the snapshot folder stays as it is. A file that is still too large is left out, and the result names it. When Discord refuses a message as a whole, ReproShot sends it again without its largest file.

A file over the limit is not sent. The preview marks it, and it is named after the send. A send tries up to 3 times on 429 and 5xx.

GitHub, Jira, Linear and Trello tickets get the marker label and, when the AI labels are on, labels of the target. A public GitHub repo asks once per repo before it sends. The release `reproshot-snapshots` holds at most 1000 assets.

## 10. Glossary

### Content

| Term | Meaning |
|---|---|
| snapshot | The saved folder of one capture |
| box | A marked rectangle on an image |
| note | The text of one box |
| title and description | The two text fields of a snapshot. They sit above the boxes in the ReproShot window |
| play session | All snapshots of one play mode run or one application start. They share one `SessionId` |

### Places and destinations

| Term | Meaning |
|---|---|
| destination | GitHub, Jira, Linear, Trello, Discord, Slack or the webhook |
| ticket | What a destination receives: an issue, a card or a message |
| ReproShot window | `Window > ReproShot > Open ReproShot` |
| setup window | `Window > ReproShot > Check Setup` |
| Project Settings page | `Edit > Project Settings > ReproShot` |
