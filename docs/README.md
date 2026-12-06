# Documentation

This documentation describes observations, not an official or guaranteed API contract.

## Read this first

- [Evidence and provenance](evidence.md) explains what was observed, what came only from frontend source, and what remains a hypothesis.
- Authentication, network access, and response limitations. [Authentication and limitations](authentication-and-limitations.md)
- Center IDs with Georgian and English names. [Center mappings](../README.md#observed-center-mappings)

## Observed read endpoints

- [`GET /practical/active-request`](endpoints/active-request.md)
- [`GET /practical/categories`](endpoints/categories.md)
- [`GET /practical/centers`](endpoints/centers.md)
- [`GET /practical/dates`](endpoints/dates.md)
- [`GET /practical/date-frames`](endpoints/date-frames.md)

Machine-readable documentation is in [OpenAPI 3.1](../openapi/openapi.yaml). Its response descriptions remain deliberately conservative because the supplied examples do not establish exhaustive server schemas.

## Research archive

The initial research is preserved alongside notes on later observations. [Research archive](research/)

## Source-only research leads

The inspected frontend bundle referred to practical invoice, manual-booking, unlock-request, terms, reCAPTCHA validation, OTP sending, and OTP validation methods. They were not verified as network contracts and are not included in the OpenAPI document. No request bodies or operational examples are inferred for them.
