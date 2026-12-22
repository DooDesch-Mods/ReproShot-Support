# Third Party Notices

ReproShot contains no third-party code. It depends on Unity packages that Unity installs for you (Input System and
built-in modules), which come under their own Unity licenses.

## Optional external services

ReproShot talks to the services below only when you configure them. Nothing is sent until you enter a key, URL or token
and use the matching button, setting or trigger. Their terms and prices are set by the provider, not by DooDesch.

| Service | Used for | You provide |
|---|---|---|
| Anthropic API | AI suggestions | your own API key |
| OpenAI API | AI suggestions | your own API key |
| Claude Code CLI | AI suggestions | an installed CLI with its own login |
| Codex CLI | AI suggestions | an installed CLI with its own login |
| Discord | posting a snapshot | a webhook URL |
| GitHub | issue with images and report | a repository and a token |
| Slack | posting a snapshot | a webhook URL |
| Jira | creating an issue | site, project and credentials |
| Linear | creating an issue | an API key and a team |
| Trello | creating a card | an API key, token and list |
| Your own webhook | upload of snapshot zips from player builds | an HTTPS endpoint |

Secrets are stored per user (environment variable or EditorPrefs) and are never written into the project or a build.
