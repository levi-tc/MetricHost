# Observability

Observability ships with the code, not in a follow-up PR. Grafana dashboards,
Prometheus alerts, and the ServiceMonitor all live in the deploy tree, so the
metrics surface always matches whatever version is running.

## HTTP surface

The control plane's HTTP server exposes:

| Endpoint            | What it's for                                                |
|---------------------|--------------------------------------------------------------|
| `/healthz`          | Liveness only. `200` if the process is up.                   |
| `/readyz`           | `200` only when informers are synced and Postgres is reachable when configured. |
| `/metrics`          | Prometheus scrape target.                                    |
| `/debug/capacity`   | JSON dump of cluster + scaling state. Off unless `ENABLE_DEBUG_ENDPOINTS=true`. |

`/healthz` and `/readyz` are deliberately separate. Liveness only fails if the
process itself is dead. Readiness reflects whether downstream dependencies are
actually usable — informers synced, Postgres reachable. Most "is the control
plane okay?" questions are about readiness, not liveness.

## Metrics that matter

Three buckets.

### Capacity pressure

- count of `Pending` game pods, with reason classification
- per-node capacity, refreshed every reconciler tick
- in-flight provision and drain workflows

### Scaling decisions

- scale-up decisions taken
- scale-up decisions **suppressed**, with the suppression reason as a label
  (cooldown, regional cap, global cap, budget cap, parallel limit, etc.)
- scale-down decisions taken
- scale-down decisions suppressed, with reason

The suppressed-reason metric is the one I actually look at first when "the
system isn't scaling and I want to know why." It maps directly onto the gate
stack inside the autoscaler, so you can read it as "where in the decision did
we bail."

### Lifecycle and cost

- active worker count, by region and status
- estimated hourly cost
- workflow operation success / failure counters

## Alerts

Two flavors.

### Application-level

Suppressed scale-ups with no human override, prolonged drain failures, orphan
cleanup hits, workflow failure rate.

### Control-plane-level

These got added after the deploy hardening incident:

- elevated `kube-apiserver` 5xx rate
- `rancher-webhook` unavailable
- `metrics-server` unavailable

Their job is to make the *real* failure pageable. Before these existed, on-call
would chase whichever symptom screamed loudest — usually the wrong place.

## Dashboards

Grafana dashboards sit next to the alerts in the deploy tree. The default
panels:

- pending pods over time
- active workers by region and status
- in-flight workflows
- decision and suppression rates by reason
- estimated cost over time

## Capacity snapshots

A periodic snapshotter writes per-node capacity into Postgres
(`controlplane.capacity_snapshots`). That backs longer-window trend dashboards
that Prometheus retention is too short to answer on its own.

## When the control plane is misbehaving

The order I work in:

1. Check `/readyz` first. If informers or Postgres are unhealthy, everything downstream will look broken regardless of what's actually wrong.
2. Check `/metrics` and the dashboards for pending pods, worker counts, suppressed scale-up reasons.
3. Check Temporal for running or failed workflows.
4. Check `controlplane.worker_nodes` and `controlplane.workflow_operations` for drift between what we expect and what we persisted.
5. Check Kubernetes node labels before assuming the autoscaler logic is wrong.

Most "the autoscaler isn't doing its job" reports turn out to be steps 1–3.
