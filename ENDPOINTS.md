# Observed endpoint contracts

Base URL: `https://exam-booking.sa.gov.ge`. Query parameter casing below matches observed requests. Types describe observed examples, not exhaustive server schemas.

| Method | Path | Query parameters | Response fixture |
|---|---|---|---|
| GET | `/practical/active-request` | `PersonalNumber` (string) | `active-request.json` |
| GET | `/practical/categories` | `PersonalNumber` (string) | `categories.json` |
| GET | `/practical/centers` | `CategoryCode` (integer), `isFirstAttempt` (integer) | `centers.json` |
| GET | `/practical/dates` | `CategoryCode` (integer), `CenterId` (integer), `isFirstAttempt` (integer) | `dates.json`, `dates-empty.json` |
| GET | `/practical/date-frames` | `CategoryCode` (integer), `CenterId` (integer), `ExamDate` (YYYY-MM-DD), `PersonalNumber` (string), `isFirstAttempt` (integer) | `date-frames.json` |

All fixtures are in `fixtures/`. For personal-number endpoints, document only placeholder values, no executable examples requiring identity by default. Use only authorized access to one's own data; authentication requirements are unverified.

## Active request
Observed HTTP 200. Example object has `serviceCodeId: 0`, and null `serviceCodeName`, `examDate`, `serviceRequestId`, `phone`. Likely no active booking; non-null field types and other states unknown.

## Categories
Observed HTTP 200. Array of objects with `code` integer, `name` string, `isFirstAttempt` integer. Code 4 returned Georgian label `B კატეგორია ავტომატიკა` (B automatic). The owner confirmed that value `1` means first attempt and `0` means repeat attempt. Do not generalize the category mapping.

## Centers
Array of objects with `serviceCenterId` integer and `serviceCenterName` Georgian string. Observed for category 4 and repeat attempt (`0`).

| ID | English | Georgian |
|---:|---|---|
| 2 | Kutaisi | ქუთაისი |
| 3 | Batumi | ბათუმი |
| 4 | Telavi | თელავი |
| 5 | Akhaltsikhe | ახალციხე |
| 6 | Zugdidi | ზუგდიდი |
| 7 | Gori | გორი |
| 8 | Poti | ფოთი |
| 9 | Ozurgeti | ოზურგეთი |
| 10 | Sachkhere | საჩხერე |
| 15 | Rustavi | რუსთავი |

## Dates
Array of objects with `bookingDate` string (observed DD-MM-YYYY) and `bookingDateStatus` integer (observed 1; exact semantics not established). Empty array observed for Rustavi via curl. Normalize valid calendar dates to YYYY-MM-DD; preserve unknown statuses. Do not silently treat unknown statuses as available.

## Time frames
Observed request used center 8 (Poti), category 4, repeat attempt (`0`) and ExamDate 2027-01-25. Response contained nine entries with integer `timeFrameId` and string `timeFrameName` (HH:mm). Personal number omitted. IDs are historical and are not reusable booking credentials. Access and booking eligibility are unverified.

## Source-only endpoints (not verified over HTTP)
The inspected JavaScript contains practical invoice, manual-booking, unlock-request, terms, validate-recaptcha, send-otp and validate-otp methods. These are outside the read-only SDK scope; do not generate operational examples or infer request bodies. Record as research leads only. Do not implement automated booking, SMS or CAPTCHA handling.
