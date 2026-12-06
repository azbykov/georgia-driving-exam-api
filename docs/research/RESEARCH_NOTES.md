# Research notes and open questions

The original research notes are archived here with references to the 6 December 2026 follow-up. [Current evidence](../evidence.md)

## Initial observations

- In the observed category and attempt context, Rustavi had center ID `15` and Poti had center ID `8`.
- Category code 4 was returned as B automatic.
- The dates endpoint accepts the three observed query parameters and returned HTTP 200 with `[]` for Rustavi via curl.
- The browser returned a nonempty dates array with unresolved center attribution. The separate Poti time-frame response had nine items for `2027-01-25`, a date also present in the dates fixture.
- The JavaScript bundle independently confirms the practical read endpoints and exact parameter names for centers, dates and date-frames.
- The repository owner confirmed that `isFirstAttempt=1` means first attempt and `isFirstAttempt=0` means repeat attempt.

## Open questions

- The meaning of `bookingDateStatus=1` remains open. A Telavi follow-up found time frames for one date with that status.
- Complete category and center mappings for other configurations.
- Whether cookies or other session context change responses, and how reproducible the observed difference between the Amsterdam Worker and the owner's network is. [Network access](../authentication-and-limitations.md#network-access)
- Official permission for automatic queries, rate limits, caching, service stability, and the range of error responses.
- Authentication/session lifetime and write/booking contracts.

## Related project

`geo-pdd-monitor` moved from Cloudflare Workers to a local Node.js process with SQLite in Georgia on 6 December 2026. Its research logs supplied the follow-up observations. [Evidence and provenance](../evidence.md#follow-up-observations)
