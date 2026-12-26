# ReproShot

> 🛟 **Need help or found a bug?** Write to [support@doodesch.de](mailto:support@doodesch.de) or [ask on Discord](https://mods.doodesch.de).
> Most problems have a quick answer in [troubleshooting.md](docs/troubleshooting.md).

Press `F8` during a playtest. ReproShot saves a screenshot, the last 15 seconds as video, the log, system info and the state of the visible objects.
Then draw a box around the problem, write one sentence and send it to Discord, GitHub, Jira, Linear, Trello, Slack or your own webhook.

![The ReproShot window: a snapshot of the Quick Start scene with a box around the floating barrel and a note](docs/images/window.png)

A saved capture is called a **snapshot**. It is a plain folder on your disk that people and AI agents can read without ReproShot.
There is no account and no server of ours. Nothing leaves your computer until you set up a destination.

## Requirements

- Unity 6000.0 or newer, with the URP, HDRP or Built-in render pipeline.
- The Input System package. Unity installs it together with ReproShot.
- `Active Input Handling` set to `Input System Package (New)` or `Both`. The start window fixes this for you.

## Install

1. Open `Window > Package Manager` and select `My Assets`.
2. Select ReproShot, then Download, then Import.
3. The window `ReproShot: Getting started` opens by itself. If its first line names a problem, select `Fix`. If it asks for a restart, select `Restart now`.

The window then leads you to your first ticket in three steps. Closed it halfway? `Window > ReproShot > Getting Started` goes on where you were.
All project checks are under `Window > ReproShot > Check Setup` and explained in [setup.md](docs/setup.md).

## Your first snapshot without the start window

1. Press Play in any scene and keep the Game view visible.
2. Press `F8`. In VR, hold both thumbstick clicks for 1 second.
   A card with the picture appears in the Game view and says **Saved**.
3. Open `Window > ReproShot > Open ReproShot` and select the snapshot at the top of the list.
4. Drag a rectangle over the problem and type a note.

The [tutorial](docs/tutorial.md) follows the start window step by step and ends with a report in Discord. It takes about 10 minutes.
Later, the `Help` button in the ReproShot window has the documentation, all shortcuts and the way to support.

## Find what you need

| You want to | Read |
|---|---|
| Send your first report to Discord | [tutorial.md](docs/tutorial.md) |
| Fix a problem | [troubleshooting.md](docs/troubleshooting.md) |
| Set up GitHub, Jira, Linear, Trello or Slack | [how-to.md](docs/how-to.md#send-a-snapshot-to-github) |
| Know what to commit, and share the webhooks with your team | [how-to.md](docs/how-to.md#share-the-setup-through-git) |
| Get reports from testers who play your build | [how-to.md](docs/how-to.md#let-testers-report-from-a-development-build), with the ready-made [receiver](docs/receiver.md) for Discord and Trello |
| Find out why the game stuttered | [how-to.md](docs/how-to.md#find-the-lags-of-a-play-session) |
| Let the AI write titles and descriptions | [how-to.md](docs/how-to.md#use-ai-suggestions) |
| Let Claude Code or Cursor read the snapshots | [how-to.md](docs/how-to.md#connect-an-ai-agent-over-mcp) |
| Know what a report contains and where it goes | [data-and-privacy.md](docs/data-and-privacy.md) |
| Look up a setting, a file, a shortcut or the code API | [reference.md](docs/reference.md) |
| Remove ReproShot | [uninstall.md](docs/uninstall.md) |

Background for the curious: [explanation.md](docs/explanation.md) says why ReproShot works the way it does.

## Privacy in short

- Text is redacted: e-mail addresses, tokens, passwords, API keys and your home folder are replaced before a report is sent.
- Screenshots, video and `clip.mp4` are **not** redacted. They show what was on the screen.
- What each destination receives is listed in [data-and-privacy.md](docs/data-and-privacy.md).

## Costs and terms of other services

ReproShot itself has no subscription and no account. These parts use a service of another company, under its terms and
prices, and only after you set them up:

- AI suggestions, titles and labels: Anthropic or OpenAI bills you for each request on your own API key. Claude Code and
  Codex use your own login there.
- Reports from player builds: the optional receiver runs on your own Cloudflare account or server.
- Destinations: GitHub, Jira, Linear, Trello, Discord and Slack need your own account.

How keys are stored and what each service is used for is in [Third Party Notices.md](Third%20Party%20Notices.md).

## For AI agents

Read a snapshot in this order and stop once you know enough. You do not need the documentation for it.

1. With the MCP server ([how-to.md](docs/how-to.md#connect-an-ai-agent-over-mcp)): `list_snapshots` with `status: "open"`, then `get_snapshot` with the folder. Its default answer is the report and the box close-ups.
2. Without it: read `report.md` and the `box-N.png` files of the snapshot folder.
3. Only when that is not enough: the log (`include: ["log"]` or `log.txt`), one object (`include: ["scene"], objects: "<words of its path>"`) or the full screen (`annotated`, `screenshot`). Do not read `snapshot.json` whole: it holds every visible object and can be over 1 MB.

---

These pages describe ReproShot 1.2.0. The same files are in the package, in the folder `Documentation~`.
