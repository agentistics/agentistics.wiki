# How we work

The full rules live in [`AGENTS.md`](https://github.com/blpsoares/agentistics/blob/main/AGENTS.md)
at the repo root — read by any AI coding harness working in this repo (Claude Code, Codex, Cursor,
Amp, Jules, Gemini CLI, ...), not only Claude. This page is the short version for a human skimming
the wiki.

## Flow

1. **Issue** — every non-trivial change starts as an Issue
   ([bug report](https://github.com/blpsoares/agentistics/issues/new?template=bug_report.yml) /
   [feature request](https://github.com/blpsoares/agentistics/issues/new?template=feature_request.yml)).
   It's added to the [Project board](https://github.com/users/blpsoares/projects/2) automatically.
2. **Discussion first, for anything architecture-affecting** — a breaking change to a public
   contract (API route, stored document shape, CLI flag, the `HarnessAdapter` contract) gets
   proposed in [Discussions → Ideas](https://github.com/blpsoares/agentistics/discussions/categories/ideas)
   before the Issue.
3. **Board** — Status moves `Backlog` → `In progress` → `In review` → `Done`; Priority is `P0`/`P1`/`P2`.
4. **PR** — references the Issue (`Closes #N`); a CI check enforces this (trivial PRs use the
   `no-issue-needed` label instead).
5. **Docs** — `docs/*.md` is the canonical documentation, updated in the same PR as the code. This
   wiki only indexes it.

## Where things live

| What | Where |
|---|---|
| Process rules (any harness) | `AGENTS.md` |
| Claude Code operational memory | `CLAUDE.md` |
| Dev setup, tests, commits | `CONTRIBUTING.md` |
| Architecture & design docs | `docs/*.md` |
| Backlog & priorities | [Project board](https://github.com/users/blpsoares/projects/2) |
| Proposals & questions | [Discussions](https://github.com/blpsoares/agentistics/discussions) |
