# Changelog

All notable changes to this package are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the package uses [Semantic Versioning](https://semver.org/).

## [1.2.1] - 2026-12-28

### Fixed

- **Long play sessions no longer fill the memory.** The performance report recorded areas of Unity's profiler that it never
  reads. It now records the CPU area only.

## [1.2.0] - 2026-12-26

### Added

- **Start window.** Opens once after the import and leads to the first ticket in three steps: play the sample, mark what is
  wrong, send it. Paste a Discord webhook and ReproShot checks it without posting anything.
- **Help menu** in the ReproShot window: getting started, documentation, keyboard shortcuts, setup check, support and what
  is new. A few hints appear on the first snapshot and go away for good.
- **Performance report.** After each play session, ReproShot tells you how smoothly the game ran, where the longest freeze
  was, what most likely caused the lags and which of your scripts cost the most time. It compares the session with the one
  before and shows a timeline with your snapshots in it. Open it with `Window > ReproShot > Performance`, or upload it as a
  GitHub issue.
- **Reports from your finished game** go straight to Discord or Trello. `Copy receiver...` gives you a small ready-made
  receiver for a free Cloudflare account or your own server, so your webhook and tokens stay out of the game.
- **New in-game form** with the screenshot in it, in the colours and font of your game. It works with the mouse, the
  keyboard alone or a gamepad, and says whether the report was sent.
- **You see and hear what happens.** A capture closes a viewfinder over the Game view and shows a card with the picture. A
  failed one stays until you click it and names the reason. In VR the controllers confirm. Sounds and movement can be
  turned down or off under `Feedback`.
- **Destinations explain themselves.** The settings have one group per topic, buttons that open the page where a token or
  key comes from, lists to pick your Trello list and Linear team, and `Send sample report` to see how a real report looks.
- **Slack with pictures.** With a bot token, Slack gets the images and the video.
- **Sends run in the background** and can be cancelled. While several snapshots go out, you can even enter Play mode. A report
  below the list shows each ticket with its number, labels and link, or why it failed. `Retry failed` and `Send the rest`
  go on from there.
- **The AI writes missing titles** together with the labels, in the language of the ticket.
- **Play the video** in the ReproShot window with the play button or Space.
- `Mark Done` stands beside the save line. Ctrl+F searches the list, Ctrl+Y redoes, Del deletes the selected snapshots after
  a question. Drop a snapshot zip or folder on the window to import it.
- `Performance report > Profiler folder` records the profiler files on a fast disk while you play, when your project is on a slow one.
- `Gamepad binding (hold)` saves a snapshot when a gamepad button is held.
- For your code: `PerfReport.SkipWhen` leaves test runs out of the performance reports.
- **Hand your webhooks to the team as a file.** `Export...` and `Import...` in the group `Destinations`. The file never holds
  personal tokens and cannot be saved into the project or a git repository.
- `ProjectSettings/ReproShot.json` says at the top that it belongs in git, and the documentation lists what to commit.

### Changed

- All menu items are under `Window > ReproShot`.
- The Quick Start room looks like a real place and works in URP, HDRP and Built-in.
- A capture stops the game for a much shorter time.
- In VR, the screenshot and the video show the whole image of one eye instead of the cropped mirror window.
- The ReproShot window fits small sizes. The notes go under the picture in a narrow window, and an empty list says why.
- Sent and Done are one status: sending a snapshot marks it Done.
- Webhook addresses are stored per project, so your next game does not post into the channel of this one. Tokens and API
  keys are still shared between your projects.
- Error messages name the cause and what to do about it. The settings check what you type, and a pasted address of a
  repository, a Jira site or a Slack channel becomes the value the field needs.
- A video that is too large for a destination is made smaller instead of left out. Snapshot zips hold the video as one file
  and are much smaller.
- An untitled ticket gets the first sentence of your text as its title, or the scene and the place.
- Reports for AI agents are about half as long: repeated log lines are folded and stack traces are cut to your own code.
- ReproShot's own log lines stay out of the reports.
- New documentation pages for troubleshooting, for data and privacy, and for removing ReproShot.

### Fixed

- Starting Play mode with the ReproShot window open left the window blank.
- Writing a video no longer blocks the Editor, and a send on a dead connection ends after a minute instead of never.
- A Discord message that Discord refused late counted as sent. A sent one is now linked, and @everyone in a note pings
  nobody.
- Ctrl+Z works in all text fields. Undoing a deleted box keeps the text you wrote since.
- While you write or draw in a snapshot, a new one no longer takes its place.
- In VR, object outlines and boxes sit exactly on what the image shows.
- With Fast Enter Play Mode, a game that never unsubscribes from `ReproShot.Saved` was called once more in each session.
- The performance report names a lag that the Unity Editor caused as the Editor's own work instead of your main thread, and
  leaves out a second lag right after the start of Play mode.
- No compiler warnings on Unity 6.6 and 6.7.
- When a service asks for a pause, ReproShot waits as long as it asks and never tries earlier. Slack and Linear name a
  missing permission and what to do about it.

## [1.1.0] - 2026-12-13

### Added

- **Send a whole play session.** Click the header of a session, or select several snapshots, filter and review them, and
  send all with one confirmation. The panel shows the state of each one and a link to each ticket.
- **AI suggestions instead of drafts.** The AI never overwrites a field: an empty field shows its suggestion dimmed (Tab
  accepts, Esc discards), a field with keywords shows it below. `Fill with AI` does it for a whole session, `Automatic`
  for the snapshot you just left.
- **Ticket preview.** A send button first shows the ticket as it goes out: text, language, labels, files with sizes.
- **Labels and language.** GitHub, Jira, Linear and Trello tickets get labels the target already has, and the AI writes
  them in the language of your team. The tester's own words stay in the ticket.
- **The whole snapshot in a GitHub issue.** The issue links a redacted zip of the snapshot folder and ends with the last
  log lines.
- **Connect an AI agent.** A local MCP server lets Claude Code, Cursor and others list snapshots, read reports and
  close-ups, set the status, and fetch the snapshot of a GitHub issue. It never shows a tester's e-mail address.
- **Pixel-exact objects.** Point at the image to see the name and outline of the object there, click to add it to a box.
  UI of uGUI and UI Toolkit is recognised too, and the report lists what else lies inside or behind a box.
- **Close-ups.** Each box is also saved and sent as its own image.
- **A list that scales.** Snapshots are grouped by day and play session, with search, a status, multi-select and a filter.
  2000 snapshots open and scroll without a stall.
- **Zoom.** Mouse wheel zooms toward the cursor, middle drag moves the image, a double-click fits it.
- **In-game form.** An `Allow upload` checkbox for the player's consent, which is remembered on the device. A notice says
  whether the report was sent. While the form is open, the game gets no input.
- New in the API: `ReproShot.Saved`, `FormOpened`, `FormClosed` and `UploadConsentChanged`.
- `ReproShotCI.ExportSession` sends a whole session in batch mode.

### Changed

- A send from the window opens no dialog and no browser tab. The link shows under the save buttons.
- Sending to a public GitHub repository asks once per repository instead of on every send.
- GitHub gets up to 4 tickets at once, and a send waits when GitHub asks it to slow down.
- The consent to upload counts for one host. If the upload URL moves to another one, the player is asked again.
- The e-mail address a tester types reaches the webhook, GitHub, Jira and Trello as typed, and never the AI.
- The boxes in the window and in the report are grouped by video frame.
- New documentation: a tutorial, how-to guides, a reference and an explanation of how ReproShot works.

### Fixed

- In VR, boxes select the objects you see in the image. Hand menus and wrist panels can be boxed.
- Objects are recorded where they are at the capture, also when they moved after the last physics step. Invisible
  colliders and light cones no longer hide what is behind them.
- A snapshot counts as sent only when all its files arrived.
- Sending many snapshots with video no longer crashes the Editor.
- Redaction finds more kinds of tokens, IPv6 addresses and passwords, also in component values, object names and error
  messages. A pattern that fails hides the whole text instead of letting it through. Long logs no longer trigger that.
- Text in password fields is no longer stored.
- The Jira token goes only to a site you confirmed.
- Reports waiting on a player's device are sent only while the player agrees, and one that is refused no longer blocks the
  others.
- A write that a virus scanner blocks for a moment is tried again.

## [1.0.0]

### Added

- Press `F8`, or hold both thumbsticks in VR, to save a snapshot: screenshot, the last 15 seconds of video, the log with
  stack traces, system info, your own fields and the visible objects with their component values.
- A window to mark problems with boxes on the screenshot or on any video frame, with the names of the objects under a box,
  notes, undo and autosave.
- Destinations: Discord, GitHub and your own webhook. Slack, Jira, Linear and Trello as Beta.
- AI drafts for notes, title and description, with your own Anthropic or OpenAI key, or an installed Claude Code or Codex
  CLI.
- An in-game form for testers, with your own texts, and uploads from player builds to your own server with the player's
  consent. Received zips open in the Editor.
- Redaction of e-mail addresses, IP addresses, tokens, webhook URLs and the home folder, with patterns you can edit.
- Automatic snapshots on exceptions, and deletion of old snapshots by age or number.
- Settings for the team in the project, your own on your machine, and secrets in the keychain of your operating system.
- A project check that finds and fixes common setup problems, and batch mode commands for a build server.
- API: `ReproShot.Capture`, `AddField`, `RemoveField` and `SetFormTexts`.
- Works in URP, HDRP and Built-in with Unity 6. A Quick Start sample is included.
