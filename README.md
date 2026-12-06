# Georgia Driving Exam API

Unofficial English-language documentation for the observed read-only API endpoints of Georgia's practical driving exam booking portal ([https://exam-booking.sa.gov.ge](https://exam-booking.sa.gov.ge)).

> [!IMPORTANT]
> This project is not affiliated with, endorsed by, or maintained by the Service Agency of Georgia or any other government body. It documents historical observations captured on 6 December 2026. It does not establish permission to access or automate the service.

## What is included

- An [OpenAPI 3.1 specification](openapi/openapi.yaml) for five observed `GET` endpoints.
- [Per-endpoint documentation](docs/endpoints/) with evidence and uncertainty called out explicitly.
- [Authentication and limitations](docs/authentication-and-limitations.md).
- Contextual [center mappings](docs/center-mappings.md).
- The original sanitized historical [JSON fixtures](fixtures/) used as research evidence.

This is intentionally a documentation-only repository. It contains no API client, executable request examples, booking automation, tests, or live-check tooling.

## Evidence at a glance

| Endpoint | Evidence available | Important limitation |
|---|---|---|
| `GET /practical/active-request` | Supplied browser request/response; HTTP 200 reported | Uses a personal number; non-null field types are unknown |
| `GET /practical/categories` | Supplied browser request/response; HTTP 200 reported | Uses a personal number; only one returned item was captured |
| `GET /practical/centers` | Supplied response and frontend source call | Mapping is only observed for category `4`, repeat attempt (`0`) |
| `GET /practical/dates` | Supplied responses, one direct HTTP 200/`[]`, and frontend source call | The center behind the nonempty fixture is not certain |
| `GET /practical/date-frames` | Supplied browser response and frontend source call | Historical IDs are not reusable booking credentials |

See [Evidence and provenance](docs/evidence.md) for the full classification and [Authentication and limitations](docs/authentication-and-limitations.md) before relying on the documented request shapes.

## Confirmed attempt values

The repository owner confirmed the parameter semantics:

| `isFirstAttempt` | Meaning |
|---:|---|
| `1` | First attempt |
| `0` | Repeat attempt |

## Documentation

- [Documentation index](docs/README.md)
- [Evidence and provenance](docs/evidence.md)
- [Authentication and limitations](docs/authentication-and-limitations.md)
- [Center mappings](docs/center-mappings.md)
- [Contributing and research rules](CONTRIBUTING.md)

The original research handoff remains in [API_RESEARCH.md](API_RESEARCH.md), [ENDPOINTS.md](ENDPOINTS.md), and [RESEARCH_NOTES.md](RESEARCH_NOTES.md).

## Safety and scope

This repository deliberately contains no executable requests, booking automation, write endpoint contracts, CAPTCHA or SMS handling, session material, real personal numbers, tokens, or cookies. A successful HTTP response is evidence of an observation, not evidence that unrestricted or automated use is authorized.

Any future live verification must stop on `401`, `403`, CAPTCHA, or another access restriction and must respect `429` and `Retry-After`.

## License

No license has been granted yet. The repository does not claim rights over government software, API behavior, or captured government data. A license for the project's original material should be added only after the owner explicitly approves one.
