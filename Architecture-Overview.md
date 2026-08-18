# Architecture Overview

The full write-up is [`docs/architecture.md`](https://github.com/blpsoares/agentistics/blob/main/docs/architecture.md);
this page is the map. agentistics is a Bun monorepo:

```
packages/
  core/     (@agentistics/core)   — shared types, pricing, formatters, i18n, otel helpers
  server/   (@agentistics/server) — Bun HTTP server, CLI (agentop), otel-watcher, scripts
  web/      (@agentistics/web)    — React + Vite frontend
  mcp/      (@agentistics/mcp)    — MCP server, publishable to npm standalone
  tui/      (@agentistics/tui)    — Ink (React) terminal dashboard + the `agentop` control center
  desktop/                        — Tauri v2 Windows installer (spawns agentop as sidecar)
```

## Data flow

```
~/.claude/ (and the equivalent dir per harness)
  → packages/server/server/data.ts        (buildApiResponse — main orchestrator)
  → packages/server/server/agent-metrics.ts
  → /api/data → useData() → useDerivedStats() → React components
```

`stats-cache.json` is **Claude-Code-only** — every other harness, and every cross-machine/team
aggregate, is computed by summing individual sessions. This single rule shows up across the whole
codebase (see `CLAUDE.md`'s "Multi-harness tracking" section for the long version) — get it wrong
in a new surface and a harness silently under- or over-counts.

## Team mode

One machine can act as a **central**, aggregating metrics pushed by **member** machines over
HTTPS — members push computed aggregates only, never raw chat content. See
[the architecture doc](https://github.com/blpsoares/agentistics/blob/main/docs/architecture.md#team-mode)
and [the security model](https://github.com/blpsoares/agentistics/blob/main/docs/security.md).

## Where to go deeper

- [Multi-Harness Support](Multi-Harness-Support) — the adapter model, capability matrix
- [Harness contract](https://github.com/blpsoares/agentistics/blob/main/docs/harness-contract.md)
- [Metrics & calculations](https://github.com/blpsoares/agentistics/blob/main/docs/metrics.md)
- [Session manager](https://github.com/blpsoares/agentistics/blob/main/docs/session-manager.md)
- [Security model](https://github.com/blpsoares/agentistics/blob/main/docs/security.md)
