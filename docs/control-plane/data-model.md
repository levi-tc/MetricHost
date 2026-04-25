# What's in Postgres

Worker lifecycle truth lives in **two** places: Temporal (durable workflow
execution) and Postgres (the operational view that humans, dashboards, and the
orphan-cleanup loop need at speed). Both have to agree, and when they don't
that's the bug to chase first.

```mermaid
erDiagram
    worker_nodes ||--o{ worker_lifecycle_events : "logs"
    worker_nodes ||--o{ workflow_operations : "tracks"
    worker_nodes ||--o{ capacity_snapshots : "snapshots"

    worker_nodes {
        uuid worker_id PK
        text status "provisioning|ready|draining|destroyed|failed"
        text region
        text node_name
        timestamptz created_at
        timestamptz updated_at
        timestamptz destroyed_at
        numeric hourly_cost
    }
    worker_lifecycle_events {
        bigserial id PK
        uuid worker_id FK
        text event_type "provision_*|drain_*|destroy_*|failure"
        text step
        jsonb details
        timestamptz at
    }
    workflow_operations {
        text workflow_id PK
        text workflow_type
        uuid worker_id FK
        text status
        timestamptz started_at
        timestamptz ended_at
    }
    capacity_snapshots {
        bigserial id PK
        uuid worker_id FK
        int cpu_allocatable_millicores
        bigint memory_allocatable_bytes
        int pod_capacity
        int pod_allocated
        timestamptz at
    }
```

## Tables

### `controlplane.worker_nodes`

System of record for managed workers.

- worker identity
- status (`provisioning`, `ready`, `draining`, `destroyed`, `failed`)
- region
- node name (set once it's joined to k3s)
- created / updated / destroyed timestamps
- hourly cost

Status transitions are guarded so a worker can't move backwards (e.g.
`destroyed → ready`) without an explicit recovery path. Easier to add a path
later than to silently allow a transition I didn't think about.

### `controlplane.worker_lifecycle_events`

Append-only audit log. Every workflow step that materially changes worker
state writes an event:

- provision started / completed / failed
- drain started / completed / aborted
- destroy started / completed
- failure events with the failing step and an error class

This is the table I read when I want a *narrative* of what happened to a
specific worker, including the failed branches that the `worker_nodes` row
alone won't show.

### `controlplane.workflow_operations`

Lightweight workflow tracking that complements Temporal history:

- workflow type
- workflow ID
- start / end timestamps
- final status
- worker ID where applicable

Why a separate table when Temporal already stores history? Speed and locality.
This table is in the same database as `worker_nodes` and
`worker_lifecycle_events`, so a single SQL query can answer "for this worker,
what workflows ran and how did each end?" — which Temporal alone makes
annoying.

### `controlplane.capacity_snapshots`

Per-node capacity snapshots — CPU, memory, pod-slot capacity, allocatable —
written by the reconciler on a tick. Used for trend dashboards that span
windows Prometheus retention can't cover.

## How the tables get used

- The autoscaler reads `worker_nodes` for in-flight worker accounting before starting a provision workflow.
- Workflows write all four tables.
- `/debug/capacity` reads in-memory state, not these tables. I don't want a debug endpoint sitting in the database hot path.
- The orphan-cleanup loop reads `worker_nodes` plus the Hetzner and Kubernetes views, then writes lifecycle events to record what it reconciled.

## Migrations

The schema is managed by SQL migrations packaged with the binary. Migrations
run on startup *before* anything else starts — informers don't sync, the
autoscaler doesn't tick, the HTTP server doesn't serve readiness, until the
schema is current.

That ordering matters. It removes a class of bug where a fresh deploy on a new
schema would start serving traffic against an old DB shape and produce
genuinely confusing failures.
