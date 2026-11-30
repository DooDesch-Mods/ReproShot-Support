# Changelog

All notable changes to this package are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the package uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- `ReproShot.Saved` event, raised on the main thread with the folder of each finished snapshot.
- In the Editor, the Game view and the ReproShot window show a notification when a capture starts, is saved or fails.
- The ReproShot window lists and opens a new snapshot as soon as it is saved, also without focus.
- Scroll wheel zooms the image toward the cursor, middle-drag moves it, double-click on an empty spot fits it again.
- The mouse cursor shows what a drag does: draw, move, or resize at a corner.
- The snapshot list and the side panel resize with splitters; the widths are kept per user.

### Changed

- The toolbar above the snapshot list is one row with Unity editor icons; Settings and the setup check sit behind the
  gear. The Refresh button is gone, since the list updates on focus and after each capture.
- AI drafts describe visual faults in a box (blotchy surfaces, blown-out lights, z-fighting and the like) instead of returning
  "no clear problem" when the object data looks normal.
- Short text in a box note, the title or the description counts as keywords: the AI draft expands it into the full field in the
  language of the keywords. Ctrl+Z restores the keywords. The AI button on a box and auto-draft fill the title and description
  only when they are empty; the footer button also expands keywords there.

### Fixed

- The object list of a snapshot no longer holds renderers on layers the camera does not draw, such as a second camera's
  loading sphere.
- Ctrl+Z waits while an AI draft runs, so the draft's notes are no longer lost.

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
