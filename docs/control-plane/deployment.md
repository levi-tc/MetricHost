# Deployment

Three layers, each with one job. The interesting parts aren't the layers
themselves — they're what happens when k3s is having a moment and CI tries to
deploy anyway.

```mermaid
flowchart LR
    subgraph L1["1. Baseline infra"]
        TF[Terraform<br/>Hetzner: networks,<br/>firewalls, DNS]
    end
    subgraph L2["2. Core node bootstrap"]
        BC[bootstrap-central-vps.sh<br/>rsync + build image<br/>+ k3s import]
        BO[bootstrap-core.sh<br/>Traefik, cert-manager,<br/>observability, Temporal,<br/>Rancher, controlplane]
        BC --> BO
    end
    subgraph L3["3. In-cluster manifests"]
        KM[Namespace, RBAC,<br/>ConfigMap, Deployment,<br/>Service, ServiceMonitor,<br/>NetworkPolicy]
    end
    TF --> BC
    BO --> KM
```

## 1. Baseline infra (Terraform)

Terraform owns the long-lived Hetzner stuff: networks, firewalls, DNS records.
DNS is gated when Cloudflare inputs are missing so a half-configured run still
applies cleanly instead of crashing partway through. I'd rather no DNS than
half-applied DNS.

## 2. Core node bootstrap (shell)

`scripts/bootstrap-central-vps.sh`:

- syncs the sibling platform repo and this repo to the core VPS
- builds the control-plane image *on the box* (no registry round-trip)
- imports the image into k3s on the remote host
- kicks off the on-box bootstrap script

`scripts/bootstrap-core.sh`:

- verifies k3s is alive
- labels the core node
- creates namespaces
- deploys Traefik and cert-manager
- deploys platform workloads from the sibling repo
- deploys observability
- deploys Temporal
- deploys Rancher
- applies control-plane kustomize manifests

## 3. In-cluster manifests

Boring stuff: namespace, ServiceAccount + RBAC, ConfigMap, Deployment,
Service, ServiceMonitor, NetworkPolicy. Important boring stuff, but boring.

The interesting parts are everywhere else.

---

## Deploy hardening

This is the bit I'd put on a slide if I were explaining what I learned on
this project.

### What kept happening

For a while, deploys would intermittently die with stuff like:

- `kubectl create namespace` failing with `failed calling webhook "rancher.cattle.io.namespaces"`
- `no endpoints available for service "rancher-webhook"`
- repeated `http: Handler timeout` in k3s logs
- `Failed to get storage metrics ... etcd-0 ... context deadline exceeded`
- multiple unrelated system components degrading at the same time — Rancher,
  `metrics-server`, aggregated APIs

My first instinct: "Rancher is broken, retry it." That was wrong, repeatedly.

The actual root cause was almost always a transient control-plane degradation:

- API server gets slow / starts timing out
- aggregated APIs and internal authz calls start failing
- admission webhooks lose availability or fail closed
- namespace creation and manifest apply fail
- CI surfaces whichever symptom is closest to the user-facing command — *not*
  the upstream cause

`rancher-webhook` was the loudest victim. It wasn't the origin.

### What changed

I built a shared guard helper (`scripts/lib/kube-guard.sh`) that does the
following before sensitive operations touch the cluster:

- API-server stability check via `kubectl get --raw='/readyz?verbose'`
- Rancher webhook endpoint check when Rancher is installed
- bounded retries scoped to *known* transient failure classes:
  - webhook endpoint gaps
  - handler timeouts
  - `context deadline exceeded`
  - transient `InternalError` / service unavailable
- automatic diagnostic dumps when retries are exhausted, so the next failure
  message points at the root cause instead of whatever happened last

```mermaid
flowchart TD
    Op([Sensitive kubectl op]) --> RZ{API server<br/>readyz OK?}
    RZ -->|no| Back[Back off + retry]
    Back --> RZ
    RZ -->|Rancher installed| WH{Rancher webhook<br/>endpoints OK?}
    RZ -->|no Rancher| Run
    WH -->|no| Back
    WH -->|yes| Run[Execute kubectl op]
    Run -->|success| Done([Done])
    Run -->|deterministic<br/>error| Diag[Emit diagnostic dump<br/>+ fail loud]
    Run -->|known transient<br/>class| Cnt{Retries<br/>remaining?}
    Cnt -->|yes| Run
    Cnt -->|no| Diag
    Diag --> Fail([Fail])
```

That guard is reused by both:

- `scripts/bootstrap-core.sh` — for on-box bootstrap and recovery
- `.github/workflows/deploy-controlplane.yml` — for CI-driven deploys

Same behavior in both places. No more "it works in CI but not on the box"
or vice versa.

The deploy steps that go through the guard:

- namespace creation
- secret creation
- kustomize apply
- manifest apply
- deployment image updates
- rollout waits

I also pushed control-plane health into Prometheus so the actual blast radius
is pageable, not just whatever symptom screamed loudest:

- elevated `kube-apiserver` 5xx rate
- `rancher-webhook` unavailable
- `metrics-server` unavailable

### How to figure out what kind of failure you're looking at

Before changing code, classify what you're seeing.

Probably an **infra / control-plane** issue if you see:

- `http: Handler timeout`
- `context deadline exceeded`
- `the server is currently unable to handle the request`
- `no endpoints available for service "rancher-webhook"`
- multiple system namespaces failing together
- `metrics-server`, Rancher, or aggregated APIs failing at the same time

Probably an **app / manifest** issue if:

- the API server is healthy
- `readyz` is stable
- system services are healthy
- only one app deployment is failing
- the error points at bad manifests, invalid fields, bad images, or missing secrets

Quick rule of thumb:

- many cluster services failing together → start with k3s and node health
- only this deployment failing while everything else is happy → start with manifests and app config

For agents specifically: **don't infer "Rancher outage" from a webhook error
alone.** Correlate API-server health, service endpoints, pod restarts, and
system namespace status first. Prove a control-plane diagnosis before guessing
from the last visible error message.

### CI through Cloudflare Tunnel

Deploy SSH runs over a Cloudflare Tunnel, so CI never needs a public-facing
SSH port on the core VPS. The tunnel terminates inside the VPC; CI auths to
the tunnel rather than to a port on the open internet. Smaller attack surface,
simpler firewall rules, no clever WireGuard config to maintain.

---

## Files to read before changing deploy behavior

In the upstream Go repo, the minimum useful reading set is:

- `scripts/bootstrap-core.sh`
- `scripts/lib/kube-guard.sh`
- `.github/workflows/deploy-controlplane.yml`
- `deploy/prometheus/alerts.yaml`
- whichever subtree under `deploy/` you're touching

If the change affects baseline host behavior, also:

- `scripts/bootstrap-central-vps.sh`
- `terraform/cloud-init/core.yaml.tmpl`

## Contribution rules I follow here

If you're touching deploy automation:

- extend the shared guard helpers; don't copy-paste more inline shell
- assume `kubectl` can fail transiently when the cluster is wobbly
- only retry known transient classes — don't hide deterministic manifest errors behind blanket retries
- keep failure output diagnostic and human-readable
- preserve idempotency for namespace and secret creation
- prefer fail-safe over aggressive rollout speed
- if you change rollout order, explain why the new order is safe
- if you change cluster health assumptions, update the alerts too

### What good changes look like

- making deploy steps idempotent
- adding readiness or endpoint gates before sensitive operations
- tightening diagnostics so the first failure message is closer to root cause
- adding targeted alerts for real control-plane failure modes
- reducing coupling between unrelated rollout phases

### What bad changes look like

- adding blind sleeps instead of health checks
- retrying every error indiscriminately
- bypassing admission or readiness failures without diagnosing them
- treating webhook failures as application failures by default
- making scale-down, cleanup, or destructive actions more aggressive *during* degraded control-plane periods (please don't)

### What evidence to collect before proposing a fix

Minimum useful set:

1. `kubectl get --raw='/readyz?verbose'`
2. `kubectl get pods -A`
3. `kubectl get svc,endpoints -n cattle-system rancher-webhook`
4. `journalctl -u k3s` around the failure window
5. rollout / pod status for the failing component

If you don't have that yet, you're still diagnosing symptoms.
