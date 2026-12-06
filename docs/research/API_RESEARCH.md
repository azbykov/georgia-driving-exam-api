# Initial API research

Archived research from the initial December 2026 capture. [Current evidence](../evidence.md)

## Scope
Official user-facing portal: https://exam-booking.sa.gov.ge/practical-exam
Observed API origin: https://exam-booking.sa.gov.ge
Goal: document observed practical driving exam API contracts for Georgia. Initial use case: Rustavi, B automatic, repeat-attempt configuration (`isFirstAttempt=0`).

## Evidence inventory
1. Browser captures recorded request URLs and JSON responses for active-request, categories, centers, dates, and date-frames. The first two had a reported HTTP 200 status. The captures were sanitized to remove the personal number.
2. A terminal capture recorded HTTP 200 and `[]` for `/practical/dates?CategoryCode=4&CenterId=15&isFirstAttempt=0`, with no explicit cookies or authorization headers. The original nonempty example appeared alongside a Rustavi URL, while later context identified Poti as the example city. The center for that response remains unresolved.
3. The Angular booking frontend uses `ExamCategoryGet2`, `ExamCentersGet2`, `ExamDatesGet2`, `ExamTimeGet2`, and `ActiveRequestGet2` with relative `/practical/...` GET paths. Call sites show the query parameter names for centers, dates, and date-frames. Server authorization remains unknown.
4. The captured HTML showed Angular 20.3.26 and the script `main-A3ZTNWYS.js`. The portal Swagger path reportedly returned 404. A separate document titled Sagency API, version 1.0, contained 116 paths and omitted all `/practical/...` paths.
5. Terminal response headers included `Server: nginx/1.20.1`, `X-Powered-By: Express`, `Content-Type: application/json; charset=utf-8`, and `ETag`.
6. On 6 December 2026, the repository owner clarified the parameter semantics: `isFirstAttempt=1` means first attempt and `isFirstAttempt=0` means repeat attempt. This is an owner-provided clarification, not a meaning inferred from HTTP traffic.

## Evidence levels
- Observed: actual supplied browser response or terminal response.
- Owner clarification: a semantic fact explicitly supplied by the repository owner after the initial handoff.
- Source-only: endpoint referenced by frontend bundle, not tested.
- Hypothesis: semantics inferred from names or UI.

## Boundaries
The research materials contain no provider-published contract for these routes. Browser session requirements, permission for automated use, and stability are unverified. The fixtures record historical responses. [Current limitations](../authentication-and-limitations.md)
