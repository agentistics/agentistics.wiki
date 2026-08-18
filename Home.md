# agentistics wiki

**agentistics** is a local analytics dashboard for AI coding assistants — tokens, costs, activity,
projects, and agent metrics, computed from the data your coding assistants already write to disk.
It tracks six harnesses (Claude Code, Codex, Gemini, Copilot, Antigravity, Kimi Code), runs
solo on one machine or aggregated across a team, and nothing leaves your machine unless you turn
Team Mode on yourself.

This wiki is a **map**, not a copy. The real documentation is
[`docs/`](https://github.com/blpsoares/agentistics/tree/main/docs) in the repo — versioned with the
code, so it never drifts out of sync with what shipped. Every page here links to it rather than
repeating it; if something reads stale, the fix is a PR to the file under `docs/`, not an edit here.

## Start here

| | |
|---|---|
| 🚀 [**Getting Started**](Getting-Started) | Clone it, run it, build the binary |
| 🤝 [**How We Work**](How-We-Work) | Issue → Project board → PR, the short version |
| 🔀 [**Multi-Harness Support**](Multi-Harness-Support) | What's tracked per assistant, and what isn't |
| 🏗️ [**Architecture Overview**](Architecture-Overview) | The monorepo, package by package |
| 🚀 [**Running a Central**](Running-a-Central) | Three shapes — published image, built from source, or no Docker at all |
| 🔐 [**Exposing a Central**](Exposing-a-Central) | Who can reach it, what it may do, and the checklist before going live |

## Everything else

The sidebar groups the rest: deployment guides (Docker, exposing a central, GitHub Actions,
OpenTelemetry, MCP), internals (the harness contract, metrics, session manager), and how to
contribute (`AGENTS.md`, `CONTRIBUTING.md`, the [Project board](https://github.com/users/blpsoares/projects/2),
[Discussions](https://github.com/blpsoares/agentistics/discussions)).

Found something wrong or missing? [Open a Discussion](https://github.com/blpsoares/agentistics/discussions/categories/ideas)
if it's a documentation gap, or edit the source under `docs/` directly and open a PR.
