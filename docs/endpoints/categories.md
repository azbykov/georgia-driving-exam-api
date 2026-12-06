# `GET /practical/categories`

Returns practical-exam category records associated with a personal-number request context.

## Evidence

- **Observed:** a browser request/response was supplied and HTTP 200 was reported.
- **Source-only corroboration:** the inspected frontend used a relative `GET /practical/categories` call.
- **Owner clarification:** `isFirstAttempt=1` means first attempt and `isFirstAttempt=0` means repeat attempt.
- **Unknown:** authentication/session requirements, the full category set, and error responses.

## Query parameter

| Name | Observed type | Required in documented request shape | Notes |
|---|---|---:|---|
| `PersonalNumber` | string | yes | Sensitive identity value; format and length are deliberately undocumented |

No executable request example is provided.

## Observed HTTP 200 body

```json
[
  {
    "code": 4,
    "name": "B კატეგორია ავტომატიკა",
    "isFirstAttempt": 0
  }
]
```

| Field | Observed type | Notes |
|---|---|---|
| `code` | integer | Only `4` was captured; it was labeled B automatic |
| `name` | string | Georgian display label |
| `isFirstAttempt` | integer | `1` means first attempt; `0` means repeat attempt; the captured item used `0` |

The category code is not a closed enum. See the historical [fixture](../../fixtures/categories.json).
