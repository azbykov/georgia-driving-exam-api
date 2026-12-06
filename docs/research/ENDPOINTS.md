# Initial endpoint observations

Archived request shapes from the initial December 2026 capture. The follow-up observations are in the current endpoint reference. [Documentation index](../README.md)

Base URL: `https://exam-booking.sa.gov.ge`. Query parameter casing below matches observed requests. Types describe observed examples, not exhaustive server schemas.

| Method | Path | Query parameters | Response fixture |
|---|---|---|---|
| GET | `/practical/active-request` | `PersonalNumber` (string) | `active-request.json` |
| GET | `/practical/categories` | `PersonalNumber` (string) | `categories.json` |
| GET | `/practical/centers` | `CategoryCode` (integer), `isFirstAttempt` (integer) | `centers.json` |
| GET | `/practical/dates` | `CategoryCode` (integer), `CenterId` (integer), `isFirstAttempt` (integer) | `dates.json`, `dates-empty.json` |
| GET | `/practical/date-frames` | `CategoryCode` (integer), `CenterId` (integer), `ExamDate` (YYYY-MM-DD), `PersonalNumber` (string), `isFirstAttempt` (integer) | `date-frames.json` |

The parameters in the table reflect the recorded requests. A later Telavi time-frame request succeeded with `PersonalNumber` omitted. [Historical fixtures](../../fixtures/) · [Current time-frame documentation](../endpoints/date-frames.md)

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
The original nonempty response contained objects with `bookingDate` in `DD-MM-YYYY` and integer `bookingDateStatus`, observed as `1`. A terminal request for Rustavi returned `[]`. The center for the original nonempty response remains unresolved.

## Time frames
Observed request used center 8 (Poti), category 4, repeat attempt (`0`) and ExamDate 2027-01-25. Response contained nine entries with integer `timeFrameId` and string `timeFrameName` (HH:mm). Personal number omitted. IDs are historical and are not reusable booking credentials. Access and booking eligibility are unverified.

## Source-only endpoints (not verified over HTTP)
The inspected frontend refers to practical invoice, manual-booking, unlock-request, terms, reCAPTCHA validation, OTP sending, and OTP validation methods. Their server behavior and request bodies were unverified.
