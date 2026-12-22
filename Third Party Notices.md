# Third Party Notices

ReproShot contains no third-party code, fonts, icons, images or sounds. It depends on Unity packages that Unity installs for you (Input System and
built-in modules), which come under their own Unity licenses.

## Optional external services

ReproShot talks to the services below only when you configure them. Nothing is sent until you enter a key, URL or token
and use the matching button, setting or trigger. Their terms and prices are set by the provider, not by DooDesch: you need
your own account there, and the provider bills you for what you use. ReproShot works without any of them.

| Service | Used for | You provide |
|---|---|---|
| Anthropic API | AI suggestions | your own API key |
| OpenAI API | AI suggestions | your own API key |
| Claude Code CLI | AI suggestions | an installed CLI with its own login |
| Codex CLI | AI suggestions | an installed CLI with its own login |
| Discord | posting a snapshot | a webhook URL |
| GitHub | issue with images and report | a repository and a token |
| Slack | posting a snapshot | a webhook URL, or a bot token and channel for images |
| Jira | creating an issue | site, project and credentials |
| Linear | creating an issue | an API key and a team |
| Trello | creating a card | an API key, token and list |
| Cloudflare Workers, or any host with Node.js | running the optional receiver for reports from player builds | your own account or server |
| Your own webhook | upload of snapshot zips from player builds | an HTTPS endpoint |

The command line tools (Claude Code, Codex, and the GitHub CLI for its login) are not part of this package and not needed
for it. ReproShot only uses them when you installed them yourself.

## How keys are stored

ReproShot reads a key, token or webhook URL from an environment variable first, then from the keychain of your operating
system (Windows Credential Manager, macOS Keychain, Secret Service). Where no keychain is available it uses EditorPrefs,
which is plain text, and says so in Project Settings. Keys are stored per user and never written into the project or a
build.

## What happens with your data

Snapshots go from your machine straight to the services you set up, and only to do what you asked for. DooDesch runs no
server for them, receives no data and trains no AI model with it. What the provider does with a request is set by its own
terms.

## AI used to make ReproShot

Parts of ReproShot's code, tests and documentation were written with the help of Claude (Anthropic).
