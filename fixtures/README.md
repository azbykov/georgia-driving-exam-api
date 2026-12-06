# Fixtures

These JSON files are the sanitized historical response examples supplied with the research handoff on 6 December 2026. They are retained as evidence, not as live availability data or exhaustive schemas.

| Fixture | Provenance note |
|---|---|
| `active-request.json` | Supplied browser response; personal number removed |
| `categories.json` | Supplied browser response; personal number removed |
| `centers.json` | Supplied response for category `4`, repeat attempt (`0`) |
| `dates-empty.json` | Direct Rustavi request reportedly returned HTTP 200 and this body |
| `dates.json` | Original nonempty response. `25-01-2027` also appears in the Poti time-frame observation, but the dates request's center is unresolved |
| `date-frames.json` | Supplied Poti response for `2027-01-25`; personal number removed |

No automated request, validation, or test tooling is included in this documentation-only repository.
