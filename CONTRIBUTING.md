# Contributing

This repository treats evidence quality as part of the API contract.

## Before changing a contract

1. Classify the evidence as **observed network response**, **source-only finding**, or **hypothesis**.
2. Record when and how the observation was made, including the request shape and sanitized response.
3. Remove personal numbers, cookies, tokens, SMS codes, phone numbers, and other session or identity data.
4. Do not turn a source-only method or inferred meaning into a documented server contract.
5. Keep unknown authentication, error responses, enums, status meanings, and field types unknown until evidence establishes them.

## Documentation review

Check local links, compare every contract statement with the research material, and review all changes for identity or session data. This repository intentionally has no test or live-request tooling. A future live check, if separately permitted, must be minimal and read-only, must respect rate limits, and must stop on `401`, `403`, CAPTCHA, or another restriction.

## Scope boundaries

- Do not add booking or other write operations.
- Do not add API clients or executable request examples unless the owner changes the scope.
- Do not add CAPTCHA/SMS bypasses or automated personal-number requests.
- Do not copy minified government frontend bundles into the repository.
- Keep this project independent from Telegram, Cloudflare Workers, and monitoring infrastructure.
- Do not publish a remote or push changes without the owner's instruction.

## Licensing

Do not add a license until the owner approves one. Any future license applies only to original project material and must not imply ownership of government code, API behavior, or data.
