# State and stores

The frontend doesn't have a database. What it has instead is several
small, opinionated stores, each scoped to one concern, plus React hooks
that talk to them. This doc is the mental map for "where does this piece
of state live, and who's allowed to mutate it."

## State, ranked by lifetime

| Lifetime              | Where it lives                          | Examples                                |
| :-------------------- | :-------------------------------------- | :-------------------------------------- |
| **Per-render**        | Component locals, `useState`            | Input field values, modal open flags    |
| **Per-route**         | URL params, hooks scoped to a page      | `?tab=console`, current server ID       |
| **Per-tab (memory)**  | Module-level singletons (stores)        | Access token, console connections       |
| **Per-tab (storage)** | `sessionStorage`                        | Pending Stripe checkout, draggable window positions |
| **Per-session**       | HttpOnly cookies                        | Refresh token, CSRF token               |
| **Persistent**        | The gateway, not us                     | User profile, server config, billing    |

This ordering matters because the question "where does X belong" almost
always has a clean answer once you know how long X has to live.

## The stores

### `tokenStore`

A module-level object with a single in-memory access token and a setter.
Not a hook. Not exported as a context. Direct module import.

Why not a context: the API client is not a React component, and pulling
React out of the API client to make it a hook-only consumer would have
been a worse tradeoff than letting the client read directly from a
module.

Why module-level is safe here: there's exactly one access token per tab,
and the token's life is bounded by the auth provider, which clears it on
logout and on hard refresh failure.

### `console-store`

Per-server singleton. The interesting one.

Each open server has at most one WebSocket. Open the same server in three
draggable windows? Still one connection. Close all three? Connection
torn down with a clean STOMP DISCONNECT.

State held:

- the WebSocket itself
- a circular buffer of recent log lines (capped to keep memory bounded)
- subscriber callbacks (each open window registers one)
- a connection-state machine (`disconnected | connecting | connected | reconnecting | failed`)
- the last seen line fingerprints, for dedup

Mutations come from three sources:

1. Inbound WebSocket frames (`MESSAGE`, batched `ConsoleLogBatch`).
2. User-typed commands (optimistically echoed, then reconciled when the
   server echoes back).
3. Synchronous `injectSystemMessage()` calls from lifecycle action
   handlers — `[INFO] Restarting server...` shows up the instant the user
   clicks Restart, not after the API responds.

The store is intentionally *not* React-aware. Subscribers receive raw
state changes; hooks (`useConsole`) translate them into render-friendly
output.

Detailed walkthrough: [console.md](console.md).

### Auth provider context

A React context, despite what I just said about module-level stores.
This one needs to drive renders — login state changes have to re-render
the whole app, and the easiest way to do that is to put it in a context
and let React do its thing.

Holds:

- `user` — current user profile, or `null`
- `entitlements` — the tier-gated feature set
- `status` — `idle | loading | authenticated | refreshing | unauthenticated`
- `lastError` — the last login/refresh error, for inline display

The `refreshing` sub-state is what stopped the "logged out during Stripe
checkout" bug — see [session-and-api.md](session-and-api.md).

### `sessionStorage` for Stripe round-trips

When a user clicks "Upgrade to PRO", we write a small reconciliation
record to `sessionStorage`:

```ts
{
  intent: 'upgrade',
  fromPlan: 'STARTER',
  toPlan: 'PRO',
  startedAt: 1714032000000,
  checkoutSessionId: 'cs_test_...',
}
```

When the user comes back from Stripe (success or cancel), the billing
page checks `sessionStorage`, finds the record, and either:

- polls entitlements until the upgrade is reflected, with a backoff and
  a hard cap,
- or shows a "your plan is updating, this can take a minute" state while
  it waits,
- or surfaces a clear error if the cap is hit.

`sessionStorage` (not `localStorage`) is deliberate: the record is scoped
to this tab. If the user opens a second tab and pays there, this tab
shouldn't try to reconcile someone else's checkout.

### `localStorage` for window positions

Draggable windows persist their last position so a user who dragged the
console window to the right of their monitor doesn't have to re-drag it
every time they open it. Read on mount, written on drag end (debounced
to avoid hammering the storage API).

This is the most boring use of `localStorage` in the app. No tokens, no
session info, no PII — just `{ x, y, w, h }` per window ID.

## Hooks layer

Hooks are the React-shaped consumers of the stores and services. The
ones worth knowing:

| Hook                 | Wraps                            | Notes                                                                          |
| :------------------- | :------------------------------- | :----------------------------------------------------------------------------- |
| `useServers`         | `serverApi` + adaptive polling   | 2s during transitions, 10s idle. Optimistic actions for start/stop/restart/kill. |
| `useUser`            | `userApi` + auth context         | Returns the current user; refetches on auth-state change.                       |
| `useBilling`         | `billingApi` + sessionStorage    | Owns the Stripe reconciliation flow.                                            |
| `useConsole`         | `console-store`                  | Subscribes a component to a per-server console; disposes on unmount.            |
| `useHibernation`     | `hibernationApi` + backoff       | Smart polling during wake. Force-Wake escape hatch.                             |
| `useImages`          | `imageApi` (cached)              | Game image catalog. Effectively static within a session.                        |
| `useServerMetrics`   | `serverApi` metrics + tab visibility | Pauses when tab is blurred.                                                  |

The pattern is uniform: each hook returns `{ data, loading, error, ...actions }`.
No SWR, no React Query. The needs are bespoke enough (different polling
shapes, different cache lifetimes, different mutation behaviors) that a
generic library would have been more abstraction overhead than payoff.

## Optimistic actions

Server lifecycle actions (Start, Stop, Restart, Kill) update local state
optimistically before the API call resolves:

1. User clicks Stop.
2. `injectSystemMessage('[INFO] Stopping server...')` fires immediately.
3. The server status in `useServers` flips to `STOPPING` locally.
4. The API call goes out.
5. On success, the polling loop picks up the real status from the gateway.
6. On failure, the local state reverts and a toast shows the error.

Step 2 is the critical one. The console showing `[INFO] Stopping server...`
within ~5ms of the click is what makes the UI feel native. Without it
there's an awkward beat between click and feedback that always reads as
"is this thing working?"

## State-machine alignment

Server status is a backend state machine. The frontend mirrors it
without inventing new states. Allowed transitions are:

```
STOPPED -> STARTING -> ACTIVE
ACTIVE -> STOPPING -> STOPPED
ACTIVE -> RESTARTING -> STARTING -> ACTIVE
* -> ERROR
```

Hibernation runs in parallel:

```
ACTIVE -> WARM (soft sleep, ~10s resume)
ACTIVE -> HIBERNATED (deep sleep, ~1s resume from snapshot)
WARM/HIBERNATED -> WAKING -> ACTIVE
```

Button visibility is the cartesian product of those, plus precedence
rules. The rules — distilled after several rounds of "why is the only
button I can see one that 403s":

1. `ERROR` always shows Start. No hibernation check.
2. `STOPPED` checks hibernation first; shows Wake if `WARM`/`HIBERNATED`,
   otherwise Start.
3. Transitional states (`STARTING`, `STOPPING`, `RESTARTING`, `WAKING`)
   show a disabled spinner with status text. No actions until the
   transition resolves.
4. `WAKING` for >60s shows a Force Wake escape hatch. The wake might be
   genuinely stuck and the user shouldn't have to wait for a backend
   timeout.

These rules live in one function (`getAvailableActions(server)`) so any
new button has exactly one place to slot in.

## What this layer deliberately doesn't do

- No global state library (Redux, Zustand, Jotai). Each store is scoped
  to one concern; if a state lives in two scopes, that's a code smell, not
  a reason to globalize.
- No persistent client-side cache. The gateway is the cache. We re-fetch
  on mount because mounts are infrequent and the bandwidth cost is small.
- No Service Worker. We considered it for offline console replay; the
  payoff was too small for the integration cost.
- No optimistic mutations on Stripe-related state. Billing has to be
  precisely correct or it gets ugly fast.
