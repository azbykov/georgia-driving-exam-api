# Evidence and provenance

This reference combines sanitized browser and terminal captures with the owner's unpublished records from 6 December 2026. The request and response details from those records are reproduced below.

## Evidence classes

- **Observed**: a browser or terminal capture, or a dated request and response recorded by the owner.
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

All checks below took place on 6 December 2026. The network probes have recorded times in Tbilisi local time (UTC+04:00). The other records give the date only.

### Centers

Both requests were made from the owner's network in Georgia.

| Request | Recorded response |
|---|---|
| `GET /practical/centers?CategoryCode=4&isFirstAttempt=1` | HTTP 200. The owner recorded the same 10 centers as in the [repeat-attempt fixture](../fixtures/centers.json), with IDs `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, and `15`. |
| `GET /practical/centers?CategoryCode=2&isFirstAttempt=1` | HTTP 500 with `Content-Type: application/json`. The body was unquoted Georgian text, reproduced below. |

```text
სერვისი დროებით მიუწვდომელია, გთხოვთ სცადოთ მოგვიანებით
```

### Telavi dates and time frames

From the owner's network in Georgia, `GET /practical/date-frames?CategoryCode=4&CenterId=4&ExamDate=2026-12-08&isFirstAttempt=0` returned HTTP 200. The request omitted `PersonalNumber`. The recorded response was:

```json
[
  { "timeFrameId": 656527, "timeFrameName": "11:10" },
  { "timeFrameId": 656530, "timeFrameName": "13:25" },
  { "timeFrameId": 656534, "timeFrameName": "16:10" }
]
```

The owner also recorded a nonempty `GET /practical/dates` response for Telavi (`CenterId=4`) and repeat attempt (`isFirstAttempt=0`). All three records had `bookingDateStatus=1`. A follow-up time-frame check returned times for one of those dates. The summary omits the exact request URL, the three date values, and the raw dates response. This observation supports the availability interpretation of status `1`. Its exact meaning remains unknown.

### Network probes

| Local time | Network | Request | Recorded result |
|---|---|---|---|
| 11:30 | Cloudflare Worker in Amsterdam | `GET /practical/dates?CategoryCode=4&CenterId=4&isFirstAttempt=0` | Timed out after 10,050 ms without an HTTP status. |
| During the 11:30 check | Owner's network in Georgia | `GET /` | HTTP 302 in 61 ms. |
| About 11:43 | Owner's network in Georgia | `GET /practical/dates?CategoryCode=4&CenterId=4&isFirstAttempt=0` | HTTP 200 with body `[]`. |

The probes establish a difference between these requests. The cause of the timeout and whether a geographic rule exists remain unknown.

## Excluded material

No personal number, token, cookie, SMS code, phone number, raw browser dump, or copied minified frontend bundle is stored. A separate Swagger document inspected during research had 116 paths but no `/practical/...` paths, so it was not used as the specification for this frontend.
