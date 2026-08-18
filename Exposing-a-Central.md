# Exposing a Central

Putting a central where people outside its host can reach it — a LAN, a tailnet, or the open
internet — without handing anyone a shell on the machine.

This page is a map. The real documentation is
[`docs/exposure.md`](https://github.com/blpsoares/agentistics/blob/main/docs/exposure.md), and the
reasoning behind it is
[`docs/security.md`](https://github.com/blpsoares/agentistics/blob/main/docs/security.md).

**Already have a central running?** If not, start at [Running a Central](Running-a-Central) — this
is a separate decision with its own variables.

## Publishing is two decisions, not one

- **Reach** — which network can open a connection. Decided by `BIND_IP` and by what you put in
  front.
- **Profile** — what the app is *allowed to do* for whoever reaches it. Decided by
  `AGENTISTICS_EXPOSURE`.

Getting the first right and the second wrong is the failure the doc exists to prevent: an instance
on a public hostname still running with local-shell routes enabled.

| You want | Reach | Profile |
|---|---|---|
| Just this host | `BIND_IP=127.0.0.1` | `local` / `lan` |
| A LAN or a tailnet you trust | `0.0.0.0` or your tailnet IP | `lan` |
| The internet | `127.0.0.1` **+ something in front** | `public` |

**To publish on the internet you do not widen `BIND_IP`.** You keep it on loopback and put a tunnel
or a TLS terminator in front. `public` permanently revokes the local-shell, local-chat,
host-transcript and MCP-admin routes — there is no opt-in — and an unrecognised value fails closed
to `public`.

## No vendor is required

The topology has exactly three requirements: **TLS terminates in front**, **the app binds
loopback**, and **the database is never routed through**. Anything that satisfies them works, and
`docs/exposure.md` works through four:

- **Cloudflare Tunnel** — no inbound port at all, plus WAF and edge rate limiting
- **Tailscale** (`tailscale serve` / `funnel`) — least machinery if your team is already on a tailnet
- **A reverse proxy you run** — nginx, Caddy, Traefik; you own the certificate and the config
- **A cloud load balancer** — ALB/GCLB/Azure AppGW

Cloudflare is listed first because it opens no port, not because the product depends on it.

## Before the first outside request

```bash
./central.sh doctor --exposed     # must print no ✗
```

Run it **inside the container**, where `central.env` is the live environment and the database is
reachable. A check that could not be verified reports a **failure**, never a reassuring pass. The
doc's §7 then verifies from outside against the real hostname, and checks the variables actually
*arrived* in the container rather than merely being set in a file.

## Where to read more

| | |
|---|---|
| 🔐 [**docs/exposure.md**](https://github.com/blpsoares/agentistics/blob/main/docs/exposure.md) | The runbook: profiles, every variable, four entry points, CI ingest splitting, the go-live checklist, incident response |
| 🛡️ [**docs/security.md**](https://github.com/blpsoares/agentistics/blob/main/docs/security.md) | Threat model, trust boundaries, the request pipeline, and the limits of each control |
| 🚀 [**Running a Central**](Running-a-Central) | Getting one up in the first place |
| 🤖 [**docs/github-actions.md**](https://github.com/blpsoares/agentistics/blob/main/docs/github-actions.md) | Keyless OIDC ingest, and the ingest-only split |

Found something wrong or missing? Edit the source under `docs/` and open a PR — not this page.
