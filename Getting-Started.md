# Getting Started

Full detail — project structure, tests, the mobile/responsive rule for UI changes, PR conventions —
lives in [`CONTRIBUTING.md`](https://github.com/blpsoares/agentistics/blob/main/CONTRIBUTING.md).
This page is the fast path to a running dev environment.

## Prerequisites

[Bun](https://bun.sh) v1.0+. Node.js is not required.

## Run it locally

```bash
git clone https://github.com/blpsoares/agentistics.git
cd agentistics
bun install
bun run dev      # API on :47291, UI on :47292 — Vite proxies /api automatically
```

agentistics reads local files already written by your coding assistants (`~/.claude/`,
`~/.codex/`, `~/.gemini/`, `~/.copilot/`, `~/.kimi-code/`) — you need at least one installed with
some usage history for data to show up. See [Data sources](https://github.com/blpsoares/agentistics/blob/main/docs/data-sources.md).

## Run the tests

```bash
bun run stub     # type stub, needed if embedded-dist.generated.ts is missing
bun test
```

## Try the CLI / terminal control center

```bash
bun run cli      # agentop from source — the control center (Services / Sessions / Dashboard / Logs)
```

## Build the installable binary

```bash
bun run build:binary   # → release/agentop
```

## Next

- [How We Work](How-We-Work) — the Issue → Project board → PR flow
- [Architecture Overview](Architecture-Overview) — where things live in the monorepo
- [`AGENTS.md`](https://github.com/blpsoares/agentistics/blob/main/AGENTS.md) — process rules
  followed by every AI harness (and human) contributing here
