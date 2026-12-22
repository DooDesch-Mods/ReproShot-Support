# Remove ReproShot

ReproShot changes no scene, no prefab and no build setting of yours, with one exception: its setup window may have set `Active Input Handling` to `Both`, see step 4.

## 1. Remove tokens and keys

Do this while ReproShot is still installed, because then the settings page removes them for you. If you use ReproShot in another project, keep the tokens and API keys, because all projects of your user account share them. The webhook addresses belong to this project only.

1. Open `Edit > Project Settings > ReproShot`.
2. Open every destination that says `set up` and the group `AI suggestions`, and empty every token, key and webhook field.
3. Delete the token or webhook at the service too: in Discord under `Server Settings > Integrations > Webhooks`, in GitHub under `Settings > Developer settings`.

ReproShot is already gone? Then delete the entries by hand:

| System | Where |
|---|---|
| Windows | `Credential Manager > Windows Credentials`, every entry that starts with `ReproShot:` |
| macOS | `Keychain Access`, search for `ReproShot` |
| Linux | Your keyring app, for example `Passwords and Keys`, search for `ReproShot` |

## 2. Remove your calls

Do this before step 3, or the project does not compile afterwards.

1. Search your scripts for `DooDesch.Repro` and remove the calls, for example `ReproShot.AddField` or `ReproShot.Capture`.
2. If one of your `.asmdef` files references `DooDesch.ReproShot`, remove that reference.

## 3. Remove the package

1. Open `Window > Package Manager`, select `In Project`, select ReproShot and select Remove.
   If ReproShot sits as a folder in `Packages/com.doodesch.reproshot`, close Unity and delete that folder instead.
2. Delete `Assets/Samples/ReproShot` if you imported the sample.

The Input System package stays. Remove it only when nothing else in the project uses it.

## 4. Remove files and settings

All of these are optional. Without ReproShot they do nothing.

| Path | What it is |
|---|---|
| `Assets/ReproShot` | The settings file |
| `ProjectSettings/ReproShot.json` | Settings of the team |
| `UserSettings/ReproShot.json` | Your own settings |
| `Library/ReproShot` | Cache, send reports and the MCP server |
| `ReproShots`, next to `Assets` | **Your snapshots and performance reports.** Keep the folder if you still need them |
| `.gitignore` | The lines under `# ReproShot snapshots` |
| `.mcp.json`, `.cursor/mcp.json` | The entry `reproshot`, if you connected an AI agent |

- `Active Input Handling`: change it back under `Project Settings > Player > Other Settings` if your game uses only one input system.
- GitHub: the images of your issues are on the branch `reproshot-media`, the zips in the release `reproshot-snapshots`. If you delete them, the images and links in the old issues stop working.
- On test devices: snapshots are in the folder `ReproShots` inside `Application.persistentDataPath`. Uninstalling the game does not remove that folder on every platform, for example not on Windows.

## Install a clean copy

If an update went wrong, do step 3, close Unity, delete `Library/ReproShot`, open the project and import ReproShot again. Your settings and snapshots stay.
