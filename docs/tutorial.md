# Tutorial: your first report in Discord

You play the sample scene, save a snapshot, mark a problem and send it to a Discord channel. Plan for about 10 minutes.

The window `ReproShot: Getting started` leads you through the same three steps and ticks them off. It opens by itself after the import. Closed it halfway? `Window > ReproShot > Getting Started` goes on at the same step.

You need a Discord server on which you may manage webhooks. Your own empty test server is fine. No Discord? Do steps 1 and 2 here, then continue with [GitHub](how-to.md#send-a-snapshot-to-github) or [another destination](how-to.md#guides).

![The start window: step 1 with the button Open sample and play, steps 2 and 3 below](images/start-window-1.png)

## 1. Take a snapshot

1. Look at the first line of the start window. If it names a problem, select `Fix`. If it asks for a restart, select `Restart now`.
2. Select `Open sample and play`.
   Unity imports the Quick Start sample, opens its scene and starts play mode. The first start can take half a minute, and the window says what Unity is doing. Two things are wrong in this storeroom on purpose: the red barrel floats, and one orange crate sinks into the floor.
3. Wait a few seconds, so the video has something to show.
4. Press `F8`.
   A card with the picture appears in the Game view and says **Saved**, and step 1 is ticked off.
5. Stop play mode.

![The Quick Start scene: a storeroom with a floating red barrel and a crate that sinks into the floor](images/quick-start-scene.png)

Nothing happened? See [F8 does nothing](troubleshooting.md#f8-does-nothing).

## 2. Mark what is wrong

1. The ReproShot window opens by itself and shows the picture. Closed it? Select `Show my snapshot` in the start window.
2. Drag a rectangle over the floating barrel.
   A card for box 1 appears on the right. It already names the object: `Floating Barrel`.
3. Type one sentence on the card, for example `Barrel floats above the floor`.

![The ReproShot window: the list of snapshots, the picture with box 1 around the barrel, and the card with the note](images/window.png)

Notes save by themselves. The timeline under the image goes back through the last 15 seconds, and you can draw boxes on those frames too.

## 3. Send it to your team

1. In Discord, open `Edit Channel > Integrations > Webhooks`, create a webhook and copy its URL.
2. Go back to the start window. Discord is already selected in step 3. Paste the URL into the field.
   ReproShot asks Discord whether the address works and posts nothing. The window shows `Works. Posts as` and the name of the webhook.
3. Read the preview under `This is what your team will see`.
4. Select `Send my first ticket`.
   The window says `Your first ticket is out`.

![Step 3 of the start window: the webhook works, and the preview shows the ticket with the marked barrel](images/start-window-3.png)

Your channel now has the note, the marked screenshot, a close-up of the box, the video and `report.md`.

The URL works like a password: anyone who has it can post in your channel. ReproShot keeps it in the keychain of your operating system, never in the project. It counts for this project only, so your next game asks for its own channel.

## From now on

You do not need the start window for the next reports:

1. Press `F8` while you play, as often as you like.
2. Open `Window > ReproShot > Open ReproShot`, select a snapshot, draw a box and type a note.
3. Select `Discord` at the bottom right, check the preview and select `Send`.

## Next steps

- [Send a whole play session at once](how-to.md#send-a-whole-play-session): press `F8` ten times, mark later, send everything with one click.
- [Add your own fields](how-to.md#add-your-own-game-fields): put the level, the seed or the quest step into every snapshot.
- [Create GitHub issues](how-to.md#send-a-snapshot-to-github) or [Jira, Linear and Trello tickets](how-to.md#send-a-snapshot-to-jira-linear-or-trello-beta).
- [Find out why the game stuttered](how-to.md#find-the-lags-of-a-play-session).
- [What a report contains and where it goes](data-and-privacy.md).
