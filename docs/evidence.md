# Evidence and provenance

Research was captured on 6 December 2026 and supplied as a sanitized handoff. No live request was made while building this repository.

## Evidence classes

- **Observed**: a supplied browser or terminal request/response was available.
- **Owner clarification**: a semantic fact was explicitly supplied by the repository owner after the initial research handoff.
- **Source-only**: a call was found in the inspected booking frontend JavaScript, but that fact alone does not establish server behavior, authorization, or permission.
- **Hypothesis**: a possible meaning inferred from a name or UI context. Hypotheses are not modeled as contract guarantees.

## Endpoint matrix

| Endpoint | Network evidence | Frontend source evidence | What remains unknown |
|---|---|---|---|
| `GET /practical/active-request` | Supplied response; user reported HTTP 200 | Relative path/method found | Authentication; non-null types; other states; errors |
| `GET /practical/categories` | Supplied response; user reported HTTP 200 | Relative path/method found | Authentication; full category set; errors |
| `GET /practical/centers` | Supplied response | Call and exact query names found | Authentication; mappings for other inputs; errors |
| `GET /practical/dates` | Supplied nonempty response; direct request to Rustavi returned HTTP 200 and `[]` | Call and exact query names found | Center of nonempty fixture; status semantics; session effect; errors |
| `GET /practical/date-frames` | Supplied Poti response with nine items | Call and exact query names found | Authentication; completeness; ID stability; errors |

## Contextual observations

- The owner confirmed that `isFirstAttempt=1` means first attempt and `isFirstAttempt=0` means repeat attempt.
- `CategoryCode=4` was returned with the Georgian label `B კატეგორია ავტომატიკა` (B automatic).
- `CenterId=15` mapped to Rustavi and `CenterId=8` mapped to Poti in the supplied centers response for category `4` and repeat attempt (`0`).
- A direct request for Rustavi dates with category `4` and repeat attempt (`0`) reportedly returned HTTP 200 and an empty JSON array.
- The nonempty dates fixture was initially supplied alongside a Rustavi URL, then Poti was identified as the city used to demonstrate available data. Its exact center attribution is therefore unresolved and is intentionally omitted.
- The date-frames response was associated with Poti, category `4`, repeat attempt (`0`), and exam date `2027-01-25`.

## Excluded material

No personal number, token, cookie, SMS code, phone number, raw browser dump, or copied minified frontend bundle is stored. A separate Swagger document inspected during research had 116 paths but no `/practical/...` paths, so it was not used as the specification for this frontend.
