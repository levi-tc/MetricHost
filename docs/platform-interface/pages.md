# Pages and routes

The full surface map. Useful when you're trying to remember which route
group a thing lives in, or when you need to add a new page and want to
match an existing pattern.

## Marketing (public, SSR)

| Route                | Description                                                          |
| :------------------- | :------------------------------------------------------------------- |
| `/`                  | Full landing page. Hero, features, pricing, games, testimonials, CTA |
| `/logo-showcase`     | Brand logo showcase                                                  |
| `/logo-variants`     | Logo variant gallery                                                 |

The landing page is one ~28KB JSX file. I left it as one file on
purpose — it's hand-tuned, every section talks to the next, and
splitting it into ten components was making it worse, not better. The
inverse of "small files" wisdom, but it's the right call for this
particular surface.

## Auth (`(auth)` route group)

Route group means the URLs are flat (`/login`, `/register`, etc.)
while the layout is shared.

| Route               | Description                                                         |
| :------------------ | :------------------------------------------------------------------ |
| `/login`            | Email + password login. Redirects authenticated users to dashboard. |
| `/register`         | New account registration                                            |
| `/forgot-password`  | Initiates password recovery                                         |
| `/reset-password`   | Token-based password reset                                          |
| `/verify-email`     | Email verification flow                                             |
| `/mfa`              | TOTP MFA challenge                                                  |

All auth pages are SSR shells with CSR forms inside them. The shell
handles "you're already logged in, redirect to dashboard"; the CSR
form handles the actual interaction. Splitting it this way means a
logged-in user doesn't see a flash of the login form before redirecting.

## Dashboard (protected, CSR)

The dashboard is gated behind `<AuthGuard>`. If the auth state is
`unauthenticated`, the guard redirects to `/login?redirect=<intended>`
with a `getSafeRedirect`-validated target.

### Top-level

| Route               | Description                                          |
| :------------------ | :--------------------------------------------------- |
| `/dashboard`        | Overview — server grid, quick stats                  |
| `/dashboard/servers`| Server list + management                             |
| `/dashboard/analytics` | Resource analytics + metrics                      |
| `/dashboard/billing`| Subscription, invoices, Stripe checkout              |
| `/dashboard/games`  | Game catalog browser                                 |
| `/dashboard/logs`   | Activity / event log                                 |
| `/dashboard/settings`| User preferences + profile                          |
| `/dashboard/status` | Platform health status                               |
| `/dashboard/team`   | Team management                                      |

### Server-scoped

| Route                                     | Description                              |
| :---------------------------------------- | :--------------------------------------- |
| `/dashboard/servers/deploy`               | New server deployment wizard             |
| `/dashboard/servers/[id]`                 | Server detail — overview, status, controls |
| `/dashboard/servers/[id]/console`         | Live WebSocket console (STOMP)           |
| `/dashboard/servers/[id]/files`           | FTP file manager                         |
| `/dashboard/servers/[id]/backups`         | Backup management                        |
| `/dashboard/servers/[id]/hibernation`     | Warm Sleep settings                      |
| `/dashboard/servers/[id]/advanced`        | Advanced server configuration            |
| `/dashboard/games/[slug]`                 | Game detail page                         |

The server-scoped routes share a `<ServerTabs>` component that's
extracted to `components/servers/server-tabs.tsx`. Adding a new sub-page
is one entry in the tab list plus the new route file. The component
handles state-machine-aware tab disabling (e.g. console disabled on
ERROR servers), so a new sub-page doesn't need to re-derive that.

## BFF API (server-side, Node runtime)

| Route                            | Method | Purpose                                        |
| :------------------------------- | :----- | :--------------------------------------------- |
| `/api/auth/session`              | GET    | Check active session state + expiry metadata   |
| `/api/auth/session`              | POST   | Persist tokens as HttpOnly cookies             |
| `/api/auth/session`              | DELETE | Clear session cookies (logout)                 |
| `/api/auth/session/refresh`      | POST   | Refresh access token via cookie                |

These are the only handlers in `app/api/`. Everything else under
`/api/*` is a `next.config.ts` rewrite to the gateway. The split is
deliberate: BFF routes own cookie writes and refresh; everything else
should be transparent forwarding.

There is no `/api/csrf` endpoint. CSRF tokens are issued in the same
cookie write as the session cookie — the client doesn't need to ask
for one separately.

## Layout structure

```
app/
├── layout.tsx              [Root: providers, fonts, toaster]
│
├── page.tsx                [Landing /]
├── logo-showcase/
├── logo-variants/
│
├── (auth)/
│   ├── layout.tsx          [Auth shell: redirect-if-authed]
│   ├── login/
│   ├── register/
│   ├── forgot-password/
│   ├── reset-password/
│   ├── verify-email/
│   └── mfa/
│
├── dashboard/
│   ├── layout.tsx          [<AuthGuard>, sidebar, header]
│   ├── page.tsx
│   ├── servers/
│   │   ├── page.tsx
│   │   ├── deploy/
│   │   └── [id]/
│   │       ├── layout.tsx  [<ServerTabs>]
│   │       ├── page.tsx
│   │       ├── console/
│   │       ├── files/
│   │       ├── backups/
│   │       ├── hibernation/
│   │       └── advanced/
│   ├── analytics/
│   ├── billing/
│   ├── games/
│   ├── logs/
│   ├── settings/
│   ├── status/
│   └── team/
│
└── api/
    └── auth/
        ├── session/
        │   ├── route.ts      [GET, POST, DELETE]
        │   └── refresh/
        │       └── route.ts  [POST]
```

## Patterns to copy when adding a new page

### A new dashboard page

1. Create `app/dashboard/<name>/page.tsx`.
2. Add a sidebar entry in `components/dashboard/sidebar.tsx`.
3. If it needs data, add a hook in `lib/api/hooks/` that wraps the
   service call. Don't fetch directly in the page component.
4. If it needs new API routes, regenerate the contract first
   (`pnpm api:contract:generate`).

### A new server sub-page

1. Create `app/dashboard/servers/[id]/<name>/page.tsx`.
2. Add an entry to the `<ServerTabs>` tab list with the right
   state-machine guards (e.g. `disabledWhen: ['ERROR']`).
3. If it needs WebSocket data, use the existing per-server console
   store pattern. Don't open a new WS unless the page genuinely needs
   one.

### A new auth flow

1. Add it under `(auth)/<name>/page.tsx`.
2. Use the existing form component patterns — don't roll a new form
   library.
3. The `(auth)` layout already handles the "logged in, redirect"
   case, so the page itself only handles the unauthenticated path.

### A new BFF route

This is the rare case. Don't add a BFF route just because you can; it
should only be there if the request needs to read or write cookies,
or do work that can't happen in a rewrite.

If you genuinely need one:

1. `app/api/<name>/route.ts` with the right HTTP method export.
2. Set the runtime explicitly (`export const runtime = 'nodejs'`).
3. CSRF-check on mutating methods unless the route is the auth flow
   itself.
4. Add a test under `src/__tests__/api/`.

## What the route layout deliberately doesn't do

- No nested route groups beyond what's already here. They're powerful
  but they make navigation hard to reason about.
- No catch-all routes (`[...slug]`). All routes are explicit.
- No internationalized routing. The product is English-only at this
  point and adding `/en` / `/de` etc. would have been premature.
- No middleware-based auth. `proxy.ts` is the closest thing to
  middleware in Next.js 16, and we use it for headers, not for
  redirects. Auth redirects happen client-side in `<AuthGuard>`,
  where they have access to the live auth state.
