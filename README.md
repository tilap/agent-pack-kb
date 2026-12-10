# agent-pack-kb

A marketplace of [Claude Code](https://code.claude.com) and [Cursor](https://cursor.com)
plugins for personal knowledge bases, one plugin per domain: a software playbook built
while developing, and foreign languages.

Every plugin ships as a single source shared by both tools — see
[HOWTO.md](HOWTO.md) for how that works and how to add to it.

## Plugins

| Plugin | Purpose |
| --- | --- |
| [kb](plugins/kb) | Software playbook: store, search and re-verify how-tos and practices, through the tilap-data MCP |
| [lang](plugins/lang) | Private glossary of foreign-language expressions, through the tilap-data MCP |

## Install

### Claude Code

Register this repository as a marketplace, then enable the plugins you want:

```bash
claude plugin marketplace add tilap/agent-pack-kb
claude plugin install kb@agent-pack-kb
claude plugin install lang@agent-pack-kb
```

To enable a plugin for every project on one machine, run the commands above once; they
write to `~/.claude/settings.json`. To enable a plugin for one project only — so anyone
who clones it gets the same tools — run the install with `--scope project` instead and
commit the `.claude/settings.json` it writes:

```bash
claude plugin marketplace add tilap/agent-pack-kb --scope project
claude plugin install kb@agent-pack-kb --scope project
claude plugin install lang@agent-pack-kb --scope project
```

This repository is public: installing from it needs no collaborator access.

### Cursor

Each plugin ships a `.cursor-plugin/plugin.json` beside its Claude Code manifest. Add a
plugin from Cursor's plugin manager by pointing it at `plugins/<name>/`.

### agent-deck

```sh
npx @toolmesh/agent-deck add tilap/agent-pack-kb@kb
```

## Repository layout and contributing

See [HOWTO.md](HOWTO.md) for structure, the full **create / change / remove / release**
workflow (including developing against a local clone), and the compatibility rules that
keep every plugin working on both Claude Code and Cursor. See [AGENTS.md](AGENTS.md) for
the rules an AI agent must follow when working in this repository.

## License

[MIT](LICENSE) © 2026 Julien La Vinh
