# `GET /practical/date-frames`

Returns time-frame records for an exam date and personal-number request context.

## Evidence

- **Observed:** a nine-item response was supplied for Poti (`CenterId=8`), category `4`, repeat attempt (`0`), and `ExamDate=2027-01-25`.
- **Source-only corroboration:** the inspected frontend confirmed the endpoint and exact query parameter names.
- **Owner clarification:** `isFirstAttempt=1` means first attempt and `isFirstAttempt=0` means repeat attempt.
- **Unknown:** authentication/session requirements, response completeness, ID stability, eligibility effects, and error responses.

## Query parameters

| Name | Observed type/format | Required in documented request shape | Notes |
|---|---|---:|---|
| `CategoryCode` | integer | yes | `4` in the supplied request |
| `CenterId` | integer | yes | `8` (Poti) in the supplied request |
| `ExamDate` | string, `YYYY-MM-DD` | yes | `2027-01-25` in the supplied request |
| `PersonalNumber` | string | yes | Sensitive; format/length deliberately undocumented |
| `isFirstAttempt` | integer | yes | `0` (repeat attempt) in the supplied request |

No executable request example is provided because this endpoint requires a personal number. Historical IDs are not safe inputs for a booking attempt.

## Observed HTTP 200 body shape

```json
[
  {
    "timeFrameId": 675347,
    "timeFrameName": "09:40"
  }
]
```

| Field | Observed type | Notes |
|---|---|---|
| `timeFrameId` | integer | Historical identifier; lifetime and reuse semantics unknown |
| `timeFrameName` | string | Observed as 24-hour `HH:mm` display text |

The full historical response is in [date-frames.json](../../fixtures/date-frames.json).
