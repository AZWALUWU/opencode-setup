# opencode-setup

My personal [OpenCode](https://opencode.ai) configuration: MCP servers, memory plugin, and custom skills.

## Contents

| Path | Description |
|------|-------------|
| `opencode.jsonc` | Global config — MCP servers (playwright, obsidian, github, context7), `MEMORY.md` instructions, and plugins |
| `AGENTS.md` | Global agent instructions — when to read memory, when to write it |
| `plugins/obsidian-memory/` | Summarizes each session into the Obsidian vault 30 seconds after the last turn |
| `skills/` | Custom skills: apple-design, explainer-default, explainer-engaging, lemo-opuscar, logo-design, motion-broll, privacy-policy, video-shotcraft, antislop (6 variants) |

## Restore

```bash
git clone git@github.com:AZWALUWU/opencode-setup.git
cp opencode-setup/opencode.jsonc opencode-setup/AGENTS.md ~/.config/opencode/
cp -r opencode-setup/skills opencode-setup/plugins ~/.config/opencode/
mkdir -p ~/vault/Memory/Sessions
```

The ponytail plugin is installed from npm by OpenCode — no vendored copy needed.

## Memory system

- Expects the Obsidian vault at `/home/aza/vault` with vault id `notes` (see the `obsidian` MCP entry).
- `MEMORY.md` lives in the vault root and is loaded into every session via `instructions`. It is personal data and is intentionally not tracked here; create one on a new machine.
- The plugin listens for session execution events, waits 30 seconds, then asks the session's model for a summary. It writes one note per session to `Memory/Sessions/`.
- Summaries contain: ringkasan, keinginan user, yang dikerjakan, fakta/preferensi menetap, ilmu penting, tindak lanjut.
- Only user and assistant text is summarized; tool output and reasoning are not stored.

## GitHub MCP token

The current config reads the token from a file:

```bash
printf '%s' 'ghp_...' > ~/.config/opencode/github-mcp-token
chmod 600 ~/.config/opencode/github-mcp-token
```

Alternatively, change the `Authorization` header in `opencode.jsonc` to use an environment variable and export it in the shell/service:

```jsonc
"Authorization": "Bearer {env:GITHUB_MCP_TOKEN}"
```

Use a fine-grained token with read access to the repos you want the agent to see.

## Notes

- Paths in `opencode.jsonc`, `AGENTS.md`, and the plugin are absolute and specific to my machine (`/home/aza/...`). Adjust them after cloning.
- `service.json` (local service password), auth files, the GitHub token file, session database, logs, `node_modules`, and the OpenCode binary are intentionally not tracked. See `.gitignore`.
- Third-party skills keep their original licenses; `video-shotcraft` includes its own `LICENSE`.
