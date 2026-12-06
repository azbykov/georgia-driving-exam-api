# `GET /practical/dates`

Returns date records for a category, center, and attempt value.

## Evidence

- **Observed:** a direct request for center `15` (Rustavi), category `4`, repeat attempt (`0`) reportedly returned HTTP 200 and `[]`.
- **Observed with unresolved attribution:** a nonempty historical dates response was supplied, but its exact center cannot be established from the handoff. It must not be labeled as verified Rustavi availability.
- **Source-only corroboration:** the inspected frontend confirmed the endpoint and exact query parameter names.
- **Owner clarification:** `isFirstAttempt=1` means first attempt and `isFirstAttempt=0` means repeat attempt.
- **Unknown:** authentication/session requirements, status meanings, center of the nonempty fixture, and error responses.

## Query parameters

| Name | Observed type | Required in documented request shape | Notes |
|---|---|---:|---|
| `CategoryCode` | integer | yes | `4` in supplied requests |
| `CenterId` | integer | yes | `15` in the observed empty Rustavi request |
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
| `bookingDateStatus` | integer | Value `1` observed; exact meaning and other values unknown |

The observed date string uses `DD-MM-YYYY`. The meaning of `bookingDateStatus=1` remains unknown and must not be translated to “available” without new evidence. The historical fixtures are [dates.json](../../fixtures/dates.json) and [dates-empty.json](../../fixtures/dates-empty.json). No executable request example is included.
