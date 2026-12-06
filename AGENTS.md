# AGENTS.md

## Mission
Maintain `georgia-driving-exam-api`, a public GitHub repository with unofficial English-language API documentation. Communicate with the owner in Russian.

## Source of truth
Read `README.md`, `docs/evidence.md`, the research archive in `docs/research/`, and all fixtures before editing. Distinguish observed network responses, owner clarifications, source-only findings, and hypotheses. Do not invent schema fields, statuses, authentication, or write contracts. Preserve uncertainty about the original nonempty dates fixture's center. The owner confirmed that `isFirstAttempt=1` means first attempt and `isFirstAttempt=0` means repeat attempt.

## Deliverables
- README with unofficial status and evidence summary.
- OpenAPI 3.1 YAML for the five observed read endpoints. Describe authentication as unknown, not explicitly anonymous; mark uncertain schemas and observed examples. Document personal-number endpoints without real identifiers or executable examples.
- Per-endpoint Markdown docs, center mappings, authentication/limitations notes.
- Preserve the sanitized research fixtures as historical evidence, without adding client code, executable request examples, tests, or separate JSON Schema files.
- A GitHub README, `.gitignore`, and clear structure for future documentation work. Choose a license for original project material only with owner approval; do not imply rights to government code/data.
- Commit, push, or change Git remotes or GitHub repository settings only at the owner's request.

## Safety and privacy
No real personal numbers, session cookies, tokens, SMS codes, phone numbers, raw browser dumps or copied minified frontend bundle. No executable personal-number requests, automated booking, CAPTCHA/SMS bypass, or attempts to circumvent server restrictions. Do not infer that HTTP 200 establishes permission. Live verification is optional and only through permitted read-only access. Stop on 401/403/CAPTCHA and respect rate limits.

## Workflow
Inspect the directory, update documentation conservatively, review for accidental credentials, and report verified facts versus outstanding questions. Summarize relevant unpublished owner records in `docs/evidence.md` with dates, requests, and responses where available. Claim live verification or deployment only if performed.
