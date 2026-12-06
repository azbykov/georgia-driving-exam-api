# Evidence and provenance

This reference combines sanitized browser and terminal captures with follow-up observations recorded in `geo-pdd-monitor` on 6 December 2026.

## Evidence classes

- **Observed**: a browser or terminal capture, or a dated request and response recorded in the monitor's research logs.
- **Owner clarification**: a semantic fact was explicitly supplied by the repository owner after the initial research handoff.
- **Source-only**: a call was found in the inspected booking frontend JavaScript, but that fact alone does not establish server behavior, authorization, or permission.
- **Hypothesis**: a possible meaning inferred from a name or UI context. Hypotheses are not modeled as contract guarantees.

## Endpoint matrix

| Endpoint | Network evidence | Frontend source evidence | What remains unknown |
|---|---|---|---|
| `GET /practical/active-request` | Supplied response; user reported HTTP 200 | Relative path/method found | Authentication; non-null types; other states; errors |
| `GET /practical/categories` | Supplied response; user reported HTTP 200 | Relative path/method found | Authentication; full category set; errors |
| `GET /practical/centers` | Same 10 centers for category `4` with both attempt values. Category `2` with attempt `1` returned HTTP 500 | Call and exact query names found | Authentication, mappings for other inputs, and cause of the 500 |
| `GET /practical/dates` | Rustavi returned HTTP 200 with `[]`. A Telavi check returned three dates with status `1` | Call and exact query names found | Center of the original nonempty fixture, status semantics, session effects, and errors |
| `GET /practical/date-frames` | Poti returned nine items. A Telavi request returned HTTP 200 with three items without `PersonalNumber` | Call and exact query names found | Authentication, completeness, ID stability, and errors |

## Contextual observations

- The owner confirmed that `isFirstAttempt=1` means first attempt and `isFirstAttempt=0` means repeat attempt.
- `CategoryCode=4` was returned with the Georgian label `B კატეგორია ავტომატიკა` (B automatic).
- `CenterId=15` mapped to Rustavi, `CenterId=8` to Poti, and `CenterId=4` to Telavi in both observed center lists for category `4`.
- A direct request for Rustavi dates with category `4` and repeat attempt (`0`) reportedly returned HTTP 200 and an empty JSON array.
- The original nonempty dates fixture was associated with a Rustavi URL in one record and with a Poti example in later context. It includes `25-01-2027`, the same calendar date as a separate Poti time-frame request. This supports Poti as a possible source. The original dates request's center remains unresolved. [Historical fixtures](../fixtures/README.md)

## Follow-up observations

The related `geo-pdd-monitor` repository recorded these results on 6 December 2026. The source paths below are relative to that repository.

| Observation | Source |
|---|---|
| Category `4` with `isFirstAttempt=1` returned HTTP 200 and the same 10 centers as the repeat-attempt response | `docs/API.md`, **GET /practical/centers** |
| Category `2` with `isFirstAttempt=1` returned HTTP 500. The header claimed `application/json` and the body was Georgian plain text | `docs/API.md`, **GET /practical/centers** |
| Telavi, category `4`, repeat attempt, and `ExamDate=2026-12-08` returned HTTP 200 and three time frames with `PersonalNumber` omitted | `docs/API.md`, **GET /practical/date-frames** |
| A Telavi repeat-attempt dates response contained three records with status `1`. A time-frame request for one of those dates returned times | `docs/IMPLEMENTATION_PLAN.md`, **Phase 0** |
| A Telavi dates request from a Cloudflare Worker in Amsterdam timed out after 10,050 ms. From Georgia, `GET /` returned HTTP 302 in 61 ms and a separate Telavi dates request returned HTTP 200 with `[]` | `docs/VERIFICATION.md`, **Access probe #1** and **Access probe #2** |

## Excluded material

No personal number, token, cookie, SMS code, phone number, raw browser dump, or copied minified frontend bundle is stored. A separate Swagger document inspected during research had 116 paths but no `/practical/...` paths, so it was not used as the specification for this frontend.
