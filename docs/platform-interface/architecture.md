# Architecture

The platform interface is one Next.js 16 app that wears two hats: the
customer-facing UI, and the BFF (Backend-for-Frontend) for the gateway. Both
hats run inside the same process, which is the part that matters for how
everything else is shaped.

## Process assembly

On startup the Next.js server:

1. Boots the App Router with SSR for marketing and auth, CSR for the dashboard.
2. Loads `proxy.ts` as the request middleware. This is where dynamic CSP
   headers get attached, because Next.js 16's static `headers()` config can't
   read env vars per-request.
3. Wires `next.config.ts` rewrites that point browser requests at the gateway
   under `/api/*` and `/ws/*`.
4. Mounts the BFF routes under `/api/auth/*` — these are the only server-side
   handlers that touch refresh tokens directly.

The browser side bootstraps on first page load:

1. The auth provider tries to rehydrate from the BFF session cookie via
   `GET /api/auth/session`.
2. If a session is alive, it pulls the user profile and entitlements once,
   then yields control to React.
3. The API client sets up its in-memory `tokenStore` and a single shared
   refresh promise (so burst 401s only trigger one refresh).

Nothing else gets to render until that first session check resolves. The
loading state is intentional — flashing an unauthenticated dashboard for half
a second before redirecting felt cheap.

## The two hats

### Hat 1: customer UI

A standard Next.js App Router app. Route groups are used for `(auth)` to
share the auth-aware layout without polluting URLs. The dashboard is a
client-rendered tree under `app/dashboard/` because every screen needs live
data and most of them have at least one WebSocket or polling concern.

The marketing page (`/`) is the exception — it's pure SSR with no data
fetches. ~28KB of hand-tuned JSX, hydrates fast, no client-side waterfall.

### Hat 2: BFF for the gateway

Three routes:

- `POST /api/auth/session` — sets HttpOnly session cookies after login
- `DELETE /api/auth/session` — clears them on logout
- `POST /api/auth/session/refresh` — exchanges the refresh cookie for a new
  access token

Plus `next.config.ts` rewrites that proxy `/api/*` to the gateway, attaching
the session cookie on the way through. The browser never holds a raw token,
and the gateway gets a clean `Authorization` header.

This is the part that's easy to get wrong. The temptation when starting out
is to put the access token in `localStorage` because it's three lines of
code. I did exactly that on a previous project. The BFF pattern is more
moving parts, but you stop having to argue about XSS exfiltration and you
stop reinventing token rotation.

## Render strategy by surface

| Surface              | Strategy                  | Why                                           |
| :------------------- | :------------------------ | :-------------------------------------------- |
| Marketing (`/`)      | SSR, no client data       | SEO, first-paint, no live state               |
| Auth pages           | SSR shell + CSR forms     | SSR redirect logic, CSR for form interaction  |
| Dashboard            | CSR                       | Live data on every screen                     |
| Server detail tabs   | CSR + WebSocket           | Console needs streaming                       |
| BFF API routes       | Node runtime              | Need cookie writes + same-origin gateway calls|

## Configuration model

Runtime config is env-based, same as everything else here. The frontend's
own knobs are small:

- **Gateway**: `PLATFORM_GATEWAY_URL` (server-side rewrites), `NEXT_PUBLIC_API_URL` (public, defaults to same-origin), `NEXT_PUBLIC_GATEWAY_URL` (WebSocket override).
- **Runtime**: `NODE_ENV` controls Secure cookie flags. `NEXT_TELEMETRY_DISABLED=1` is set in the Dockerfile because nobody asked for telemetry.

Validation rules worth knowing:

- `PLATFORM_GATEWAY_URL` must be set at runtime in production. If it isn't,
  the proxy rewrite still works (rewrites can use the request origin), but
  CSP `connect-src` won't have a gateway entry and WebSocket upgrades will
  fail.
- `NEXT_PUBLIC_*` is baked in at build time. Changing it in prod requires a
  rebuild, not just a restart. Learned this one the dumb way.

## Why dynamic CSP

CSP lives in `proxy.ts`, not `next.config.ts`. Three reasons:

1. `connect-src` needs the gateway URL from env, and `next.config.ts`'s
   `headers()` runs at build time.
2. We wanted to try nonce-based CSP (`'nonce-...' 'strict-dynamic'`) without
   a rebuild dance. (Spoiler: that experiment failed for a different reason —
   see [security.md](security.md).)
3. Static headers in `next.config.ts` and dynamic ones in `proxy.ts` are easy
   to keep separate because the static ones (HSTS, `X-Frame-Options`,
   etc.) literally never change between environments.

## What lives where

The mental map for new contributors:

- `src/app/` — pages and BFF routes only. No business logic.
- `src/lib/api/` — the typed fetch client, services, hooks, OpenAPI contract.
  This is the most important folder.
- `src/lib/security/` — CSRF, session parsing, sanitize. Small, dense, has
  the most tests per line.
- `src/components/ui/` — primitives. If something is reusable across more
  than one feature, it lives here.
- `src/components/landing/`, `src/components/servers/`, etc. — feature-scoped
  components. Don't import from one feature folder into another; lift to
  `ui/` instead.
- `src/__tests__/` — Vitest. Mirrors the source layout so finding the test
  for a file is `find` away.

## What it deliberately does not do

- It does not own state for anything that has to outlive a tab close. That's
  what the gateway and Postgres are for.
- It does not retry mutations on its own. A `POST /servers` that 500s does
  not get re-fired; the user sees an error and decides. Auto-retrying
  mutations is how you get duplicate Stripe checkouts.
- It does not do client-side feature flags. Tier gating is read from
  entitlements; everything else is either on or off in code.
- It does not talk to microservices directly, ever. Everything goes through
  the gateway.
