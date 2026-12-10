# kb

```
/plugin install kb --marketplace tilap/agent-pack-kb
```

A software playbook: how-tos and proven practices learned while developing, such as
how to make a Next app multilingual or how to build a high-performance API with Hono.
Install it in the project where the work happens, not in the site that stores the
playbook.

## Skills

| Skill                                                          | Use when                                     |
| -------------------------------------------------------------- | -------------------------------------------- |
| [software-playbook](skills/software-playbook/SKILL.md)               | The user invokes `/kb:software-playbook`          |
| [software-playbook-search](skills/software-playbook-search/SKILL.md) | Before designing or implementing a topic     |
| [software-playbook-review](skills/software-playbook-review/SKILL.md) | The user invokes `/kb:software-playbook-review` |

`software-playbook` runs only when invoked. It checks the index with `list_knowledge`, then
writes one entry (`create_knowledge`, or `update_knowledge` when one already covers the
decision). New entries stay `draft` until the user approves activating them.

`software-playbook-search` is the only skill that runs on its own. Before a design or
implementation topic it calls `list_knowledge` then `get_knowledge`, applies the matching
entries as the default, and flags a deviation instead of forcing the rule. It is read-only.

`software-playbook-review` runs only when invoked. It takes the oldest `active` entries not
verified for 90 days (`list_knowledge` with `notVerifiedSinceDays`, at most 5 per run),
checks their facts against official sources, and reports each as `current`, `needs-update`
or `deprecate` with a source link per claim. A claim without a source is listed as
unverified, never proposed. Nothing is written before the owner approves that entry; then
`update_knowledge` sets the changes, `verifiedAt` and `status: active`.
`/kb:software-playbook-review [slug | stack | --older-than <days>]` is the entry point. It
does not create entries: gaps are only listed.

## MCP client

The client is the `tilap-data` server: Streamable HTTP, `Authorization: Bearer <token>`.
The URL is the site MCP endpoint (`https://<host>/api/mcp`). The token is an `omk_`
token with full access, created in the site back-office. Neither value is stored in this
plugin.

| Host        | Where the person sets the URL and the token                    | Config file |
| ----------- | -------------------------------------------------------------- | ----------- |
| Claude Code | The plugin's configuration dialog (`notes_url`, `notes_token`) | `.mcp.json` |
| Cursor      | Plugins → Configure (`NOTES_URL`, `NOTES_TOKEN`)               | `mcp.json`  |

A `read_only` token can search and read. Storing an entry needs `full_access`.

## Privacy

See the [privacy policy](PRIVACY.md): what the plugin sends, and where.
