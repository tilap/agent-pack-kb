# Privacy policy: kb plugin

The plugin is a set of skills and an MCP client configuration. It has no
telemetry and no analytics. Its skills send data only to the destinations below.

## What is sent, and where

| Destination | What is sent | When |
| --- | --- | --- |
| The `tilap-data` server at the URL you set | Your API token, search terms, playbook entries, and any other call your assistant makes to the server's tools | `software-playbook-search` runs on its own before a design or implementation task; the rest runs when you invoke a skill or ask for it |
| Official documentation sites | Web searches and page requests on the topics of the entries under review | `/kb:software-playbook-review` |

## Storage

The server URL and the token are stored by the host (Claude Code or Cursor) in the plugin
configuration, not in the plugin. What the server keeps, and for how long, is decided by
whoever operates the URL you set. The host and its model provider process the conversation
under their own privacy policies.

## Contact

Open an issue on [tilap/agent-pack-kb](https://github.com/tilap/agent-pack-kb/issues).
