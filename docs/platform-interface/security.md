# Security

The platform interface is the public-facing edge of MetricHost. Anything
that goes wrong here is a credential, a session, or a billing flow. The
posture is: paranoid by default, with regression tests for the specific
attacks we worry about.

## Threat model

The realistic attack surfaces, ranked by likelihood:

1. **XSS via a compromised dependency** — npm supply chain. Mitigated by
   not letting JS reach tokens.
2. **CSRF from a malicious origin** — anything that can form-POST to our
   gateway as a logged-in user. Mitigated by SameSite + double-submit.
3. **Open redirect for phishing** — `?redirect=//evil.com` style. Mitigated
   by `getSafeRedirect()`.
4. **Token leakage in logs / errors** — sloppy logging. Mitigated by not
   logging request bodies on the client and by keeping the access token
   off the URL.
5. **Timing attacks on CSRF token** — exotic but a known class. Mitigated
   by `timingSafeEqual()`.

These are the things tested in `cve-mitigations.test.ts`, ~13KB of
regression tests where each test maps to a real issue caught during
review or in production.

## Session model

Tokens never live in a place JavaScript can read.

| Token type     | Where it lives                                                | Why                       |
| :------------- | :------------------------------------------------------------ | :------------------------ |
| Refresh token  | `platform_session` cookie. HttpOnly, Secure, SameSite=Lax     | XSS-proof; cookie = auto  |
| Access token   | In-memory module-level store, plus a hot copy fed to fetch    | Survives a tab; not disk  |
| CSRF token     | `csrf_token` cookie (readable). Mirrored in `X-CSRF-Token`.   | Double-submit pattern     |

Cookies are set by the BFF route, not by the gateway. That keeps the
cookie's `Secure` and `HttpOnly` attributes in the same place where the
session route lives, so changing them is a one-file diff.

Detailed flow: [session-and-api.md](session-and-api.md).

## CSRF

Same-origin browser requests carry the session cookie automatically.
Without CSRF protection, anything that can submit a form to our origin
(cross-origin frames, malicious links) could act as the user.

Two mechanisms layer on top:

1. **SameSite=Lax** on the session cookie. Modern browsers will not
   attach the cookie on cross-origin POSTs from a different origin.
   This blocks most CSRF before it starts.
2. **Double-submit token**. The client reads `csrf_token` (which is
   readable, not HttpOnly) and sends it back as `X-CSRF-Token` on every
   mutating request. The server compares them with `timingSafeEqual`.

Why both: SameSite is necessary but not sufficient. Older browsers,
embedded browser views, and certain misconfigurations can still let a
cross-origin POST through with cookies. The double-submit catches those.

The timing-safe comparison is the unsexy detail. A naive `===` compare
on cryptographic strings can leak information byte-by-byte through
response time differences. `timingSafeEqual` runs in constant time
regardless of where the strings differ. There's a test in the security
suite that explicitly measures this and would fail on a regression.

## Open redirect prevention

`getSafeRedirect(input, fallback)` is the only way a redirect URL gets
out of user-provided params and into a `Response.redirect`. It blocks:

- absolute URLs to other origins
- protocol-relative URLs (`//evil.com`)
- backslash variants (`/\evil.com`, `\/evil.com`)
- encoded variants (`%2F%2Fevil.com`, `%5C%5Cevil.com`)
- whitespace-prefixed variants (`/ /evil.com`)
- mixed-case scheme tricks (`HTTP://evil.com`)

If the input fails any check, the function returns `fallback` (always
`/dashboard` for the auth pages). The full match list is in
`cve-mitigations.test.ts` — every entry there started as a manual fuzz
attempt.

## Security headers

Two layers:

### Static (in `next.config.ts`)

| Header                      | Value                                                  |
| :-------------------------- | :----------------------------------------------------- |
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains; preload`         |
| `X-Content-Type-Options`    | `nosniff`                                              |
| `X-Frame-Options`           | `DENY`                                                 |
| `X-XSS-Protection`          | `1; mode=block`                                        |
| `Referrer-Policy`           | `strict-origin-when-cross-origin`                      |
| `Permissions-Policy`        | `camera=(), microphone=(), geolocation=()`             |

These never change between environments. They live in the static config
because there's no benefit to making them dynamic.

### Dynamic (in `proxy.ts`)

```
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'unsafe-inline';
  connect-src 'self' ws: wss: <PLATFORM_GATEWAY_URL>;
  frame-ancestors 'none';
  ...
```

CSP lives in `proxy.ts` so `connect-src` can reference the gateway URL
at runtime. Different environments have different gateway hosts; we
didn't want to rebuild the image to change CSP.

## The CSP nonce dead-end

I tried for two days to get nonce-based CSP working
(`script-src 'nonce-XXX' 'strict-dynamic'`, no `'unsafe-inline'`). It
should be the right answer for a Next.js 16 app: every inline script
gets the nonce attached automatically, the browser runs scripts only if
they match, XSS-injected `<script>` tags are blocked.

It almost works. The blocker is that Next.js 16's proxy function
doesn't propagate the `x-nonce` request header to the renderer, so the
inline hydration scripts that React SSR emits don't carry the nonce,
and the browser blocks them. Page loads as a blank screen.

Workarounds I tried:

- Set the nonce in a custom `_document.tsx` — no longer possible in App
  Router.
- Mutate the response body in the proxy to inject the nonce — fragile
  and breaks streaming SSR.
- Set the nonce as a cookie and have a client-side script add it to
  inline scripts — defeats the point of CSP entirely.

Conclusion: revert to `script-src 'self' 'unsafe-inline'` until Next.js
exposes a supported way to thread the nonce through. React's
auto-escaping JSX output is the actual XSS defense; CSP is supposed to
be a second layer, and right now a working second layer isn't on offer.

The investigation is documented inline in the test suite, so the next
person who wants to try the same thing has the prior art.

## Sanitization

Three places do explicit sanitization:

- `getSafeRedirect()` — see above.
- Username display — passed through React JSX, which auto-escapes. We
  don't `dangerouslySetInnerHTML` user content anywhere.
- Console output — server stdout passes through the color-code renderer,
  which only emits Tailwind class names, never raw HTML attributes.

The fourth thing that often shows up here, but doesn't, is "sanitize
search params before rendering them". We don't render search params
unfiltered anywhere — they're either parsed into typed objects or
ignored.

## Credential handling

Login form:

- Password field is `type="password"`, autocomplete `current-password`.
- After successful login, the form clears and the password field is
  unmounted. The plaintext password is in memory only as long as the
  fetch promise is unresolved.
- Failed login responses contain a generic "Invalid credentials"
  message. We deliberately don't differentiate "user not found" from
  "wrong password" — that's username enumeration on a silver platter.

Registration:

- The same generic-error treatment for "email already in use" — we
  show a "If this email is registered, you'll receive..." style
  message instead of confirming the email exists.

Password reset:

- Reset tokens have a short TTL (gateway-enforced). The frontend
  doesn't trust its own clock for this; it asks the gateway whether the
  token is still valid before showing the new-password form.

## MFA

TOTP via the standard 6-digit code. The frontend:

- Renders the 6-digit input as 6 separate boxes that auto-advance, with
  paste support that fills all 6 from a clipboard string.
- Submits as soon as the 6th digit is entered (no "submit" button).
- On success, the auth provider transitions to `authenticated` and the
  redirect fires. On failure, the boxes clear and focus returns to box 1.

There's no "remember this device" checkbox by design. Every login goes
through MFA when MFA is on; the UX cost is intentional.

## Test surface

The security suite is the single most-tested area of the codebase:

| File                            | Purpose                                                                |
| :------------------------------ | :--------------------------------------------------------------------- |
| `cve-mitigations.test.ts`       | Regression tests for every named mitigation (~13KB).                   |
| `csrf.test.ts`                  | Cookie generation, timing-safe compare, mutating-method detection.     |
| `session.test.ts`               | JWT parsing, expiry detection, refresh-window math, base64url decoding.|
| `sanitize.test.ts`              | Open redirect attempts, including encoded and mixed-case bypasses.     |
| `api-client-security.test.ts`   | Auto-401 refresh, dedup under burst, single-retry, AbortController.    |

Every entry in `cve-mitigations.test.ts` corresponds to a real issue
caught during review or in production. New tests get added there
whenever a security-relevant fix lands.

## Operational rules for changes in this area

- Never log tokens, request bodies, or response bodies in production.
  Even at debug level. Even temporarily.
- CSP changes go in `proxy.ts`. Static headers live in `next.config.ts`
  and there's a reason for that split — see above.
- New redirect targets must go through `getSafeRedirect`. There are no
  exceptions. If a feature needs a redirect that the existing helper
  blocks, fix the feature, not the helper.
- New mutating endpoints require CSRF. The API client handles header
  injection automatically, but a route that bypasses the client (e.g.
  a `<form action>`) needs explicit handling.
- Anything that touches auth has to land with a test in the security
  suite. This is enforced by reviewers, not by tooling, but the bar is
  hard.
