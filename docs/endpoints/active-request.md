# `GET /practical/active-request`

Returns an active-request record for a personal number. This description is based on one supplied response; no non-null active booking was captured.

## Evidence

- **Observed:** a browser request/response was supplied and HTTP 200 was reported.
- **Source-only corroboration:** the inspected frontend used a relative `GET /practical/active-request` call.
- **Unknown:** authentication/session requirements, non-null field types, other states, and error responses.

## Query parameter

| Name | Observed type | Required in documented request shape | Notes |
|---|---|---:|---|
| `PersonalNumber` | string | yes | Sensitive identity value; format and length are deliberately undocumented |

No executable request example is provided. Never place a real personal number in source control, shared logs, or screenshots.

## Observed HTTP 200 body

```json
{
  "serviceCodeId": 0,
  "serviceCodeName": null,
  "examDate": null,
  "serviceRequestId": null,
  "phone": null
}
```

| Field | Observed value/type | Contract limit |
|---|---|---|
| `serviceCodeId` | integer (`0`) | Meaning and other values unknown |
| `serviceCodeName` | `null` | Non-null type unknown |
| `examDate` | `null` | Non-null type and format unknown |
| `serviceRequestId` | `null` | Non-null type unknown |
| `phone` | `null` | Non-null type/format unknown; potentially sensitive |

It is plausible that the all-null record means no active booking, but that interpretation is not established as a server contract. See the historical [fixture](../../fixtures/active-request.json).
