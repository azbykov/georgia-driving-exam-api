# API research

## Scope
Official user-facing portal: https://exam-booking.sa.gov.ge/practical-exam
Observed API origin: https://exam-booking.sa.gov.ge
Goal: document observed practical driving exam API contracts for Georgia. Initial use case: Rustavi, B automatic, repeat-attempt configuration (`isFirstAttempt=0`).

## Evidence inventory
1. User supplied actual browser request URLs and JSON responses for active-request, categories, centers, dates and date-frames. The first two returned HTTP 200 according to the user. Personal number removed from the package.
2. User supplied terminal output for `/practical/dates?CategoryCode=4&CenterId=15&isFirstAttempt=0`: HTTP 200, body `[]`, without explicit cookies or authorization headers. The user explained that Rustavi had no available places and Poti was used to illustrate response structure. A previous nonempty dates example was supplied alongside a Rustavi URL; exact attribution of that historical example is therefore uncertain. Do not label it verified Rustavi availability.
3. Uploaded `booking-main.js` was inspected directly in the preparation of this handoff. The Angular service contains `ExamCategoryGet2`, `ExamCentersGet2`, `ExamDatesGet2`, `ExamTimeGet2`, and `ActiveRequestGet2` using relative `/practical/...` GET paths. Call sites confirm the query parameter names for centers, dates and date-frames. Source inspection establishes client behavior, not server authorization or public permission.
4. Uploaded `booking.html` previously showed Angular 20.3.26 and script `main-A3ZTNWYS.js`. The portal Swagger path reportedly returned 404. The separate uploaded `swagger.json` was inspected: OpenAPI document titled Sagency API, version 1.0, 116 paths; no `/practical/...` paths. It is not the specification for this booking frontend.
5. Terminal response headers included nginx/1.20.1, X-Powered-By: Express, application/json; charset=utf-8, and ETag. These describe observed headers, not a guarantee of underlying architecture.
6. On 6 December 2026, the repository owner clarified the parameter semantics: `isFirstAttempt=1` means first attempt and `isFirstAttempt=0` means repeat attempt. This is an owner-provided clarification, not a meaning inferred from HTTP traffic.

## Evidence levels
- Observed: actual supplied browser response or terminal response.
- Owner clarification: a semantic fact explicitly supplied by the repository owner after the initial handoff.
- Source-only: endpoint referenced by frontend bundle, not tested.
- Hypothesis: semantics inferred from names or UI.

## Boundaries
The API is undocumented by the provider in the materials available here. HTTP 200 with an empty array does not establish that nonempty results are accessible without authentication. Browser session requirements and permitted automated usage remain unknown. No live requests were made while assembling this package. Do not assume a stable public API or bypass access controls. Historical fixtures contain no credentials and must not be used to claim current availability.
