# ReproShot receiver

Reports from the finished game arrive in your Discord channel or on your Trello board. The receiver is a small script
that you host. The game only knows its address. Your webhook and tokens stay with the receiver, so nobody can read them
out of the game.

```
game  --report-->  receiver (your address)  --message or card-->  Discord, Trello
```

A Discord message or Trello card shows the note, the category, the e-mail address if the tester gave one, the build and
the screenshot. The whole snapshot is attached as a zip, which you open with **Import** in `Window > ReproShot > Open ReproShot`.

## Option A: Cloudflare Workers

You need a Cloudflare account (the free plan is enough to start) and [Node.js](https://nodejs.org) 22.19 or newer. Setup
takes about ten minutes.

1. In Unity, open `Edit > Project Settings > ReproShot`, section **Player builds**, and click **Copy receiver...**. Pick a
   folder outside `Assets`.
2. In Discord, open `Server Settings > Integrations > Webhooks`, create a webhook for your channel and copy its URL.
3. Open a terminal in the copied folder and run:

   ```
   npx wrangler login
   npx wrangler deploy
   npx wrangler secret put DISCORD_WEBHOOK
   ```

   The first command opens your browser. The second prints the address of your receiver, for example
   `https://reproshot-receiver.<your-name>.workers.dev`. The third asks for the webhook URL.
4. Open the address in a browser. It says `Reports go to: Discord`.
5. Paste the address into **Upload URL** in the ReproShot settings and click **Send a test report**. The
   report appears in your channel.

## Option B: your own server

Node.js 22 or newer, no packages to install.

1. Create a file `.env` next to `serve.mjs`:

   ```
   DISCORD_WEBHOOK=https://discord.com/api/webhooks/...
   ```

2. Run `node serve.mjs 8787` and put it behind HTTPS with your web server. For a test on your own PC, the address
   `http://localhost:8787` works without HTTPS.

## Trello

Set these three instead of `DISCORD_WEBHOOK`, or in addition to it:

| Name | Where to find it |
|---|---|
| `TRELLO_KEY` | The API key of your Power-Up at <https://trello.com/apps/admin>, tab **Trello Auth** |
| `TRELLO_TOKEN` | The **Token** link next to that key |
| `TRELLO_LIST` | Open a card of the list, add `.json` to its address and copy `idList` |

With both set, each report goes to both.

## Settings

All settings are secrets or variables with these names. Only one destination is required.

| Name | Default | Meaning |
|---|---|---|
| `REPORT_KEY` | none | When set, the upload URL needs `?key=<value>`. Change it with a new build to stop reports from old builds |
| `MAX_PER_HOUR` | 30 | Reports per hour from one address. Cloudflare runs several copies of the script, so this slows a flood down but is no exact limit |
| `MAX_MB` | 50 | Larger reports are refused |
| `DISCORD_MAX_MB` | 20 | Discord's limit per file. Raise it for a boosted server |
| `TRELLO_MAX_MB` | 10 | Trello's limit per file on the free plan. Raise it on a paid plan |

A zip over the limit goes without the video frames. When it is still too large, the message goes without the zip. To
keep the video, lower **Length (s)** or **Frame width (px)** in the ReproShot settings.

## Good to know

- **Anyone with the game can find the address** and send something to it. They cannot read your channel, your webhook or
  your tokens, and they cannot ping anyone.
- **A failed report is not lost.** The game keeps it on the device and sends it again at the next start.
- **The free Cloudflare plan** allows 100,000 requests a day and 10 ms of computing time per request, with some
  tolerance. If large reports fail with `exceeded CPU` in the Worker's log, lower **Max upload size (MB)**, move to the
  paid plan or use option B.
- **Personal data:** a report can contain an e-mail address and a screenshot. Tell your players where it goes.

## When something does not arrive

| You see | Cause and fix |
|---|---|
| `No destination is set` | The secret is missing. Run `npx wrangler secret put DISCORD_WEBHOOK` again |
| `Discord answered HTTP 404` or `401` | The webhook was deleted or copied incompletely. Create a new one and set the secret again |
| `Trello answered HTTP 401` | Key and token do not belong together. Create the token from the same key |
| `Wrong or missing ?key=` | `REPORT_KEY` is set, but the upload URL has no `?key=<value>` |
| `Too many reports from this address` | `MAX_PER_HOUR` is reached. It counts per address, so testers in one office share it |

`npx wrangler tail` shows each report live. `node test.mjs` checks the script itself without sending anything.

## Format, for your own receiver

One `multipart/form-data` POST. Text parts are UTF-8 and left out when empty.

| Part | Content |
|---|---|
| `id` | Snapshot name |
| `note`, `category`, `email` | What the tester entered |
| `info` | One line: game and version, platform, scene, frame rate, graphics card |
| `preview` | The screenshot as a JPG, at most 1280 pixels wide |
| `snapshot` | The snapshot folder as a zip |

Any 2xx answer means the report arrived, and the game deletes its zip. After 401, 403, 404, 408, 409, 423, 425, 429 and
5xx the game keeps the report and sends it later. After any other 4xx it does not send that report again until the next
start.
