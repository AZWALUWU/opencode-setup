# opencode-setup

My personal [OpenCode](https://opencode.ai) configuration: MCP servers, plugin, and custom skills.

## Contents

| Path | Description |
|------|-------------|
| `opencode.json` | Global config — MCP servers (playwright, obsidian, github, context7) and the `@dietrichgebert/ponytail` plugin |
| `skills/` | Custom skills: apple-design, explainer-default, explainer-engaging, lemo-opuscar, logo-design, motion-broll, privacy-policy, video-shotcraft |

## Restore

```bash
git clone git@github.com:AZWALUWU/opencode-setup.git
cp -r opencode-setup/opencode.json opencode-setup/skills ~/.config/opencode/
```

The ponytail plugin is installed from npm by OpenCode — no vendored copy needed.

## Required environment variable

The GitHub MCP server needs a personal access token:

```bash
export GITHUB_MCP_TOKEN="ghp_..."
```

Use a fine-grained token with read access to the repos you want the agent to see. OpenCode expands `{env:GITHUB_MCP_TOKEN}` at runtime.

## Notes

- Paths in `opencode.json` are absolute and specific to my machine (`/home/aza/...`, vault at `/home/aza/vault`). Adjust them after cloning.
- `service.json` (local service password), auth files, session database, logs and the OpenCode binary are intentionally not tracked. See `.gitignore`.
- Third-party skills keep their original licenses; `video-shotcraft` includes its own `LICENSE`.
