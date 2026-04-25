# Observability

A frontend has a different observability story than a backend. There's
no `/healthz`, no Prometheus scrape target, no internal queues to
measure. What you have instead is: the user's experience as the metric,
and the runtime checks you ship to catch silent regressions.

## Health checks

Next.js doesn't expose a built-in health endpoint, but the deploy
needs one. The Kubernetes Deployment uses `GET /` as the readiness
probe — if the home page renders, the process is healthy enough to
serve traffic.

The home page is a good probe target because:

- It's SSR, so it exercises the render pipeline.
- It hits no downstream service. A gateway outage doesn't fail the
  probe, which is correct — the frontend can still serve marketing
  while the gateway is degraded.
- It's the most cached page in the system. The probe is cheap.

There's no separate `/api/health` endpoint. We considered adding one
that pings the gateway; we decided against it because the frontend's
job during a gateway outage is to fail gracefully, not to declare
itself unhealthy and rolling-restart.

## What "monitoring the frontend" actually means

Three distinct concerns:

1. **Did the deploy work** — the rollout finished, pods are ready, the
   readiness probe is green.
2. **Are users hitting errors** — JS errors, failed API calls, broken
   redirects.
3. **Is the experience degraded** — slow first paint, slow API
   responses, failed WebSocket connects.

Each gets a different surface.

## (1) Deploy health

The deploy workflow's verify stage is the first signal. If pods don't
go ready in 6×10s, the workflow fails and the rollout is rolled back
to the previous SHA. The control-plane alert set covers the underlying
cluster — if k3s is degraded, both deploys fail loud and we look there
first, not at app code.

Beyond that, the same Prometheus scrape that monitors gateway latency
catches frontend issues at the edge: 5xx rate at the gateway, p95
latency, error rate per route. If a frontend bug causes a flood of
malformed requests, the gateway sees it first.

## (2) User-visible errors

The auth provider, API client, and console store all surface errors
the same way:

- Non-fatal: a Sonner toast with a clear, non-technical message.
  ("Couldn't refresh your billing — try reloading.")
- Fatal: a redirect to `/login` for auth issues, or a full-page error
  state for everything else. The full-page error has a "Try again"
  button that re-mounts the failing component, not a hard reload.

There is no client-side error reporting service wired up at this
point. We considered Sentry; the integration cost wasn't worth it for
a v1 surface that talks to one well-instrumented gateway. If error
budgets start being a problem, that's the first thing to add.

## (3) Experience signals

The signals we actually watch:

| Signal                       | Where it surfaces                  | What it tells us                        |
| :--------------------------- | :--------------------------------- | :-------------------------------------- |
| Gateway p95 latency          | Backend dashboards                 | API slowness reaching the user          |
| Gateway 5xx rate             | Backend dashboards                 | Real failures the user sees             |
| WebSocket connect rate       | server-service metrics             | Console reliability                     |
| WebSocket reconnect rate     | server-service metrics             | Network or proxy churn                  |
| Failed login rate            | auth-service metrics               | Backend auth issues, not frontend       |
| Stripe webhook lag           | billing-service metrics            | Drives the Stripe reconciliation UX     |

All of these are gateway-side metrics. The frontend doesn't need its
own Prometheus surface; it's a thin shell around the gateway, and the
gateway is well-instrumented.

If we ever needed frontend-native metrics (real-user TTFB, hydration
time, route-level error rate), the right plug-in point is a tiny
client-side beacon to a `POST /api/metrics` BFF route that fans out to
Prometheus. Designed for, not built.

## Runtime checks

The frontend ships with a small set of self-checks that run on every
production boot:

- **Env var sanity** — `PLATFORM_GATEWAY_URL` is set, parses as a URL,
  uses HTTPS. If not, the process logs a warning at startup. We don't
  fail boot — there are valid local-dev cases for HTTP — but the
  warning is loud.
- **Contract checksum match** — the contract checksum baked into the
  build is logged on startup. If the upstream gateway's `/openapi`
  hash doesn't match (when the gateway exposes one), a warning is
  logged. This is a development aid; it's not a hard gate.
- **CSP sanity** — `proxy.ts` asserts that the constructed CSP string
  contains `frame-ancestors`, `connect-src`, and `script-src`
  directives before sending it. A malformed CSP is a silent security
  regression; this catches misconfiguration in code review when the
  test suite would catch it in CI.

## Test surface as observability

The Vitest suite doubles as observability for behaviors that don't
have a runtime metric:

| Suite                          | What it catches                                                  |
| :----------------------------- | :--------------------------------------------------------------- |
| `cve-mitigations.test.ts`      | Regression on any of the named CVE-class issues                  |
| `csrf.test.ts`                 | Timing-safe compare regressions                                  |
| `auth-provider.test.ts`        | "Logged out during entitlement refresh" regression               |
| `console-store.test.ts`        | Dedup correctness, optimistic echo, system message injection     |
| `billing-checkout.test.ts`     | Stripe round-trip reconciliation                                 |
| `contract.test.ts`             | OpenAPI contract integrity                                       |

Each of these is the first place we'd notice a regression. If a test
in the security suite starts failing in a PR, that's the alert.

## Quick debug checklist

When the frontend is misbehaving:

1. **Is the gateway healthy?** Hit `/api/auth/session` with an active
   cookie and check the response. If it's 5xx or hangs, the issue is
   downstream.
2. **What does the deploy look like?** `kubectl get pods -n frontend`,
   `kubectl rollout history deployment/frontend`. Recent rollback?
   Stuck pod? Image pull error?
3. **Browser console.** Look for CSP violations, network errors,
   uncaught exceptions. CSP violations especially — they're easy to
   miss in code review and very visible in the console.
4. **Network tab.** Check whether `Set-Cookie` is arriving on
   `POST /api/auth/session`. Check whether `X-CSRF-Token` is going out
   on mutating requests. Check whether the gateway URL in `connect-src`
   matches what the WebSocket is actually trying to reach.
5. **Test suite.** Run `pnpm test` locally on the suspected area. If
   a regression test exists, it's the fastest path to a confirmed
   diagnosis.

If you're missing any of those, you're still diagnosing symptoms.

## What this layer deliberately doesn't do

- **No client-side telemetry pipeline yet.** The case for it is real;
  the case against it (privacy review, vendor selection, integration
  surface, CSP impact) was bigger than v1 wanted to carry.
- **No log forwarding from the frontend pod beyond stdout.** k3s
  collects stdout via the node logging stack; nothing app-level is
  shipped separately.
- **No A/B framework.** The 6-tier feature matrix is the only client
  branching surface; flags would be one more thing to keep in sync
  between frontend and backend, and we don't currently need them.
- **No client-side performance budgets enforced in CI.** Lighthouse
  exists; we don't gate on it because the SSR marketing page is the
  only performance-sensitive surface and it's small enough to eyeball.
