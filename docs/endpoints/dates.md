# `GET /practical/dates`

Returns date records for a category, center, and attempt value.

## Evidence

- **Observed:** a direct request for center `15` (Rustavi), category `4`, repeat attempt (`0`) reportedly returned HTTP 200 and `[]`.
- **Observed with unresolved attribution:** the original nonempty dates fixture includes `25-01-2027`, which matches the date of a separate Poti time-frame request. Poti is plausible. The capture does not establish the dates request's center.
- **Observed:** a repeat-attempt check for Telavi on 6 December 2026 returned three dates, all with `bookingDateStatus=1`. A follow-up time-frame request returned times for one of those dates. [Evidence and provenance](../evidence.md#follow-up-observations)
- **Source-only corroboration:** the inspected frontend confirmed the endpoint and exact query parameter names.
- **Owner clarification:** `isFirstAttempt=1` means first attempt and `isFirstAttempt=0` means repeat attempt.
- **Unknown:** authentication/session requirements, status meanings, center of the nonempty fixture, and error responses.

## Query parameters

| Name | Observed type | Required in documented request shape | Notes |
|---|---|---:|---|
| `CategoryCode` | integer | yes | `4` in supplied requests |
| `CenterId` | integer | yes | `15` (Rustavi) in the empty response check and `4` (Telavi) in the later nonempty check |
| `isFirstAttempt` | integer | yes | `0` (repeat attempt) in supplied requests |

## Observed HTTP 200 bodies

Empty Rustavi response:

```json
[]
```

Shape from the nonempty historical fixture:

```json
[
  {
    "bookingDate": "21-01-2027",
    "bookingDateStatus": 1
  }
]
```

| Field | Observed type | Notes |
|---|---|---|
| `bookingDate` | string | Observed as `DD-MM-YYYY`, not ISO `YYYY-MM-DD` |
| `bookingDateStatus` | integer | Value `1` was observed. The Telavi follow-up supports the availability interpretation, and the exact meaning and other values remain unknown |

The original nonempty response and the empty Rustavi response are preserved in the historical fixtures. [dates.json](../../fixtures/dates.json) · [dates-empty.json](../../fixtures/dates-empty.json)
