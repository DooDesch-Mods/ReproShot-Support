# ReproShot how-to guides

One guide per task. They assume that ReproShot is installed and that you saved at least one snapshot. If not, start with the [tutorial](tutorial.md).

## Guides

| Send | |
|---|---|
| GitHub issues with images and the whole snapshot | [Send a snapshot to GitHub](#send-a-snapshot-to-github) |
| Tickets in your tracker | [Send a snapshot to Jira, Linear or Trello (Beta)](#send-a-snapshot-to-jira-linear-or-trello-beta) |
| Messages in a channel, or a zip to your own server | [Send a snapshot to Discord, Slack or a webhook](#send-a-snapshot-to-discord-slack-or-a-webhook) |
| Everything from one round of testing | [Send a whole play session](#send-a-whole-play-session) |

| Write less by hand | |
|---|---|
| The AI suggests notes, titles and descriptions | [Use AI suggestions](#use-ai-suggestions) |
| The AI fills them while you go on | [Fill the title and description with Automatic fill](#fill-the-title-and-description-with-automatic-fill) |

| Extend and automate | |
|---|---|
| Level, seed or quest step in every report | [Add your own game fields](#add-your-own-game-fields) |
| Reports from people who play your build | [Let testers report from a development build](#let-testers-report-from-a-development-build) |
| Why the game stuttered, and where | [Find the lags of a play session](#find-the-lags-of-a-play-session) |
| Checks and sends without an open Editor | [Validate and export on a build server](#validate-and-export-on-a-build-server) |
| Claude Code or Cursor reads the snapshots | [Connect an AI agent over MCP](#connect-an-ai-agent-over-mcp) |

| Work as a team | |
|---|---|
| What to commit and what stays on your computer | [Share the setup through git](#share-the-setup-through-git) |
| Everyone sends into the same channel | [Give your team the webhooks](#give-your-team-the-webhooks) |

Every setting, file and command is listed in [reference.md](reference.md). Every row of `Check Setup` is explained in [setup.md](setup.md).

## The settings page

You find it under `Edit > Project Settings > ReproShot`. It has one group per topic. Click a group to open it. A closed group shows in one line what is set. The search field of the settings window opens all groups, so it finds every field.

Two headings tell you who gets a value:

- `For the team (committed)`: everyone gets it with the project. Commit `ProjectSettings/ReproShot.json` and `Assets/ReproShot/Resources/ReproShotSettings.asset`.
- `Only for you (stays on this computer)`: tokens, keys, webhook URLs and your own choices. Tokens, keys and webhook URLs go to the keychain of your operating system, never into the project.

Each token, key and webhook URL can also come from an environment variable, which then wins over the field. The names are in [reference.md](reference.md#secrets-environment-variables-and-keychain-names).

What a report contains and what the redaction covers is in [data-and-privacy.md](data-and-privacy.md). The short version: texts are cleaned before a send, images and video go out as captured.

## Share the setup through git

Your git client lists new files after you set up ReproShot. This is what to do with them:

| File | Commit it | What it is |
|---|---|---|
| `Assets/ReproShot/Resources/ReproShotSettings.asset`, with the `.meta` files of the asset and its two folders | Yes | How everyone captures and reports: key, video, privacy, performance report |
| `ProjectSettings/ReproShot.json` | Yes | Where the team sends to: repository, Jira project, labels. It holds no secrets |
| `UserSettings/ReproShot.json` | No | Your own choices on this computer |
| `ReproShots/` | No | Your snapshots, often several MB each |

The two files to commit appear only after you create or change a team setting.

ReproShot does not write into your `.gitignore` by itself. When git would commit the last two rows, `Window > ReproShot > Check Setup` says so, and `Fix` adds the missing line.

## Give your team the webhooks

A webhook address stays out of the project, because everyone who has it can post into your channel. You send it to your team once, as a file:

1. Open `Edit > Project Settings > ReproShot`, then `Destinations`.
2. At `Webhooks as a file`, select `Export...` and choose a folder outside of the project. ReproShot refuses a folder in a Unity project or a git repository, so nobody commits the file by accident.
3. Send the file to your team in a private way, such as a password manager or a direct message.

Each colleague selects `Import...` in the same place, or `Import a webhook file from a colleague` in the start window. ReproShot shows which servers the file names, asks, and then stores the webhooks in the keychain of that computer, for this project. After that the file can be deleted.

The file holds the Discord webhook, the Slack webhook and your own webhook with its authorization. It never holds a GitHub, Jira, Linear, Trello or Slack token or an AI key. Those belong to one person, and with a shared one all tickets would carry the same name.

The lines have the names of the [environment variables](reference.md#secrets-environment-variables-and-keychain-names), so a build server that reads `.env` files can use the same file.

## Send a snapshot to GitHub

You get one GitHub issue with the report, the images and a link to a zip of the whole snapshot.

### Connect GitHub

1. Open `Edit > Project Settings > ReproShot`, then `Destinations`, then `GitHub`.
2. Enter your repository in `GitHub repo (owner/name)`.
3. Sign in, one of two ways:
   - You use the GitHub CLI: run `gh auth login` in a terminal. The row `GitHub token` then says that the token comes from there.
   - Otherwise select `Create GitHub token`. GitHub opens with the name and the permissions filled in. Under `Repository access`, select your repository, generate the token and paste it into `GitHub token`. It needs write access to Issues and Contents.
4. Select `Test connection`. The line below names the result, and on a failure the cause and what to do.

`Send sample report` creates an issue with a made-up report, so you see how a real one looks. Delete it afterwards.

### Send it

1. Open `Window > ReproShot > Open ReproShot` and select a snapshot in the list.
2. Select `GitHub` at the bottom right.
3. Read the preview. It shows the text, the labels and every file that goes out.
4. Select `Send`. It runs beside Unity, and `Cancel` stops it. If something goes wrong, the preview says what.

The line below the notes names the time and links the issue. In the list, the snapshot now reads `sent to GitHub`.

If the repository is public, a dialog lists what everyone will be able to see. ReproShot asks this once per repository. `Forget` in the settings makes it ask again. If the repository has no commits yet, ReproShot creates a first one with a `README.md`.

You do not want the preview every time? Turn off `Preview before sending` in the settings.

### The zip of the whole snapshot

The issue links a zip with everything the snapshot folder holds, so a colleague or an AI agent can open it in full. To send issues without it, turn off `Attach full snapshot (zip)`.

- The zip is a redacted copy of the folder. Images, video frames and the clip in it are as captured. AI suggestions are left out.
- It is uploaded to the release `reproshot-snapshots` of your repository. The images of the issue go to the branch `reproshot-media`.
- The first zip creates that release as a pre-release with a git tag. If a workflow of your repository runs on new tags or releases, it starts once.
- A release holds at most 1000 files. A repository with immutable releases can refuse uploads.
- Above 1900 MiB the video frames and `clip.mp4` are left out.
- If the upload fails, the issue is created anyway and lists what is missing.

## Send a snapshot to Jira, Linear or Trello (Beta)

You get one ticket per snapshot in your tracker. These three are marked `(Beta)`.

### Connect Jira

1. Open `Edit > Project Settings > ReproShot`, then `Destinations`, then `Jira`.
2. Enter the host name of your site in `Jira site`, for example `studio.atlassian.net`, and select `Confirm <your site>`. ReproShot sends your token only to a site you confirmed.
3. Enter the short key of the project in `Jira project key`, for example `GAME`.
4. Leave `Jira issue type` at `Bug`, or enter another type of that project.
5. Enter the e-mail of your Atlassian account in `Jira account e-mail`.
6. Select `Create Jira API token`, create one and paste it into `Jira API token`.
7. Select `Test connection`. It creates no issue.

Jira accepts labels only when the field Labels is on the create screen of the project. Without it, the issue is created without labels and the Console says so. Files are limited to 10 MB. A larger video is made smaller first.

### Connect Linear

1. Open the settings page, then `Destinations`, then `Linear`.
2. Select `Create Linear API key`, create a personal key and paste it into `Linear API key`. Full access works. A limited key needs the permissions `Read` and `Create and update issues`, and access to your team.
3. Select `Choose Linear team...` and pick your team.
4. Select `Test connection`. It answers with your name and the team.

No button for a new key on Linear's page? An admin has turned off keys for members, under `Settings > Administration > API`.

Linear gets the images, not the video. Files are limited to 25 MB.

### Connect Trello

1. Open the settings page, then `Destinations`, then `Trello`.
2. Select `Get Trello API key`. On Trello's page, create a Power-Up with any name, open its tab `Trello Auth`, generate an API key and copy it into `Trello API key`.
3. Select `Get Trello token`, allow the access and paste the token into `Trello token`.
4. Select `Choose Trello list...` and pick the board and the list.
5. Select `Test connection`. It answers with the name of the list.

Files are limited to 10 MB.

### Send it

1. Open `Window > ReproShot > Open ReproShot` and select a snapshot in the list.
2. Select `Jira (Beta)`, `Linear (Beta)` or `Trello (Beta)` at the bottom right.
3. Read the preview. Click a label that ends with `×` to leave it out, and click it again to take it back.
4. Select `Send`.

Every ticket gets the label `reproshot`. With an AI provider, the AI also picks fitting labels, only from those your tracker already has. It can rewrite the ticket into the language of your team; your own notes then stay in the ticket under `Original notes`. Change the label or set the language under `Ticket marker label` and `Ticket language`.

## Send a snapshot to Discord, Slack or a webhook

You get one message in a channel, or one zip at your own endpoint.

### Connect Discord

1. In Discord, open `Edit Channel > Integrations > Webhooks`, create a webhook and copy its URL.
2. Open `Edit > Project Settings > ReproShot`, then `Destinations`, then `Discord`, and paste it into `Discord webhook URL`.
3. Select `Test connection`. `Send sample report` posts a made-up report with images and a video.

![The settings page with the group Destinations open and the field for the Discord webhook URL](images/settings-discord.png)

### Connect Slack (Beta)

1. Open the settings page, then `Destinations`, then `Slack (Beta)`, and select `Create Slack app`. Slack opens with the name and the permissions filled in.
2. Pick your workspace, create the app and select `Install to Workspace`. In some workspaces an admin has to allow it.
3. Open `OAuth & Permissions`, copy the `Bot User OAuth Token` (it starts with `xoxb-`) and paste it into `Slack bot token`.
4. In Slack, type `/invite @ReproShot` in the channel.
5. Click the name of the channel, copy the channel ID at the bottom of the window and paste it into `Slack channel ID`.
6. Select `Test connection`, then `Send sample report`.

Is text enough? Open `Incoming Webhooks` in your Slack app, turn on `Activate Incoming Webhooks`, select `Add New Webhook to Workspace` and paste the URL into `Slack webhook (text only)`. Slack takes no files this way.

### Connect your own webhook

1. Open the settings page, then `Destinations`, then `Webhook`, and paste the address of your endpoint into `Webhook URL`.
2. Does it need a login? Enter the value of the header in `Authorization (optional)`, for example `Bearer abc123`.
3. Select `Test connection`. Your endpoint gets one POST with the field `test` set to `1`.

### Send it

1. Open `Window > ReproShot > Open ReproShot` and select a snapshot in the list.
2. Select `Discord`, `Slack (Beta)` or `Webhook` at the bottom right.
3. Check the preview and select `Send`.

What arrives:

| Destination | Text | Files |
|---|---|---|
| Discord | Title, description and notes, up to 1900 characters | Up to 8 images, `clip.mp4` and `report.md`, 20 MiB each. A larger video is made smaller first |
| Slack, bot token | The same, up to 3800 characters | The same, 100 MiB each |
| Slack, webhook | The same, plus the folder path on your computer | None |
| Webhook | The fields `id`, `title`, `description` and `notes` of a multipart POST. Empty ones are left out | `snapshot`, the zip of the whole snapshot. Above 50 MB it goes without the video |

The images are the marked screenshot, one close-up per box, then the marked video frames.

## Send a whole play session

Press `F8` as often as you like while you play, mark the snapshots later and send them all at once.

### Pick the snapshots

1. Open `Window > ReproShot > Open ReproShot` and click the header of a play session in the list. For a free choice, select several rows with Shift or Ctrl instead.
2. Pick the destination under `Send to`. If none is set up yet, `Set up a destination` opens the settings.
3. Check the filters. Snapshots without boxes, snapshots already sent there and snapshots marked Done are left out. Turn a filter off to include them. If nothing is left, the list says which filter hides them.
4. Clear the checkbox of every snapshot you do not want to send.

![The panel for several snapshots: filters, destination, the review list and the button Send 6 to Discord](images/send-several.png)

A row shows a warning when something is off, for example a file that is too big for the destination. Click a row to open that snapshot and change its text.

When you go through the snapshots, press Tab or Ctrl+Enter in a box note. It opens the next one, and you can draw the next box right away.

### Let the AI fill the gaps (optional)

`Fill with AI` writes a title and a description into the empty fields. What you typed stays. It needs an AI provider, see [Use AI suggestions](#use-ai-suggestions). `Discard` on a row takes one back. Ctrl+Z takes the whole fill back while no text field has the focus.

`AI titles, labels and language` works during the send, for GitHub, Jira, Linear and Trello. The AI picks labels, rewrites each ticket into the language of your team and writes a title where one is missing. That is one request per ticket. It is off by default. Without it, a missing title is the first sentence of your text, or the scene and the place.

### Send

1. Select `Send N to <destination>`. Some destinations ask once before the first send, for example for a public GitHub repository.
2. Go on working. The send runs in the background, also when you start Play mode.
3. Read the report under the list. It has one row per snapshot, with the number of its ticket or the reason why it was not sent. Double-click a row to open the ticket.

`Retry failed` sends the failed ones again. `Copy links` copies a Markdown list for your chat or your notes. The dropdown on top shows earlier sends. `Cancel` or Esc stops after the tickets that are on their way, and `Send the rest` goes on later.

- GitHub gets up to 4 tickets at once, the others one after another.
- If GitHub asks ReproShot to slow down, the send waits and goes on by itself. If your hourly limit is used up, the row says when it resets.
- A snapshot that lost its boxes or was sent in the meantime is skipped, and its row says so.
- A ticket that lost a file reads `Created without` and the name of the file. The snapshot does not count as sent, and `Retry failed` leaves it out, so you do not get a second ticket by accident.
- `no AI` on a row means that the AI gave no answer. The ticket went out as you wrote it.

## Use AI suggestions

The AI looks at your boxes and suggests a note for each, a title and a description. Nothing counts until you accept it.

### Choose a provider

1. Open `Edit > Project Settings > ReproShot`, then `AI suggestions`.
2. Pick a `Provider`:
   - `Claude Code (installed)` or `Codex CLI (installed)` use the login of that tool. No key needed.
   - `Anthropic API (your key)` or `OpenAI API (your key)` need a key. Paste it into `API key`.
3. Select `Test`. It checks the key and the model you chose, and uses no tokens.

The default models are the cheapest ones that read images. With an API key, a request costs about 0.1 cent, paid to your provider. `Default provider` sets one for the whole team.

A request sends close-ups of the boxes, the marked screenshot, marked video frames and the text of the report to the provider. The redaction does not change images.

### Get suggestions

1. Open `Window > ReproShot > Open ReproShot` and select a snapshot with at least one box.
2. Select `Get suggestions` at the top right. Before that, you can type two or three keywords into a field. The AI turns them into a full text in your language.
3. In an empty field, the suggestion appears dimmed. Tab accepts it, Esc or typing discards it.
4. In a field with keywords, the suggestion appears below, with `Accept`, `Discard` and a button that asks again.

`Accept all` and `Discard all` handle every open suggestion. Ctrl+Z takes an accept back.

A finished text gets no suggestion: 40 characters or more that end like a sentence. If the AI sees no problem in a box, the note stays empty and the card says `No clear problem seen here`. Type a keyword and select `Try again`.

## Fill the title and description with Automatic fill

The AI fills an empty title and description by itself when you go on to the next snapshot. What you typed stays, and box notes are never touched.

1. [Choose a provider](#choose-a-provider).
2. Turn on `Automatic fill` in the group `AI suggestions`. In the ReproShot window, the menu of the model name has the same switch, called `Automatic`.
3. Mark a snapshot, then select the next one in the list. ReproShot fills the one you left in the background.

It works for snapshots with a box, a note, a title or a description. If a request fails, the Console says why. The setting counts only for you. It sends the same data as [Get suggestions](#get-suggestions).

## Add your own game fields

Put values from your game into every report, for example the level or the seed.

1. Create the script `ReproShotFields.cs`:

   ```csharp
   using DooDesch.Repro;
   using UnityEngine;

   public class ReproShotFields : MonoBehaviour
   {
       public int seed = 12345;
       public string level = "Forest";

       void OnEnable()
       {
           ReproShot.AddField("Seed", () => seed.ToString());
           ReproShot.AddField("Level", () => level);
       }

       void OnDisable()
       {
           ReproShot.RemoveField("Seed");
           ReproShot.RemoveField("Level");
       }
   }
   ```

2. Add the component to an object in your scene.
3. Press Play, then `F8`.
4. In the ReproShot window, select `Show files` at the bottom right and open `report.md`. The list `Context` has the lines `Seed: 12345` and `Level: Forest`.

The search field of the ReproShot window finds these values too, so a search for `Forest` lists every snapshot from that level. They are in every ticket, in the zip and in what an AI agent reads.

Good to know:

- The function runs when a snapshot is saved, on the main thread. If it throws, the value reads `error: <message>`.
- The same key again replaces the function.
- The keys `Time`, `Scenes`, `Build`, `System` and `Camera` replace the built-in line of that name.
- All fields are cleared when Play mode or the app starts. Add them in `Awake`, `Start` or `OnEnable`.
- The redaction also cleans keys and values.
- Do you use your own `.asmdef`? Add `DooDesch.ReproShot` to its references.

## Let testers report from a development build

A tester presses `F8` in your build, types a note and selects `Send`. The report arrives in your Discord channel or on your Trello board, and you open the whole snapshot in the Editor.

### Turn on the form

1. Open `Edit > Project Settings > ReproShot`, then `Player builds`. If the page shows `Create settings file`, select it first.
2. Turn on `In-game report form`.
3. Optional: change `Categories` and `Form texts`, and turn on `Ask for an e-mail address`.
4. Optional: open `Form look` and set the colours, the font, the size and the corners of your game's menus.
5. Optional, for testers with a gamepad: set `Gamepad binding (hold)` in the group `Capture`, for example the Select button. Holding it for 0.8 seconds saves a snapshot.

![The report form over the game: screenshot, note, category, e-mail address, Send and Discard](images/report-form.png)

The form opens after each `F8` press and each `ReproShot.Capture` call. It does not open while a VR headset is active.

It works with the mouse, the keyboard alone, or a gamepad:

| Action | Keyboard | Gamepad |
|---|---|---|
| Send | Ctrl+Enter (Cmd+Enter on a Mac) | A on `Send` |
| Discard | Esc | B |
| Next or previous control | Tab, Shift+Tab, arrow keys | D-pad or left stick |
| Change the category | Left and right | Left and right, or LB and RB |
| Use the marked control | Enter or Space | A |

The form names the buttons of the gamepad in use, for example Cross and Circle. After text was typed, the first Esc or B only marks `Discard`, and the second one discards. On consoles and phones, A on a text field opens the on-screen keyboard.

### Get the reports into Discord or Trello

Everyone who has your game could read a webhook or token inside it. So the game sends to a small receiver of yours, and that one posts to Discord or Trello. A ready-made one comes with ReproShot.

1. In `Player builds`, select `Copy receiver...` and pick a folder outside `Assets`.
2. Follow the `README.md` in the new folder. It takes about ten minutes with a free Cloudflare account. The receiver also runs on your own server with Node.js.
3. Paste its address into `Upload URL`. Never paste a Discord or Slack webhook here.
4. Select `Send a test report`. If nothing arrives, the box below the button says why.

`Max upload size (MB)` is 25. A larger snapshot goes without the video. Discord takes 20 MB per file, the free plan of Trello 10 MB.

You would rather write your own receiver? What it gets is in [reference.md](reference.md#privacy-and-player-builds) under `Upload URL`.

### Ask the player for consent

`Require player consent` is on by default: nothing is uploaded before the player agrees. The form has a checkbox `Allow upload` for that. Until it is ticked, the button reads `Save` and the snapshot stays on the device.

To ask in your own menu instead, call this from your dialog. A VR game always has to do that, because the form does not open while a headset is active:

```csharp
using DooDesch.Repro;
using UnityEngine;

public class ReproShotConsent : MonoBehaviour
{
    // Call this from the button of your consent dialog.
    public void OnPlayerAnswered(bool agreed)
    {
        ReproShot.SetUploadConsent(agreed);
    }
}
```

ReproShot remembers the answer on the device, so you do not need to store it. It asks again when your upload URL moves to another host. Snapshots that waited on the device are sent once the player agrees. The details are in [reference.md](reference.md#class-reproshot-static).

### Build and try it

1. Make a development build. Release builds save snapshots only with `Also in release builds` in the group `Capture`.
2. Start it, press `F8`, type a note and select `Send`. A line at the bottom of the screen shows `Sending...` and then `Sent`.
3. Check your channel or your board.

Without an upload URL, the snapshots are in the folder `ReproShots` inside `Application.persistentDataPath` of the device.

### Open a report in the Editor

1. Download the zip from the Discord message or the Trello card.
2. Open `Window > ReproShot > Open ReproShot`, and drop the zip on the window. `Import` in the toolbar opens a file dialog instead. A copied snapshot folder works too.

The snapshot is now in your list like one of your own.

### Keep the game quiet while the form is open

If your game uses the Input System, you have nothing to do. ReproShot turns the enabled actions off, shows the cursor and restores both when the form closes. Time keeps running, so a multiplayer session does not stall.

If your game reads the old `UnityEngine.Input`, or should pause, use the two events:

```csharp
using DooDesch.Repro;
using UnityEngine;

public class PauseWhileReportForm : MonoBehaviour
{
    public static bool InputBlocked;

    void OnEnable()
    {
        ReproShot.FormOpened += Block;
        ReproShot.FormClosed += Unblock;
    }

    void OnDisable()
    {
        ReproShot.FormOpened -= Block;
        ReproShot.FormClosed -= Unblock;
    }

    void Block() => InputBlocked = true;
    void Unblock() => InputBlocked = false;
}
```

### Translate the form

If your game has several languages, call this each time the language changes:

```csharp
using DooDesch.Repro;
using UnityEngine;

public class ReproShotLanguage : MonoBehaviour
{
    public void ApplyLanguage(string language)
    {
        // null goes back to the texts of the settings.
        ReproShot.SetFormTexts(language != "de" ? null : new ReproShotFormTexts
        {
            title = "Problem melden",
            prompt = "Was ist passiert, und was hast du erwartet?",
            email = "E-Mail für Rückfragen, kommt ins Ticket (optional)",
            allowUpload = "Upload erlauben",
            send = "Senden",
            saveNotice = "Bleibt auf diesem Gerät.",
            save = "Speichern",
            saved = "Auf diesem Gerät gespeichert",
            discard = "Verwerfen",
            sending = "Wird gesendet...",
            sent = "Gesendet",
            notSent = "Nicht gesendet, auf diesem Gerät gespeichert"
        });
    }
}
```

A text you leave out shows the English default. All fields are in [reference.md](reference.md#class-reproshotformtexts-serializable).

## Find the lags of a play session

ReproShot records the frame times while you play. After the session it tells you where the game lagged and what most likely caused it. This is on by default and needs no setup.

### Read the report

1. Play for more than a minute, then stop. If the game lagged or ran slow, the ReproShot window shows a note such as `3 lags in this session`.
2. Select `Show report` in the note, or open `Window > ReproShot > Performance`.

![The summary of a play session: 3 freezes, the timeline of the frame time and where the time went](images/performance.png)

From top to bottom:

- **The first lines** say how the session ran, against which target, and what changed since the session before.
- **The timeline** shows the frame time. Red triangles are freezes, orange ticks are hitches, white diamonds are your snapshots. Grey stretches were not measured, because the game was starting or paused or another window had the focus. Point at it to read the numbers of that second. Click a diamond to open the snapshot, or a triangle to find the lag in `Worst moments`.
- **Where the time went** and **Code with the most time** name the causes: whether the CPU or the GPU was the limit, and which scripts took the most time. Point at a cause to see the name of Unity's profiler marker. Grey rows wait for another thread or belong to the Editor.
- **Earlier sessions on this computer** has one bar per session. The higher the bar, the more late frames. The number on top counts the freezes. Click a bar to see that session.

`Upload as issue` sends the report to your GitHub repository. If GitHub is not set up yet, `Connect GitHub to upload` takes you there. After the upload, the button reads `Issue #n` and opens the issue. `Delete` removes the report from this computer.

### Set the target

Without a headset the target is 60 fps, or less when your game or the monitor is slower. If your game aims for 120 or 144 fps, set `Screen Target Fps` in the group `Performance report`.

### Keep the recording off a slow disk

In the Editor, Unity's profiler files grow by up to 2 GB a minute while you play. If your project is on a slow disk, the recording itself can make the game stutter. Open the group `Performance report` and enter a folder on a fast disk in `Profiler folder`, such as `D:/Temp`. The folder must exist. The setting is only for you, so everyone on the team can name their own. At the end the files move into the report.

### Name the places

If you add a field called `place`, the report says in which room or level each lag happened, and the timeline shows the places as coloured bands:

```csharp
ReproShot.AddField("place", () => currentRoom.name);
```

ReproShot reads it every 2 seconds and at each hitch. Does your field have another name? Enter it in `Place field`.

### Choose what happens after a session

Set `After each session` at the bottom of the Performance window. It counts for this computer only:

| Choice | What happens |
|---|---|
| Quiet note | The note in the ReproShot window. This is the default |
| Always upload | Every report becomes a GitHub issue with the label `perf-report` |
| Nothing | No note. The report stays on disk |
| Open the report window | The Performance window opens with the new report |

### Skip automated tests

Sessions that nobody plays, such as test runs, can be left out. Return a reason before the first scene loads:

```csharp
[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
static void SkipTestRuns() =>
    PerfReport.SkipWhen = () => SceneManager.GetActiveScene().name.StartsWith("InitTestScene") ? "test run" : null;
```

## Validate and export on a build server

Check the project and send snapshots without an open Editor. Replace `Unity` with the path of your Unity executable and `.` with the path of your project.

### Check the project

```
Unity -batchmode -quit -projectPath . -executeMethod DooDesch.Repro.Editor.ReproShotCI.Validate -logFile -
```

The log has one line per check, then `[ReproShot] validate passed` or `[ReproShot] validate failed:` with the checks that failed. The exit code is 1 when a required check fails. A check you ignored counts as passed. This command only checks, it never fixes.

### Send one snapshot

1. Set the token of the destination as an environment variable on the server, for example `REPROSHOT_GITHUB_TOKEN`. The repository or project comes from `ProjectSettings/ReproShot.json`, which you commit.
2. Run:

   ```
   Unity -batchmode -projectPath . -executeMethod DooDesch.Repro.Editor.ReproShotCI.Export -reproShotSink github
   ```

This sends the newest snapshot. Add `-reproShotDir <folder>` for another one. A public GitHub repository needs `-reproShotAllowPublic`, and Jira needs `-reproShotJiraSite <site>`, because nobody is there to confirm them. A snapshot that was already sent is sent again.

### Send a whole session

```
Unity -batchmode -projectPath . -executeMethod DooDesch.Repro.Editor.ReproShotCI.ExportSession -reproShotSink github -reproShotSession <session id>
```

Do not add `-quit` here. Unity would close before anything is sent. The session id is the field `session` in the `snapshot.json` of any snapshot of that session.

The same filters as in the window apply: only snapshots with boxes, not marked Done, not sent there before. Add `-reproShotFill` to let the AI fill empty titles and descriptions first, and `-reproShotTicketAi` for its labels and the ticket language.

All arguments and exit codes are in [reference.md](reference.md#5-command-line-methods-of-reproshotci).

## Connect an AI agent over MCP

Claude Code, Cursor or another MCP client can then list your snapshots, read the reports with the close-ups and mark snapshots as done.

You need Node.js 18 or newer, and the project must have been open in Unity once: the Editor puts the server into `Library/ReproShot`. Nothing else to install. The server opens no port, and only fetching a snapshot from a GitHub issue uses the network.

### Claude Code

1. Create the file `.mcp.json` in the project folder, next to `Assets`:

   ```json
   { "mcpServers": { "reproshot": { "command": "node", "args": ["Library/ReproShot/reproshot-mcp.mjs"] } } }
   ```

2. Start `claude` in that folder and ask: `List my open ReproShot snapshots.`

To add the server from any folder instead, use the full path of your project:

```
claude mcp add reproshot -- node <project>/Library/ReproShot/reproshot-mcp.mjs
```

### Cursor

1. Create the file `.cursor/mcp.json` in your workspace:

   ```json
   { "mcpServers": { "reproshot": { "command": "node", "args": ["${workspaceFolder}/Library/ReproShot/reproshot-mcp.mjs"] } } }
   ```

2. If the Unity project is a subfolder of the workspace, add its name before `Library`, for example `${workspaceFolder}/MyGame/Library/...`.
3. Ask: `List my open ReproShot snapshots.`

After an update of ReproShot, restart the server in your client.

### What the agent can do

| Tool | What it does |
|---|---|
| `list_snapshots` | Lists snapshots, filtered by status, play session or words |
| `get_snapshot` | Reads one snapshot: the report and the close-ups, and on request the full images, the scene data or the log |
| `set_status` | Marks a snapshot open, sent or done |
| `fetch_issue_snapshot` | Downloads the snapshot zip that a ReproShot GitHub issue links |

Texts pass the redaction of the project. Images are as captured. The e-mail address of a tester is never shown to an agent. All parameters are in [reference.md](reference.md#6-mcp-tools).

### Let the agent read a GitHub issue

1. Log in with `gh auth login`, or set `REPROSHOT_GITHUB_TOKEN`. For a private repository, the login needs read access.
2. Ask: `Fetch the snapshot of owner/repo#12 and tell me what is wrong.`

The zip is unpacked into your snapshot folder, so the snapshot also appears in the ReproShot window. A folder that already exists is never overwritten.
