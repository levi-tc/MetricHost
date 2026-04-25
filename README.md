<p align="center">
  <img src="logo-dark.svg" alt="MetricHost" width="96" height="96" />
</p>

<h1 align="center">MetricHost — what I built</h1>

<p align="center">
  Notes on the MetricHost game-server hosting platform — the Go control plane
  that keeps the cluster sized, and the Next.js app customers actually click
  around in. Written up so I can point people at it without making them read
  the private repos.
</p>

<p align="center">
  <a href="#metrichost-control-plane">Control Plane (Go / k3s / Temporal)</a>
  &nbsp;·&nbsp;
  <a href="docs/platform-interface.md">Platform Interface (Next.js 16 / React 19)</a>
</p>

---

## What's in here

| Piece                                  | Stack                                                  | Write-up                                                 | Built by                                  |
| :------------------------------------- | :----------------------------------------------------- | :------------------------------------------------------- | :---------------------------------------- |
| **Control Plane**                      | Go, k3s, Temporal, Hetzner, Postgres                   | below + [docs/control-plane/](docs/control-plane/)       | me                                        |
| **Platform Interface** (frontend / BFF)| Next.js 16, React 19, TypeScript, Tailwind v4          | [docs/platform-interface.md](docs/platform-interface.md) | me                                        |
| **Platform Backend**                   | Spring Boot microservices, gateway, auth/billing/users | [docs/platform-backend.md](docs/platform-backend.md)     | [whitehat](https://github.com/WhitehatD)  |

The control plane keeps the cluster sized. The platform interface is what
customers click around in. The platform backend is the gateway + microservices
the interface talks to — auth, users, servers, billing, hibernation, and the
rest. The interface and the backend ship as a pair.

**Credit:** the **platform backend** was built and shipped by
**[whitehat](https://github.com/WhitehatD)** — the Spring Boot microservices,
the gateway, the auth model, billing integration, hibernation service, all of
it. The frontend in this repo wouldn't have anything to talk to without his
work. Go say hi: [github.com/WhitehatD](https://github.com/WhitehatD).

---

## MetricHost Control Plane

A Go service that watches the cluster, decides when we need more compute, and
spins up Hetzner VPSes as k3s workers — then takes them back down when it's
actually safe to. Single binary, single-core k3s underneath, Temporal for the
durable lifecycle stuff, Postgres for the things Temporal history can't
answer at 2am.

### What it actually does

The control plane is one Go binary. On a tick it:

- watches the `game-servers` namespace for capacity pressure
- provisions burst worker nodes in Hetzner when the core node fills up
- drains and destroys idle workers — but only when I can *prove* it's safe
- exposes health, readiness, Prometheus metrics, and an optional debug dump
- writes worker lifecycle and capacity history to Postgres

It's reactive on purpose. It doesn't sit in the pod creation path, it isn't an
admission webhook, it isn't a custom scheduler, and the application services
don't have to know anything about nodes. If the control plane falls over, the
existing capacity keeps serving — you just don't get new burst workers until
it comes back.

## The rules I gave myself

Five non-negotiables, decided up front and stuck to:

1. The platform has to keep working in baseline mode if the control plane is down.
2. Scale-up only happens because Kubernetes state says so — never because an app asked.
3. Auto scale-down is **off by default** and stays conservative when it's on.
4. A worker is only drain-safe with zero game pods *and* zero live `VolumeAttachment` objects on it.
5. Anything that touches infra goes through a durable workflow. No "fire and hope" cloud calls.

## How it's wired

```mermaid
flowchart LR
    subgraph K8s["Kubernetes (game-servers ns)"]
        Inf[Informers]
    end
    Inf --> Mem[In-memory<br/>cluster state]
    Mem --> Rec[Reconciler tick]
    Rec --> AS[Autoscaler decision]
    AS -->|provision / drain| WF[Temporal workflow]
    WF --> Hetz[Hetzner API]
    WF --> K3S[k3s node ops]
    WF --> PG[(Postgres<br/>worker state)]

    Prom[Prometheus] -. scrape .-> HS[HTTP server]
    HS --> Hz["/healthz"]
    HS --> Rz["/readyz"]
    HS --> Mt["/metrics"]
    HS --> Dbg["/debug/capacity (optional)"]
```

One process, a handful of cooperating bits:

- env-driven config with strict validation — live mode refuses to start without the k3s join settings and an SSH key
- Postgres connection plus migrations on startup (no, the API server doesn't get to come up before the schema does)
- informer-backed Kubernetes watcher tracking nodes, pods, PVCs, PVs, and `VolumeAttachment`s
- Temporal client with workflows registered on the queue
- Prometheus metrics
- the autoscaler, the reconciler, an optional capacity snapshotter, the HTTP server, and a periodic orphan-cleanup loop

More detail in [docs/control-plane/architecture.md](docs/control-plane/architecture.md).

## Autoscaling without setting money on fire

We only consider a new worker when a game pod has been `Pending` long enough
*and* is pending for capacity reasons (not for an image pull or some weird
scheduling predicate — I check). Before any cloud call, the decision walks
through a gate stack: cooldown, global cap, regional cap, hourly budget cap,
max parallel provisions, and an in-flight count from Postgres so we don't
double-count an in-progress provision.

If a decision survives all that, it kicks off a Temporal workflow. If
*anything* blows up after the VPS exists — cloud-init never completes, the
node never joins, hardening explodes — the workflow's compensation step
destroys the server. Half-built workers don't get to live.

```mermaid
flowchart TD
    P[Pending game pod] --> R{Reason ==<br/>capacity?}
    R -->|no| X1([Skip])
    R -->|yes| T{Pending ><br/>threshold?}
    T -->|no| X2([Wait])
    T -->|yes| C{Cooldown<br/>elapsed?}
    GC{Global<br/>cap OK?}
    RC{Regional<br/>cap OK?}
    B{Hourly<br/>budget OK?}
    MP{Parallel<br/>limit OK?}
    IF{In-flight<br/>count OK?}
    GO([Start ProvisionWorkerWorkflow])

    C -->|no| Sup[Suppressed:<br/>cooldown]
    C -->|yes| GC
    GC -->|no| Sup2[Suppressed:<br/>global cap]
    GC -->|yes| RC
    RC -->|no| Sup3[Suppressed:<br/>regional cap]
    RC -->|yes| B
    B -->|no| Sup4[Suppressed:<br/>budget]
    B -->|yes| MP
    MP -->|no| Sup5[Suppressed:<br/>parallel]
    MP -->|yes| IF
    IF -->|no| Sup6[Suppressed:<br/>in-flight]
    IF -->|yes| GO
```

Scale-down is the half I lost the most sleep over. A worker only becomes a
drain candidate when it's schedulable, has zero game pods, has zero attached
volumes, and has been quiet long enough. The drain workflow cordons it, waits
up to 30 minutes for the workload to leave *on its own*, and aborts if that
doesn't happen. It will never delete a game pod itself. Drain-safe means
**both** zero pods and zero `VolumeAttachment`s — anything less and we leave
the worker alone.

Walkthrough: [docs/control-plane/autoscaling.md](docs/control-plane/autoscaling.md).

## Storage safety (the part that scared me most)

Game servers are stateful. People's worlds live on per-VPS volumes. A naive
scale-down here doesn't just cost uptime — it can vaporize someone's saves.
So there are two interlocking guards:

- the autoscaler flat-out refuses to drain a node that still has a live `VolumeAttachment`
- a separate retention verifier only lets a PVC be released after the workload has signalled hard-hibernation

Net effect: a worker can only get destroyed after the workload has *itself*
let go of its volumes. I'd rather pay for an idle VPS than ship a system
that can lose data because of a race.

## How it gets deployed

Three layers, each with one job:

1. **Baseline infra** — Terraform owns the long-lived Hetzner stuff: networks, firewalls, DNS records. DNS is gated when Cloudflare inputs are missing so a half-configured run still applies cleanly instead of crashing in the middle.
2. **Core node bootstrap** — shell scripts sync the repo to the core VPS, build the control-plane image *on the box*, import it into k3s, and stand up Traefik, cert-manager, observability, Temporal, Rancher, and the control plane in a known order.
3. **In-cluster manifests** — boring but important: namespace, ServiceAccount + RBAC, ConfigMap, Deployment, Service, ServiceMonitor, NetworkPolicy.

Walkthrough: [docs/control-plane/deployment.md](docs/control-plane/deployment.md).

## The deploy bug that taught me the most

This is the part I'd put on the front of a slide if I were giving a talk about
this project.

For weeks, our deploys would intermittently die with stuff like:

- `failed calling webhook "rancher.cattle.io.namespaces"`
- `no endpoints available for service "rancher-webhook"`
- `http: Handler timeout`
- `Failed to get storage metrics ... etcd-0 ... context deadline exceeded`

My first instinct was "Rancher's broken, I'll retry it." That was wrong. What
was actually happening: the k3s API server was degrading transiently — embedded
etcd was slow, handler timeouts piled up, aggregated APIs went sideways —
and `rancher-webhook` was just the loudest victim. CI was reporting whichever
symptom happened closest to the user-facing command.

So the fix wasn't to wrap everything in `retry`. It was:

- a shared `kube-guard.sh` helper that gates sensitive operations on `kubectl get --raw='/readyz?verbose'` before they touch the cluster
- a real Rancher-webhook endpoint check when Rancher is installed
- retries scoped to known transient failure classes (webhook endpoint gaps, handler timeouts, `context deadline exceeded`, transient `InternalError` / service unavailable) — not "everything"
- automatic diagnostic dumps when retries run out, so the next failure points at the root cause instead of whatever happened last
- Prometheus alerts that point at the *actual* blast radius: elevated `kube-apiserver` 5xx, `rancher-webhook` unavailable, `metrics-server` unavailable

That guard is reused by both the on-box bootstrap and the GitHub Actions
deploy job, so namespace creation, secret creation, kustomize apply, manifest
apply, image updates, and rollout waits all behave the same way under control-plane stress. No more "this works in CI but not on the box" or vice versa.

Full incident write-up: [docs/control-plane/deployment.md](docs/control-plane/deployment.md#deploy-hardening).

## What's in Postgres

Temporal owns workflow history, but there are questions Temporal can't answer
fast — "how many workers are live in this region right now?", "what was the
last lifecycle event for worker X?", "what did capacity look like a week ago?"
For those, I store:

- `controlplane.worker_nodes` — worker identity, status, region, node name, timestamps, hourly cost
- `controlplane.worker_lifecycle_events` — append-only audit log for provision / drain / destroy / failure
- `controlplane.workflow_operations` — lightweight workflow tracking that complements Temporal history
- `controlplane.capacity_snapshots` — per-node capacity, written on a tick, used for trend dashboards

Schema and access patterns: [docs/control-plane/data-model.md](docs/control-plane/data-model.md).

## What you can poke at from the outside

- `GET /healthz` — liveness only
- `GET /readyz` — `200` only when informers are synced and Postgres is reachable (when configured)
- `GET /metrics` — Prometheus
- `GET /debug/capacity` — JSON dump of cluster + scaling state, gated behind `ENABLE_DEBUG_ENDPOINTS`

Grafana dashboards, Prometheus alerts, and the ServiceMonitor all live next to
the code in the deploy tree. Observability ships with the feature, not in a
follow-up PR a week later.

More: [docs/control-plane/observability.md](docs/control-plane/observability.md).

## The actual work I did

Listed roughly by how much I learned doing them:

- **PVC-aware worker scheduling.** Wrote the spec for it, then made the code actually enforce it, so scale-down can never strand a workload on a worker that's about to disappear.
- **Storage-safe autoscaling.** Added volume-attachment gating to drain decisions, plus a separate PVC retention verifier that refuses to release a volume until the workload signals hard-hibernation. This is the bit I'm most paranoid about and most proud of.
- **Cost and regional caps.** Hourly cloud budget cap, regional worker caps, max parallel provisions — enforced *before* the first Hetzner API call. Nobody wants to learn about a runaway provision loop from a billing email.
- **Durable lifecycle workflows.** Provision / drain / destroy / orphan-cleanup all run on Temporal, with a compensating destroy whenever a provision blows up partway through.
- **Pod-slot exhaustion fix.** Found a class of missed scale-ups where on-demand VPS provisioning was stalling behind pod-slot limits instead of node capacity. The classification was wrong; I fixed the classification.
- **Deploy hardening.** `kube-guard.sh`, the retry-class taxonomy, diagnostic dumps, and the alerts that point at *control-plane* problems instead of "Rancher is broken." See above for the full story.
- **CI over Cloudflare Tunnel.** Moved deploy SSH onto a tunnel so CI never needs a public SSH port on the core VPS. Smaller attack surface, simpler firewall rules.
- **TLS on monitoring ingress + root-domain routing.** Traefik + cert-manager wired into bootstrap so observability is HTTPS from day one.
- **Temporal on the same cluster.** Got Temporal up with a startup-probe-based readiness model, a TCP readiness probe on the server, a `Recreate` strategy, and force-delete diagnostics for the pods that occasionally get stuck. Not glamorous, but it stays up now.
- **Go stdlib vuln sweep.** Bumped Go to a patch version that closed 15 stdlib CVEs and wired `govulncheck` into CI so we don't drift again.
- **Governance scaffolding.** Used `crag` to put the same quality gates in front of every contributor and every agent (`go vet`, lint, fmt-check, test, race, terraform fmt + validate). Means I don't have to argue about tabs.

## Quality gates

CI fails on the first one of these that fails, in order:

```bash
go vet ./...
make lint
make fmt-check
make test
make build
go test -race -v ./...
terraform -chdir=terraform fmt -check -recursive
terraform -chdir=terraform validate -no-color
```

## Where stuff lives in the upstream Go repo

If you ever read the source, this is the order I'd recommend:

- `cmd/controlplane` — wiring, lifecycle
- `internal/config` — env parsing + validation
- `internal/k8s` — informer-backed cluster state model
- `internal/reconciler` — main loop and capacity snapshotting
- `internal/autoscaler` — scaling policy and Temporal submission
- `internal/workflows` — provisioning / drain / destroy / orphan-cleanup
- `internal/provisioner` — Hetzner API, cloud-init, SSH host key handling, Ansible glue
- `internal/store` — Postgres persistence and migrations
- `internal/server` — health, readiness, metrics, debug endpoints
- `deploy/` — k8s manifests, observability, Temporal, Rancher, Ansible, Docker
- `scripts/` — bootstrap and ops scripts (especially `lib/kube-guard.sh`)

## Mental model if you (or a future agent) edit this

- Think of it as a **reactive autoscaler sitting on top of a cluster**, not as the cluster orchestrator. That framing avoids ~80% of the bad ideas.
- `DRY_RUN=true` is the safe default. Local runs should never touch Hetzner unless I'm specifically testing that path.
- If you make scale-down more aggressive, you also have to update the storage-safety story. Otherwise you're drawing on the same Jenga tower.
- Lifecycle truth lives in **both** Temporal and Postgres. Change one without the other and you'll spend a Sunday explaining drift to yourself.
- A config change usually means a Go validation update *and* a `deploy/k8s/configmap.yaml` update. Forget one and the deploy will look fine until restart.
- Many cluster services failing together = suspect k3s / node health first. Only this deployment failing while everything else is happy = suspect manifests and app config.

---

## MetricHost Platform Interface

The Next.js app customers actually live in. Marketing site, login, dashboard,
deploy wizard, server detail with a real-time console, billing, hibernation,
team, settings — all of it. Single Next 16 app, App Router, React 19,
TypeScript everywhere, Tailwind v4 + Radix on the visual side, and a
backend-for-frontend (BFF) layer so the browser never sees a raw token.

Detailed write-up: [docs/platform-interface.md](docs/platform-interface.md).
Sub-docs in [docs/platform-interface/](docs/platform-interface/).

### Rules I gave myself on the frontend

1. The browser never holds a raw access token. Refresh lives in an `HttpOnly` cookie; access lives in a tab-local in-memory store and is refreshed through a server route.
2. The UI keeps working when the gateway is degraded. A 401 burst dedupes into one refresh, not a hundred.
3. Stripe round-trips are **resumable**. Closing the tab mid-checkout, refreshing, hitting back, or coming back tomorrow all land in a recoverable state.
4. The OpenAPI contract is enforced at build time. Routes that don't exist on the backend cannot be called from the frontend.
5. Hibernation, error, and lifecycle states are mutually consistent. There is no UI state where the only available button is one that can't succeed.

### How it's wired

```
Browser
  -> Next.js (App Router, SSR)
  -> BFF route handlers (HttpOnly session cookies)
  -> Platform Gateway
  -> 9 Spring Boot microservices  ← built by whitehat (see platform-backend.md)

Browser
  -> WebSocket /ws/console
  -> Gateway
  -> server-service (STOMP broker)
  -> game pod stdout
```

Three layers in the app itself:

1. **Pages and components** — App Router under `src/app`, with `(auth)` and `dashboard` route groups.
2. **BFF API routes** — `src/app/api/*` Next.js route handlers that wrap the platform gateway. The browser never calls platform-api directly.
3. **Edge proxy / middleware** — `src/proxy.ts` enforces session presence, CSRF, CSP, and redirect rules before a request reaches a route handler.

The BFF pattern was deliberate. Tokens stay out of the browser, multi-call
flows (session refresh + billing reconciliation) compose in one place, and the
public API can evolve independently of what the gateway exposes.

### The session model

Tokens flow through a deliberately narrow path:

```
Login -> authApi.login()
      -> POST /api/auth/session   (BFF route, server-side)
      -> sets HttpOnly + Secure + SameSite=Lax cookies
      -> access token kept in-memory (tokenStore)
      -> refresh token in HttpOnly cookie only
```

A 401 from the gateway triggers exactly **one** refresh, even under burst —
the in-flight refresh promise is shared across concurrent failed requests, so
a hundred parallel 401s trigger one refresh, not a hundred. The original
requests retry once after refresh succeeds.

The auth provider treats transient billing-refresh 4xx as **non-terminal**.
Earlier versions logged the user out on every entitlement refresh blip, which
turned a Stripe webhook lag into an annoying "you've been signed out" dance.
Took me a while to figure out that was happening.

### Type-safe contract

The merged 9-microservice OpenAPI spec is committed as a submodule of the
backend. A Node script consumes it and produces a SHA-256-checksummed route
manifest:

```ts
// Compile error if the route doesn't exist in the contract
const url = contractPath('/servers/{id}', { id: serverId })
```

CI runs `pnpm api:contract:check`. The check refuses to fall back to the
local spec when the platform submodule pointer is present, so a stale gitlink
fails the build instead of silently regressing.

### The real-time console

Probably the bit I'm proudest of on the frontend. One WebSocket connection
per active server (even if the same server is open in multiple draggable
windows), STOMP 1.2 over WS, session-bound handshake.

Decisions that took iteration:

- **History on connect** — the last 200 lines are fetched via HTTP before subscribing to live updates. Users open to a populated buffer, not a blank screen that fills in over time.
- **Optimistic command echo** — typed commands render as `> command` immediately, before the server acknowledges. Unacknowledged commands reconcile when the server-side echo arrives.
- **Fingerprint dedup that allows real repeats** — pure content-hash dedup dropped legitimate repeated log lines (`Player joined` twice in 30 seconds is real). The fingerprint includes a timestamp bucket, so true duplicates within ~50ms collapse but legitimate repeats survive.
- **In-band commands** — RCON-style commands ride the existing WS channel, not an HTTP round-trip per keystroke.
- **Graceful teardown** — STOMP UNSUBSCRIBE + DISCONNECT before socket close. The broker stops pushing immediately rather than waiting for a TCP RST.
- **Exponential reconnect** — 1s → 2s → 4s → 8s capped, max 10 attempts. 10s heartbeat to keep the path through proxies alive.
- **Lifecycle feedback before the API call** — Stop / Restart / Kill / Start / Hibernate / Wake all inject `[INFO]` console messages synchronously, so the user sees instant feedback even if the action takes seconds to propagate.
- **Color codes** — Minecraft `§` codes and ANSI escapes mapped to Tailwind classes. Same renderer covers history, live stream, and injected system messages.

### Stripe round-trips

Stripe Checkout looks linear and is not. The user can close the tab, refresh,
come back tomorrow, hit back, or land mid-webhook. The frontend has to absorb
all of that without losing state or kicking the user out.

What I shipped:

- **Persisted pending checkout state** across navigation and refresh. Returning from Stripe lands in the same recovery flow whether the tab survived or not.
- **Entitlement refresh that does not log the user out**. Earlier versions invalidated the session on transient 4xx during refresh.
- **Confirm-style paid upgrades**. The backend uses Stripe's confirm flow for in-app paid plan changes; the UI surfaces the pending state explicitly instead of an ambiguous transition.
- **No forced session refresh after checkout**. Earlier versions force-refreshed the session on Stripe return, which churned auth state for no benefit.
- **Pending checkout reconciliation** keeps polling on a backoff if entitlements lag the webhook, and resolves once the gateway sees the upgrade.

### Hibernation UX

Warm Sleep is the product's flagship differentiator: sub-second resume from a
hibernated game server. Small surface, state-dense.

- **Sleeping banners** on every server view with one-click wake.
- **Smart polling with exponential backoff** during a wake. Dormant servers don't hammer the hibernation service.
- **Hibernation type, reason, and duration** rendered in the game-pod panel. Soft-sleep no longer mislabels as deep-hibernate.
- **Force Wake** for stuck `WAKING` state. Users can escape a stuck wake instead of waiting for a backend timeout.
- **Status precedence**:
  - `ERROR` always shows Start, regardless of stale hibernation state
  - `STOPPED` checks hibernation for Wake-vs-Start
  - Only `ERROR` bypasses hibernation state entirely

Earlier versions had hibernation state blocking Start on crashed servers. Tiny
bug, big impact — the only path off `ERROR` was a button the user couldn't see.

### Security on the frontend

This is the public-facing edge of MetricHost, so it's paranoid by default.

- **BFF session cookies** — HttpOnly, Secure, SameSite=Lax. Access token in memory, refresh token in HttpOnly cookie only.
- **CSRF double-submit** — `csrf_token` cookie + `X-CSRF-Token` header on mutating requests, with timing-safe comparison.
- **Open redirect prevention** — `getSafeRedirect()` blocks protocol-relative URLs (`//evil.com`), backslash tricks (`/\evil.com`), and encoded bypasses. Untrusted redirects fall back to `/dashboard`.
- **Header suite** — HSTS preload, `X-Content-Type-Options`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, dynamic CSP set per-request in `proxy.ts` so `connect-src` can reference the gateway URL from env.
- **Regression tests for real CVEs** — `cve-mitigations.test.ts` covers open redirect, CSRF bypass, timing attacks, XSS via redirect, and token leakage. These aren't theoretical — each test maps to an actual issue I caught and fixed.

#### CSP nonce dead-end

I prototyped nonce-based CSP (`'nonce-...' 'strict-dynamic'`) and reverted it.
Next.js 16's proxy function doesn't propagate the `x-nonce` request header
into rendered `<script>` tags, so the browser blocks every hydration script.
React's auto-escaped JSX output mitigates the residual `'unsafe-inline'`
risk, and dynamic CSP in `proxy.ts` keeps the rest of the surface tight.
Documented inline in the test suite so the next person doesn't repeat the
investigation.

### Adaptive polling

Polling is cheap until it isn't. Different surfaces use different cadences:

- **Servers list** — 2s during status transitions (`STARTING`, `STOPPING`, `RESTARTING`), 10s when idle
- **Hibernation** — exponential backoff during wake. A 30s wake doesn't trigger 30 sequential pokes
- **Server metrics** — fixed 5s, paused on tab blur
- **Console history** — fetched once on connect, then live via WS
- **Billing entitlements** — only on explicit user action or Stripe return

### Tier-gated feature matrix

The 6-tier subscription model is enforced server-side at the gateway and
mirrored client-side for UX (disable buttons that would 403 anyway).

| Feature                  | FREE | STARTER | PLUS | PRO  | ULTRA | UNLIMITED |
| :----------------------- | :--: | :-----: | :--: | :--: | :---: | :-------: |
| File Manager             |  ✅  |   ✅    |  ✅  |  ✅  |  ✅   |    ✅     |
| Backups                  |  ✅  |   ✅    |  ✅  |  ✅  |  ✅   |    ✅     |
| Console (WebSocket)      |  ✅  |   ✅    |  ✅  |  ✅  |  ✅   |    ✅     |
| Warm Sleep (sub-1s)      |  ❌  |   ✅    |  ✅  |  ✅  |  ✅   |    ✅     |
| Scheduled Tasks          |  ❌  |   ❌    |  ✅  |  ✅  |  ✅   |    ✅     |
| One-Click Modpacks       |  ❌  |   ❌    |  ✅  |  ✅  |  ✅   |    ✅     |
| Full Analytics History   |  ❌  |   ❌    |  ✅  |  ✅  |  ✅   |    ✅     |
| Dedicated IP             |  ❌  |   ❌    |  ❌  |  ✅  |  ✅   |    ✅     |
| Priority Support         |  ❌  |   ❌    |  ❌  |  ✅  |  ✅   |    ✅     |
| Custom Domain            |  ❌  |   ❌    |  ❌  |  ❌  |  ✅   |    ✅     |

`platform-access.ts` is the single source of truth for the matrix on the
client side; routes and components ask it directly.

### Custom window manager

The dashboard server views aren't a stock tab strip. I built a Safari-style
inline tab manager: tabs in the title bar, drag-and-drop window chrome,
traffic-light controls, multi-window per-server isolation, a deploy `+`
button that opens an inline wizard, and a separate mobile tab switcher that
swaps content (not just URL). No windowing library underneath — it's
custom because nothing off-the-shelf had the layout density I wanted.

### Testing on the frontend

Vitest 4 + Testing Library + jsdom. 19 test files across 6 categories:

| Category           | Files | Focus                                                                       |
| :----------------- | :---- | :-------------------------------------------------------------------------- |
| **Security**       | 5     | CSRF validation, session parsing, CVE mitigations, sanitization, API client |
| **Auth**           | 5     | Page redirects, session recovery, token refresh, BFF routes                 |
| **Billing**        | 4     | Background refresh, checkout sync, upgrade flow, usage metrics              |
| **API**            | 2     | Contract integrity, feature support verification                            |
| **Infrastructure** | 2     | Proxy configuration, server connection resolution                           |
| **User**           | 1     | Current user service                                                        |

The security suite is regression-first. Every test in `cve-mitigations.test.ts`
maps to a real issue caught during review or in production.

### Frontend CI/CD

```
+-----------+    +------------------+    +---------+    +--------+
| Validate  | -> | Build Docker     | -> | Deploy  | -> | Verify |
| tests,    |    | multi-stage,     |    | k3s     |    | pod    |
| lint,     |    | SHA-tagged       |    | rollout |    | health |
| contract, |    |                  |    |         |    |        |
| build     |    |                  |    |         |    |        |
+-----------+    +------------------+    +---------+    +--------+
```

| Stage        | Actions                                                         |
| :----------- | :-------------------------------------------------------------- |
| **Validate** | Submodule checkout → contract check → test → lint → build      |
| **Build**    | Multi-stage Dockerfile, Git-SHA tag, gzip tarball export        |
| **Deploy**   | SCP image to VPS via Cloudflare Tunnel → k3s import → rollout   |
| **Verify**   | Pod readiness polling (6 attempts, 10s intervals)               |

Same Cloudflare Tunnel approach as the control-plane deploy — CI never needs
a public-facing port on the core VPS.

### What I built on the frontend, condensed

- **BFF session model** — HttpOnly cookies, in-memory access tokens, dedicated refresh route, deduplicated refresh under burst 401s, retry-once after refresh.
- **Type-safe OpenAPI contract** — build-time route validation against the merged 9-microservice spec, SHA-256 checksumming, CI gate that refuses the fallback spec when a submodule pointer exists.
- **WebSocket console** — STOMP 1.2 client, per-server singleton store, history-on-connect, optimistic echo, timestamp-bucketed dedup, exponential reconnect, in-band commands, graceful teardown, color-code rendering, `injectSystemMessage()` for synchronous lifecycle feedback.
- **Stripe round-trip resilience** — persisted pending state, entitlement refresh that doesn't log the user out, confirm-style paid upgrades, post-checkout session safety.
- **Hibernation UX** — sleeping banners, exponential-backoff wake polling, Force Wake escape hatch, status-precedence rules that fixed the "ERROR-server has no Start button" bug class.
- **Server lifecycle alignment** — `startServer` made fire-and-forget to match stop/restart/kill, smooth `RESTARTING → STARTING → ACTIVE` transitions, `getRestartCommand()` mirroring the backend's `resolveRestartCommand()` per game.
- **Adaptive polling** — 2s/10s servers, exponential hibernation, blur-aware metrics, on-action billing.
- **Security suite** — CSRF double-submit with timing-safe compare, open redirect defenses, full header set, dynamic per-request CSP in `proxy.ts`, regression tests for every CVE-class issue caught.
- **Custom window manager** — Safari-style inline tabs, deploy `+` button, drag-and-drop chrome, traffic-light controls, multi-window per-server isolation, mobile content-swap switcher.
- **Universal `ServerTabs`** — consistent tab navigation across Overview / Console / Files / Backups / Hibernation / Advanced.
- **Connection details normalization** — backend sometimes surfaced container-local addresses like `localhost`. The UI now swaps in the actual hostname the user reached, with reusable parsing + tests.
- **Notification center** — bell icon + dropdown for platform-wide events.
- **Domain unification** — standardized references to `metrichost.net` across the surface.
- **CI through Cloudflare Tunnel** — same SSH-via-tunnel approach used by the control plane, applied to the standalone frontend deploy.

### Frontend mental model

- The safest framing is **"BFF for the gateway"**, not "client of N microservices."
- The browser never sees a raw token. If a code path needs one, it's wrong.
- The contract is the source of truth. If a route doesn't exist in the contract, don't call it; bump the submodule and regenerate.
- Polling is adaptive on purpose. Tightening a poll interval without justifying it is a regression.
- Stripe round-trips can be resumed from any point. New billing UI must keep that property.
- Server status precedence is `ERROR > hibernation > STOPPED > running`. New buttons need to respect that order or users get stuck.
- Console messages must be testable. Anything synchronous goes through `injectSystemMessage()` so it can be asserted in tests, not chased through WebSocket frames.
- CSP changes need verification by the security suite. The dynamic CSP in `proxy.ts` is the place to change directives; the static headers in `next.config.ts` are not.

### Frontend stack summary

| Category              | Technology                              | Version    |
| :-------------------- | :-------------------------------------- | :--------- |
| **Framework**         | Next.js (App Router, Turbopack)         | 16.1.6     |
| **UI Library**        | React                                   | 19.2.3     |
| **Language**          | TypeScript (strict mode)                | 5.x        |
| **Styling**           | Tailwind CSS v4 + `tw-animate-css`      | 4.x        |
| **Component Library** | Radix UI                                | Latest     |
| **Animation**         | Framer Motion                           | 12.x       |
| **Icons**             | Lucide React + Material Symbols         | Latest     |
| **Toasts**            | Sonner                                  | 2.x        |
| **Testing**           | Vitest + Testing Library + jsdom        | 4.x        |
| **Linting**           | ESLint (Core Web Vitals + TS rules)     | 9.x        |
| **Package Manager**   | pnpm                                    | 9.x        |
| **Runtime**           | Node.js (Alpine)                        | 22         |

---

## License

MIT — see [LICENSE](LICENSE).

---

## Progress Log

### Current Status

- **Phase**: Phase 1 — Public showcase live at `levi-tc/MetricHost`.
- **Just completed**: Added Mermaid diagrams across the control-plane material — runtime architecture, scale-up gate stack, provision workflow with compensation, drain workflow, worker lifecycle state machine, three deployment layers, kube-guard flow, and a Postgres ER diagram.
- **Next**: Optional polish — excerpted code snippets, dashboard screenshots, maybe a console-frame screenshot from the platform interface.

### Phase 1 — Public showcase scaffold

- [x] Top-level README scoping both halves (Control Plane + Platform Interface)
- [x] `docs/control-plane/architecture.md` — process assembly, watcher, reconciler, workflow runtime, HTTP surface, config model
- [x] `docs/control-plane/autoscaling.md` — scale-up gates, provision workflow, scale-down conservatism, drain-safety, cost/region caps, orphan cleanup
- [x] `docs/control-plane/deployment.md` — three deployment layers, deploy hardening incident write-up, contribution rules
- [x] `docs/control-plane/observability.md` — endpoint surface, metric groups, alerts, dashboards, capacity snapshots, debug checklist
- [x] `docs/control-plane/data-model.md` — Postgres tables, access patterns, migration ordering
- [x] `docs/platform-interface.md` — BFF model, session/CSRF/CSP, WebSocket console, Stripe round-trip resilience, hibernation UX, tier matrix, testing, CI/CD, timeline
- [x] LICENSE (MIT)
- [x] Architecture diagram for README (Mermaid in `## How it's wired`)
- [x] Autoscaler decision-flow diagram (Mermaid scale-up gate stack in README + provision/drain/lifecycle diagrams in `docs/control-plane/autoscaling.md`)
- [x] Deployment layer diagram + kube-guard flow diagram (`docs/control-plane/deployment.md`)
- [x] Postgres ER diagram (`docs/control-plane/data-model.md`)
- [ ] Excerpted code snippets for headline features
- [ ] Optional: short demo screencast or screenshots of Grafana dashboards / dashboard UI

### Session Log

#### 2026-04-26 — Mermaid diagrams across the control-plane material
- **Phase**: Phase 1
- **What**: Replaced the README's ASCII runtime block with a Mermaid `flowchart LR` of the runtime architecture, and added eight more diagrams across the control-plane docs: scale-up gate stack (README), process architecture (architecture.md), provision workflow with compensation arrows + drain workflow + worker lifecycle `stateDiagram-v2` (autoscaling.md), three deployment layers + kube-guard flow (deployment.md), and an `erDiagram` for the four Postgres tables (data-model.md). Marked the "Architecture diagram" / "Autoscaler decision-flow" deliverables done in the Phase 1 checklist.
- **Files**:
  - `README.md` — runtime architecture diagram + scale-up gate stack diagram + checklist + status + this log entry
  - `docs/control-plane/architecture.md` — process architecture diagram at top
  - `docs/control-plane/autoscaling.md` — provision workflow, drain workflow, worker lifecycle state machine
  - `docs/control-plane/deployment.md` — three-layer pipeline + kube-guard flow
  - `docs/control-plane/data-model.md` — ER diagram for `worker_nodes` / `worker_lifecycle_events` / `workflow_operations` / `capacity_snapshots`
- **Status**: Diagrams render natively on GitHub. Local commit ready to amend; force-push still pending user.

#### 2026-04-26 — Group control-plane docs under `docs/control-plane/`
- **Phase**: Phase 1
- **What**: Mirrored the `docs/platform-interface/` shape on the control-plane side. Moved `architecture.md`, `autoscaling.md`, `deployment.md`, `observability.md`, `data-model.md` into a new `docs/control-plane/` folder via `git mv` so history is preserved. Updated every active README navigation link to the new paths (the table row, the "more detail in", "walkthrough", "schema and access patterns", "more", and "full incident write-up" links). Also refreshed the Phase 1 deliverable checklist paths.
- **Files**:
  - `docs/control-plane/architecture.md` — moved from `docs/architecture.md`
  - `docs/control-plane/autoscaling.md` — moved from `docs/autoscaling.md`
  - `docs/control-plane/deployment.md` — moved from `docs/deployment.md`
  - `docs/control-plane/observability.md` — moved from `docs/observability.md`
  - `docs/control-plane/data-model.md` — moved from `docs/data-model.md`
  - `README.md` — edited (six navigation links + checklist paths + current status)
- **Status**: Symmetric layout — `docs/control-plane/` and `docs/platform-interface/` as siblings, with `docs/platform-backend.md` and `docs/platform-interface.md` as top-level umbrellas.

#### 2026-04-26 — Real logo, full frontend write-up in README, sole-author commit
- **Phase**: Phase 1
- **What**: Switched the README's hero image to `logo-dark.svg` (the dark-rounded-rect framed version that actually renders on GitHub's light theme). Copied the real `favicon.ico` from the platform-interface project. Added a substantial **MetricHost Platform Interface** section to the README at the same depth as the Control Plane section — rules I gave myself, how it's wired, session model, type-safe OpenAPI contract, the WebSocket console (history-on-connect, optimistic echo, timestamp-bucketed dedup, exponential reconnect), Stripe round-trip resilience, hibernation UX, security suite + the CSP nonce dead-end, adaptive polling, tier-gated feature matrix, custom window manager, testing buckets, CI/CD pipeline, condensed work list, mental model, stack summary. Then re-committed without the Claude `Co-Authored-By` trailer so the repo has a clean sole-author history, and force-pushed.
- **Files**:
  - `README.md` — edited (logo swap to `logo-dark.svg`, full Platform Interface section appended after the Control Plane content)
  - `favicon.ico` — added (copied byte-identical from `platfrom-interface/src/app/favicon.ico`)
- **Status**: Repo published at `levi-tc/MetricHost` with sole-author commit history.

#### 2026-04-26 — Fix credit: whitehat owns the platform backend, not the frontend
- **Phase**: Phase 1
- **What**: Earlier I misattributed the platform interface to whitehat. Wrong — I built both the control plane and the platform interface; whitehat built the **`platform/` Spring Boot backend** (gateway + nine microservices). Reverted the byline from `docs/platform-interface.md`, rewrote the README's "What's in here" table as a 3-row matrix (Control Plane / Platform Interface / Platform Backend) with correct attributions, replaced the credit paragraph, and added a new `docs/platform-backend.md` describing the gateway + services and crediting whitehat properly.
- **Files**:
  - `README.md` — edited (3-row table, corrected credit paragraph, current status)
  - `docs/platform-interface.md` — edited (removed the incorrect whitehat byline)
  - `docs/platform-backend.md` — created (new, with whitehat byline, services table, frontend dependencies)
- **Status**: Ready to commit and push to `https://github.com/levi-tc/MetricHost.git`.

#### 2026-04-26 — Tone rewrite (student-with-experience voice)
- **Phase**: Phase 1
- **What**: Rewrote the README and all five control-plane docs in first-person, "22-year-old student who's done more than it looks" voice. Kept all the technical content; cut the corporate framing. Made it sound like notes I wrote, not a marketing case study. Left `docs/platform-interface.md` alone — the user had already populated it with content that matches the new voice.
- **Files**:
  - `README.md` — rewritten (intro, "what's in here", control plane intro, rules, runtime, autoscaling section, storage safety, deploy shape, deploy hardening narrative, "what's in Postgres", external surface, "actual work I did", quality gates, repo map, mental model)
  - `docs/architecture.md` — rewritten (startup, watcher, reconciler loop, workflows, HTTP surface, config, validation rules)
  - `docs/autoscaling.md` — rewritten (scale-up gates, provision workflow, pod-slot exhaustion fix, scale-down conservatism, drain safety, cost/region caps, orphan cleanup)
  - `docs/deployment.md` — rewritten (three layers, deploy hardening narrative, classification rules, Cloudflare Tunnel rationale, contribution rules, evidence checklist)
  - `docs/observability.md` — rewritten (HTTP surface, three metric buckets, alerts split, dashboards, snapshot rationale, debug order)
  - `docs/data-model.md` — rewritten (table-by-table, access patterns, migration ordering rationale)
- **Status**: Tone pass complete on the Go side. Repo still local-only.

#### 2026-04-25 — Scope expanded to Platform Interface; reconciliation pass
- **Phase**: Phase 1
- **What**: README scope broadened to cover both halves of MetricHost (Control Plane + Platform Interface). Confirmed the existing comprehensive `docs/platform-interface.md` write-up — BFF session model, type-safe OpenAPI contract, WebSocket console, Stripe round-trip resilience, hibernation UX, tier matrix, security suite, testing, CI/CD, timeline. Marked the platform interface deliverable as complete in the checklist and recorded the user's instruction not to push this repo to a remote.
- **Files**:
  - `README.md` — edited (Current Status updated, Platform Interface deliverable checked off, no-push note added)
- **Status**: Both write-ups in place. Repo remains local-only. Diagrams and excerpted code snippets are still optional next steps.

#### 2026-04-25 — Initial public showcase scaffold
- **Phase**: Phase 1
- **What**: Scaffolded the public MetricHost repo as a portfolio-grade write-up of the work in `platform-control-plane`. Translated the private README, deployment runbook, and architecture notes into public-friendly documentation grouped by concern. Kept the existing logo assets (`logo.svg`, `logo-dark.svg`) untouched.
- **Files**:
  - `README.md` — created (top-level overview, invariants, runtime architecture, autoscaling summary, deploy hardening summary, contributions list, quality gates, mental model)
  - `docs/architecture.md` — created (process assembly, watcher, reconciler, workflow runtime, HTTP surface, config validation rules)
  - `docs/autoscaling.md` — created (scale-up gating + provision workflow, conservative scale-down + drain safety, pod-slot exhaustion fix, cost/region caps, orphan cleanup)
  - `docs/deployment.md` — created (three deployment layers, full deploy hardening incident write-up, kube-guard responsibilities, contribution rules, debug evidence checklist)
  - `docs/observability.md` — created (endpoint roles, metric groups, application + control-plane alerts, dashboards, capacity snapshots, debug checklist)
  - `docs/data-model.md` — created (worker_nodes, worker_lifecycle_events, workflow_operations, capacity_snapshots, access patterns, migration ordering)
  - `LICENSE` — created (MIT)
- **Status**: Repo is ready to push as a public showcase. Diagrams and excerpted code snippets are the next obvious upgrade but not blocking.
