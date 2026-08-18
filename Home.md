# agentistics wiki

This wiki is an **index into [`docs/`](https://github.com/blpsoares/agentistics/tree/main/docs)** —
the real, versioned documentation. Wiki pages here link to the source of truth; they never repeat
its prose. If a doc changes, edit it under `docs/` in a PR — this page just needs its link kept
current.

See [How we work](How-We-Work) for the Issue → Project board → PR flow, and `AGENTS.md` in the repo
root for the process rules every AI harness (and human) follows in this repo.

## Guides

- [CLI — `agentop`](https://github.com/blpsoares/agentistics/blob/main/docs/cli.md) — the single
  binary: dashboard, sessions, hooks, events, team mode.
- [Docker deployment](https://github.com/blpsoares/agentistics/blob/main/docs/DEPLOY.md) — running
  a central aggregator with Docker Compose.
- [Exposing a central on the internet](https://github.com/blpsoares/agentistics/blob/main/docs/exposure.md)
- [GitHub Actions tracking](https://github.com/blpsoares/agentistics/blob/main/docs/github-actions.md) —
  Claude Code usage from CI runners, per repository.
- [MCP server](https://github.com/blpsoares/agentistics/blob/main/docs/mcp.md) — usage analytics as
  MCP tools for any compatible client.
- [Nay — AI chat assistant](https://github.com/blpsoares/agentistics/blob/main/docs/nay.md)
- [OpenTelemetry integration](https://github.com/blpsoares/agentistics/blob/main/docs/opentelemetry.md)
- [Data sources](https://github.com/blpsoares/agentistics/blob/main/docs/data-sources.md) — what
  agentistics reads and why nothing leaves your machine.

## Architecture and internals

- [Architecture](https://github.com/blpsoares/agentistics/blob/main/docs/architecture.md)
- [Harness contract](https://github.com/blpsoares/agentistics/blob/main/docs/harness-contract.md) —
  what every metric MUST mean across every harness. Read before adding a harness.
- [Metrics and calculations](https://github.com/blpsoares/agentistics/blob/main/docs/metrics.md)
- [Session manager](https://github.com/blpsoares/agentistics/blob/main/docs/session-manager.md) —
  `agentop session`: start, list, attach, name, stop.
- [Session events](https://github.com/blpsoares/agentistics/blob/main/docs/session-events.md) — the
  event channel behind `agentop events`.
- [Claude Code integration](https://github.com/blpsoares/agentistics/blob/main/docs/claude-integration.md) —
  `agentop hooks`.
- [Security model](https://github.com/blpsoares/agentistics/blob/main/docs/security.md)

## Contributing

- [`AGENTS.md`](https://github.com/blpsoares/agentistics/blob/main/AGENTS.md) — process rules for
  any AI harness (Issues, Project board, Discussions, docs).
- [`CONTRIBUTING.md`](https://github.com/blpsoares/agentistics/blob/main/CONTRIBUTING.md) — dev
  setup, tests, commit conventions.
- [Project board](https://github.com/users/blpsoares/projects/2) — backlog, priorities, status.
- [Discussions](https://github.com/blpsoares/agentistics/discussions) — ideas, Q&A, show and tell.
