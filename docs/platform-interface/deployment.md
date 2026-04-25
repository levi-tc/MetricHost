# Deployment

The frontend deploys as a single Docker image into the same k3s cluster
the control plane runs on. The interesting parts are the contract gate,
the build pipeline, and how the deploy fits in next to the control
plane's hardening rules.

## Layers

Three layers, each with a clearly bounded job:

1. **CI build (GitHub Actions)** — validate, build the Docker image, tag
   with the commit SHA, export as a gzipped tarball.
2. **Image transport** — SCP the tarball to the core VPS via Cloudflare
   Tunnel; import into k3s on the remote.
3. **k3s rollout** — `kubectl set image` on the Deployment, then poll
   pod readiness with bounded retries.

No Helm. No ArgoCD. The deploy is a shell script and a workflow file,
because the platform fits in your head and adding a CD tool would have
been one more thing to debug.

## Validate stage

```
checkout (with platform submodule)
  -> pnpm install (frozen lockfile)
  -> pnpm api:contract:check
  -> pnpm test
  -> pnpm lint
  -> pnpm build
```

Order matters. Contract first because if the contract is broken,
nothing else has a chance of being right. Lint after tests because lint
is fast and tests give better feedback when they fail.

The contract check refuses to validate against the local fallback spec
when the platform submodule pointer is present. This was added after a
near-miss where a stale gitlink caused CI to silently validate against
an old local spec.

## Build stage

Multi-stage Dockerfile, three stages:

```
Stage 1: deps
  - alpine + node 22
  - pnpm install --frozen-lockfile

Stage 2: builder
  - copy deps
  - copy source
  - pnpm build (Next.js standalone output)

Stage 3: runner
  - alpine + node 22
  - copy standalone output
  - non-root user (nextjs:1001)
  - CMD ["node", "server.js"]
```

The runner stage is ~150MB. There's no `node_modules` because the
standalone output bundles only what's actually imported. Telemetry is
disabled via `NEXT_TELEMETRY_DISABLED=1` baked into the runner.

Tagged with the Git SHA, never `latest` for production. `latest` is
only used for local dev builds, and the Dockerfile is the same — there's
no separate dev image to drift out of sync with prod.

## Deploy stage (the Cloudflare Tunnel bit)

SSH used to be on a public-facing port on the core VPS. That's a bad
default — every port-scanner on the internet pokes at it, and rotating
keys becomes a pain because you have to stay reachable through the
rotation.

We moved deploy SSH onto a Cloudflare Tunnel:

- The core VPS runs `cloudflared` as a service. It dials out to
  Cloudflare; nothing inbound is exposed.
- CI authenticates to the tunnel using a service token, not a password
  or SSH key on a public port.
- The control-plane deploy uses the same approach. One tunnel, two
  consumers.

The script flow:

1. CI gzips the image tarball locally.
2. SCP's it through the tunnel to `/tmp/frontend-<sha>.tar.gz` on the VPS.
3. Runs `sudo k3s ctr images import` to load it into containerd.
4. `kubectl set image deployment/frontend frontend=...:<sha>`.
5. `kubectl rollout status deployment/frontend --timeout=2m`.

`sudo` on the import is a recent fix — `k3s ctr` requires root, and the
deploy user doesn't have it transparently.

## Verify stage

After rollout, the workflow polls pod readiness:

- 6 attempts, 10 seconds apart.
- Failure on any attempt with no other ready pods = workflow fails.
- Failure with at least one ready pod = workflow waits and retries.

The 10-second interval matches the readiness probe interval. Polling
faster than the probe is wasted work; polling slower wastes deploy time.

## How this slots into the control-plane hardening

The control-plane deploy doc has a section on transient k3s API server
degradation and a shared `kube-guard.sh` helper that retries
`kubectl` calls under specific failure classes. The frontend deploy
uses the same helper for:

- `kubectl set image`
- `kubectl rollout status`
- `kubectl get pods` during verify

That means a transient API server blip during a frontend deploy gets
retried with the same logic as a control-plane deploy, instead of
bouncing the whole workflow. Both deploys also share the same
diagnostic dump that emits when retries are exhausted, so a deploy
failure points at root cause instead of at the symptom.

If the cluster genuinely is degraded, the frontend deploy will fail
fast with a clear error pointing at the API server, not at the deploy
script. That's the goal.

## The standalone-deploy guard

There's a `[skip CI]` workflow guard that skips the deploy when the
commit message contains `[skip CI]`. This sounds trivial; it stopped a
real class of bug.

Pointer-only commits — bumping the platform submodule, updating a
README, fixing a typo — were running the full Validate → Build →
Deploy cycle. That's 4-5 minutes of CI per pointer commit, and it had
caused at least one rollout that didn't need to happen during a
sensitive backend deploy window.

Now: pointer commits add `[skip CI]` and the deploy doesn't fire.
Submodule pointer bumps still trigger validation when they imply real
changes; the skip is opt-in per commit.

## Triggers

| Trigger                          | Behavior                                                |
| :------------------------------- | :------------------------------------------------------ |
| Push to `main`                   | Full pipeline                                           |
| Push to `main` (Markdown only)   | Skipped (path filter)                                   |
| Push to `main` with `[skip CI]`  | Skipped (commit-message guard)                          |
| `workflow_dispatch`              | Full pipeline, manual                                   |
| Submodule pointer bump           | Triggers validation (contract regenerates)              |
| PR to `main`                     | Validate only — no build, no deploy                     |

## Files to read before changing deploy behavior

For humans and agents, the minimum useful reading set in the upstream
Next.js repo is:

- `.github/workflows/deploy.yml`
- `Dockerfile`
- `next.config.ts`
- `proxy.ts`
- `scripts/generate-platform-contract.mjs`
- the relevant `kube-guard.sh` invocation site

If the change affects how the image is built, also read:

- `package.json` (scripts and ignoreScripts)
- `next.config.ts` (output mode)

## Contribution rules for this area

- Prefer extending the shared guard helper over inline retry logic. The
  control-plane deploy and frontend deploy share that helper on
  purpose.
- Assume `kubectl` can fail transiently during cluster instability.
  Retry only known transient failure classes.
- Keep the runner image small. New runtime deps go through review;
  most of what people want to add belongs in the builder stage.
- Don't bake env-specific values into the image. CSP gateway URL,
  public API URL, etc. all come from runtime env.
- Don't add `latest` tags to production rollouts. SHA tags or nothing.

### What good changes look like

- making the validate stage faster without weakening the contract gate
- shrinking the runner image
- adding readiness gates that catch degraded states earlier
- moving more deploy steps under the shared guard

### What bad changes look like

- adding sleeps instead of readiness checks
- skipping the contract check "because the backend hasn't merged yet"
- bypassing CSP changes through static config
- making the deploy faster by removing verification

### How to debug a failing deploy

Minimum useful evidence:

1. The CI logs for all four stages.
2. `kubectl get pods -n frontend` and `kubectl describe pod ...` on any
   non-ready pod.
3. `kubectl logs ...` for the most recent pod restart.
4. `kubectl rollout history deployment/frontend` to see what changed
   between the last good rollout and this one.
5. The same control-plane evidence (`/readyz?verbose`, system pod
   health) if multiple things failed at once.

If you're missing any of those, you're still diagnosing symptoms.
