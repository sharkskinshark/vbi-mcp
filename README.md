# vbi-mcp

MCP server that exposes [vbi-cli](https://github.com/sharkskinshark/vbi-cli)'s local AI usage data to LLM agents (Claude Code, Claude Desktop). Same data layer as the CLI, served as JSON-schema tools so the LLM doesn't have to parse terminal text.

## Install

```bash
pip install git+https://github.com/sharkskinshark/vbi-mcp.git
```

This pulls `vbi-mcp` and its dependency `vbi-cli` (from GitHub) in one step. After install you have both `vbi` (CLI) and the MCP server module on your PATH.

## Register with Claude Code

```bash
vbi mcp install
```

Auto-detects `~/.claude.json` (Claude Code CLI) or `claude_desktop_config.json` (Claude Desktop) and writes the entry. Restart Claude Code, then ask something like *"what AI tooling is on this machine?"* — the LLM discovers and calls the right vbi tool on its own.

## Tools

| Tool | Purpose | Cost |
| --- | --- | --- |
| `status` | Cached provider records (no sync) | free |
| `inventory` | Tier1 confirmed + tier2 heuristics | ~10s with `heuristics=True` |
| `map_relationships` | Host-first map of apps, CLIs, MCPs | <1s |
| `audit` | Release-safety findings | <1s |
| `runtime_scan` | Duplicate MCP / Node / Python processes | 1-2s |
| `live_snapshot` | One-shot live sync of every provider | 1-3s |
| `export_report` | Sanitized full report | 1-2s |
| `cleanup_plan` | Dry-run cleanup plan (safe) | 1-2s |
| `cleanup_apply` | **Destructive** — terminate older duplicates | 1-2s |

Plus one resource: `vbi://report/latest` — same payload as `export_report` for clients that prefer attaching reports by URI.

## Safety on `cleanup_apply`

`cleanup_apply` is the only destructive tool. Three layers protect against accidents:

1. `confirm=True` is required. Default refuses with a hint to call `cleanup_plan` first.
2. A file lock at `~/.vbi/cleanup.lock` prevents concurrent applies from racing.
3. `groups` accepts fnmatch globs so you can target only safe signatures (e.g. `mcp:*` to spare long-running Node helpers).

Recommended LLM workflow: **always call `cleanup_plan` first**, summarize for the user, then call `cleanup_apply` with the same `groups` filter and `confirm=True` only after the user assents.

## Token cost note

Connecting vbi as MCP adds ~2 KB of tool schemas to every Claude session's system prompt — small but not free. For one-off tasks where you already know which `vbi` command you want, the [CLI](https://github.com/sharkskinshark/vbi-cli) is faster, free, and produces zero LLM context. MCP earns its keep when the LLM needs to chain calls (`runtime_scan` → `cleanup_plan` → `cleanup_apply`) or when you want vbi data inline with a broader conversation.

## Relationship to vbi-cli

This package is a thin LLM-facing wrapper over [vbi-cli](https://github.com/sharkskinshark/vbi-cli)'s public data functions:

- `vbi.runtime_cmd.scan_runtime_processes()` → `runtime_scan` tool
- `vbi.audit.run_audit()` → `audit` tool
- `vbi.inventory.run_inventory()` → `inventory` tool
- `vbi.map_cmd.build_map_relationships()` → `map_relationships` tool
- `vbi.live.collect_live_records()` → `live_snapshot` tool
- `vbi.export_cmd.build_export_report()` → `export_report` tool + resource
- `vbi.runtime_cmd.build_cleanup_plan() / terminate_pid()` → `cleanup_*` tools

All upstream code is pinned to `vbi-cli@main`. New vbi-cli features become available to vbi-mcp users on next install; for stable pinning, fork this repo and pin to a specific tag.

## License

MIT
