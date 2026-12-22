# ReproShot setup checks

The setup window (`Window > ReproShot > Check Setup`) lists the checks in this file. Each check has one section below. The section
name is the check id. The Docs button in a row opens this file in your default app.

## First run

The window **Getting started** opens one time for each user and project, the first time the Editor loads ReproShot. It leads
in three steps to the first ticket: take a snapshot, mark what is wrong, send it. Each step ticks itself off when it happened.

1. Open a Unity project that has the ReproShot package.
   You now see the window **ReproShot: Getting started**. Its first line says that the project is ready, or names the first
   Required check that fails, with its Fix button.
2. To open it again, select `Window > ReproShot > Getting Started`, or **Help > Getting started** in the ReproShot window.
3. To see every check, select `Window > ReproShot > Check Setup`.
   You now see the setup window with a first line: `Everything is set up.`, `1 check needs attention.` or `N checks need attention.`

When the first line is `Everything is set up.` and a capture key is set, it adds `Press <key> in Play mode to save a snapshot.`

ReproShot remembers that the start window opened in the Editor setting `ReproShot.SetupShown.<hash of the Assets path>`, and
its steps in `ReproShot.Start.*`. 
This setting is stored for each user. Batch mode never opens the window.

## How the setup window works

Each row shows one check: a title, one sentence with its state, and buttons.
The window groups the rows under the headings Required, Recommended and Info.

| Group | What a failing check means | Icon |
|---|---|---|
| Required | ReproShot does not work, or data can leave the project. | Red error icon |
| Recommended | Data, privacy or memory is at risk. | Yellow warning icon |
| Info | The row only reports. It never fails. | Grey "i" |

A passing Required or Recommended check shows a green check mark.

The window has these buttons:

- Fix: runs the fix of one row. A row has Fix only when the check fails and a fix exists.
- Fix all: runs every Fix of failing Required and Recommended rows that are not ignored.
- Ignore: marks a failing row as ignored for the whole team. The row stays in the list, dimmed, and shows `Ignored.` before its state. It stores `ignore.<id>` in `ProjectSettings/ReproShot.json`, a file the team commits.
- Unignore: removes the ignore mark of a row.
- Check again: loads `ProjectSettings/ReproShot.json` again and runs all checks. The window also runs all checks each time it gets focus.
- Open Project Settings: opens the Project Settings page (`Edit > Project Settings > ReproShot`).
- Docs: opens this file.

ReproShot never installs packages and never opens web pages from the setup window.
The `Test <destination>` buttons at the end of the window are described under [export-target](#export-target).

## settings-asset

Recommended. Checks that a `ReproShotSettings` asset exists in a `Resources` folder. Without it, ReproShot uses default settings and you cannot change them.

Fix: select Fix. It creates `Assets/ReproShot/Resources/ReproShotSettings.asset`.
You now see the row turn green and the state name the asset path.

## input-handler

Required. Checks `Edit > Project Settings > Player > Other Settings > Active Input Handling`. ReproShot reads the capture key and the VR buttons through the Input System. If only the old Input Manager is active, the capture key and the VR buttons do nothing.

Fix: select Fix. It sets Active Input Handling to Both, so old input code keeps working. Unity applies the setting only after an Editor restart.
You now see a dialog with the buttons Restart now and Later. In batch mode no dialog appears.

If ReproShot cannot read the setting, the row is an Info row and the Console names the reason.

## render-pipeline

Info. Names the active render pipeline: URP, HDRP, Built-in or a custom pipeline. ReproShot is tested with URP, HDRP and Built-in. A custom pipeline is not tested.

Fix: none. The row only reports.

## webgl-video

Recommended. Fails when the active build target is WebGL and the video length is above 0. WebGL cannot read frames back from the GPU, so the video stays empty and uses memory.

Fix: select Fix. It sets `Length (s)` in the group Video replay of the Project Settings page to 0. It creates the settings asset first when there is none.
You now see the row turn green.

## xr-trigger

Info. Reports two facts: whether XR Plug-in Management is in the project, and whether both VR bindings are set. Without XR Plug-in Management the VR trigger has no controller to read. The desktop key still works.

Fix: none. The row only reports.

## trigger-set

Recommended. Fails when the capture binding is empty and the two VR bindings are not both set. Then only `ReproShot.Capture()` called from your code saves a snapshot.

Fix: none. To set a trigger, follow these steps.

1. Open `Edit > Project Settings > ReproShot`.
   You now see the Project Settings page.
2. Open the group Capture and enter a key in `Capture binding`, for example `<Keyboard>/f8`.
   You now see the row turn green after you select Check again.

If your code starts every snapshot, select Ignore on this row.

## release-builds

Recommended. Fails when `Also in release builds` (section Capture) is on. Release builds then save snapshots and keep a video buffer in memory on every player's device. The Editor and development builds always capture.

Fix: none, because this is your choice. To turn it off, clear `Also in release builds` on the Project Settings page. To keep it on, select Ignore.

## gitignore

Recommended. Checks that git ignores the snapshot folder (setting `Snapshot folder`, default `ReproShots`). Snapshots hold screenshots, video frames and logs, which do not belong in the repository.

The check reads the `.gitignore` files from the project folder (the folder that holds `Assets`) up to the git root.

Fix: select Fix. It appends `# ReproShot snapshots` and `/<folder>/` to the `.gitignore` closest to the project. When that file is in a higher folder, the path is relative to that file. When no `.gitignore` exists, it creates one in the project folder. Git then does not commit snapshots.

The check passes when the project is not in a git repository and the project folder has no `.gitignore`.
It does not evaluate negated patterns or wildcards other than `**/`, a trailing `/*` and a trailing `/**`. For such setups, select Ignore.

## usersettings-gitignore

Recommended. Runs the test of [gitignore](#gitignore) for the folder `UserSettings`. ReproShot keeps your personal values in `UserSettings/ReproShot.json`: AI provider, model, effort, automatic suggestions, preview before sending, Jira e-mail and the keychain switch. If this file is committed, its values apply to every user who pulls it.

The `.gitignore` line from Unity's template, `/[Uu]ser[Ss]ettings/`, counts as passing.

Fix: select Fix. It appends `# Unity user settings` and `/UserSettings/` to the closest `.gitignore`. Git then does not commit your personal file.

## upload-url

Required. Checks the `Upload URL` field (group Player builds). The check fails when the URL is a Discord or Slack webhook, or when it does not start with `https://`. Plain `http` is allowed for `localhost`, `127.0.0.1` and `::1`.

Every build stores the URL. Anyone with the build can send data to it. A webhook in this field lets anyone read it from the build and write into your channel. Plain HTTP sends snapshots unencrypted.

Fix for a failing URL:

1. Select Fix.
   You now see a dialog that asks `Clear the upload URL?`.
2. Select Clear. Builds then keep snapshots on the player's device.
   You now see the row turn green.
3. Optional: enter the address of a receiver in the `Upload URL` field. `Copy receiver...` below the field gives you a ready-made one for Discord and Trello, see [how-to.md](how-to.md#let-testers-report-from-a-development-build).
   You now see the field with your address.

A `localhost` URL passes in the Editor and in Windows, macOS and Linux standalone builds.
For every other build target, such as Android, iOS or WebGL, the row is a Recommended row that fails, because on a device `localhost` is the device itself. This case has no Fix. Change the field by hand.

A build with a failing URL logs a warning. The warning never stops the build. If you select Ignore on this row, the build does not log the warning.

## team-secrets

Required. Fails when a value in `ProjectSettings/ReproShot.json` looks like a token or a webhook URL. Everyone with the repository can read this file, because the team commits it.

The check uses the token and webhook patterns of the redactor:

- bearer and basic authorization values
- `sk-`, `gh*_`, `github_pat_` and `xox*` tokens
- Atlassian, Linear, GitLab, Stripe, AWS and Google keys
- Trello key and token values
- JWT and Discord bot tokens
- Discord and Slack webhook URLs

A match of `Bearer` or `Basic` followed only by letters counts as normal text and does not fail.

Fix: none. Do these steps.

1. Open `ProjectSettings/ReproShot.json` and delete the line with the value. The row names the key.
   You now see the file without the value.
2. Create a new token at the provider and delete the old token there, because the old token is in the git history.
   You now have a new token.
3. Enter the new token on the Project Settings page. With `Secrets in the keychain` on, ReproShot stores it in your keychain.
   You now see the row turn green after you select Check again.

## secret-storage

Recommended. Fails when ReproShot stores your tokens, keys and webhook URLs in EditorPrefs as plain text. That happens when `Secrets in the keychain` (section Secrets) is off, or when the keychain is not available. Any program of your user account can read EditorPrefs.

ReproShot uses the Windows Credential Manager, the macOS Keychain (`security`) or the Secret Service on Linux (`secret-tool`).

Fix: select Fix when the switch is off and a keychain is available. It turns on `Secrets in the keychain`. ReproShot moves a secret that is still in EditorPrefs into the keychain the first time it reads that secret.
If the keychain is not available, the row has no Fix. On Linux, install `secret-tool`.

## memory

Recommended. Fails when the active build target is Android (Quest and phones) and the estimated video buffer is above 40 MB. The estimate is the one on the Project Settings page: frames, times width, times height (16:9), times a JPG size per pixel that depends on the quality.

Fix: select Fix. It halves `Frame width (px)` in the group Video replay, to a minimum of 480. The row has no Fix when the width is already 480 or less. Then lower `Length (s)` or `Frame rate (fps)` by hand.

## export-target

Info. Names the destinations that can send now. It also names AI suggestions when an AI provider is ready.

ReproShot reads webhook URLs, tokens and keys in this order:

1. An environment variable, for example `REPROSHOT_DISCORD_WEBHOOK` or `REPROSHOT_GITHUB_TOKEN`.
2. The OS keychain.
3. EditorPrefs.

GitHub also accepts the token of a logged-in GitHub CLI (`gh auth token`). ReproShot never stores or logs that token.
Team values such as `github.repo` come from `ProjectSettings/ReproShot.json`.

The row lists a configured destination that cannot send yet as not ready, with the reason. Jira is an example before its site is confirmed.
When no destination is configured, snapshots stay on your computer. This is allowed.

Fix: none. To check a destination, select the button `Test <destination>` at the end of the setup window.
You now see the result of the test as one line next to the button.

## privacy

Recommended when it fails, Info when it passes. The check fails in two cases: redaction is off, or redaction is on and no pattern is set.

- Redaction off: logs, notes and custom fields keep e-mail addresses, tokens and API keys.
- No pattern set: ReproShot hides only your home folder.

ReproShot hides your home folder (as `~`) in both cases.

Redaction changes text only. Screenshots, video frames and `clip.mp4` are saved as captured. Text you type in the ReproShot window after the capture is saved unchanged in `marks.json` and `report.md`. Each destination cleans the text when it sends the ticket.

Fix: none. Open the Project Settings page, section Privacy, and turn on `Redact sensitive data`. Or select Ignore.

## state-fields

Info. Checks whether a script under `Assets` calls `ReproShot.AddField`. Scripts in the imported ReproShot samples do not count. When no script calls it, the row suggests adding game state, such as the level, the mode or a quest step.

Fix: none. The row never blocks anything.

## CI

This section runs the checks on a build server. `<path>` is the project folder, the folder that holds `Assets`.

1. Run this command.

   ```
   Unity -batchmode -quit -projectPath <path> -executeMethod DooDesch.Repro.Editor.ReproShotCI.Validate -logFile -
   ```

   `-logFile -` prints the Unity log to the terminal.
   You now see one line per check: `[ReproShot] check <id>: ok|FAIL|ignored - <state>`.

2. Read the exit code.
   You now see exit code 1 when a Required check fails that is not ignored. Otherwise you see exit code 0.

Fixes never run in CI.
