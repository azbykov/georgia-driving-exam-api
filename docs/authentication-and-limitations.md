# Authentication and limitations

## Authentication is unknown

The captured evidence does not establish an authentication contract. Some supplied requests reportedly succeeded without explicit `Authorization` or `Cookie` headers, but that does not prove anonymous access: ambient browser state, upstream controls, or other context may still matter. The OpenAPI document therefore does not declare an empty security requirement and does not invent a security scheme.

Two endpoints take `PersonalNumber` as a query parameter. Treat that value as sensitive identity data. Use only your own data or data you are explicitly authorized to use, and avoid logs, shell history, analytics, and shared URLs. This repository provides no executable personal-number examples.

## Operational limitations

- The API is undocumented by the provider in the available evidence and may change without notice.
- Official permission for automated queries, rate limits, caching behavior, and service stability are unknown.
- HTTP 200 proves only the reported observation. It does not grant permission or establish that every response is accessible in every context.
- No error response body or status contract was captured, so none is invented in the OpenAPI document.
- A nonempty dates response may depend on session or eligibility context. An empty response does not reveal the cause.
- Historical dates and time-frame IDs are examples, not current availability and not booking credentials.
- The owner confirmed both `isFirstAttempt` values: `1` means first attempt and `0` means repeat attempt.
- The meaning of `bookingDateStatus=1` is not established. It must not be documented as “available” without new evidence.

## Safe-use rules

Use minimal, manually initiated, read-only requests only after checking applicable terms and permission. Do not poll by default. Stop on `401`, `403`, CAPTCHA, or another access restriction. Respect `429`, `Retry-After`, and any published rate limit. Never attempt to bypass access controls, CAPTCHA, SMS, or booking eligibility checks.

This repository contains no live-verification or CI request tooling.
