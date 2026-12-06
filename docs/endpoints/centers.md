# `GET /practical/centers`

Returns service centers for the supplied category and attempt value.

## Evidence

- **Observed:** category `4` returned the same 10 centers for repeat attempt (`0`) and first attempt (`1`). The first-attempt request returned HTTP 200 from the owner's network in Georgia on 6 December 2026.
- **Observed:** category `2` with first attempt (`1`) returned HTTP 500 in a separate check on the same day.
- **Owner clarification:** `isFirstAttempt=1` means first attempt and `isFirstAttempt=0` means repeat attempt.
- **Source-only corroboration:** the inspected frontend confirmed the endpoint and exact query parameter names.
- **Unknown:** authentication and session requirements, results for other inputs, the complete center list, and the cause of the HTTP 500.

## Query parameters

| Name | Observed type | Required in documented request shape | Observed value |
|---|---|---:|---:|
| `CategoryCode` | integer | yes | `4` for the center list, `2` in the HTTP 500 observation |
| `isFirstAttempt` | integer | yes | `0` (repeat attempt) and `1` (first attempt) |

Parameter names are case-sensitive in this documentation because their exact casing was observed. `CategoryCode` is not asserted as a closed enum.

## Observed HTTP 200 body

An array of objects:

```json
[
  {
    "serviceCenterId": 15,
    "serviceCenterName": "რუსთავი"
  }
]
```

| Field | Observed type | Notes |
|---|---|---|
| `serviceCenterId` | integer | Contextual ID; do not treat the captured list as exhaustive |
| `serviceCenterName` | string | Georgian display name |

The full captured response and English translations are available in [centers.json](../../fixtures/centers.json) and [center mappings](../../README.md#observed-center-mappings).

## Observed HTTP 500 response

The request used `CategoryCode=2` and `isFirstAttempt=1`. The server sent `Content-Type: application/json` with the following unquoted body, which fails JSON parsing.

```text
სერვისი დროებით მიუწვდომელია, გთხოვთ სცადოთ მოგვიანებით
```

The message says the service is temporarily unavailable and asks the reader to try again later. This single response leaves the validity of category `2` and the cause of the failure unresolved. [Evidence and provenance](../evidence.md#follow-up-observations)
