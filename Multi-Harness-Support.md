# Multi-Harness Support

agentistics tracks **six** AI coding assistants ("harnesses"), each read from the local files it
already writes to disk — no telemetry opt-in, no vendor API:

| Harness | `HarnessId` | Reads from |
|---|---|---|
| Claude Code | `claude` | `~/.claude/` |
| Codex CLI | `codex` | `~/.codex/sessions/` |
| Gemini CLI | `gemini` | `~/.gemini/tmp/` |
| GitHub Copilot CLI | `copilot` | `~/.copilot/session-state/` |
| Antigravity (agy) | `antigravity` | `~/.gemini/antigravity-cli/` |
| Kimi Code | `kimi` | `~/.kimi-code/sessions/` |

## Not every harness can report every metric

Different CLIs simply don't write the same data — Gemini's local chat files carry no token data at
all, Copilot only reports tokens cumulatively at shutdown, and an `invoke_subagent` call in
Antigravity is its own conversation rather than an "agent invocation" the way Claude Code's `Task`
tool is. Rather than guess, agentistics renders **N/A** for a metric a harness genuinely can't
produce, never a confident `0` — the exact matrix per harness (tokens, cost, agent metrics, context
window, git line counts, dynamic workflows, ...) is `HARNESS_CAPABILITIES` in
[`packages/core/src/types.ts`](https://github.com/blpsoares/agentistics/blob/main/packages/core/src/types.ts),
documented in full in [the harness contract](https://github.com/blpsoares/agentistics/blob/main/docs/harness-contract.md).

## Adding a harness

Each harness is one adapter module under `packages/server/server/adapters/` — never a separate
package. The complete, load-bearing checklist (every point has, historically, produced a harness
that "compiles clean" and is then silently missing from half the product if skipped) lives in
`CLAUDE.md`'s "Adding a harness" section and in
[the harness contract](https://github.com/blpsoares/agentistics/blob/main/docs/harness-contract.md).
Start there before writing a new adapter.

## Cross-harness process

The [Project board](https://github.com/users/blpsoares/projects/2), Issue templates, and
`AGENTS.md` apply the same way regardless of which harness (or human) is doing the implementation
work — see [How We Work](How-We-Work).
