# `GET /practical/centers`

Returns service centers for the supplied category and attempt value.

## Evidence

- **Observed:** a ten-item response was supplied for category `4`, repeat attempt (`0`).
- **Owner clarification:** `isFirstAttempt=1` means first attempt and `isFirstAttempt=0` means repeat attempt.
- **Source-only corroboration:** the inspected frontend confirmed the endpoint and exact query parameter names.
- **Unknown:** authentication/session requirements, results for other inputs, completeness, and error responses.

## Query parameters

| Name | Observed type | Required in documented request shape | Observed value |
|---|---|---:|---:|
| `CategoryCode` | integer | yes | `4` |
| `isFirstAttempt` | integer | yes | `0` (repeat attempt) |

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

The full captured response is in [centers.json](../../fixtures/centers.json), with translations in [center mappings](../center-mappings.md). No executable request example is included.
