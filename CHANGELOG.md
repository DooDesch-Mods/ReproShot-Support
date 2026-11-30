# Changelog

All notable changes to this package are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the package uses [Semantic Versioning](https://semver.org/).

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
- Project settings page with team settings in `ProjectSettings/ReproShot.json` and secrets in environment variables or EditorPrefs.
- Quick Start sample.
- Tested with URP, HDRP and Built-in in Unity 6; profiler markers for frame grab, readback and capture; video frames reuse their buffers instead of allocating about 2 MB each.
- EditMode tests for redaction, report building, pick map, zip pack and import, and team settings.
