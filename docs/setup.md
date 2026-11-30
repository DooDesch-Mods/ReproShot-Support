# ReproShot setup checks

`Window > ReproShot Setup` lists every check below, grouped by severity, with its state in one sentence. Required
checks break ReproShot when they fail, Recommended checks cost data or privacy, Info checks only report and show a
neutral "i". A row that needs attention says what Fix does; Fix all runs every fix of failing Required and Recommended
checks that are not ignored. Only rows that need attention have Ignore; it stores `ignore.<id>` in
`ProjectSettings/ReproShot.json`, so the choice holds for the whole team. ReproShot never installs packages or opens web
pages by itself.

## settings-asset

Recommended. Checks for a `ReproShotSettings` asset in a Resources folder. Without one, ReproShot runs with the
defaults and nothing can be changed. Fix creates `Assets/ReproShot/Resources/ReproShotSettings.asset`.

## input-handler

Required. Checks Player Settings > Other Settings > Active Input Handling. ReproShot's triggers are Input System
actions, so with "Input Manager (Old)" only, F8 and the VR buttons never save a snapshot. Fix sets it to Both, which
keeps old input code working, and offers to restart the Editor: Unity applies this setting only after a restart. When
the setting cannot be read, the check shows as Info and the Console names the reason.

## render-pipeline

Info. Names the active render pipeline: URP, HDRP, Built-in or a custom one. ReproShot is tested with URP, HDRP and
Built-in in Unity 6; a custom pipeline is expected to work but is not tested.

## webgl-video

Recommended. Fails when the active build target is WebGL and the video length is above 0. WebGL has no
AsyncGPUReadback, so the video of the last seconds stays empty there and only costs memory. Fix sets the video length
to 0 in the settings asset and creates the asset first when there is none.

## xr-trigger

Info. Reports whether XR Plug-in Management is in the project and whether both VR bindings are set. Without an XR
plug-in the VR trigger has no controller to read and is unused; the desktop key still works.

## trigger-set

Recommended. Fails when the desktop binding and both VR bindings are empty. Then only `ReproShot.Capture()` from code
saves a snapshot. There is no fix; set a binding in Project Settings > ReproShot or ignore the check when code triggers
are intended.

## release-builds

Recommended. Fails when "Also in release builds" is on. Release builds then record all the time and keep a video
buffer in memory. This is a choice, so there is no fix; ignore the check when it is intended.

## gitignore

Recommended. Looks at the `.gitignore` files from the project root (the folder above `Assets`) up to the git root and
fails when none ignores the snapshot folder (setting Snapshot folder, default `ReproShots`). Snapshots hold screenshots,
video frames and logs, which do not belong in the repository. Fix appends `# ReproShot snapshots` and
`/<folderName>/` to the `.gitignore` closest to the project, with the path relative to that file when it sits higher
up, and creates one at the project root when there is none. Outside a git repository the check passes. Negated and
wildcard patterns other than `**/` and trailing `/*` are not evaluated; ignore the check for such setups.

## upload-url

Required. Fails when the upload URL is set and is not HTTPS, or when it is a Discord or Slack webhook. The URL is
embedded in the build, so anyone with the build can post to it; a webhook there lets anyone write into your channel,
and plain HTTP sends snapshots unencrypted. Use an endpoint of your own that accepts the zip. Fix clears the field
after a confirmation dialog.

## memory

Recommended. Fails when the active build target is Android (Quest and phones) and the video buffer estimate is over
40 MB. The estimate is the one in Project Settings: frames times width times height (16:9) times a JPG size per pixel
by quality. Fix halves the video width, down to 480 pixels at least.

## export-target

Info. Names the configured destinations: Discord webhook, GitHub repo and token, and an AI provider. Webhook and token
come from the environment variables `REPROSHOT_DISCORD_WEBHOOK` and `REPROSHOT_GITHUB_TOKEN` or from this user's
EditorPrefs; the GitHub repo from EditorPrefs or the team setting `github.repo`. With none, snapshots stay local,
which is fine. "Test destinations" at the end of the wizard tests each configured destination.

## privacy

Info while redaction is on; Recommended when it is off. With redaction off, logs, notes and custom fields are written
as they are, including e-mail addresses, tokens and paths. There is no fix; turn it on in the settings asset or ignore
the check.

## First run

The first time the Editor loads ReproShot in a project, the setup wizard opens by itself once and logs
`[ReproShot] first start in this project: opening Window > ReproShot Setup`. The flag is stored per user in
EditorPrefs under `ReproShot.SetupShown.<hash of the Assets path>`; batch mode never opens it. Open it again under
`Window > ReproShot Setup`.

## CI

Run the checks on a build server:

```
Unity -batchmode -quit -projectPath <path> -executeMethod DooDesch.Repro.Editor.ReproShotCI.Validate -logFile -
```

Each check logs `[ReproShot] check <id>: ok|FAIL|ignored - <state>`. Unity exits with 1 when a Required check fails
that is not ignored, else with 0. Fixes never run in CI.
