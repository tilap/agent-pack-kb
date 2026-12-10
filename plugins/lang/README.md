# lang

```
/plugin install lang --marketplace tilap/agent-pack-kb
```

A private glossary of foreign-language expressions and their French translation.

## Skills

| Skill                        | Use when                       |
| ---------------------------- | ------------------------------ |
| [lang](skills/lang/SKILL.md) | The user invokes `/lang:lang` |

`lang` runs only when invoked. It checks `list_expressions`, then stores one phrase and its
French translation with `create_expression` (or `update_expression` when that phrase is
already there). It does not create a file.

## MCP client

The client is the `tilap-data` server: Streamable HTTP, `Authorization: Bearer <token>`.
The URL is the site MCP endpoint (`https://<host>/api/mcp`). The token is an `omk_`
token with full access, created in the site back-office. Neither value is stored in this
plugin.

| Host        | Where the person sets the URL and the token                    | Config file |
| ----------- | -------------------------------------------------------------- | ----------- |
| Claude Code | The plugin's configuration dialog (`notes_url`, `notes_token`) | `.mcp.json` |
| Cursor      | Plugins → Configure (`NOTES_URL`, `NOTES_TOKEN`)               | `mcp.json`  |

Storing an expression needs a `full_access` token.

## Privacy

See the [privacy policy](PRIVACY.md): what the plugin sends, and where.
