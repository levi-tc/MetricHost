# Architecture

One Go binary, six cooperating bits, sitting on top of a single-core k3s
cluster. Nothing fancy in the structure — most of the design effort went into
what happens when the cluster is having a bad day.

```mermaid
flowchart LR
    subgraph Proc["controlplane process"]
        Cfg[Config + validation]
        Migr[Postgres migrations]
        W[Watcher<br/>informers]
        State[In-memory<br/>cluster state]
        R[Reconciler]
        AS[Autoscaler]
        Snap[Capacity snapshotter]
        Orph[Orphan cleanup loop]
        HTTP[HTTP server]
    end

    Cfg --> Migr --> W --> State
    State --> R
    R --> AS
    R --> Snap
    R --> Metr[Prometheus metrics]

    AS -->|provision / drain| TC[Temporal client]
    Orph --> TC
    Snap --> PG[(Postgres)]
    AS --> PG
    Migr --> PG

    HTTP --> Hz["/healthz"]
    HTTP --> Rz["/readyz"]
    HTTP --> Mt["/metrics"]
    HTTP --> Dbg["/debug/capacity"]

    Prom[Prometheus] -. scrape .-> Mt
```

## What happens on startup

The binary, in order:

1. Loads env config and validates it. In live mode it refuses to start without
   the Hetzner token, the k3s join settings, and the Ansible SSH key. In
   dry-run mode the only required thing is the Hetzner token, so I can run
   the whole process locally without touching real infra.
2. Connects to Postgres and runs migrations. Nothing else starts until the
   schema is current — that's deliberate, it removes a class of bug where a
   fresh deploy would start serving against an old DB shape.
3. Builds a Kubernetes client + informer-backed watcher.
4. Connects to Temporal and registers workflows on the configured task queue.
5. Sets up Prometheus metrics.
6. Starts the autoscaler, the reconciler, the (optional) capacity snapshotter,
   the HTTP server, and the periodic orphan-cleanup loop.

If startup fails, it fails loud and early. A misconfigured live-mode start is
much more expensive than a clear "you forgot a setting" error.

## Watching the cluster

Cluster state is informer-backed, not polling-based. The watcher tracks:

- nodes
- game pods in the `game-servers` namespace
- PVCs
- PVs
- `VolumeAttachment` objects

`/readyz` only flips green once informers have actually synced and Postgres
is reachable. Anything reading "is the control plane up?" gets the right
answer instead of catching us mid-warmup.

## The reconciler loop

A tick:

1. Read current cluster state from the watcher.
2. Build autoscaler status — active worker counts, cost estimate, etc.
3. Refresh Prometheus metrics.
4. Ask the autoscaler for a decision and act on it.

The reconciler is the **only** caller that asks the autoscaler to decide
anything. Everything else is observation or workflow execution. Keeping that
boundary tight made the test surface much easier to reason about.

## Workflows

Anything that touches infra runs through Temporal. That gets me, basically
for free:

- compensating destroys when a provision blows up halfway through
- replayable history for diagnosis ("why did this worker take 9 minutes to come up?")
- retry policies scoped to the failure class instead of blanket retry
- safe cancellation for in-flight provisions

Without Temporal I'd be writing a worse version of Temporal.

## HTTP surface

A small HTTP server exposes:

- `/healthz` — liveness only
- `/readyz` — informers synced + Postgres reachable when configured
- `/metrics` — Prometheus
- `/debug/capacity` — JSON dump of cluster + scaling state, gated behind `ENABLE_DEBUG_ENDPOINTS`

`/debug/capacity` is intentionally off by default. It's invaluable when
something is wrong, but it leaks topology, so production keeps it dark unless
I flip it on for a debugging session.

## Config

All env-driven. Cluster defaults live in the Deployment's ConfigMap; secrets
come from the `controlplane-secrets` Secret. The groups that matter most:

- **Kubernetes** — `KUBECONFIG`, `GAME_SERVERS_NAMESPACE`
- **Hetzner** — `HCLOUD_TOKEN`, `HCLOUD_REGION`, `HCLOUD_SERVER_TYPE`, `HCLOUD_SSH_KEY_ID`, `HCLOUD_FIREWALL_ID`, `HCLOUD_NETWORK_ID`
- **Temporal** — `TEMPORAL_ADDRESS`, `TEMPORAL_NAMESPACE`, `TEMPORAL_TASK_QUEUE`, optional TLS paths
- **Autoscaler** — cooldowns, thresholds, worker caps, budget caps, reconcile intervals
- **k3s join** — `K3S_SERVER_URL`, `K3S_JOIN_TOKEN`, installer URL and SHA
- **Ansible** — enable flag, playbook path, SSH key path
- **Server** — `LISTEN_ADDR`, `ENABLE_DEBUG_ENDPOINTS`
- **Logging** — `LOG_LEVEL`, `LOG_FORMAT`
- **Safety** — `DRY_RUN`

### Validation rules I learned the hard way

- `HCLOUD_TOKEN` is always required.
- In live mode (`DRY_RUN=false`), the process also requires the k3s join settings and `ANSIBLE_SSH_KEY_PATH`.
- If Ansible is enabled, `ANSIBLE_PLAYBOOK_PATH` is required.
- Safe default is `DRY_RUN=true`.
- Safe default is `ENABLE_GAME_WORKER_SCALEDOWN=false`.

The validation is strict on purpose. I'd rather a deploy refuse to come up
than a deploy come up *almost* right and start making expensive cloud calls.
