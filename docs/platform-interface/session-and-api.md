# Session model and API client

This is the core domain of the frontend in the same way autoscaling is the
core domain of the control plane. Everything else routes through it, and
when it breaks, every other surface looks broken.

## Goal

A user can:

- log in once,
- close the browser,
- come back a day later,
- and either land in a logged-in dashboard or get redirected cleanly to login.

A user cannot:

- inspect or exfiltrate their access token via XSS,
- have their session silently expire mid-action without recovery,
- hit a 401 storm if the token expired during a burst of parallel requests,
- get logged out because the billing entitlement endpoint was slow.

These sound obvious. Each one corresponds to an actual incident or
near-miss during the project.

## Token flow (BFF)

```
Login
  -> authApi.login()                    [client]
  -> POST /api/auth/session             [BFF route, server-side]
     |- forwards credentials to gateway
     |- on success, sets:
     |    platform_session  (HttpOnly, Secure, SameSite=Lax)  [refresh]
     |    csrf_token         (readable, SameSite=Lax)
     |    + caches access token in tabbed memory (tokenStore)
  -> redirect to dashboard
```

Refresh:

```
401 from gateway
  -> API client checks: is a refresh already in flight?
       yes -> await the existing promise
       no  -> POST /api/auth/session/refresh
              |- BFF reads platform_session cookie
              |- forwards to gateway
              |- on success: rotate access token in memory, set new refresh cookie
              |- on failure: clear cookie, throw `SessionExpired`
  -> retry the original request once
  -> if still 401, give up and bounce to /login
```

The "is a refresh already in flight" check is a single shared promise. A
hundred parallel requests that 401 trigger one refresh, not a hundred. The
first time I wrote this I forgot the dedup and watched a dashboard load
trigger seventeen refresh calls in 200ms.

## Why a BFF at all

You have three options for storing tokens in a SPA:

1. `localStorage`. Easy, three lines of code, completely vulnerable to XSS.
   Any third-party script with access to your origin can read it.
2. In-memory only. Survives nothing, including a refresh.
3. HttpOnly cookie via a server proxy (BFF). More moving parts, but the
   token is unreachable from JS, and refresh is a single network hop.

We picked (3). The cost is an extra Next.js process and three small route
handlers. The benefit is that "what if a CDN-hosted dependency is
compromised tomorrow" stops being a panic question.

## Same-origin vs cross-origin

Browser requests to the gateway are **same-origin** because of the
`next.config.ts` rewrite — the browser hits `/api/...` on the Next host,
which proxies to the gateway. Cookies ride along automatically. The API
client doesn't attach a Bearer header for these.

Cross-origin requests (rare — image uploads, mostly) get an explicit Bearer.
This is one of the few places the access token leaves the in-memory store,
and it's gated behind an `authenticatedFetch` helper that asserts the
request is in fact cross-origin before attaching it.

There was a subtle bug here: an early version always attached Bearer, even
on same-origin requests. That worked, but it meant the cookie path was
untested. When we tried to remove the redundant Bearer, three things broke.
The fix was to make `authenticatedFetch` enforce one path or the other,
never both.

## CSRF

Same-origin requests with cookies need CSRF protection or anything that can
form-POST to your origin can act as the user.

The implementation:

- `csrf_token` is set by the BFF when the session cookie is set. It is **not**
  HttpOnly — the client needs to read it.
- The API client adds `X-CSRF-Token: <value>` to every mutating request
  (POST/PUT/PATCH/DELETE).
- The gateway compares the cookie value to the header value with
  `timingSafeEqual()`.

Two non-obvious bits:

- `timingSafeEqual` matters even though the token is random. Otherwise a
  patient attacker can extract a valid token character by character via
  timing. Yes, this is paranoid; the test suite proves the comparison is
  constant-time anyway.
- The CSRF cookie is `SameSite=Lax`, which already blocks most cross-origin
  form submissions in modern browsers. The double-submit pattern is a
  belt-and-suspenders move for older browsers and edge embeddings.

## Auto-401 refresh, in detail

Pseudocode of the relevant slice of the API client:

```ts
async function request(input, init) {
  const res = await fetch(input, init)
  if (res.status !== 401) return res

  // Already refreshing? Wait on the same promise.
  if (refreshInFlight) {
    await refreshInFlight
    return fetch(input, init)  // single retry
  }

  refreshInFlight = (async () => {
    try {
      await fetch('/api/auth/session/refresh', { method: 'POST' })
    } finally {
      refreshInFlight = null
    }
  })()

  await refreshInFlight
  return fetch(input, init)
}
```

What the simplified version above hides:

- The retry is **single**. A second 401 after refresh means the session is
  truly dead, not slow. We bounce to login.
- The original `init` has to be cloned. Re-using a `fetch` body that's
  already been read throws.
- `AbortController` on the original request is honored — if the user
  navigated away, the retry doesn't fire.
- The refresh route is the only unauthenticated POST in the API client. It
  bypasses CSRF intentionally because it's authenticated by the refresh
  cookie itself.

## Why session refresh isn't a logout

This was the most important bug fix in the auth stack. Before the fix:

1. User opens billing page.
2. Billing entitlements endpoint takes 2s to respond (Stripe webhook lag).
3. Auth provider's background refresh ticks during that window.
4. Refresh sees a transient 4xx from the entitlements call and decides the
   session is bad.
5. User gets bounced to `/login` mid-checkout.

After the fix:

- Entitlement refresh failures are scoped to the entitlement reducer.
- Only an explicit 401 *on the refresh route itself* invalidates the session.
- The auth provider holds a "refresh in progress" sub-state that doesn't
  cascade into "session dead".

Two lines of state, but they prevented a class of "I lost my Stripe session"
support tickets.

## Type-safe contract

The other half of the API surface is the OpenAPI contract.

The platform exposes 9 microservices behind one gateway. The merged spec is
committed as a git submodule. A Node script (`scripts/generate-platform-contract.mjs`)
parses it and emits:

- `src/lib/api/api-types.ts` — full TypeScript types for every request and
  response shape (~150KB, auto-generated, never edit by hand).
- `src/lib/api/generated/platform-contract.ts` — a route manifest with a
  SHA-256 checksum of the source spec.

`contractPath()` and `contractEndpoint()` build URLs from the manifest with
template parameter checking:

```ts
contractPath('/servers/{id}', { id: serverId })
// -> "/servers/abc123"

contractPath('/servers/{id}', { wrong: 'key' })
// -> compile error: missing 'id'

contractPath('/servers/{not-real}', { id: x })
// -> compile error: not a contract path
```

CI runs `pnpm api:contract:check`. The check:

1. Re-runs the generator against the current submodule.
2. Compares the SHA-256 of the generated manifest to the committed one.
3. Fails the build if they differ.
4. **Refuses to validate against the local fallback spec when a submodule
   gitlink is present.** This was added after a near-miss where a stale
   gitlink caused CI to silently validate against an old local spec.

This is the boring, paranoid kind of build gate. It catches one specific
class of bug — backend renamed an endpoint, frontend was about to ship
against the old name — and it catches it 100% of the time.

## API services

Each domain gets its own service module. They're thin wrappers over the
typed client; the value is in the consistent error handling and the
single-place-to-grep-for-billing-calls property.

| Module           | File                       | Responsibilities                                 |
| :--------------- | :------------------------- | :----------------------------------------------- |
| `authApi`        | `services/auth.ts`         | Login, register, logout, password reset, MFA     |
| `serverApi`      | `services/servers.ts`      | CRUD, start/stop, RCON, scheduled tasks, versions|
| `billingApi`     | `services/billing.ts`      | Plans, subscriptions, invoices, Stripe checkout  |
| `userApi`        | `services/users.ts`        | Profile, preferences, current user, avatars      |
| `imageApi`       | `services/images.ts`       | Game image catalog, custom images                |
| `hibernationApi` | `services/hibernation.ts`  | Warm Sleep status, wake, hibernate, settings     |
| `discoveryApi`   | `services/discovery.ts`    | Active server discovery                          |

The rule: services don't know about React. They take inputs, they return
either a `Result<T>` or throw. Hooks (in `lib/api/hooks/`) wrap them.

## Adaptive polling

Polling is cheap until you have a thousand users on a free tier hitting the
servers endpoint every 2 seconds.

| Surface              | Idle interval | Active interval                |
| :------------------- | :------------ | :----------------------------- |
| Servers list         | 10s           | 2s during status transitions   |
| Server metrics       | 5s            | 5s, paused on tab blur         |
| Hibernation status   | 30s           | exponential backoff during wake|
| Console history      | n/a           | once on connect, then WS       |
| Billing entitlements | n/a           | only on user action / Stripe return |

The transition awareness is the win. A server in `STARTING` for 12 seconds
gets 6 polls. The same server idle in `ACTIVE` for an hour gets 360 polls,
not 1800. Tab-blur pausing on metrics is a free 3x cut of background load
because most users have a dashboard open in a tab they aren't looking at.

## What this layer deliberately doesn't do

- It does not retry mutations. A failed `POST /servers` is the user's call
  to make.
- It does not cache GETs across hooks. There's no SWR / React Query layer.
  The hooks are bespoke because the polling shape varies per surface.
- It does not log requests in production. Sensitive data passes through; we
  don't want it in any client-side log accidentally.
- It does not infer auth state from API responses. The auth provider is the
  one true source for "are we logged in"; services trust it.
