# What a report contains and where it goes

ReproShot works on your computer. There is no ReproShot account, no server of ours and no usage tracking. We never receive your snapshots.
Data leaves the computer only in the cases listed under [Where it goes](#where-it-goes).

## What a snapshot contains

| Data | Details | Redacted |
|---|---|---|
| Screenshot | The full game image. In VR the image of one eye | **No** |
| Video | The last 15 seconds, 10 frames per second, no sound | **No** |
| Log | The last 500 log lines, with stack traces for warnings and errors | Yes |
| System | Operating system, processor, graphics card, memory, screen size, frame rate | - |
| Game | Product name, game version, Unity version, platform, open scenes | Scene names |
| Camera | Name, position, rotation, field of view | Name |
| Visible objects | Path in the hierarchy, position, size, layer, tag and the values of their components, including your own scripts. The text of password fields is left out | Yes |
| Your own fields | What your code adds with `ReproShot.AddField` | Yes |
| Your text | Title, description and box notes | When it is sent |
| Play session | A random id that is new for each start | - |
| Tester's e-mail | Only when `Ask for an e-mail address` is on and the tester types one | See below |

The numbers are the defaults. You can change them under `Project Settings > ReproShot`.

Not collected: the player's name, IP address, location, device id, key presses, sound, or anything outside the game image. Your game can still print such data to its log or show it on screen, and then it is in the report.

The performance report of a play session adds frame times, memory numbers, the device model and, in the Editor and development builds, Unity profiler files.

## What redaction does

With `Redact sensitive data` on (the default), ReproShot replaces these with `[redacted]`:

- e-mail and IP addresses
- passwords, bearer tokens and common API keys
- Discord and Slack webhook URLs, and logins inside URLs

The path of your home folder becomes `~`. You can add your own patterns, for example for player names.

Redaction works on **text only**. Screenshots, video frames and `clip.mp4` stay as they are. Look at the images before you send them to a public place.
The local files `marks.json` and `report.md` keep the text you typed; it is cleaned when it is sent.

## Where it goes

| Trigger | Receiver | What is sent |
|---|---|---|
| You press `F8` | Your disk, folder `ReproShots` | The whole snapshot |
| You send to Discord | Your Discord channel | Text, up to 8 images, the video, `report.md` |
| You send to GitHub | Your repository | Text, report, images and, by default, a zip of the whole snapshot |
| You send to Jira or Trello | Your project or board | Text, images, the video, `report.md` |
| You send to Linear | Your team | Text, report and images |
| You send to Slack | Your Slack channel | With a bot token: text, images, video and report. With a webhook: text and the path of the folder on your computer |
| You send to a webhook | Your own address | A zip of the whole snapshot |
| You use AI suggestions, AI labels or Automatic fill | Anthropic or OpenAI, with your own account | Images and text of the snapshot |
| You upload a performance report | Your GitHub repository | The report with its chart and a zip |
| An AI agent reads a snapshot over MCP | The agent on your computer, and its provider | What the agent asks for |
| A player sends from a build | The `Upload URL` you set, for example the ready-made [receiver](receiver.md) | The note, the category, the e-mail address if given, one line about the build, a small screenshot and a zip of the whole snapshot |
| Your receiver passes a report on | Your Discord channel or Trello board | The same data. The receiver itself stores nothing |

Every service has its own privacy terms. What you send there is stored there, and you delete it there.

A **public** GitHub repository makes the issue, the images and the zip visible to everyone. ReproShot asks before the first send to one.

The tester's e-mail goes as typed to Jira, GitHub, Trello, the webhook and your upload address, so you can answer. Discord and Slack get it redacted when you send from the Editor. A report from a build that goes through the receiver shows it as typed, also in Discord. Linear, the AI and MCP never get it.

## Reports from testers and players

Reports from a build are off until you set an `Upload URL`. With `Require player consent` on (the default), nothing is uploaded before the player agrees.
Release builds do not capture at all until you turn on `Also in release builds`.
If you host the receiver at Cloudflare or another provider, the reports pass through that provider too.

You decide what is collected and where it goes, so you are the one who has to tell your testers. This text covers the defaults. Adapt it to your game and check it against the law that applies to you:

> When you send a report, we receive a screenshot, the last 15 seconds of gameplay as video without sound, the game's log, the state of the objects on screen, and your operating system, processor, graphics card and memory. If you enter an e-mail address, we use it only to ask about this report. Reports are sent only when you agree. The report reaches us through `<your hosting provider>` and is stored in `<Discord or Trello>`. To have a report deleted, write to `<your address>`.

## Limit or delete data

| Goal | How |
|---|---|
| No video | Set `Length (s)` in the group `Video replay` to 0 |
| Fewer log lines | Lower `Log lines kept` in the group `Advanced` |
| Hide more text | Add a pattern in the group `Privacy` |
| No zip on GitHub | Turn off `Attach full snapshot (zip)` |
| Delete old snapshots by themselves | Set `Auto-delete after (days)` or `Max snapshots kept`. Both are off by default |
| Delete one snapshot | Right-click it in the ReproShot window and select `Delete snapshot` |
| Keep snapshots out of git | Select Fix on the row `.gitignore` in the setup window |

Tokens, keys and webhook URLs are kept in the keychain of your operating system, or in an environment variable. They are never written into the project or a build. The only file with webhook URLs is the one you [export for your team](how-to.md#give-your-team-the-webhooks) yourself. How to delete them is in [uninstall.md](uninstall.md#1-remove-tokens-and-keys).

The exact list of files, keys and limits is in [reference.md](reference.md#1-snapshot-folder).
