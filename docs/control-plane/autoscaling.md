# Autoscaling

Two halves with very different risk profiles. Scale-up costs money if I get it
wrong. Scale-down costs *data* if I get it wrong. So they're written like
they're scared of each other.

## Scale-up

A new worker only gets considered when a game pod is:

- still `Pending`,
- pending *for capacity* (not for an image pull, not for some unrelated
  scheduling predicate — I check the reason),
- and has been pending longer than `SCALE_UP_PENDING_THRESHOLD_SECONDS`.

Before any cloud call, the decision walks a stack of gates:

- cooldown between scale-up actions
- global worker cap
- optional regional worker caps
- optional hourly cloud budget cap
- max parallel provision workflows
- in-flight worker count from Postgres

If a decision survives all of that, it kicks off `ProvisionWorkerWorkflow` on
Temporal. The workflow:

1. Records workflow start.
2. Creates the Hetzner server.
3. Inserts a worker row with status `provisioning`.
4. Waits for cloud-init to finish.
5. Waits for the k3s node to join and become `Ready`.
6. Runs Ansible hardening on a best-effort basis.
7. Marks the worker `ready`.
8. Writes lifecycle events to the audit log.

If any step fails *after* the VPS exists, the workflow's compensation path
destroys the server. There is no scenario where a half-provisioned VPS
sits around without a workflow either trying to finish it or undo it.

```mermaid
flowchart TD
    Start([Workflow start]) --> Rec[Record start in DB]
    Rec --> Cre[Create Hetzner server]
    Cre --> Ins[Insert worker row<br/>status = provisioning]
    Ins --> CI[Wait for cloud-init]
    CI --> J[Wait for k3s node Ready]
    J --> Ans[Best-effort<br/>Ansible hardening]
    Ans --> Rdy[Mark worker ready]
    Rdy --> Log[Write lifecycle events]
    Log --> Done([Done])

    Cre -. fail .-> Comp[Compensate:<br/>destroy server +<br/>mark failed]
    Ins -. fail .-> Comp
    CI -. fail .-> Comp
    J -. fail .-> Comp
    Ans -. fail .-> Comp
    Comp --> End([Failed])
```

### The pod-slot exhaustion thing

There was a class of "we should be scaling up, why aren't we?" bugs where the
cluster was actually under capacity pressure but the `Pending` reason looked
like a pod-slot limit instead of node capacity. The autoscaler now classifies
that case correctly, so on-demand provisioning kicks in instead of the system
sitting there politely waiting for slots to free up.

That one took longer to find than I'd like to admit.

## Scale-down

Off by default unless `ENABLE_GAME_WORKER_SCALEDOWN=true`. The default is off
because the cost of an aggressive scale-down on stateful workloads is *much*
higher than the cost of an idle worker.

A worker becomes a drain candidate when **all** of these hold:

- it's a game worker
- it's schedulable
- it has zero game pods
- it has zero attached volumes
- it's been empty for `SCALE_DOWN_QUIET_PERIOD_SECONDS`

If that worker is still `ready` and there's no drain workflow running, the
autoscaler kicks off `DrainWorkerWorkflow`. The workflow is paranoid on
purpose:

1. Cordon the node.
2. Wait up to 30 minutes for the worker to become drain-safe.
3. Abort and uncordon if it doesn't empty in time.
4. Delete the k3s node object.
5. Destroy the Hetzner VPS.
6. Mark the worker `destroyed` in Postgres.

**Drain-safe** = no active game pods on the node *and* no active
`VolumeAttachment` objects targeting it. The workflow never deletes a game
pod itself — pod departure is the workload's job. The workflow's job is to
wait for it and clean up safely.

```mermaid
flowchart TD
    Cand([Drain candidate]) --> Cor[Cordon node]
    Cor --> Wait[Wait up to 30 min]
    Wait --> S{Drain-safe?<br/>zero pods<br/>AND<br/>zero VolumeAttachments}
    S -->|timeout| Abort[Uncordon node<br/>+ leave worker alone]
    Abort --> End1([Aborted])
    S -->|yes| Del[Delete k3s node object]
    Del --> Dest[Destroy Hetzner VPS]
    Dest --> Mark[Mark worker destroyed<br/>+ write lifecycle event]
    Mark --> End2([Done])
```

### Worker lifecycle state machine

Statuses recorded in `controlplane.worker_nodes`. Transitions are guarded —
nothing moves backwards without an explicit recovery path.

```mermaid
stateDiagram-v2
    [*] --> provisioning : provision workflow starts
    provisioning --> ready : cloud-init OK +<br/>k3s join +<br/>hardening
    provisioning --> failed : any step fails<br/>(compensating destroy)
    ready --> draining : scale-down<br/>candidate
    draining --> ready : timeout<br/>(uncordon)
    draining --> destroyed : drain-safe<br/>+ VPS destroyed
    failed --> [*]
    destroyed --> [*]
```

## Cost and region caps

Two related guardrails sit outside the per-decision gates:

- **Hourly budget cap** — sums the hourly cost of active workers and refuses scale-up that would push us over.
- **Regional caps** — upper bound per Hetzner region, so a runaway scale-up can't pile everything into one region.

These get checked *before* the global cap, so a regional saturation case fails
fast with a clear suppressed-reason metric instead of churning.

## Orphan cleanup

A periodic workflow cross-checks three sources of truth:

- Hetzner managed worker servers
- Kubernetes worker nodes
- Postgres worker records

It cleans up the obvious mismatches:

- VPS exists, no DB record → record it, classify it, let scale-down handle it later
- k8s node exists, no DB record → same shape
- DB record exists but the VPS *and* the node are both gone → mark `destroyed`

This is the loop that keeps me from waking up to silent drift between three
independent systems.
