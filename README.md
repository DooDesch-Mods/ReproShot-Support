# ReproShot

> 🛟 **Need help or found a bug?** Get support at [support.doodesch.de/reproshot-support](https://support.doodesch.de/reproshot-support).

One press during a playtest saves everything needed to understand and reproduce a problem: a screenshot, the last
seconds as video, logs, system info, custom fields and the state of every visible object. Afterwards you draw boxes on
the screenshot in an Editor window and write a note per box. Each snapshot is a plain folder that people and AI agents
read directly.

Unity 6, URP. Needs the Input System package.

## Use

1. Install the package. It starts by itself in play mode and in development builds.
2. Press `F8`, or in VR hold both thumbstick clicks for 1 second. Controllers pulse when the snapshot is saved.
   In the Editor the Game view must be visible: without a rendered frame, video and capture wait and log a warning.
3. Open `Window > ReproShot` and pick the snapshot. Drag on the image to mark an area, on the capture or on any video
   frame of the timeline. Each box suggests the objects under it; Alt+click adds the object under the cursor. Notes
   save by themselves.
4. Optional: "Draft empty fields with AI" writes a first note per box, a title and a description from the images and
   the object state. Set the provider under `Project Settings > ReproShot`: your own Anthropic or OpenAI API key, or
   an installed Claude Code or Codex CLI. With the default models a request costs about 0.1 cent.

Each snapshot lands in `ReproShots/<time>_<scene>/` next to `Assets`:

| File | Content |
|---|---|
| `report.md` | Summary: context, marked areas with the state of the objects under them, last errors |
| `snapshot.json` | Everything captured, including all visible objects and their component values |
| `screenshot.png`, `annotated.png` | Full screenshot, and the same with its boxes drawn in |
| `annotated-NNNN.png` | Video frames that have boxes, with the boxes drawn in |
| `frames/*.jpg`, `clip.mp4` | The last seconds; the clip is written on Save or export |
| `log.txt`, `marks.json` | Log lines with stack traces, and the boxes and notes |

## Code

```csharp
using DooDesch.Repro;

ReproShot.AddField("Seed", () => world.Seed.ToString());
ReproShot.Capture("door did not open");

// Multilingual game: set the in-game form texts on each language change.
ReproShot.SetFormTexts(new ReproShotFormTexts { title = "Problem melden", send = "Senden" });
```

## Setup

`Window > ReproShot Setup` opens on the first load and checks the project: settings asset, Input System handler,
render pipeline, triggers, release builds, `.gitignore`, upload URL, memory, destinations, privacy. Each finding has a
Fix, Ignore and Docs button. On a build server:

```
Unity -batchmode -projectPath . -executeMethod DooDesch.Repro.Editor.ReproShotCI.Validate
Unity -batchmode -projectPath . -executeMethod DooDesch.Repro.Editor.ReproShotCI.Export -reproShotSink github
```

## Settings

`Project Settings > ReproShot`:

- Capture: on/off, release builds, auto-capture on exceptions. Triggers: bindings, VR hold time, haptics.
- Replay buffer: length, fps, width, JPG quality. Object state: max objects, object state per video frame.
- Log and storage: log lines, snapshot folder, retention (days, count).
- Privacy: redaction of logs, notes and custom fields before anything is written, with editable patterns.
- Player builds: in-game form with editable texts, categories, optional e-mail, upload to your own HTTPS endpoint
  after `ReproShot.SetUploadConsent(true)`. Testers' zips go in through Import in the window.
- Destinations: Discord, GitHub, Slack, Jira, Linear, Trello and a generic webhook, each with a Test button. Secrets
  come from environment variables or EditorPrefs, never from the project; team values such as the GitHub repo live in
  `ProjectSettings/ReproShot.json`. A button per configured destination appears in the window.
- AI drafts: provider, key, model and effort, and whether each new box is drafted right away.
