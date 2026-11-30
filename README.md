# ReproShot

> 🛟 **Need help or found a bug?** Get support at [support.doodesch.de/reproshot-support](https://support.doodesch.de/reproshot-support).

One press during a playtest saves everything needed to understand and reproduce a problem: a screenshot, the last
seconds as video, logs, system info, custom fields and the state of every visible object. Afterwards you draw boxes on
the screenshot in an Editor window and write a note per box. Each snapshot is a plain folder that people and AI agents
read directly.

Unity 6 with URP, HDRP or the Built-in pipeline. Needs the Input System package.

## Use

1. Install the package. It starts by itself in play mode and in development builds.
2. Press `F8`, or in VR hold both thumbstick clicks for 1 second. Controllers pulse when the snapshot is saved; in the Editor, the Game view shows a notification.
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

`Window > ReproShot Setup` opens on the first load and checks the project: settings file, Input System, render
pipeline, triggers, release builds, `.gitignore`, upload URL, video memory, destinations, redaction. A row that needs
attention says what its Fix button does and can be ignored for the team; every row links its docs. On a build server:

```
Unity -batchmode -projectPath . -executeMethod DooDesch.Repro.Editor.ReproShotCI.Validate
Unity -batchmode -projectPath . -executeMethod DooDesch.Repro.Editor.ReproShotCI.Export -reproShotSink github
```

The GitHub export reads the repo first. A public repo asks before the issue and its images go public; in batch mode
add `-reproShotAllowPublic` to send to a public repo.

## Settings

`Project Settings > ReproShot`:

- Capture: on/off, release builds, auto-capture on exceptions. Triggers: bindings, VR hold time, haptics.
- Replay buffer: length, fps, width, JPG quality. Object state: max objects, object state per video frame.
- Log and storage: log lines, snapshot folder, retention (days, count).
- Privacy: redaction of logs, notes and custom fields before anything is written, with editable patterns.
- Player builds: in-game form with editable texts, categories, optional e-mail, upload to your own HTTPS endpoint
  after `ReproShot.SetUploadConsent(true)`. Testers' zips go in through Import in the window.
- Destinations: Discord, GitHub and a generic webhook, plus Slack, Jira, Linear and Trello as Beta, each with a Test button. A button per
  configured destination appears in the window.
- AI drafts: provider, key, model and effort, and whether each new box is drafted right away.
- Settings in three places. Team values (GitHub repo, Jira project, default AI provider and model) live in
  `ProjectSettings/ReproShot.json`, which you commit. Your own choices (AI provider and model, effort, ask before
  sending) live in `UserSettings/ReproShot.json` and override the team default. Tokens, keys and webhook URLs come from
  an environment variable or the OS keychain (Windows Credential Manager, macOS Keychain, Secret Service on Linux), never
  from the project. A logged-in GitHub CLI (`gh`) replaces the GitHub token.

## Technical details

- Render pipelines: URP, HDRP and Built-in, tested in Unity 6. A custom pipeline is expected to work but is not tested.
- While the video records, the main thread spends about 0.15 ms more per frame and less than 1 KB of garbage is
  allocated per frame. Each video frame costs about 0.25 ms on the main thread; JPG encoding runs on a worker thread.
  Measured in URP development builds on an RTX 3070 Laptop and a Ryzen 5 5600H, at 1920x1080 and with OpenXR at
  1512x1680 per eye.
- A capture takes one frame of about 100 ms for the screenshot, object state and files.
- Profiler markers: `ReproShot.GrabFrame`, `ReproShot.FrameReadback`, `ReproShot.Capture`.
- WebGL: capture works, the video does not.
