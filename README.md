# vbi-mcp/Visual Budget Inspection
Local-first MCP server for AI tooling inspection. Exposes [vbi-cli](https://github.com/sharkskinshark/vbi-cli)'s data layer to LLM agents (Claude Code, Claude Desktop) as JSON-schema tools, so the LLM can answer questions about your machine's AI footprint directly instead of parsing terminal text. Reads local usage records that AI CLIs already write; credential values, prompts, and message bodies are not extracted, and provider APIs are not called for usage collection.

## Introduction

AI tooling quickly becomes hard to track: different assistants have their own CLIs, MCP servers, connectors, editor extensions, accounts, usage limits, reset windows, and billing signals. It is easy to forget what is installed, which tool is connected where, and which quota or plan is currently shaping your work.

vbi-mcp lets your LLM agent inspect that sprawl directly. Instead of switching to a terminal and remembering which `vbi` subcommand to run, you ask the LLM a natural-language question — *"what's running on this machine?"*, *"are there duplicate MCP processes I should clean up?"*, *"give me a sanitized usage report"* — and it discovers the right tool, calls it, and weaves the result into the conversation.

The `cleanup_apply` tool also helps you keep a fresh machine status: it scans for duplicate MCP, Node, and Python runtime processes that AI clients leave behind across sessions, and can stop the older copies on demand so resident memory and PID count stay in check. The LLM is expected to call `cleanup_plan` first, summarize for you, and only invoke `cleanup_apply` after you assent.

Example map output from `map_relationships`:

```text
machine
├─ Claude Code
│  ├─ CLI: claude
│  └─ MCP: filesystem, github
├─ Codex CLI
│  ├─ CLI: codex
│  └─ MCP: configured servers
├─ VS Code
│  └─ Extensions: ChatGPT, Copilot
└─ Connectors
   ├─ GitHub
   └─ Google Drive
```

## Purpose

vbi-mcp is for developers already using Claude Code or Claude Desktop who want their LLM agent to inspect local AI usage on demand — before plan, context, rate-limit, or budget surprises hit, or when several AI tools are competing for attention on the same machine.

Because the same data layer powers `vbi-cli` (terminal) and `vbi-mcp` (LLM agents), reports are consistent across both surfaces. A `cleanup_plan` shown by the LLM is the same plan you'd see from `vbi cleanup` on the CLI.

The `export_report` tool and the matching `vbi://report/latest` MCP resource return sanitized JSON, so vbi-mcp can also feed broader LLM workflows that decide when to pause, resume, switch tools, or schedule work around token, context, rate-limit, and reset-time windows.

vbi-mcp is designed to use very little machine resource: the server is a Python process spawned by your MCP client (Claude Code), idles between requests, stores small JSON cache records, and does not run a background service. `status` reads cache only; `live_snapshot`, `runtime_scan`, and `audit` scan local files, so their cost depends on how much local CLI history exists.

### When to prefer the CLI over MCP

If you already know which `vbi` command you want, the [CLI](https://github.com/sharkskinshark/vbi-cli) is faster, free, and produces zero LLM context. MCP earns its keep when the LLM needs to chain calls (`runtime_scan` → `cleanup_plan` → `cleanup_apply`) or when you want vbi data inline with a broader conversation. Connecting vbi as MCP adds ~2 KB of tool schemas to every Claude session's system prompt — small but not free.

## Install

Requires Python 3.10+.

```bash
pip install git+https://github.com/sharkskinshark/vbi-mcp.git
```

This pulls `vbi-mcp` and its dependency `vbi-cli` (from GitHub) in one step. After install you have both `vbi` (CLI) and the MCP server module available.

## Register with Claude Code

```bash
vbi mcp install
```

Auto-detects `~/.claude.json` (Claude Code CLI) or `claude_desktop_config.json` (Claude Desktop) and writes the `mcpServers.vbi` entry. Restart your MCP client, then ask something like *"what AI tooling is on this machine?"* — the LLM discovers and calls the right vbi tool on its own.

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

### Safety on `cleanup_apply`

`cleanup_apply` is the only destructive tool. Three layers protect against accidents:

1. `confirm=True` is required. Default refuses with a hint to call `cleanup_plan` first.
2. A file lock at `~/.vbi/cleanup.lock` prevents concurrent applies from racing.
3. `groups` accepts fnmatch globs so you can target only safe signatures (e.g. `mcp:*` to spare long-running Node helpers).

Recommended LLM workflow: **always call `cleanup_plan` first**, summarize for the user, then call `cleanup_apply` with the same `groups` filter and `confirm=True` only after the user assents.

## Supported providers

The same providers as vbi-cli — vbi-mcp surfaces the same data over MCP:

| Provider | What's exposed | Trigger required |
| --- | --- | --- |
| **Antigravity** (Google AI Pro/Ultra) | Plan, AI credits, monthly subscription requests, hourly rate-limit, Month reset | None — extension auto-writes SQLite + cloudcode.log |
| **Claude Code** | Tokens today, cost (estimated), sessions, hourly spark, 5h + Week reset | 5h/Week reset values require running `/usage` inside Claude Code |
| **Codex CLI** (ChatGPT Plus/Pro) | Context tokens vs window, plan, subscription expiry, 5h + Week reset, quota % | None — every API call writes `rate_limits` to session JSONL |
| **Gemini CLI** | Session count today | No quota data — Gemini CLI doesn't log token usage locally |
| **OpenCode** | Session counts and configured provider names | No token/quota data — credential values are not read |

## Limits

- Gemini CLI does not expose local token/quota data, so `vbi` reports session activity only.
- Claude Code 5h / Week reset values require running `/usage` inside Claude Code first.
- Cost values derived from local usage records are estimates, not official billing.
- MCP tool calls add tokens to your LLM session — see *When to prefer the CLI over MCP* above.

## Privacy

- Tools read local files and write only VBI-owned cache records under `~/.vbi/cache/`.
- Credential values are not extracted. Some adapters may read non-secret metadata from local auth files, such as `auth.json` JWT body claims for plan/expiry; signing keys and token values are not used or returned.
- No transcript content, no message bodies, no prompts are exposed.
- No provider API calls are made for usage collection.
- The `export_report` tool and `vbi://report/latest` resource sanitize home-directory paths to `~/...` before returning content.
- The MCP server itself does not phone home; it only responds to tool calls from the local MCP client (Claude Code, Claude Desktop) over stdio.

## Disclaimer

vbi-mcp is provided as-is, without warranty. It surfaces best-effort local usage signals and estimates; it is not an official billing, quota, security, or compliance authority.

LLM agents acting on vbi-mcp output must still defer to the user before executing any action — especially `cleanup_apply`, which can stop processes that other tools (IDEs, browsers, dev servers) depend on. The agent should call `cleanup_plan` first, surface what would be killed, and wait for user confirmation.

Users are responsible for reviewing exported reports before sharing them, securing their own machine and home directory, and deciding how to use any automation built on top of vbi-mcp tool output.

vbi-mcp should not be used as the sole control for high-risk, financial, security-critical, or production automation decisions.

## Attribution

vbi-mcp is the MCP wrapper for vbi-cli, which was originally created by CLUSTER & Associates. Forks and modified versions should preserve the original copyright and license notice, and should not imply that modified versions are the original upstream project unless they are released by the original maintainers.

## Data Contract

Each adapter has a strict documented contract about what is automatic vs. trigger-required. The contract is enforced in code: adapters do not probe provider APIs to fill gaps, and missing data is surfaced honestly with a hint when a manual trigger is required. vbi-mcp inherits this contract directly from vbi-cli — the JSON returned by `status`, `inventory`, `live_snapshot`, and `export_report` follows the same schema and honesty guarantees as the CLI's `vbi status`, `vbi inventory`, etc.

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
