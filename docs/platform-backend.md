# Platform Backend

> Built by **[whitehat](https://github.com/WhitehatD)**. This page is a short
> overview from the outside — the platform interface in this repo talks to
> what whitehat built, so it's worth a paragraph or two on what's actually
> sitting on the other side of the gateway.

The platform backend is the Spring Boot side of MetricHost — the gateway plus
nine microservices that own all of the product business logic. None of the
billing, auth, server lifecycle, or hibernation behavior the frontend depends
on lives in the frontend; it lives here.

## Shape

```
Platform Interface (Next.js BFF)
  -> Platform Gateway
  -> { auth, user, server, billing, hibernation,
       game-registry, notification, platform-api, platform-proxy }
```

One gateway in front. Nine services behind it. Shared common library. One
merged OpenAPI spec exposed at the gateway, which is what the frontend
generates types against.

## The services

| Service                      | What it owns                                                  |
| :--------------------------- | :------------------------------------------------------------ |
| **platform-gateway**         | Single ingress; routing, auth filter, rate limiting           |
| **platform-api**             | Customer-facing API surface; merged OpenAPI                   |
| **platform-proxy**           | Inbound traffic for managed game servers                      |
| **auth-service**             | Login, registration, MFA, sessions, password reset            |
| **user-service**             | Profile, team, invitations, preferences                       |
| **server-service**           | Game-server lifecycle, console (STOMP broker), commands       |
| **billing-service**          | Stripe integration, plans, entitlements, invoices             |
| **hibernation-service**      | Warm-sleep state machine, wake orchestration                  |
| **game-registry-service**    | Game catalog, versions, deploy templates                      |
| **notification-service**     | Email, in-app notifications, webhook fan-out                  |
| **platform-common**          | Shared library — DTOs, error contract, security primitives    |

## Things the frontend leans on

The platform interface (which I built, see [platform-interface.md](platform-interface.md))
depends on the backend for:

- **Auth & sessions** — JWT issuance, refresh semantics, MFA enrollment + challenge
- **OpenAPI contract** — the merged spec is the source of truth my frontend types are generated from
- **Server lifecycle state machine** — STARTING / ACTIVE / RESTARTING / STOPPING / ERROR / etc., including the precedence rules my UI mirrors
- **Hibernation** — warm-sleep status, wake, the `resolveRestartCommand()` I mirror as `getRestartCommand()` on the client
- **Stripe integration** — checkout sessions, return URL handling, confirm-flow paid upgrades, entitlement reconciliation
- **WebSocket console** — STOMP 1.2 broker on `server-service` that the frontend subscribes to for live game-pod stdout

## Why this matters for reading the rest of the repo

When you read `docs/platform-interface.md` and see things like "the contract is
the source of truth" or "the BFF only talks to the gateway", that's because
the backend whitehat built has an actual gateway with an actual merged OpenAPI
spec, and an actual coherent state machine on the server side. None of the
frontend's nice properties would survive if the backend behind it didn't
already have those properties.

So: credit where it's due. [github.com/WhitehatD](https://github.com/WhitehatD).
