# ReproShot how-to guides

Each guide solves one task. Each step is one action. The line after a step names what you now see.

Terms in these guides, part 1:

- snapshot: the saved folder of one capture.
- box: a marked rectangle on an image.
- note: the text of one box.
- title and description: the two text fields of a snapshot.
- play session: all snapshots of one play mode run.

Terms in these guides, part 2:

- destination: GitHub, Jira, Linear, Trello, Discord, Slack or a webhook.
- ticket: what a destination receives, which is an issue, a card or a message.
- ReproShot window: `Window > ReproShot > Open ReproShot`.
- setup window: `Window > ReproShot > Check Setup`.
- Project Settings page: `Edit > Project Settings > ReproShot`.

## Guides

Send snapshots:

- [Send a snapshot to GitHub](#send-a-snapshot-to-github)
- [Send a snapshot to Jira, Linear or Trello (Beta)](#send-a-snapshot-to-jira-linear-or-trello-beta)
- [Send a snapshot to Discord, Slack or a webhook](#send-a-snapshot-to-discord-slack-or-a-webhook)
- [Send a whole play session](#send-a-whole-play-session)

Write less by hand:

- [Use AI suggestions](#use-ai-suggestions)
- [Fill the title and description with Automatic fill](#fill-the-title-and-description-with-automatic-fill)

Extend and automate:

- [Add your own game fields](#add-your-own-game-fields)
- [Let testers report from a development build](#let-testers-report-from-a-development-build)
- [Find the lags of a play session](#find-the-lags-of-a-play-session)
- [Validate and export on a build server](#validate-and-export-on-a-build-server)
- [Connect an AI agent over MCP](#connect-an-ai-agent-over-mcp)

These guides assume ReproShot is installed and you have saved at least one snapshot. For install and the first snapshot, read the README. For every project check, read [setup.md](setup.md). For every setting, file and command, read [reference.md](reference.md). For the reasons behind the behavior, read [explanation.md](explanation.md).

## How the Project Settings page is laid out

The Project Settings page has one foldable group per topic. Click a group to open it. A closed group shows in one line what is set.

- `Destinations` holds one fold per service. Each one tells how to connect it, has buttons that open the pages where you get a token or key, and ends with `Test connection` and `Send sample report`.
- `For the team (committed)` above a field means that everyone gets the value with the project. These values are saved in `Assets/ReproShot/Resources/ReproShotSettings.asset` and `ProjectSettings/ReproShot.json`.
- `Only for you (stays on this machine)` above a field means that the value stays with you: tokens, keys, webhook URLs, `Preview before sending` and your own AI choices. They are saved in `UserSettings/ReproShot.json` and in the OS keychain.
- The search field of the settings window opens all groups, so it finds every field.

## What every destination does with your data

Read this once before you send the first ticket.

- Every destination cleans its texts and its `.md`, `.txt` and `.json` attachments with the redaction patterns before sending. This includes text you typed in the ReproShot window.
- Screenshots, video frames and `clip.mp4` are sent as captured. Redaction does not cover them.
- The e-mail a tester typed in the in-game form is sent as typed to a webhook, Jira, GitHub and Trello. Discord and Slack redact it.
- Tokens, keys and webhook URLs come from an environment variable, then the OS keychain, then EditorPrefs. GitHub reads the GitHub CLI login between the environment variable and the stored token. They are never written into the project.

## Send a snapshot to GitHub

Goal: one GitHub issue that holds the report, the images and a zip of the whole snapshot.

### Part 1: Set up GitHub

1. Open `Edit > Project Settings > ReproShot`.

   You now see the Project Settings page.

2. Open the group `Destinations`, then `GitHub`.

   You now see the field `GitHub repo (owner/name)` and the toggle `Attach full snapshot (zip)`.

3. Enter the repository as `owner/name` in the field `GitHub repo (owner/name)`.

   The value is saved in `ProjectSettings/ReproShot.json`. That file is a team value. Commit it.

Use one of the two options below.

Option A: use the GitHub CLI.

4. Run `gh auth login` in a terminal.

   You now see that the row `GitHub token` shows the text `From your GitHub CLI login (gh auth token).` instead of an input field. ReproShot keeps the token in memory for at most one minute.

Option B: use a token.

5. Select `Create GitHub token`.

   You now see the token form on github.com. The name and the permissions are filled in.

6. Under `Repository access`, select your repository. Check that Issues and Contents have write access, then generate the token.

   You now see the token.

7. Paste the token into the field `GitHub token`. You can set the environment variable `REPROSHOT_GITHUB_TOKEN` instead.

   You now see a text that names where the token is stored. The order in which ReproShot reads the sources is in [reference.md](reference.md).

8. Select `Test connection`.

   You now see a result line. It says the test succeeded, or it names the cause of the failure and what to do. `Send sample report` creates one issue with a made-up report, which you can delete.

### Part 2: Send one snapshot

1. Open `Window > ReproShot > Open ReproShot`.

   You now see the ReproShot window with the list of snapshots on the left.

2. Select a snapshot in the left list.

   You now see its image in the middle and its title, description and boxes on the right.

3. Select the button `GitHub` in the footer of the right column.

   You now see the preview window with the heading `Send to GitHub` and the repository name. The preview window opens because `Preview before sending` is on. It is on by default and is a toggle in the block `Only for you (stays on this machine)`.

   If the repository is public, you first see the dialog `<repo> is a public repository.` It lists what becomes visible to everyone. Select `Send` to continue or `Cancel` to close the preview. ReproShot asks once per repository: after `Send` it remembers the repository in your personal settings, and later sends to it, single or bulk, skip the dialog. To make it ask again, select `Forget` in the block `Only for you (stays on this machine)`. If the repository has no commits yet, the dialog also says that ReproShot creates a first commit with a README.md.

4. Read the title, description, notes and the list of files in the preview window.

   You now see exactly what the issue receives.

5. Select `Send` in the preview window.

   You now see the preview close. No browser tab opens. The Console and the line under the save buttons show the link of the new issue. Skipped or failed files still open one dialog, and a snapshot with failed attachments is not marked sent, so the window shows no link.

6. Check the line under the save buttons in the right column.

   You now see `Sent to` followed by the destination, the time and the link of the issue. The row in the left list shows `sent to` and the destination.

### Part 3: Control the snapshot zip

The setting `Attach full snapshot (zip)` is on by default. The issue then links a zip of the whole snapshot.

1. Open the Project Settings page and open `Destinations`, then `GitHub`.

   You now see the toggle `Attach full snapshot (zip)`.

2. Clear the toggle to send the issue without the zip. Leave it on to send the zip.

   The choice is a team value in `ProjectSettings/ReproShot.json`.

What the zip contains and where it goes:

- The zip is a redacted copy of the snapshot folder. It does not contain `ai.json`.
- Images, frames and the clip in the zip are copied as captured.
- The zip is uploaded to the release `reproshot-snapshots` of the repository. The images of the issue are stored on the branch `reproshot-media` of the repository.
- The first zip creates that release as a pre-release and its git tag. The tag can start release or tag workflows of the repository.
- In a public repository, the zip and the images are public too.

Limits:

- A release holds at most 1000 assets.
- A repository with immutable releases can refuse uploads to the published release.
- A zip over 1900 MiB is packed again without the video frames and `clip.mp4`.
- A zip that fails to upload never stops the issue. The issue is sent without the link and lists the files not uploaded.

## Send a snapshot to Jira, Linear or Trello (Beta)

Goal: one ticket per snapshot in your tracker. The buttons and settings of these three destinations say `(Beta)`.

- All three destinations read the labels that the target already has.
- With an AI provider, the AI picks fitting labels from that list and never adds one.
- Every ticket also gets the label `reproshot`. Without an AI provider it gets only this label.
- When the AI rewrites a ticket into the team language, the original notes go in a collapsed block named `Original notes`.
- The setting `Ticket language` is in [reference.md](reference.md).

### Part 1a: Set up Jira

1. Open `Edit > Project Settings > ReproShot`, open `Destinations`, then `Jira`.

   You now see the fields `Jira site`, `Jira project key`, `Jira issue type`, `Jira account e-mail` and `Jira API token`.

2. Enter the bare host name of your site in `Jira site`, for example `studio.atlassian.net`.

   You now see a warning that the site is not confirmed, and a button named `Confirm` followed by your site.

3. Select the button `Confirm <your site>`.

   Result: the warning disappears. ReproShot sends the Jira token only to a site that you confirmed. The confirmation is stored in `UserSettings/ReproShot.json`, which is your own file.

4. Enter the short key of your Jira project in `Jira project key`, for example `GAME`.

   The value is saved in `ProjectSettings/ReproShot.json` for the team.

5. Leave `Jira issue type` as `Bug`, or enter the name of another issue type of the project.

   The value is saved in `ProjectSettings/ReproShot.json` for the team.

6. Enter the e-mail of your Atlassian account in `Jira account e-mail`.

   The value is saved in `UserSettings/ReproShot.json`.

7. Select `Create Jira API token` and create a token.

   You now see the token on the Atlassian page.

8. Paste the token into `Jira API token`. You can set `REPROSHOT_JIRA_TOKEN` instead.

   You now see a text that names where the token is stored.

9. Select `Test connection`.

   You now see a result line. ReproShot sends sign-in and project requests, not an issue.

Jira takes labels only when the field Labels is on the create screen of the project. Otherwise ReproShot sends the create request again without labels and the Console shows a warning. Each attachment is limited to 10 MB. A larger `clip.mp4` is made smaller first.

### Part 1b: Set up Linear

1. Open the Project Settings page and open `Destinations`, then `Linear`.

   You now see the fields `Linear team ID` and `Linear API key`.

2. Select `Create Linear API key` and create a personal API key.

   You now see the key in Linear.

3. Paste the key into `Linear API key`. You can set `REPROSHOT_LINEAR_KEY` instead.

   You now see a text that names where the key is stored.

4. Select `Choose Linear team...` and pick your team.

   You now see its ID in `Linear team ID`. The value is saved in `ProjectSettings/ReproShot.json` for the team.

5. Select `Test connection`.

   You now see a result line with your name and the name of the team.

Each Linear upload is limited to 25 MB. Linear gets the images and no `clip.mp4`.

### Part 1c: Set up Trello

1. Open the Project Settings page and open `Destinations`, then `Trello`.

   You now see the fields `Trello list ID`, `Trello API key` and `Trello token`.

2. Select `Get Trello API key`, create a Power-Up with any name and copy its API key.

   You now have the API key in the clipboard.

3. Paste the API key into `Trello API key`. You can set `REPROSHOT_TRELLO_KEY` instead.

   You now see a text that names where the key is stored, and the button `Get Trello token` appears.

4. Select `Get Trello token` and allow the access.

   You now see the token on the Trello page.

5. Paste the token into `Trello token`. You can set `REPROSHOT_TRELLO_TOKEN` instead.

   You now see a text that names where the token is stored.

6. Select `Choose Trello list...` and pick the board and the list.

   You now see its ID in `Trello list ID`. The value is saved in `ProjectSettings/ReproShot.json` for the team.

7. Select `Test connection`.

   You now see a result line with the name of the list.

Trello creates a card on the list. Each attachment is limited to 10 MB. Trello has no collapsible block, so the `Original notes` appear as a quote.

### Part 2: Send one snapshot to Jira, Linear or Trello

1. Open `Window > ReproShot > Open ReproShot` and select a snapshot in the left list.

   You now see the snapshot in the middle and on the right.

2. Select the button of your destination in the footer: `Jira (Beta)`, `Linear (Beta)` or `Trello (Beta)`.

   You now see the preview window. It shows the target, the AI provider the text goes to, the title, the description, the notes, the label chips and the files with their sizes.

3. Select a label chip that ends with `×` if you do not want that label. The marker label chip is fixed and cannot be removed.

   You now see the chip struck out. Select the chip again to add it back.

4. Select `Send` in the preview window.

   You now see the preview close. The Console names the labels the destination took and shows the link of the new ticket. No browser tab opens, and the line under the save buttons shows the link when the destination returns one. Skipped or failed files still open one dialog, and a snapshot with failed attachments is not marked sent, so the window shows no link.

For Jira, the first send needs the confirmed site from Part 1a. Without it, a dialog says so and offers `Open Settings`.

## Send a snapshot to Discord, Slack or a webhook

Goal: one message in a channel, or one zip posted to your own endpoint.

### Part 1: Set up one destination

Do one of the three sections below.

#### Discord

1. In Discord, open the settings of the channel (gear icon), open `Integrations > Webhooks`, select `New Webhook` and copy its URL.

   You now have the URL in the clipboard.

2. Open `Edit > Project Settings > ReproShot`, open `Destinations`, then `Discord`, and paste the URL into `Discord webhook URL`. You can set `REPROSHOT_DISCORD_WEBHOOK` instead.

   You now see a text that names where the URL is stored.

3. Select `Test connection`, then `Send sample report`.

   You now see a test message in the channel, and then a report with images and a video.

![The settings page with the group Destinations open and the field for the Discord webhook URL](images/settings-discord.png)

#### Slack (Beta)

With a bot token, Slack gets the images and the video. With only an incoming webhook it gets the text.

1. Open the Project Settings page, open `Destinations`, then `Slack (Beta)`, and select `Create Slack app`.

   You now see Slack's page for a new app. The name and the two permissions ReproShot needs are filled in.

2. Pick your workspace, create the app and select `Install to Workspace`. Your workspace may ask an admin to allow it.

   You now see the app's page.

3. Open `OAuth & Permissions` and copy the `Bot User OAuth Token`. It starts with `xoxb-`. Paste it into `Slack bot token`. You can set `REPROSHOT_SLACK_TOKEN` instead.

   You now see a text that names where the token is stored.

4. In Slack, open the channel and type `/invite @ReproShot`.

   You now see that ReproShot joined the channel.

5. Click the name of the channel and copy the channel ID at the bottom of the window. Paste it into `Slack channel ID`.

   The value is saved in `ProjectSettings/ReproShot.json` for the team.

6. Select `Test connection`, then `Send sample report`.

   You now see a test message in the channel, and then a report with images and a video.

Text only: open your Slack app, open `Incoming Webhooks`, select `Add New Webhook to Workspace` and paste the URL into `Slack webhook URL (text only)`. You can set `REPROSHOT_SLACK_WEBHOOK` instead.

#### Webhook

1. Open the Project Settings page, open `Destinations`, then `Webhook`, and paste the URL of your endpoint into `Webhook URL`. You can set `REPROSHOT_WEBHOOK_URL` instead.

   You now see a text that names where the URL is stored.

2. Optional: enter the value of the Authorization header, for example `Bearer abc123`, in `Authorization header (optional)`. You can set `REPROSHOT_WEBHOOK_AUTH` instead.

   You now see a text that names where the value is stored. ReproShot sends it as the Authorization header.

3. Select `Test connection`.

   Result: your endpoint receives one POST with the field `test` set to `1`.

### Part 2: Send one snapshot

1. Open `Window > ReproShot > Open ReproShot` and select a snapshot in the left list.

   You now see the snapshot in the middle and on the right.

2. Select the button of your destination in the footer: `Discord`, `Slack (Beta)` or `Webhook`.

   You now see the preview window. Discord, Slack and Webhook show no language and no labels.

3. Select `Send` in the preview window.

   You now see the preview close and a line in the Console. The line under the save buttons names the destination.

What each destination receives:

- Discord: the title, the description and the notes as the message text, cut at 1900 characters. It receives up to 8 images, `clip.mp4` and `report.md` as files. Each file is limited to 20 MiB; a larger `clip.mp4` is made smaller first. The images are `annotated.png`, then `box-N.png` in box order, then the annotated video frames.
- Slack with a bot token: the same as Discord, with the text cut at 3800 characters and files up to 100 MiB. With only a webhook: the text and the local folder path, no images.
- Webhook: one multipart POST. The fields are `id`, `title`, `description` and `notes`. Empty fields are left out. The file `snapshot` is the zip of the whole snapshot, limited to 50 MB. Above the limit, the zip goes without the video frames and `clip.mp4`.

## Send a whole play session

Goal: send every marked snapshot of one play session with one confirmation. Set up one destination first. For GitHub, use the GitHub guide above.

### Part 1: Open the session

1. Open `Window > ReproShot > Open ReproShot`.

   You now see the list of snapshots on the left. It has one header per day and play session.

2. Select a play session header in the left list.

   You now see the export panel on the right. Its heading names the session, and a line reads `N of M snapshots`. To send a free choice of snapshots, select several rows with Shift or Ctrl instead.

3. Open the dropdown `Send to` and pick a destination.

   You now see the count update and the button `Send N to <destination>`. If no destination is set up, the button reads `No destination set up`. The button `Set up` then opens the Project Settings page.

4. Check the three filters `Only snapshots with boxes`, `Skip snapshots already sent` and `Skip snapshots marked Done`. All three are on by default.

   You now see the count change when you change a filter. The dropdown `Status` is `All` by default.

![The panel for several snapshots: filters, destination, the review list and the button Send 6 to Discord](images/send-several.png)

### Part 2: Fill and review

1. Select `Fill with AI`. This needs an AI provider (see the guide `Use AI suggestions`).

   You now see a progress bar `Filling k of N`, the seconds elapsed and a `Cancel` button. The AI writes a title and a description into empty fields only. Text you typed is kept.

2. Wait until the status line reports the result.

   You now see a chip per row: `AI filled`, `AI failed`, `AI title` or a warning. `AI title` marks a snapshot without a title whose title the AI writes on the send. An empty title or description is no warning. A warning, such as a file too big for the destination, is written out under the row.

3. Read the review list. Each row shows a checkbox, a thumbnail, the title, the time, the box count, the size and a chip.

   You now see which snapshots will be sent.

4. Clear the checkbox of a snapshot you do not want to send.

   You now see the `Send` button count drop by one.

5. Select a row to open that snapshot and edit its title or description. Do this when no fill or send is running.

   You now see that snapshot in the middle and on the right.

   To go on with the next snapshot from a box note, press Tab or Ctrl+Enter there. It acts like a click on the next row and puts the focus on the image, so you can drag the next box at once. On the last snapshot the key does nothing.

6. To undo the fill, press Ctrl+Z while no text field has focus. To undo one snapshot, select `Discard` on its row.

   You now see the fields empty again. A field you changed after the fill keeps your text.

### Part 3: Send

1. For GitHub, Jira, Linear or Trello: decide on `AI titles, labels and language`. It is off by default. When it is on, the AI picks labels and rewrites each ticket into the team language, with one request per ticket. In the same request it writes a title for each snapshot whose title is empty, in the ticket's language, and saves it into the snapshot; a snapshot with several boxes gets its main problem and `(+2 more)`. Turn this off with `Title untitled tickets` in the AI settings; then the title is the first sentence of the description, the capture note or a box note, or the scene and place when there is no text.

   You now see a line under the switch that names its state. Without an AI provider the switch is disabled.

2. For GitHub: decide on `Attach full snapshot (zip, <size>)`.

   You now see the size of the ticked snapshots before packing in the label.

3. Select the button `Send N to <destination>`.

   You now see a consent dialog if the destination needs one. It appears once, before the first send. Examples are a public GitHub repository and an unconfirmed Jira site.

4. Keep working while the progress bar reads `Sending k of N`. The send runs in the background: no dialog opens per ticket, and you can open other snapshots or enter Play mode. When Play mode reloads the scripts, the send goes on by itself after the reload.

   You now see one chip per row change to `Sent #12` (GitHub) or `Sent`, and the report under the list fill in row by row. Unity's status bar shows the send as a background task. The Console shows one line per sent snapshot with its link.

   When the send ends, the status bar names the count. If the ReproShot window was not in front, its tab reads `ReproShot 16 sent` (or `16 sent, 2 failed`) until you look at it.

5. Read the report under the list. Drag the line above it to give it more room; select `×` to fold it.

   You now see one row per ticket: its number, title, labels in the tracker's colours, and boxes, zip and size, or the reason it failed. `AI title` marks a title the AI wrote for an untitled snapshot. Select a row to see its details: the description, the notes, the text before the AI rewrite, the link and the folder. Double-click a row or select its number to open the ticket. `Retry failed` sends the failed ones again, `Copy links` copies a Markdown list, and the dropdown at the top shows earlier sends of these snapshots. The report is kept per project in `Library/ReproShot/send-history.json` and survives a restart of Unity.

6. Select `Cancel` or press Esc outside a text field to stop sending.

   You now see the progress stop and the unsent snapshots keep `Not sent`. For GitHub, a send that waits stops at once and a request already under way finishes first, so a ticket that exists is recorded.

GitHub sends up to 4 snapshots at once. Sends run one at a time until the first ticket exists, because that send creates the media branch and the release. When GitHub answers with a rate limit, ReproShot logs a warning in the Console, waits for the time GitHub names (its Retry-After, else the reset time of its rate limit, at most 60 seconds per wait; the warning names which one), lowers the number of sends at once and tries the snapshot again. During the wait no request of the bulk send goes out. When the reset of the hourly limit is further away than the remaining tries can wait, the snapshot fails at once with "GitHub rate limit reached, resets at HH:mm" in your local time, and the other sends stop too. After 30 seconds without a rate limit it raises the number by one. The other destinations send one snapshot at a time.

Before each send, ReproShot reads the snapshot again. A snapshot that lost its boxes, or was sent elsewhere in the meantime, is not sent. Its row shows the reason. A destination that uploads `clip.mp4` (Discord, Jira, Trello, webhook) gets the missing clips written first, one clip per Editor update, with a progress bar. A snapshot whose clip cannot be written is not sent. A snapshot with an attachment that failed to upload is not marked `Sent`. Its row shows `Not sent` and the Console names the attachment.

## Use AI suggestions

Goal: let an AI suggest a note per box, a title and a description. You decide on each suggestion. The AI writes into a field only after you accept.

### Part 1: Set the provider

1. Open `Edit > Project Settings > ReproShot` and open the group `AI suggestions`.

   You now see the dropdown `Default provider` for the team and, under `Only for you`, the dropdown `Provider`.

2. Pick one provider: `Anthropic API (your key)`, `OpenAI API (your key)`, `Claude Code (installed)` or `Codex CLI (installed)`.

   You now see more settings for that provider.

3. For an API provider, paste your key into `API key`. You can set `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` instead. ReproShot uses the environment variable when it is set.

   You now see a text that names where the key is stored. Claude Code and Codex CLI use their own login and need no key.

4. Select the button `Test` next to the key.

   You now see a result line. For an API provider the test lists the provider's models and uses no tokens. For a CLI it runs `<cli> --version`.

- The default models are the cheapest ones that read images: `claude-haiku-5-5` for Anthropic, `gpt-6-luna` for OpenAI, `haiku` for Claude Code and `gpt-6-luna` for Codex CLI.
- An API request with the default model costs about 0.1 cent.
- Your own choices are stored in `UserSettings/ReproShot.json`. A team default provider and model is stored in `ProjectSettings/ReproShot.json`.

The AI request sends close-ups of the boxes, the annotated capture, annotated video frames and the text of `report.md` to the provider. Redaction does not change the images.

### Part 2: Ask for suggestions

1. Open `Window > ReproShot > Open ReproShot` and select a snapshot that has at least one box.

   You now see the AI bar at the top of the right column. It reads `AI ready`.

2. Select `Get suggestions`.

   You now see the AI bar show `Writing` with the seconds and a `Cancel` button.

3. Wait until the request ends.

   You now see suggested text. In an empty field, the suggestion appears dimmed inside the field and the line `Tab accepts · Esc discards` (a middle dot separates the parts) appears below it. In a field that holds keywords, a block below the field shows the suggestion with `Accept`, `Discard` and a retry button with a circular arrow.

4. Press Tab in an empty field with a dimmed suggestion.

   You now see the suggestion become normal text.

5. To discard a dimmed suggestion instead, press Esc in the field. Typing in the field also discards it.

   You now see the dimmed text disappear.

6. Select `Accept all` or `Discard all` in the AI bar to handle every open suggestion at once.

   You now see the open suggestions disappear.

7. Press Ctrl+Z. After a Tab accept, keep the focus in that field and do not change its text. After `Accept` or `Accept all`, keep no text field in focus.

   You now see the field as it was before the accept.

A field is open for a suggestion when it is empty or holds keywords. In a box note or a description, keywords are a text under 40 characters, or a longer text that does not end with a sentence end. In a title, only the length counts. The AI expands keywords into the full text in their language. A box that shows no clear problem gets no note, and the window says `No clear problem seen here` with a button `Try again`.

## Fill the title and description with Automatic fill

Goal: the AI fills an empty title and description of a marked snapshot when you open the next snapshot. Text you typed is kept. This needs an AI provider (see the guide `Use AI suggestions`).

1. Open `Edit > Project Settings > ReproShot` and open the group `AI suggestions`. Pick a provider first.

   You now see the toggle `Automatic fill` below the provider settings. It is off by default and appears only when a provider is set.

2. Select the toggle `Automatic fill`.

   You now see the toggle on. In the ReproShot window, the AI bar reads `AI ready · automatic` (a middle dot separates the parts). The model chip of the AI bar has the same switch. It is named `Automatic` there.

3. Open `Window > ReproShot > Open ReproShot` and select a snapshot that has a box, a note, a title or a description.

   You now see that snapshot.

4. Select another snapshot, or a session header, in the list.

   Result: ReproShot fills the snapshot you left in the background. It writes only into an empty title and an empty description. Box notes stay as they are.

5. Select the first snapshot again after the Console shows a line that starts with `[ReproShot] bulk fill done`.

   You now see the filled title and description, unless the request failed. The Console names a failure.

Automatic fill sends images and `report.md` of the snapshot to the provider, as the guide `Use AI suggestions` describes. The setting is personal and stored in `UserSettings/ReproShot.json`.

## Add your own game fields

Goal: every snapshot records values from your game, for example the level or a seed.

The call is `ReproShot.AddField(string key, Func<string> value)` in the namespace `DooDesch.Repro`. The function is read at capture time on the main thread. It returns a string.

### Part 1: Write the script

1. Create the file `Assets/Scripts/ReproShotFields.cs`.

   You now see the file in the Project window.

2. Paste this complete script into the file:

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

   You now see no compile error in the Console.

3. Add the component to a game object in the scene that you play. Select the object, select `Add Component` and pick `ReproShotFields`.

   You now see the component with the fields `Seed` and `Level` in the Inspector.

Rules for `AddField`:

- Call it again with the same key to replace the function.
- Call `ReproShot.RemoveField(key)` to remove a field.
- A key that equals a built-in report line (`Time`, `Scenes`, `Build`, `System`, `Camera`), ignoring case and outer spaces, replaces that line's value instead of adding a second line. `Camera` matches the camera line, which is named `Camera <camera name>`. If several keys match, the last one wins.
- ReproShot clears all fields at the start of every play mode run and every app start. Call `AddField` in `Awake`, `Start` or `OnEnable` each time.
- If your function throws, the field value becomes `error: <message>` and the Console shows a warning.
- The keys and the values pass the redaction patterns before they are written, when `Redact sensitive data` is on.
- The class `ReproShot` is in the assembly `DooDesch.ReproShot`. The default `Assembly-CSharp` sees it. If you use your own `.asmdef`, add `DooDesch.ReproShot` to its references.

### Part 2: Check the fields

1. Press Play.

   You now see the scene run in the Game view.

2. Select the Game view tab so that the Game view is visible.

   You now see the Game view in front.

3. Press `F8`.

   You now see the Console line `[ReproShot] saved <folder>` and a card with the picture in the Game view.

4. Open `Window > ReproShot > Open ReproShot` and select the new snapshot.

   You now see the snapshot. The search field of the window matches field names and values, so a search for `Forest` finds it.

5. Select `Show files` in the footer of the right column.

   You now see the file manager of your computer with `report.md` selected.

6. Open `report.md` in a text editor.

   You now see the list `## Context` with the lines `- Seed: 12345` and `- Level: Forest`.

Where the fields show:

- Window: the search field matches field names and values. The window has no separate panel for fields. The files hold them.
- Snapshot folder: `snapshot.json` holds the list `fields`. `report.md` shows them under `## Context`.
- Ticket: a GitHub issue body holds the text of `report.md`, so the `## Context` list is in the issue. Discord, Jira and Trello attach `report.md`. The GitHub zip and the webhook zip contain `snapshot.json`.
- MCP: `get_snapshot` with `include` set to `report` returns the `## Context` list. With `include` set to `scene` it returns `snapshot.json` without its object list, with the `fields` list. The field `reporter e-mail` shows as `(hidden from agents)` in the report and is left out of the `fields` list.

The check `state-fields` in the setup window reports whether a script under `Assets` calls `ReproShot.AddField`. See [setup.md](setup.md#state-fields).

## Let testers report from a development build

Goal: a tester presses F8 in your build, types a note and selects Send. The report shows up in your Discord channel or on your Trello board, and you open the full snapshot in the Editor.

### Part 1: Turn on the form

1. Open `Edit > Project Settings > ReproShot` and open the group `Player builds`. If the page shows the button `Create settings file`, select it first.

   You now see the toggle `In-game report form`. It is off by default.

2. Select the toggle `In-game report form`.

   You now see the fields `Categories`, `Ask for an e-mail address`, `Form texts` and `Form look` become editable.

3. Optional: select `Ask for an e-mail address`.

   You now see the toggle on. The tester sees an optional e-mail field.

4. Optional: edit `Categories` and `Form texts`.

   Result: the form shows your words. An empty form text shows the English default.

5. Optional: open `Form look` and set the accent colour, background, text colour, font, size and corners of your game's menus. `Show Screenshot` shows the picture that is about to be sent.

   Result: the form looks like a part of your game.

6. Optional, for testers with a gamepad: set `Gamepad binding (hold)` in the group `Capture`, for example the Select button.

   Result: holding that button for 0.8 seconds takes a snapshot, like F8.

![The report form over the game: screenshot, note, category, e-mail address, Send and Discard](images/report-form.png)

With an upload URL and `Require player consent` on, `Allow upload` starts unticked. The button then reads `Save`, and the report stays on the tester's device. After a tick it reads `Send`.

The form works with mouse, keyboard and gamepad:

| Action | Keyboard | Gamepad |
|---|---|---|
| Send | Ctrl+Enter (Cmd+Enter) | A on `Send` |
| Discard | Esc | B |
| Move between the controls | Mouse | D-pad or left stick |
| Change the category | Mouse | Left and right, or LB and RB |
| Use the marked control | Mouse | A |

After text was typed, the first Esc or B only marks `Discard`, and the second one discards. On consoles and phones, A on a text field opens the system's on-screen keyboard. On a PC without a keyboard, the tester picks a category and sends without a note.

The form shows after each F8 press and after each `ReproShot.Capture` call. It does not show after an automatic snapshot on an exception. It does not show while an XR headset is active.

While the form is open, player input goes to the form and not to the game. Time keeps running, so a multiplayer session does not stall. ReproShot disables every enabled Input System action when the form opens and enables exactly those again when it closes, including when the form closes because ReproShot is disabled or destroyed. Actions that become enabled while the form is open, for example after a scene load, are disabled on the next frame and enabled again on close. The ReproShot capture key stays on. It also unlocks and shows the cursor and restores the old cursor state on close, unless the game changed the cursor in the meantime. A game that locks the cursor every frame takes it back at once and uses the events instead. The legacy Input Manager has no global switch, so ReproShot cannot block it. A game that reads `UnityEngine.Input` ignores its own input between the events `ReproShot.FormOpened` and `ReproShot.FormClosed`. The events also let any game pause itself:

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

Result: the Console shows `[ReproShot] game input locked` when the form opens and `[ReproShot] game input restored` when it closes.

### Part 2: Send the reports to Discord or Trello

A webhook or token inside a game can be read by anyone who has the game. So the game sends to a small receiver of yours, and the receiver posts to Discord or Trello. ReproShot brings a ready-made one.

1. In the group `Player builds`, select `Copy receiver...` and pick a folder outside `Assets`.

   You now see the folder `reproshot-receiver` with a `README.md`.

2. Follow the README. It takes about ten minutes with a free Cloudflare account. The receiver also runs on your own server with Node.js.

   You now have an address such as `https://reproshot-receiver.<your-name>.workers.dev`.

3. Enter the address in `Upload URL (HTTPS, or http on localhost)`. A localhost URL works only in the Editor and in desktop builds.

   You now see `Require player consent` and `Max upload size (MB)` become editable. Without a URL, snapshots stay on the device.

4. Select `Send a test report`.

   You now see the test report in your channel or on your board. If it does not arrive, the box below the button says why.

5. Leave `Require player consent` on. It is on by default.

   Result: nothing is uploaded before the game calls `ReproShot.SetUploadConsent(true)` or the player ticks `Allow upload` in the form.

6. Set `Max upload size (MB)`. The default is 25. Discord takes 20 MB per file, and Trello's free plan 10 MB.

   Result: a larger zip is sent without the video frames and `clip.mp4`. The receiver does the same for the limit of its destination.

You can also write your own receiver. It gets a multipart POST with the fields `id`, `note`, `category`, `email` and `info` (game, version, platform, scene, frame rate, graphics card), the file `preview` (the screenshot as a JPG) and the file `snapshot`. The snapshot is a zip. ReproShot tries up to 3 times on HTTP 429, HTTP 5xx and network errors. A zip that failed stays on the device. ReproShot sends up to 5 such zips at the next start, once uploads are allowed. A leftover over `maxUploadMb` is never sent. A leftover the server rejects (4xx other than 401, 403, 404, 408, 409, 423, 425, 429) is logged, skipped and kept, and the next zips are sent.

The URL is embedded in the build. Anyone with the build can post to it, but nobody can read your webhook or tokens from it. Do not enter a Discord or Slack webhook here. See [setup.md](setup.md#upload-url).

### Part 3: Ask the player for consent

1. Create the file `Assets/Scripts/ReproShotConsent.cs`.

   You now see the file in the Project window.

2. Paste this complete script into the file:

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

   You now see no compile error in the Console.

3. Add the component to a game object in your first scene and call `OnPlayerAnswered` from your consent dialog.

   You now see the Console line `[ReproShot] upload consent given` after the player agrees, or `withdrawn` after the player declines.

ReproShot remembers the answer in PlayerPrefs on this device and loads it at the next start, so your game does not need to store it. ReproShot stores the host of the upload URL with the answer. When the upload URL points to another host later, ReproShot drops the answer, logs the old and the new host, and the form shows `Allow upload` unticked. A different path, port or scheme on the same host keeps the answer. An answer stored by an older version has no host and is dropped once. An answer given while the upload URL is empty or unreadable is stored without a host, so it is dropped once the URL is set. A `SetUploadConsent` call at start overrides the remembered answer, also the one the player gave in the form. A game that keeps its own copy of the answer updates it from `UploadConsentChanged`, or stops calling `SetUploadConsent` at start. The form also shows an `Allow upload` checkbox when there is an upload URL and `Require player consent` is on. It is the same consent: ticking it raises `UploadConsentChanged` and sends the snapshots that stayed on the device, and unticking it stops further uploads. Withdrawing consent keeps queued uploads waiting and stops started uploads before their next attempt. The zip stays on disk.

`SetUploadConsent` can be called from any thread, for example from a `Task` callback. A call from another thread is posted to the main thread: `UploadConsent`, the stored answer and `UploadConsentChanged` change when it runs, usually in the next frame, and calls apply in the order they were made. A call made before ReproShot has started, or while no synchronization context exists, runs on the calling thread. ReproShot replaces the stored answer with its own at start, so a call made before that start does not stick. A call from an `UploadConsentChanged` handler runs at once.

### Part 4: Build and test

1. Build the game as a development build. Release builds record only when `Also in release builds` is on. That toggle is in the group `Capture`.

   You now see the finished build.

2. Start the build and press `F8`.

   You now see the form with your texts. The tester types a note and selects `Send`. Without upload URL or consent, the button reads `Save` and the form says the snapshot stays on the device.

   After `Send`, a small line at the bottom of the screen shows `Sending...` and then `Sent` with the snapshot id.

3. Check your channel or board.

   You now see the report with the note, the screenshot and the zip.

A snapshot that stays on the device is in the folder `ReproShots` inside `Application.persistentDataPath`.

### Part 5: Import the zip in the Editor

1. Open `Window > ReproShot > Open ReproShot` and select `Import` in the toolbar.

   You now see a file dialog titled `Import snapshot`.

2. Download the zip from the Discord message or the Trello card, and pick it. You can also pick the `snapshot.json` of a snapshot folder.

   You now see the snapshot in the left list. A zip with entries outside the snapshot folder stops the import, and a dialog says `Import failed`. A folder import copies the folder without `ai.json`.

### Translate the form at runtime

Use this when your game has several languages.

1. Create the file `Assets/Scripts/ReproShotLanguage.cs`.

   You now see the file in the Project window.

2. Paste this complete script into the file:

   ```csharp
   using DooDesch.Repro;
   using UnityEngine;

   public class ReproShotLanguage : MonoBehaviour
   {
       // Call this each time the game language changes.
       public void ApplyLanguage(string language)
       {
           if (language == "de")
           {
               ReproShot.SetFormTexts(new ReproShotFormTexts
               {
                   title = "Problem melden",
                   prompt = "Was ist passiert, und was hast du erwartet?",
                   email = "E-Mail für Rückfragen, kommt ins Ticket (optional)",
                   allowUpload = "Upload erlauben",
                   send = "Senden",
                   save = "Speichern",
                   discard = "Verwerfen",
                   sending = "Wird gesendet...",
                   sent = "Gesendet",
                   notSent = "Nicht gesendet, auf diesem Gerät gespeichert"
               });
           }
           else
           {
               ReproShot.SetFormTexts(null);
           }
       }
   }
   ```

   You now see no compile error in the Console.

3. Call `ApplyLanguage` when the language changes.

   You now see the Console line `[ReproShot] form texts set by the game: Problem melden`. Passing `null` returns to the texts of the settings asset. An empty text field shows the English default.

## Find the lags of a play session

Goal: after each play session, a report of every hitch, freeze and hang, with its time, place and likely cause, as a
GitHub issue. Recording is on by default and needs nothing for the report on disk; the upload uses the GitHub
destination.

### Part 1: Name the place and skip test runs

1. Register a field that names where the player is, with the key of **Session report > Place field** (default `place`):

   ```csharp
   ReproShot.AddField("place", () => currentRoom.name);
   ```

   ReproShot reads it every 2 seconds and once at each hitch. The report then has a per-place table and colored place
   bands in its chart.

2. Skip sessions that are no real play, before the first scene loads:

   ```csharp
   [RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.BeforeSceneLoad)]
   static void SkipTestRuns() =>
       PerfReport.SkipWhen = () => SceneManager.GetActiveScene().name.StartsWith("InitTestScene") ? "test run" : null;
   ```

   You now see `[ReproShot] perf: not recording this session (test run)` in a test run.

### Part 2: Play and look at the note

1. Play for more than a minute (**Session report > Min Session Seconds**), then stop.

   You now see a note in the ReproShot window, for example `3 lags in this session`, with the length of the longest one.
   A session without lags shows no note. The report is on disk in both cases.

2. Click **Show report** in the note, or open **Window > ReproShot > Performance**.

   You now see the summary of Part 3.

3. Optional: choose what happens after each session on this PC. In **Project Settings > ReproShot**, set **After each
   session (this PC)**:

   - **Quiet note**: the note above. This is the default.
   - **Always upload**: every report becomes a GitHub issue with the label `perf-report`, the chart and a zip of the
     report. It sends to a public repository only after you confirmed that repository once.
   - **Nothing**: no note. The report stays on disk.
   - **Open the report window**: a window with the verdict and the buttons **Upload**, **Keep only** and **Discard**.

### Part 3: Read the summary

1. In **Window > ReproShot > Open ReproShot**, click the header of a play session in the list, then **Performance**.

   You now see the summary: a few sentences on how the session ran and what changed against the session before, the
   key numbers with arrows, and a timeline of the frame time. Freezes are red triangles, hitches orange ticks, your
   snapshots white diamonds, places the colored band below.

   ![The summary of a play session: 3 freezes, the timeline of the frame time and where the time went](images/performance.png)

   The first line names the target. Without a headset it is 60 fps, or less when your game or the monitor is slower. Does
   your game aim for 120 or 144 fps? Set **Session report > Screen Target Fps** in the group `Performance report`.

2. Point at the timeline.

   You now see the second under the pointer: the typical and the slowest frame, the main thread, render thread and GPU
   time, and the place. Click a diamond to open that snapshot, click a triangle to find the lag in **Worst moments**.

3. Read **Where the time went** and **Code with the most time**: the causes of the lost time, whether the CPU or the
   GPU was the limit, and the scripts with the most self time. Grey items wait for another thread or belong to the
   Editor.

4. Click **Issue #n** to open the uploaded report, or **Upload as issue** when it was not uploaded.

5. Read **Earlier sessions on this PC**: one bar per session, its height the share of late frames, the number on top
   its freezes. Click a bar to see that session.

   A session without snapshots has no header in the list: open it with **Window > ReproShot > Performance** or with
   **Summary** in the window after Play.

## Validate and export on a build server

Goal: check the project and send snapshots without the Editor open. Each command runs Unity in batch mode.

Replace `Unity` with the full path of your Unity executable. Replace `.` with the path of your project if it is not the current folder.

### Part 1: Validate the project

1. Run this command:

   ```
   Unity -batchmode -quit -projectPath . -executeMethod DooDesch.Repro.Editor.ReproShotCI.Validate -logFile -
   ```

   You now see one log line per check in the form `[ReproShot] check <id>: ok|FAIL|ignored - <state>`. `-logFile -` prints the log to the terminal.

2. Read the last line.

   You now see `[ReproShot] validate passed`, or `[ReproShot] validate failed:` followed by the failed check ids.

3. Read the exit code.

   Exit code 0 means no Required check failed. Exit code 1 means a Required check that is not ignored failed. Fixes never run in this command. The checks are in [setup.md](setup.md). A check that is ignored counts as passed.

### Part 2: Export one snapshot

1. Set the credentials of the destination as environment variables on the build server, for example `REPROSHOT_GITHUB_TOKEN` for GitHub. Set the other values (repository, project, team) in `ProjectSettings/ReproShot.json`, which you commit.

   Result: the batch run finds the values without a window.

2. Run this command:

   ```
   Unity -batchmode -projectPath . -executeMethod DooDesch.Repro.Editor.ReproShotCI.Export -reproShotSink github
   ```

   You now see the log line `[ReproShot] export to GitHub done`, or `failed`.

3. Read the exit code.

   Exit code 0 means the snapshot was sent and recorded in `status.json`. 1 means the send failed, was declined, or was not recorded. 2 means a wrong argument.

Flags of `Export`:

- `-reproShotSink <id>`: the destination. The ids are `discord`, `github`, `slack`, `jira`, `linear`, `trello` and `webhook`.
- `-reproShotDir <folder>`: the snapshot to send. Without it, the newest snapshot is sent.
- `-reproShotAllowPublic`: required to send to a public GitHub repository that the user did not confirm before.
- `-reproShotJiraSite <site>`: required for Jira. The value must equal the site in `ProjectSettings/ReproShot.json`, because a batch machine has no confirmed site.

A snapshot that was already sent to that destination is sent again, with a warning in the log. The window asks first instead.

### Part 3: Export a whole play session

1. Find the session id. Read the field `session` in the `snapshot.json` of a snapshot, or call `list_snapshots` over MCP.

   You now see a 12-character id.

2. Run this command. Do not add `-quit`:

   ```
   Unity -batchmode -projectPath . -executeMethod DooDesch.Repro.Editor.ReproShotCI.ExportSession -reproShotSink github -reproShotSession <session id> -reproShotFill
   ```

   You now see the log line `[ReproShot] export session: N of M snapshots go to GitHub`.

3. Wait until Unity exits.

   Result: ReproShot sends after the start method has finished, so the process must stay open. `-quit` stops it before the send: Unity exits with code 0 and nothing is sent. ReproShot logs a warning when `-quit` is set.

4. Read the exit code.

   Exit code 0 means every selected snapshot was sent. 1 means a snapshot was not sent, none qualified, a snapshot changed after the filter, or the run took longer than ten minutes. A snapshot whose AI fill failed is not sent. 2 means a wrong argument.

Flags of `ExportSession`:

- `-reproShotSink <id>`: the destination, as for `Export`.
- `-reproShotSession <session id>`: send the snapshots of one play session.
- `-reproShotDirs <a;b;c>`: send a list of snapshot folders, separated by semicolons. Folder names count from the snapshot folder. Use this instead of `-reproShotSession`.
- `-reproShotLimit <n>`: send only the first n snapshots. `n` must be above 0.
- `-reproShotFill`: let the AI fill empty titles and descriptions first. This needs an AI provider. Without one, the run exits with 1 before anything is sent.
- `-reproShotTicketAi`: let the AI pick labels and the ticket language for GitHub, Jira, Linear and Trello. Without this flag, tickets are sent as written. This needs an AI provider.
- `-reproShotAllowPublic`: as for `Export`.

The filters of the export panel apply: only snapshots with boxes, not marked Done, and not yet sent to that destination.

## Connect an AI agent over MCP

Goal: Claude Code or Cursor lists snapshots, reads reports and box close-ups, and sets the status of a snapshot.

Requirements:

- Node.js 18 or newer. The server needs no `npm install`.
- Open the Unity project once. The Editor copies the server to `Library/ReproShot/reproshot-mcp.mjs` and writes `Library/ReproShot/mcp.json` next to it.
- After a package update, restart the server in your client.

Every text the server returns passes the redaction of the project. Images are sent as captured. The e-mail a tester typed in the in-game form is never shown to agents. The Editor writes the redaction settings to `Library/ReproShot/mcp.json`. The server opens no port and talks over stdio.

### Claude Code

1. Create the file `.mcp.json` in the Unity project folder. That is the folder that holds `Assets`.

   You now see `.mcp.json` in the folder that contains `Assets`.

2. Paste this JSON into the file:

   ```json
   { "mcpServers": { "reproshot": { "command": "node", "args": ["Library/ReproShot/reproshot-mcp.mjs"] } } }
   ```

   You now see the file saved.

3. Start `claude` in that folder.

   You now see Claude Code start with the server `reproshot` available.

4. Ask: `List my open ReproShot snapshots.`

   You now see the agent call `list_snapshots`. The answer lists snapshots newest first with folder, time, scene, play session, title, note, status, box count and last destination.

To add the server from any folder, run this command with the absolute path of your project:

```
claude mcp add reproshot -- node <project>/Library/ReproShot/reproshot-mcp.mjs
```

### Cursor

1. Create the file `.cursor/mcp.json` in your workspace.

   You now see the file in the folder `.cursor`.

2. Paste this JSON into the file:

   ```json
   { "mcpServers": { "reproshot": { "command": "node", "args": ["${workspaceFolder}/Library/ReproShot/reproshot-mcp.mjs"] } } }
   ```

   You now see the file saved.

3. If the Unity project is a subfolder of the workspace, write the subfolder name before `Library`. Example: `${workspaceFolder}/MyGame/Library/ReproShot/reproshot-mcp.mjs`.

   Result: the path points to the server file.

4. Ask: `List my open ReproShot snapshots.`

   You now see the agent call `list_snapshots`.

### The four tools

- `list_snapshots`: lists snapshots. Filters are `status` (`all`, `open`, `sent`, `done`), `session` (an id or `latest`), `search` and `limit` (default 50).
- `get_snapshot`: reads one snapshot by `folder`. `include` takes `report`, `crops`, `annotated`, `screenshot`, `scene` and `log`. The default is `report` and `crops`.
- `set_status`: sets `open`, `sent` or `done` for an existing snapshot. It writes `status.json` like the window.
- `fetch_issue_snapshot`: downloads the zip that a ReproShot GitHub issue links and unpacks it into the snapshot folder.

### Fetch the snapshot of a GitHub issue

1. Make a GitHub token available as `REPROSHOT_GITHUB_TOKEN`, `GH_TOKEN` or `GITHUB_TOKEN`. Alternatively, log in with `gh auth login`. A private repository needs read access.

   Result: the server reads the token in that order and never logs it.

2. Ask the agent: `Fetch the snapshot of owner/repo#12.` You can also give `https://github.com/owner/repo/issues/12`.

   You now see the agent call `fetch_issue_snapshot`. The zip is unpacked into the snapshot folder.

3. Ask the agent to read the snapshot with `get_snapshot`.

   You now see the report of the downloaded snapshot. A folder that already exists is never overwritten.

Only `fetch_issue_snapshot` talks to GitHub. Every other tool stays on this computer. Zips up to 2 GB are fetched.
