# Troubleshooting

Find your problem, try the fix. Two places tell you most:

- `Window > ReproShot > Check Setup` checks the project and fixes the common causes.
- The Console. Every ReproShot message starts with `[ReproShot]`, so type that into its search field.

Capturing:
[F8 does nothing](#f8-does-nothing) ·
[VR buttons do nothing](#the-vr-buttons-do-nothing) ·
[Video is missing](#the-video-is-missing-or-too-short) ·
[Game stutters](#the-game-stutters-or-uses-too-much-memory) ·
[Nothing is saved in a build](#nothing-is-saved-in-a-build)

ReproShot window:
[Snapshot is not in the list](#a-snapshot-is-not-in-the-list) ·
[Box names the wrong object](#a-box-names-the-wrong-object-or-none)

Sending:
[No send button](#there-is-no-send-button) ·
[Connection test fails](#the-connection-test-reports-an-error) ·
[Files are missing in the ticket](#files-are-missing-in-the-ticket) ·
[Sent twice or not marked sent](#a-ticket-exists-but-the-snapshot-is-not-marked-sent)

Other:
[AI suggestions fail](#ai-suggestions-fail) ·
[MCP server is not found](#the-ai-agent-does-not-find-the-mcp-server) ·
[Uploads from builds do not arrive](#uploads-from-a-build-do-not-arrive) ·
[Text reads "redaction failed"](#text-reads-redaction-failed) ·
[Message about lags after a play session](#a-message-about-lags-appears-after-a-play-session)

Still stuck? [Ask for help](#ask-for-help).

## Capturing

### F8 does nothing

Look for `[ReproShot] ready: desktop '<Keyboard>/f8'` in the Console after you press Play.

**The line is there:**

- Click into the Game view, so it has the keyboard focus.
- On a Mac or a laptop, `F8` may be a media key. Press `Fn+F8`, or pick another key under `Project Settings > ReproShot > Capture > Capture binding`.
- Keep the Game view visible. When it is hidden behind another tab, the capture waits and the Console says `capture waits for a rendered frame`.
- A card in the Game view that says **Not saved** names the reason. It stays until you click it.
- `capture already running, press ignored` means the snapshot before is still being saved. Press again a moment later.

**The line is missing:**

- Open `Window > ReproShot > Check Setup` and select Fix on the row `Input System`, then restart the Editor. With only the old Input Manager, no key reaches ReproShot.
- Check that `Project Settings > ReproShot > Capture > Capture enabled` is on.

### The VR buttons do nothing

- Hold **both** thumbstick clicks for 1 second. The controllers tick when the picture is taken and pulse twice when the snapshot is saved. One long buzz means it was not saved; the Console says why.
- The project needs XR Plug-in Management, and the controllers must be tracked. The row `VR trigger` in the setup window shows both facts.
- If your game uses the thumbstick clicks itself, set other buttons under `Project Settings > ReproShot > Capture`.
- The desktop key `F8` still works while a headset runs.

PC VR (OpenXR) is tested. Quest standalone is not tested.

### The video is missing or too short

- The video holds the time before the key press. Right after Play there is not much to show yet.
- `no rendered frame ..., video recording paused` means the Game view was not visible.
- `Length (s)` under `Project Settings > ReproShot > Video replay` is 0. Set it to 15.
- On WebGL there is no video, only the screenshot. WebGL cannot read the frames back from the graphics card.
- `clip.mp4` is written when you save or send. Until then, the frames are in the folder `frames`.

### The game stutters or uses too much memory

- One capture takes about a tenth of a second. A short hitch when you press the key is normal.
- The video buffer uses memory all the time. The estimate is shown under `Video replay` in the settings. Lower `Frame width (px)`, `Length (s)` or `Frame rate (fps)`.
- Turn `Object state per video frame` off in the group `Advanced`. It is off by default and costs the most.
- To rule ReproShot out, clear `Capture enabled` and play again.

If the game itself stutters, the [performance report](how-to.md#find-the-lags-of-a-play-session) names the likely cause.

### Nothing is saved in a build

- Release builds do not capture by default. Make a development build, or turn on `Also in release builds`.
- In a build the snapshots are in `Application.persistentDataPath`, folder `ReproShots`. On Windows that is `%USERPROFILE%\AppData\LocalLow\<company>\<product>\ReproShots`.
- The in-game form is off by default, and it never shows while a headset is active.

## The ReproShot window

### A snapshot is not in the list

- Clear the search field and set the filter above the list to `All`.
- The window lists the folder `ReproShots` next to `Assets`. If you changed `Snapshot folder`, older snapshots stay in the old folder.
- A snapshot from a build or from another computer has to be added: drop its zip or its folder on the window, or select `Import`.
- `Auto-delete after (days)` or `Max snapshots kept` may have removed it. Both are off by default.

### A box names the wrong object, or none

- Draw the box tighter around the object.
- Click the object in the image. Its name is added to the box.
- Type a part of the name into the field `Add object: type a name` on the card.
- On an earlier video frame, boxes have no object names unless `Object state per video frame` was on while you played.

## Sending

### There is no send button

ReproShot shows one button per destination that is set up. Without any, the button reads `Set up a destination`. Select it to connect one. Discord needs only a webhook URL, see the [tutorial](tutorial.md#3-send-it-to-your-team).

### The connection test reports an error

Under `Project Settings > ReproShot > Destinations`, open the destination and select `Test connection`. The message below the button names the cause and what to do. These causes are easy to miss:

- **Discord or Slack webhook not found:** someone deleted the webhook or the channel. Create a new webhook and paste its URL.
- **GitHub refuses the token:** the token needs write access to Issues **and** Contents for this repository. A fine-grained token must also list the repository.
- **GitHub does not find the repository:** check the spelling `owner/name`. GitHub gives the same answer when the token cannot see a private repository.
- **No connection:** check the VPN, the proxy and the firewall. Some companies block Discord or Slack.

Is the test fine, but you want to see a full report? Select `Send sample report`. It sends a made-up one with a picture and a short video.

The token you typed seems to be ignored? An environment variable such as `REPROSHOT_GITHUB_TOKEN` and the login of the GitHub CLI win over the field. The line under the field says which one is in use.

Jira does not send at all? Confirm the site once with the button `Confirm <your site>` under Jira. ReproShot sends the token only to a site you confirmed.

### Files are missing in the ticket

- Each service has a size limit per file. ReproShot makes a video that is too large smaller. Another file above the limit is left out. The preview says so before you send. The limits are in [reference.md](reference.md#limits-per-destination).
- To keep the full quality of the video, lower `Frame width (px)` or `Length (s)` under `Video replay`.
- Slack gets files only with a bot token. An incoming webhook takes text only. See [how-to.md](how-to.md#send-a-snapshot-to-discord-slack-or-a-webhook).
- Discord takes 10 files per message: up to 8 images, the video and `report.md`.

### A ticket exists, but the snapshot is not marked sent

A file failed to upload, so ReproShot does not count the send as complete. In the list of several snapshots it reads `Files missing`, and the send report names the file. If you send again, you get a second ticket. To keep the first one, select `Mark Done` below the notes.

## Other problems

### AI suggestions fail

- Select `Test` in the group `AI suggestions` of the settings page. It checks your key without using tokens.
- `not found on PATH`: Claude Code or Codex CLI is not installed, or Unity was started before it was installed. Restart Unity **and** Unity Hub.
- `HTTP 401`: the key is wrong. `HTTP 429` or a message about credit: the limit or the balance of your provider account is used up.
- A box note stays empty and says `No clear problem seen here`: the AI saw no problem. Type two or three keywords and ask again.

### The AI agent does not find the MCP server

- Open the project in Unity once. The Editor writes the server to `Library/ReproShot/reproshot-mcp.mjs`. The file is gone after the `Library` folder was deleted.
- Node.js 18 or newer must be installed. Check with `node --version`.
- The path in `.mcp.json` is relative to the folder in which you start the agent. Start it in the folder that contains `Assets`.
- Restart the agent after a ReproShot update.

### Uploads from a build do not arrive

- The player has to agree first. Call `ReproShot.SetUploadConsent(true)` after your own question, or let the player tick `Allow upload` in the form.
- Select `Send a test report` in the group `Player builds` of the settings page. If it fails, the box below the button says why.
- You use the ready-made receiver? Its page has a table with [each message and its fix](receiver.md#when-something-does-not-arrive).
- `Upload URL` must start with `https://`. A Discord or Slack webhook does not belong there: everyone who has the build could read it.
- The log of the build names the answer of your server, for example `upload of <id> failed (attempt 1/3): HTTP 500`.
- A zip that did not arrive stays on the device and is sent again at the next start, unless the server rejected it.

### Text reads "redaction failed"

A pattern under `Project Settings > ReproShot > Privacy` is not a valid regular expression, or it took too long. ReproShot then hides the whole text instead of risking a leak. The Console names the pattern. Correct it, or reset the list with the button below it. Snapshots saved in the meantime keep `[redaction failed]`.

### A message about lags appears after a play session

ReproShot records frame times. After a play session of a minute or more that had lags or ran slow, the ReproShot window shows a note such as `3 lags in this session`. `×` hides it, `Show report` opens the summary.
To turn the notes off, set `After each session` at the bottom of `Window > ReproShot > Performance` to `Nothing`. The reports stay available there.

## Ask for help

The menu `Help` in the ReproShot window has the setup check, this documentation and every way to reach me.

![The open Help menu in the toolbar of the ReproShot window](images/help-menu.png)

1. **Mail:** [support@doodesch.de](mailto:support@doodesch.de). `Help > Email support@doodesch.de` opens a mail with your versions filled in. This is the best way, also for anything that should not be public.
2. **Discord:** [Join the server](https://mods.doodesch.de) for quick questions.
3. **GitHub:** `Help > Report a problem on GitHub (public)` opens a report with your versions filled in. Everyone can read it.
4. **Support page:** [support.doodesch.de/reproshot-support](https://support.doodesch.de/reproshot-support), a form without an account. Everyone can read what you write there.

These details save a round of questions:

1. The Unity version, the render pipeline and the platform.
2. The ReproShot version. It is the last line of the `Help` menu in the ReproShot window.
3. What you did, what you expected and what happened.
4. The Console lines that start with `[ReproShot]`.

Reports on GitHub are public. Do not paste tokens, webhook URLs or images of an unannounced game there.
