# `GET /practical/date-frames`

Returns time-frame records for an exam date.

## Evidence

- **Observed:** on 6 December 2026, a request for Telavi (`CenterId=4`), category `4`, repeat attempt (`0`), and `ExamDate=2026-12-08` returned HTTP 200 with three time frames. The request omitted `PersonalNumber`.
- **Observed:** an earlier Poti request (`CenterId=8`) for category `4`, repeat attempt (`0`), and `ExamDate=2027-01-25` returned nine items. The browser request included `PersonalNumber`.
- **Source-only corroboration:** the inspected frontend confirmed the endpoint and exact query parameter names.
- **Owner clarification:** `isFirstAttempt=1` means first attempt and `isFirstAttempt=0` means repeat attempt.
- **Unknown:** authentication/session requirements, response completeness, ID stability, eligibility effects, and error responses.

## Query parameters

| Name | Observed type/format | Required in documented request shape | Notes |
|---|---|---:|---|
| `CategoryCode` | integer | yes | `4` in the supplied request |
| `CenterId` | integer | yes | `4` (Telavi) and `8` (Poti) |
| `ExamDate` | string, `YYYY-MM-DD` | yes | `2026-12-08` for Telavi and `2027-01-25` for Poti |
| `isFirstAttempt` | integer | yes | `0` (repeat attempt) in both requests |
| `PersonalNumber` | string | no | Sensitive. Included in the Poti browser request and omitted in the successful Telavi check |

The effect of sending `PersonalNumber` and the portal's authentication and session requirements remain unknown. [Authentication and limitations](../authentication-and-limitations.md)

## Observed HTTP 200 body for Telavi

```json
[
  { "timeFrameId": 656527, "timeFrameName": "11:10" },
  { "timeFrameId": 656530, "timeFrameName": "13:25" },
  { "timeFrameId": 656534, "timeFrameName": "16:10" }
]
```

| Field | Observed type | Notes |
|---|---|---|
| `timeFrameId` | integer | Historical identifier; lifetime and reuse semantics unknown |
| `timeFrameName` | string | Observed as 24-hour `HH:mm` display text |

## Historical Poti response

The Poti response jumps from ID `675347` (`09:40`) to `675349` (`11:10`). This gap is consistent with the hypothesis that the endpoint returns only available time frames. ID allocation is unknown, including whether `675348` represents an omitted `10:25` time frame. [Historical response](../../fixtures/date-frames.json)
