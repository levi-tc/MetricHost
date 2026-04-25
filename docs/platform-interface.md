# Platform Interface (Frontend)

The customer-facing Next.js application for MetricHost — the entire surface a
paying customer interacts with, from the marketing site through deployment,
billing, and the live game-server console.

This is a public engineering write-up of the work I did on the
`platform-interface` repo. The production source is private; what follows is
the system shape, the decisions, the failure modes I hit, and the contributions
that took the UI from "renders pages" to "survives Stripe round-trips, control
plane stress, and webhook-driven console deluges."

## Deeper reading

This page is the overview. The detailed walkthroughs live alongside it:

| Doc                                                                | What's in it                                                       |
| :----------------------------------------------------------------- | :----------------------------------------------------------------- |
| [platform-interface/architecture.md](platform-interface/architecture.md)       | Process model, render strategies, BFF hat, config validation       |
| [platform-interface/session-and-api.md](platform-interface/session-and-api.md) | The auth + API client core. Token flow, CSRF, dedup, OpenAPI gate  |
| [platform-interface/state-and-stores.md](platform-interface/state-and-stores.md) | Where state lives, stores vs hooks, optimistic actions, lifecycle  |
| [platform-interface/console.md](platform-interface/console.md)                 | WebSocket / STOMP, dedup, reconnect, optimistic echo               |
| [platform-interface/security.md](platform-interface/security.md)               | Threat model, CSP nonce dead-end, sanitization, MFA, test surface  |
| [platform-interface/deployment.md](platform-interface/deployment.md)           | CI pipeline, multi-stage Docker, Cloudflare Tunnel, kube-guard reuse|
| [platform-interface/observability.md](platform-interface/observability.md)     | Health, runtime checks, debug checklist, what is deliberately absent|
| [platform-interface/pages.md](platform-interface/pages.md)                     | Full route map, layout structure, patterns for adding pages        |

## What this documents

The platform interface is a single Next.js 16 app on the App Router. It is the
**Backend-for-Frontend** for the customer experience — it owns session cookies,
mediates Stripe return flows, proxies WebSocket upgrades into the gateway, and
enforces a 6-tier feature matrix on the client side. The browser never sees a
raw access token.

It is reactive on purpose. It does not own product business rules, it does not
talk to the game-server pods directly, and it does not know about Hetzner
workers. Everything goes through the platform gateway.

## Core invariants

These were the non-negotiables that shaped every design decision:

1. Tokens are never accessible to client JavaScript. Refresh lives in an
   `HttpOnly` cookie; access lives in a tab-local in-memory store and is
   refreshed through a server route.
2. The UI must remain usable while the platform gateway is degraded — 401 is
   handled with a single deduplicated refresh, not a logout cascade.
3. Stripe return flows must be **resumable**. A user closing the tab mid-flow,
   refreshing, or coming back later must land in a recoverable state.
4. The OpenAPI contract is enforced at build time. Routes that do not exist on
   the backend cannot be called from the frontend.
5. Hibernation, error, and lifecycle states are mutually consistent. There is
   no UI state where the only available button is one that cannot succeed.

## Runtime architecture

```
Browser
  -> Next.js (App Router, SSR)
  -> BFF route (HttpOnly session cookies)
  -> Platform Gateway
  -> 9 Spring Boot microservices (auth, server, user, billing, hibernation, ...)

Browser
  -> WebSocket /ws/console
  -> Gateway
  -> server-service (STOMP broker)
  -> game pod stdout
```

One process serves several cooperating surfaces:

- **Marketing site** (`/`) — single-page hero, features, pricing, games, CTA. SSR.
- **Auth pages** (`/login`, `/register`, `/forgot-password`, `/reset-password`, `/verify-email`, `/mfa`) — SSR + CSR mix.
- **Dashboard** — protected, CSR. 8 sections: overview, servers, deploy wizard, server detail (overview / console / files / backups / hibernation / advanced), analytics, billing, games, logs, settings, status, team.
- **BFF API routes** — `/api/auth/session` GET/POST/DELETE and `/api/auth/session/refresh` for HttpOnly-cookie session management.
- **WebSocket console** — STOMP 1.2 over WS, session-bound handshake, batched log ingestion.

Detailed page map: [platform-interface/pages.md](platform-interface/pages.md).

## Session model

Tokens flow through a deliberately narrow path:

```
Login -> authApi.login()
      -> POST /api/auth/session   (BFF route, server-side)
      -> sets HttpOnly + Secure + SameSite=Lax cookies
      -> access token kept in-memory (tokenStore)
      -> refresh token in HttpOnly cookie only
```

A 401 from the gateway triggers exactly one refresh, even under burst — the
in-flight refresh promise is shared across concurrent failed requests, so a
hundred parallel requests that 401 trigger one refresh, not a hundred. After
refresh succeeds, the original requests retry once.

The auth provider treats transient billing-refresh 4xx as **non-terminal**.
Earlier versions logged the user out on every entitlement refresh blip, which
turned a Stripe webhook lag into an annoying "you've been signed out" dance.

## Type-safe contract

The platform exposes 9 microservices behind one gateway. The merged OpenAPI
spec is committed as a submodule. A Node script consumes it and produces a
SHA-256-checksummed route manifest:

```ts
// Compile error if the route does not exist in the contract
const url = contractPath('/servers/{id}', { id: serverId })
```

CI runs `pnpm api:contract:check`. The check refuses to fall back to the local
spec when the platform submodule pointer is present, so a stale gitlink fails
the build instead of silently regressing.

## Real-time console

The console is a standalone per-server store, not a React hook. One WebSocket
connection per active server, even if the same server is open in multiple
draggable windows.

Decisions worth surfacing:

- **History on connect** — the last 200 lines are fetched via HTTP before
  subscribing to live updates, so the user opens to a populated buffer instead
  of a blank screen that fills in over time.
- **Optimistic command echo** — typed commands render as `> command`
  immediately, before the server acknowledges. Unacknowledged commands are
  reconciled when the server-side echo arrives.
- **Fingerprint deduplication that allows real repeats** — pure content-hash
  dedup dropped legitimate repeated log lines (e.g. `Player joined` twice in 30
  seconds). The fingerprint includes a timestamp bucket, so true duplicates
  within ~50ms collapse but legitimate repeats survive.
- **In-band commands** — RCON-style commands ride the existing WS channel, not
  a new HTTP round-trip per keystroke.
- **Graceful teardown** — STOMP UNSUBSCRIBE + DISCONNECT before socket close,
  so the broker stops pushing immediately rather than waiting for a TCP RST.
- **Exponential reconnect** — 1s -> 2s -> 4s -> 8s capped, max 10 attempts. A
  10s heartbeat keeps the path through proxies alive.
- **Lifecycle feedback before the API call** — Stop / Restart / Kill / Start /
  Hibernate / Wake all inject `[INFO]` console messages synchronously, so the
  user sees instant feedback even if the action takes seconds to propagate.
- **Color codes** — Minecraft `§` codes and ANSI escapes mapped to Tailwind
  classes; the same renderer covers history, live stream, and injected system
  messages.

Detailed walkthrough: [platform-interface/console.md](platform-interface/console.md).

## Billing and Stripe round-trips

Stripe Checkout looks linear and is not. The user can close the tab, refresh,
come back tomorrow, hit back, or land mid-webhook. The frontend has to absorb
all of those without losing state or kicking the user out.

Specific things I shipped:

- **Persisted pending checkout state** across navigation and refresh. A user
  returning from Stripe lands in the same recovery flow whether the tab was
  alive or not.
- **Entitlement refresh that does not log the user out**. Earlier versions
  invalidated the session on transient 4xx during refresh. Now the auth
  provider keeps a valid session through a billing-refresh window.
- **Confirm-style paid upgrades**. The backend uses Stripe's confirm flow for
  in-app paid plan changes; the UI surfaces the pending state explicitly
  instead of an ambiguous transition.
- **No forced session refresh after checkout**. Earlier versions force-refreshed
  the session on return from Stripe, which churned auth state for no benefit.
- **Pending checkout reconciliation** survives if entitlements lag the webhook
  — the UI keeps polling on a backoff and resolves once the gateway sees the
  upgrade.

## Hibernation UX

Warm Sleep is the product's flagship differentiator: sub-second resume from a
hibernated game server. The UI surface is small but state-dense.

- **Sleeping banners** on every server view with one-click wake.
- **Smart polling with exponential backoff** during a wake. Dormant servers
  don't hammer the hibernation service.
- **Hibernation type, reason, and duration** rendered in the game pod panel.
  Soft-sleep no longer mislabels as deep-hibernate.
- **Force Wake** for stuck `WAKING` state. Users can escape a stuck wake
  attempt instead of waiting for a backend timeout.
- **Status precedence**:
  - `ERROR` always shows Start, regardless of stale hibernation state.
  - `STOPPED` checks hibernation for Wake-vs-Start.
  - Only `ERROR` bypasses hibernation state entirely.

Earlier versions had hibernation state blocking Start on crashed servers — a
small bug with a big impact, because the only path off ERROR was a button the
user could not see.

## Security

The platform interface is the public-facing edge of MetricHost. Everything
that follows is paranoid by default.

- **BFF session cookies** — HttpOnly, Secure, SameSite=Lax. Access token in
  memory, refresh token in HttpOnly cookie only.
- **CSRF double-submit** — `csrf_token` cookie + `X-CSRF-Token` header on
  mutating requests, with timing-safe comparison.
- **Open redirect prevention** — `getSafeRedirect()` blocks protocol-relative
  URLs (`//evil.com`), backslash tricks (`/\evil.com`), and encoded bypasses.
  All untrusted redirects fall back to `/dashboard`.
- **Security header suite** — HSTS preload, `X-Content-Type-Options`,
  `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, dynamic CSP
  set per-request in `proxy.ts` so `connect-src` can reference the gateway URL
  from env.
- **Regression tests for real CVEs** — `cve-mitigations.test.ts` (~13KB)
  covers open redirect, CSRF bypass, timing attacks, XSS via redirect, and
  token leakage. These are not theoretical; each test corresponds to an
  actual issue found and fixed during the project.

### CSP nonce dead-end

I prototyped nonce-based CSP (`'nonce-...' 'strict-dynamic'`) and reverted it.
Next.js 16's proxy function does not propagate the `x-nonce` request header
into rendered `<script>` tags, so the browser blocks every hydration script.
React's auto-escaped JSX output mitigates the residual `'unsafe-inline'` risk,
and dynamic CSP in `proxy.ts` keeps the rest of the surface tight. The
investigation is documented inline in the test suite so the next person
considering the same path finds the prior art.

## Adaptive polling

Polling is cheap until it isn't. The interface tunes per surface:

- **Servers list** — 2s during status transitions (`STARTING`, `STOPPING`,
  `RESTARTING`), 10s when idle.
- **Hibernation** — exponential backoff during wake. A wake that takes 30s
  doesn't trigger 30 sequential pokes.
- **Server metrics** — fixed 5s, paused on tab blur.
- **Console history** — fetched once on connect, then live via WS.
- **Billing entitlements** — only on explicit user action or Stripe return.

## Design system

The visual language is built on Tailwind v4 with a 640-line custom CSS layer
on top. oklch color tokens, full light/dark mode, and a deliberate "premium
hardware" feel.

Surface components I built:

| Component         | Purpose                                       |
| :---------------- | :-------------------------------------------- |
| `.chrome-text`    | Premium chrome gradient text effect           |
| `.hero-title`     | Hero gradient with drop shadow                |
| `.glass-panel`    | Solid dark panel with inset highlight         |
| `.spec-card`      | Hover-activated card with shimmer border      |
| `.btn-glow`       | Button with blur glow on hover                |
| `.grid-bg`        | Subtle grid background pattern                |
| `.glow-line`      | Horizontal gradient separator                 |

Animations include a CSS `preserve-3d` rotating cube nav, a multi-axis
tesseract loop, a breathing pulse on the popular pricing tier, scale-translate
mobile-app-open transitions, and a 4-stage staggered hero entrance with spring
easing.

The window-manager surface (Safari-style inline tabs, deploy `+` button,
drag-and-drop window chrome, traffic-light controls, mobile server switcher)
is a custom implementation. There is no windowing library underneath it.

18 shared UI primitives wrap Radix (Dialog, Dropdown, Tabs, Label) plus a
styled `Select`, Sonner-based toasts, an animated logo, and the draggable
window chrome.

## Tier-gated feature matrix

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

A `platform-access.ts` module is the single source of truth for the matrix on
the client side; routes and components ask it directly.

## Testing

- **Vitest 4 + Testing Library + jsdom**
- 19 test files across 6 categories

| Category           | Files | Focus                                                                            |
| :----------------- | :---- | :------------------------------------------------------------------------------- |
| **Security**       | 5     | CSRF validation, session parsing, CVE mitigations, sanitization, API client      |
| **Auth**           | 5     | Page redirects, session recovery, token refresh, BFF routes                      |
| **Billing**        | 4     | Background refresh, checkout sync, upgrade flow, usage metrics                   |
| **API**            | 2     | Contract integrity, feature support verification                                 |
| **Infrastructure** | 2     | Proxy configuration, server connection resolution                                |
| **User**           | 1     | Current user service                                                             |

The security suite is regression-first. Every test in `cve-mitigations.test.ts`
maps to an actual issue caught during review or in production.

## CI / CD

```
+-----------+    +------------------+    +---------+    +--------+
| Validate  | -> | Build Docker     | -> | Deploy  | -> | Verify |
| tests,    |    | multi-stage,     |    | k3s     |    | pod    |
| lint,     |    | SHA-tagged       |    | rollout |    | health |
| contract, |    |                  |    |         |    |        |
| build     |    |                  |    |         |    |        |
+-----------+    +------------------+    +---------+    +--------+
```

| Stage        | Actions                                                        |
| :----------- | :------------------------------------------------------------- |
| **Validate** | Submodule checkout -> contract check -> test -> lint -> build |
| **Build**    | Multi-stage Dockerfile, Git-SHA tag, gzip tarball export       |
| **Deploy**   | SCP image to VPS via Cloudflare Tunnel -> k3s import -> rollout|
| **Verify**   | Pod readiness polling (6 attempts, 10s intervals)              |

Triggers: push to `main` (excluding Markdown-only changes), `[skip CI]`
workflow guard, `workflow_dispatch` for manual deploys, and submodule pointer
bumps for the platform repo.

The same Cloudflare Tunnel approach used by the control-plane deploy is reused
here, so CI never needs a public-facing port on the core VPS.

## What I built, concretely

Highlights of the contributions in this project:

- **BFF session model** — HttpOnly cookies, in-memory access tokens, dedicated
  refresh route, deduplicated refresh under burst 401s, retry-once semantics
  on failed requests after refresh.
- **Type-safe OpenAPI contract** — build-time route validation against the
  merged 9-microservice spec, SHA-256 checksumming, CI gate that refuses to
  validate against the fallback spec when a submodule pointer exists.
- **WebSocket console** — STOMP 1.2 client, per-server singleton store,
  history-on-connect, optimistic echo, timestamp-bucketed dedup, exponential
  reconnect, in-band commands, graceful teardown, color-code rendering, and
  `injectSystemMessage()` for synchronous lifecycle feedback.
- **Stripe round-trip resilience** — persisted pending checkout state,
  entitlement refresh that does not log the user out, confirm-style paid
  upgrades, post-checkout session safety.
- **Hibernation UX** — sleeping banners, exponential-backoff wake polling,
  Force Wake escape hatch, status-precedence rules that fixed the
  "ERROR-server has no Start button" class of bugs.
- **Server lifecycle** — `startServer` made fire-and-forget to match
  stop/restart/kill, smooth `RESTARTING -> STARTING -> ACTIVE` transitions,
  `getRestartCommand()` mirroring backend `resolveRestartCommand()` per game.
- **Adaptive polling** — 2s/10s servers, exponential hibernation, blur-aware
  metrics, on-action billing.
- **Security suite** — CSRF double-submit with timing-safe compare, open
  redirect defenses (protocol-relative, backslash, encoded), full header
  suite, dynamic per-request CSP in `proxy.ts`, regression tests for every
  CVE-class issue caught during the project.
- **Custom window manager** — Safari-style inline tabs in the title bar, a
  deploy `+` button, drag-and-drop window chrome, traffic-light controls,
  multi-window per-server isolation, and a separate mobile tab switcher that
  changes content (not just URL) on switch.
- **Universal `ServerTabs`** — consistent tab navigation across Overview,
  Console, Files, Backups, Hibernation, Advanced, extracted to a shared
  component for reuse.
- **Connection details normalization** — backend sometimes surfaced
  container-local addresses like `localhost`. The UI now swaps in the actual
  hostname the user reached, with a reusable parsing layer plus tests.
- **Notification center** — bell icon + dropdown for platform-wide events.
- **Domain unification** — standardized references to `metrichost.net`
  across the surface.
- **CI through Cloudflare Tunnel** — same SSH-via-tunnel approach used by
  the control plane, applied to the standalone frontend deploy.

## Quality gates

The project enforces these in order; CI fails on the first mandatory gate that fails:

```bash
pnpm api:contract:check
pnpm test
pnpm lint
pnpm build
```

Plus, on the deploy job, pod-readiness polling with bounded retries.

## Repository map (in the private upstream)

If you have access to the upstream Next.js source, the high-value reading set
is:

- `src/app` — App Router pages and BFF API routes
- `src/components/landing` — marketing site sections
- `src/components/servers` — universal `ServerTabs` and window manager
- `src/components/ui` — shared UI primitives (Radix wrappers + custom)
- `src/lib/api/client.ts` — typed fetch with auto-401 refresh and CSRF
- `src/lib/api/contract.ts` — type-safe route contract validator
- `src/lib/api/websocket.ts` — STOMP 1.2 WebSocket client
- `src/lib/api/services` — domain API modules (auth, servers, billing, ...)
- `src/lib/api/hooks` — React data hooks with adaptive polling
- `src/lib/security` — CSRF, session, sanitize
- `src/lib/platform-access.ts` — tier-gated feature matrix
- `src/__tests__` — Vitest suite (security, auth, billing, contract, infra)
- `proxy.ts` — Next.js proxy with dynamic CSP
- `next.config.ts` — gateway rewrites and static security headers
- `scripts/generate-platform-contract.mjs` — OpenAPI -> route manifest codegen
- `.github/workflows/deploy.yml` — 4-stage CI/CD

## Mental model for contributors and agents

- The safest framing is **"BFF for the gateway"**, not "client of N microservices."
- The browser never sees a raw token. If a code path needs one, it is wrong.
- The contract is the source of truth. If a route does not exist in the
  contract, do not call it; bump the submodule and regenerate.
- Polling is adaptive on purpose. Tightening a poll interval without justifying
  it is a regression.
- Stripe round-trips can be resumed from any point. New billing UI must keep
  that property.
- Server status precedence is `ERROR > hibernation > STOPPED > running`. New
  buttons need to respect that order or the user gets stuck.
- Console messages must be testable. Anything synchronous goes through
  `injectSystemMessage()` so it can be asserted in tests, not chased through
  WebSocket frames.
- CSP changes need to be verified by the security suite. The dynamic CSP in
  `proxy.ts` is the place to change directives; the static headers in
  `next.config.ts` are not.

## Tech stack summary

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

## Timeline (condensed)

Newest first. Each entry is a shipped change in `main`.

### 2026-04 — Recent

- Instant status updates via WebSocket on server detail page
- Replace native selects with styled `Select` component
- Soft-sleep no longer shows as deep hibernate
- Dashboard overview missing hibernation/wake status badges
- Polish wake-on-connect UX and console log cutoff
- Notification center with bell icon and dropdown
- Standardize domain references to `metrichost.net`

### 2026-03-29 — CSP refactor

- Move CSP from static `next.config.ts` to dynamic `proxy.ts` so `connect-src`
  can reference `PLATFORM_GATEWAY_URL` env var.
- Investigate nonce-based CSP — reverted (Next.js 16 proxy doesn't inject `x-nonce`).
- Update `cve-mitigations.test.ts` to verify CSP is set in `proxy.ts`.

### 2026-03-24 — Server action priority

- ERROR servers always show Start regardless of stale hibernation state.
- STOPPED servers still check hibernation for Wake-vs-Start; only ERROR bypasses.

### 2026-03-22 — Console feedback + lifecycle

- `startServer` made fire-and-forget (matches stop/restart/kill).
- Initial network rate now shows "Measuring…" instead of cumulative bytes.
- Smooth restart status transitions (`RESTARTING -> STARTING -> ACTIVE`).
- Instant console feedback for all action buttons.
- `getRestartCommand()` mirrors backend `resolveRestartCommand()` per game.
- `injectSystemMessage()` for `[INFO]` lifecycle messages.
- Force Wake button for stuck WAKING state.

### 2026-03-21 — State-machine alignment

- Hibernation button rendering deduplication.
- Server button states aligned with backend state machine.
- Lifecycle console feedback for start/stop/kill/restart.
- Minecraft `§` color codes and ANSI escapes rendered with Tailwind classes.
- Console auto-scroll on initial load and reconnect.

### 2026-03-19 — Hibernation UX + ServerTabs

- Hibernation UX — sleeping banners, one-click wake, smart polling with backoff.
- Universal `ServerTabs` (Overview/Console/Files/Backups/Hibernation/Advanced).
- Enable File Manager for all subscription tiers.
- Console layout cleanup — compact flexbox, all controls visible.

### 2026-03-18 — Enterprise WebSocket console

- WS-first commands, batched log ingestion, optimistic command echo.
- Enterprise error contract — `formatApiError` + deploy-page client-side validation.
- Session persistence — hydrate `tokenStore` after BFF refresh.

### 2026-03-15 — Frontend deploy

- Enterprise frontend deploy — CI-side Docker builds, readiness checks.
- Wire proxy as Next.js middleware; remove destructive token clearing.
- Display server connection details (address, host, port).

### 2026-03-12 — Billing recovery

- Stabilize billing checkout refresh flow.
- Auth session recovery after Stripe checkout.
- Retry session recovery on login return.

### 2026-03-07 — Initial dashboard surface

- Complete dashboard — analytics, billing, games, logs, settings, team, deploy, server detail.
- Auth pages — forgot-password, MFA, reset-password.
- Empty-state handling across analytics/billing/server flows.
