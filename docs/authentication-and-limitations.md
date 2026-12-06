# Authentication and limitations

## Authentication is unknown

Authentication and session requirements are unknown. The direct Rustavi dates request had no explicit `Authorization` or `Cookie` headers. The Telavi time-frame request succeeded with `PersonalNumber` omitted. The effect of other request context is unverified.

The observed request shapes for `/practical/active-request` and `/practical/categories` include `PersonalNumber`. The parameter was also present in a historical `/practical/date-frames` browser request. Treat it as sensitive and keep it out of logs, shell history, analytics, and shared URLs.

## Network access

On 6 December 2026, a Telavi dates request from a Cloudflare Worker in Amsterdam timed out after 10.05 seconds without an HTTP status. From the owner's network in Georgia, `GET /` returned HTTP 302 in 61 ms. A separate Telavi dates request from that network returned HTTP 200 with `[]`. The cause of the timeout, access from other networks, and the existence of a geographic policy remain unverified. [Evidence and provenance](evidence.md#follow-up-observations)

## Operational limitations

- The API is undocumented by the provider in the available evidence and may change without notice.
- Official permission for automated queries, rate limits, caching behavior, and service stability are unknown.
- HTTP 200 proves only the reported observation. It does not grant permission or establish that every response is accessible in every context.
- One centers request returned HTTP 500 with plain text labeled `application/json`. Error formats for other requests remain unknown. [Observed error](endpoints/centers.md#observed-http-500-response)
- A nonempty dates response may depend on session or eligibility context. An empty response does not reveal the cause.
- Historical dates and time-frame IDs are examples, not current availability and not booking credentials.
- The owner confirmed both `isFirstAttempt` values: `1` means first attempt and `0` means repeat attempt.
- The Telavi time-frame response supports the interpretation of `bookingDateStatus=1` as availability. The exact meaning of the status remains unknown. [Dates evidence](endpoints/dates.md#evidence)

## Safe-use rules

Use minimal, manually initiated, read-only requests only after checking applicable terms and permission. Do not poll by default. Stop on `401`, `403`, CAPTCHA, or another access restriction. Respect `429`, `Retry-After`, and any published rate limit. Never attempt to bypass access controls, CAPTCHA, SMS, or booking eligibility checks.

This repository contains no live-verification or CI request tooling.
