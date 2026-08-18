# Running a Central

A **central** aggregates coding-assistant metrics from many machines. This page is a map; the real
documentation is [`docs/central-deploy.md`](https://github.com/blpsoares/agentistics/blob/main/docs/central-deploy.md),
versioned with the code.

**Getting one running and publishing it are two different jobs.** Nothing here opens a port to the
world — for that, see [Exposing a Central](Exposing-a-Central).

## Three shapes, and the choice is yours

A central is one program that runs three ways. The CLI and the terminal cockpit resolve this
through the same module, so they can never offer different deployments.

| Shape | Command | Needs |
|---|---|---|
| Published image | `agentop central up --image` | Docker |
| Built from source | `agentop central up --build` | Docker + a clone |
| Native (no Docker) | `agentop central up --native` | An external `MONGO_URL` |

A shape that cannot work on your machine is **refused in a sentence**, never silently swapped for
another. In the cockpit's Services tab those shapes simply are not offered, and the detail pane
says why under `NOT AVAILABLE HERE`.

Unsure? `--image` works everywhere Docker does and needs no clone.

## The short version

```bash
agentop central init      # port, org, bind, database, shape — writes central.env (chmod 600)
agentop central up
agentop central logs | grep -A6 "OWNER SETUP"   # the one-time owner token, printed once
```

Then open the dashboard, create the owner account with that token, and enrol a second factor.
There is **no dashboard password** — a central authenticates accounts.

## Where to read more

| | |
|---|---|
| 📘 [**docs/central-deploy.md**](https://github.com/blpsoares/agentistics/blob/main/docs/central-deploy.md) | The whole thing: every shape, `central.sh`, raw compose, the variables, the database choice, keeping it running, upgrading, troubleshooting |
| 🐳 [**docker/**](https://github.com/blpsoares/agentistics/tree/main/docker) | One compose file per thing you might run, each directly runnable |
| 🔐 [**Exposing a Central**](Exposing-a-Central) | The separate decision: who can reach it, and what it is allowed to do |
| 🖥️ [**docs/cli.md**](https://github.com/blpsoares/agentistics/blob/main/docs/cli.md) | Every `agentop` command |
| 🤖 [**docs/github-actions.md**](https://github.com/blpsoares/agentistics/blob/main/docs/github-actions.md) | CI runners pushing their metrics to a central |

## Keeping it running

`agentop autostart central enable` registers it with the host's own service manager — **systemd**
user units on Linux, **launchd** user agents on macOS, or **pm2** anywhere it is installed. None of
them needs root, and each names the one step it cannot take for you so a reboot really does bring
the service back.

Found something wrong or missing? Edit the source under `docs/` and open a PR — not this page.
