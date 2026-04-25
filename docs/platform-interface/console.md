# Real-time console

The live console is the single feature in this app that has to feel
*good*. Everything else can be a 200ms-late render and nobody notices.
The console is the user typing commands at a thing they expect to talk
back, and any lag here reads as "is the server even alive."

## Pipeline

```
Browser
  |  STOMP 1.2 over WebSocket
  v
Gateway  /ws/console
  |
  v
server-service  (STOMP broker)
  |
  v
Game pod stdout (via `kubectl exec` style stdin/stdout)
```

STOMP gives us subscriptions, batched messages, ack semantics, and a
clean DISCONNECT frame. Plain WS would have worked but we'd have
reinvented those four things.

## Per-server singleton stores

Each open server has at most one WebSocket. Open the same server in
three draggable windows? Still one connection. Close all three? The
connection is torn down with a clean STOMP DISCONNECT.

Why a store and not a hook:

- The connection has to outlive component unmounts. A user dragging a
  window across the screen briefly unmounts and remounts the inner
  console — we don't want to reconnect every time.
- Multiple subscribers (multiple open windows of the same server) need
  to see the same buffer. A hook can't easily share that without lifting
  state, and lifting state into a global hook is just a worse store.

The store exposes `subscribe(serverId, callback)` and tracks active
subscribers. When the last subscriber unsubscribes, a 5-second
"someone might come back" grace timer starts; if nothing subscribes
again in 5s, the connection closes.

## History on connect

The first thing the store does after the WS opens is fetch the last
200 log lines via HTTP. Reasons:

1. The user just opened the console. They want to see *what's going on*,
   not what's about to happen.
2. STOMP only delivers messages from the moment of subscription. Without
   the HTTP backfill, you'd open a quiet server and stare at a blank
   buffer.
3. The HTTP fetch is parallel to the STOMP subscribe, so by the time the
   user can read the first historical line, live messages are already
   wired up.

There was a race condition I had to fix here: live messages arriving
before history finished loading would get prepended out of order. The
fix is a small staging buffer for live messages while history is
loading; once history lands, the staged buffer is sorted by timestamp
and merged.

## Optimistic command echo

User types `say hello` and hits Enter. What happens, in order:

1. Client renders `> say hello` in the buffer immediately.
2. Client sends a STOMP `SEND` to `/app/console/{serverId}` with the
   command.
3. Server processes the command, the game pod prints `[Server] say
   hello` to stdout.
4. The stdout line streams back through the broker as a `MESSAGE` frame.
5. The dedup layer recognizes the echo and merges it with the local
   `> say hello` instead of duplicating it.

Step 5 is where the dedup gets interesting. See the next section.

## Fingerprint dedup that allows real repeats

The naive approach: hash the line content, drop duplicates. This works
right up until two players named `Steve` join your Minecraft server
30 seconds apart and the second `Steve joined the game` gets eaten.

The fix: the fingerprint is `hash(content) + floor(timestamp / 50ms)`.

- True duplicates from broker re-delivery or echo merging fall in the
  same 50ms bucket and get collapsed.
- Real repeats (same line, seconds apart) fall in different buckets and
  are kept.

50ms is a magic number that came from looking at actual broker timing.
Re-deliveries we observed were always within ~10ms of each other; real
repeats were always 100ms+ apart. 50ms is the cleanest split I could
find. If you push it to 200ms you start eating real events; if you
drop it to 10ms you start letting echo dupes through.

## Lifecycle feedback

When the user clicks Stop / Restart / Kill / Start / Hibernate / Wake,
the console shows `[INFO] Stopping server...` *before* the API call
returns. This is one of the small things that takes the UI from "feels
like a web app" to "feels like a control panel."

The mechanism is a single function:

```ts
injectSystemMessage(serverId: string, line: string)
```

It writes a synthetic line into the per-server buffer with a special
fingerprint that the dedup layer recognizes (so a real broker message
with the same content doesn't get eaten by the synthetic one). The
function returns synchronously; the line is on screen by the next
animation frame.

## Color codes and ANSI

Game servers emit two flavors of formatting:

- Minecraft-style `§` codes (`§a` for green, `§l` for bold, etc.).
- ANSI escape sequences (`\x1b[31m` for red).

Both are mapped to Tailwind classes by a small renderer. The renderer
is shared between history, live stream, and `injectSystemMessage`, so
synthetic `[INFO]` lines render with the same styling as real server
output.

There was an early version that just stripped color codes for safety.
That worked but the console looked dead. Putting the colors back was a
noticeable quality bump for ~150 lines of code.

## Reconnect

Connection state machine:

```
disconnected -> connecting -> connected
connected -> reconnecting -> connecting (+1 attempt) -> connected
            \-> failed (after 10 attempts)
```

Backoff is `1s, 2s, 4s, 8s, 8s, ...` capped at 8s, max 10 attempts. The
cap is intentional — if the gateway is genuinely down, we don't want to
sit at 8s forever pinging it; if it's a network blip, 10 attempts is
more than enough. After `failed`, the user gets a "Reconnect" button
and we stop trying on our own.

A 10s heartbeat keeps the connection alive through proxies that close
idle TCP. It's a STOMP heartbeat (sent in both directions per the spec),
not a custom ping.

## Graceful teardown

On unmount or page unload, the store sends:

1. `UNSUBSCRIBE` for the active subscription.
2. `DISCONNECT` with a receipt.
3. Closes the underlying WebSocket on receipt or 500ms timeout, whichever
   comes first.

The DISCONNECT matters because without it, the broker keeps the
subscription state alive briefly and may push messages that arrive
*after* the socket close, which logs as broker-side errors. With the
DISCONNECT, the broker tears down cleanly and the logs are quiet.

## In-band commands

Commands are sent over the same WebSocket as log streaming. There is no
separate `POST /servers/:id/exec` endpoint for the typed-command path.
Reasons:

- One channel, one ordering. A command sent at T1 is guaranteed to
  arrive before the response at T2.
- No extra HTTP latency per keystroke.
- Auth is the WS handshake — we don't re-auth per command.

The exception is bulk commands (e.g. paste a 10-line script). Those go
over HTTP because we want the gateway to validate them as a unit before
streaming through stdin.

## Buffer management

The per-server buffer is capped at 5000 lines. When it fills, the
oldest line drops off. Lines are stored as small objects, not React
nodes, so the memory cost is bounded.

When the user scrolls up to read history, auto-scroll-to-bottom is
suspended. When they scroll back to the bottom (within 50px), it
re-engages. This is a tiny detail that makes the console feel like a
real terminal instead of a chat window that keeps yanking your scroll.

## What it deliberately doesn't do

- No client-side filtering or grep. The console is for raw output. If
  you want to filter, you can scroll-back through buffer.
- No persistent log storage on the client. Reload the page, the buffer
  is gone. Server-side logs are the source of truth.
- No multi-server console. One server per console window. Multiple open
  consoles are multiple windows.
- No command history across sessions. Up-arrow within a session works;
  reload and you start fresh. Persisted command history was deemed not
  worth the storage and PII complexity.
