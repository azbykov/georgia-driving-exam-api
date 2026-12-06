# Research notes and open questions

## Confirmed
- Rustavi center ID 15; Poti center ID 8, in the observed category/attempt context.
- Category code 4 was returned as B automatic.
- The dates endpoint accepts the three observed query parameters and returned HTTP 200 with `[]` for Rustavi via curl.
- The browser returned a nonempty dates array and a nine-item time-frame array for a Poti request. The precise city attribution of the dates fixture is uncertain because the user clarified Poti was used as an example after initially supplying a Rustavi dates URL.
- The JavaScript bundle independently confirms the practical read endpoints and exact parameter names for centers, dates and date-frames.
- The repository owner confirmed that `isFirstAttempt=1` means first attempt and `isFirstAttempt=0` means repeat attempt.

## Not confirmed
- Meaning of every `bookingDateStatus` value, including whether 1 guarantees at least one currently bookable time.
- Complete category and center mappings for other configurations.
- Whether nonempty dates are accessible outside an authenticated browser, whether cookies or session context matter, and whether Cloudflare Workers can reach the endpoint.
- Official permission for automatic queries, rate limits, caching, service stability, and error schemas.
- Authentication/session lifetime and write/booking contracts.

## Next steps
1. Keep the OpenAPI and endpoint documentation aligned with the supplied evidence.
2. If permitted, compare a normal browser response and a single direct read-only request for an actually available center at approximately the same time. Do not use personal data for that test.
3. Verify status meanings through the normal UI or provider documentation.
4. Check official usage rules before any automated polling; respect 429/Retry-After and stop on access restrictions.
5. Document the date, environment and limitations of every new observation. Do not run live requests in CI.

## Related but separate project
The planned Telegram monitor uses TypeScript, Cloudflare Workers, D1 and Cron. Its initial target is Rustavi. This repository is independent; no bot code or infrastructure should be created here.
