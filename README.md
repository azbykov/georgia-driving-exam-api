# Georgia Driving Exam API

Unofficial English-language documentation for the observed read-only API endpoints of Georgia's practical driving exam booking portal ([https://exam-booking.sa.gov.ge](https://exam-booking.sa.gov.ge)).

> [!IMPORTANT]
> This project is not affiliated with, endorsed by, or maintained by the Service Agency of Georgia or any other government body. It documents historical observations captured on 6 December 2026. It does not establish permission to access or automate the service.

## What is included

- An [OpenAPI 3.1 specification](openapi/openapi.yaml) for five observed `GET` endpoints.
- [Per-endpoint documentation](docs/endpoints/) with evidence and uncertainty called out explicitly.
- [Authentication and limitations](docs/authentication-and-limitations.md).
- [Center IDs and city names](#observed-center-mappings).
- The original sanitized historical [JSON fixtures](fixtures/) used as research evidence.

This is intentionally a documentation-only repository. It contains no API client, executable request examples, booking automation, tests, or live-check tooling.

## Evidence at a glance

| Endpoint | Evidence available | Important limitation |
|---|---|---|
| `GET /practical/active-request` | Supplied browser request/response; HTTP 200 reported | Uses a personal number; non-null field types are unknown |
| `GET /practical/categories` | Supplied browser request/response; HTTP 200 reported | Uses a personal number; only one returned item was captured |
| `GET /practical/centers` | Category `4` returned the same 10 centers for both attempt values | Category `2` with attempt `1` returned HTTP 500 with a plain-text body labeled JSON |
| `GET /practical/dates` | Rustavi returned `[]`. A later Telavi check returned three dates with status `1` | The status meaning and the center of the original nonempty fixture remain open |
| `GET /practical/date-frames` | Historical Poti response and a Telavi HTTP 200 response without `PersonalNumber` | Authentication and session requirements remain unknown |

One access check from a Cloudflare Worker in Amsterdam timed out. The portal responded to checks from the owner's network in Georgia. [Authentication and limitations](docs/authentication-and-limitations.md#network-access)

## Confirmed attempt values

The repository owner confirmed the parameter semantics:

| `isFirstAttempt` | Meaning |
|---:|---|
| `1` | First attempt |
| `0` | Repeat attempt |

## Observed center mappings

For `CategoryCode=4`, the API returned the same 10 centers for first and repeat attempts (`isFirstAttempt=1` and `0`). The full set of center IDs is unknown. The API returned the Georgian names below. [Historical repeat-attempt response](fixtures/centers.json)

| ID | English name | Georgian name |
|---:|---|---|
| 2 | Kutaisi | ქუთაისი |
| 3 | Batumi | ბათუმი |
| 4 | Telavi | თელავი |
| 5 | Akhaltsikhe | ახალციხე |
| 6 | Zugdidi | ზუგდიდი |
| 7 | Gori | გორი |
| 8 | Poti | ფოთი |
| 9 | Ozurgeti | ოზურგეთი |
| 10 | Sachkhere | საჩხერე |
| 15 | Rustavi | რუსთავი |

## Documentation

- [Documentation index](docs/README.md)
- [Evidence and provenance](docs/evidence.md)
- [Authentication and limitations](docs/authentication-and-limitations.md)
- [Contributing and research rules](CONTRIBUTING.md)

The original research is archived under [docs/research/](docs/research/).

## Safety and scope

This repository deliberately contains no executable requests, booking automation, write endpoint contracts, CAPTCHA or SMS handling, session material, real personal numbers, tokens, or cookies. A successful HTTP response is evidence of an observation, not evidence that unrestricted or automated use is authorized.

Any future live verification must stop on `401`, `403`, CAPTCHA, or another access restriction and must respect `429` and `Retry-After`.

## License

No license has been granted yet. The repository does not claim rights over government software, API behavior, or captured government data. A license for the project's original material should be added only after the owner explicitly approves one.
