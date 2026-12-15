# tapo-mcp Agent Context

MCP server for TP-Link Tapo cameras and smart plugs.

## Quick Ref

```powershell
uv sync              # install all deps (tapo + pytapo included)
uv run ruff check src/
uv run pytest tests/ -q
just serve           # MCP stdio
just serve-web       # Vite dev on 11103
.\start.ps1          # full stack (backend + frontend)
```

## Ports

| Port | Service |
|------|---------|
| 11102 | Backend (FastAPI + MCP HTTP /mcp) |
| 11103 | Frontend (Vite dev) |

## Key Files

| File | Purpose |
|------|---------|
| `src/tapo_mcp/server.py` | FastMCP server, tool registration |
| `src/tapo_mcp/web_app.py` | FastAPI REST backend |
| `src/tapo_mcp/devices/plug.py` | Tapo smart plug driver (tapo lib) |
| `src/tapo_mcp/devices/camera.py` | Tapo camera driver (pytapo) |
| `src/tapo_mcp/db/timeseries.py` | SQLite time-series for plug energy |


## Fleet rules: line endings and branches

- Line endings are LF only (UTF-8, no BOM); only `.bat` and `.cmd` keep CRLF. The repo's
  `.gitattributes` (`* text=auto eol=lf`) and `.editorconfig` enforce this; do not remove or
  loosen them. If a tool wrote CRLF, convert your own files back to LF before committing, and
  never commit a whole-file line-ending diff.
- One trunk: work on the default branch. Do not leave `agent/*`, feature or WIP branches behind.
  If a risky change needs isolation, use a short-lived branch or worktree, rebase it onto the
  trunk, merge it and delete it before you finish.
- Before pushing, `git fetch` and rebase onto the remote trunk. Never force-push the trunk.
- Full rules: `mcp-central-docs/templates/agent_kit/AGENTS.md` and
  `mcp-central-docs/standards/GIT_AND_GITHUB.md`.
