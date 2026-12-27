# Case Study: Security Audit of a Trading-Bot Platform

**Author:** Enoch Lawrence
**Role:** Security auditor
**Type:** Static security review (code read and scanned; the application was not run)

> This is a sanitised case study. The product name, repository, identifiers and the
> exact location of each finding are left out on purpose. It is published with the
> owner's permission to show the method and the result, not to expose any live system.

---

## 1. Context

The platform is an automated trading-bot product with a mobile app, an API and a
background worker engine. It stores broker and exchange credentials and can place
trades for users, so weaknesses in authentication and in the step-up checks that
guard live-money actions matter more than they would in an ordinary app. The goal
of the audit was to measure the code against its own written security rules before
real money and real users were involved.

## 2. Scope

- The API (NestJS, Prisma, Redis), the mobile app (React Native / Expo) and the worker engine.
- Shared packages, the container setup, the CI workflow and the API specification.
- Measured against the project's own security requirements.

Out of scope: dynamic testing of a running instance, mobile binary analysis, hosting
and infrastructure configuration, and penetration testing of third-party services.

## 3. Method

- **Spec-to-code review.** Each security rule (password hashing, short-lived rotated
  tokens, step-up second factor, encrypted stored credentials, secure storage on the
  phone, decimal money handling) was checked against the source.
- **Authorization review.** Every route guard and every database lookup by id was
  checked for an ownership filter.
- **Secrets scan.** gitleaks over the full git history, plus a check for any committed
  environment, key or keystore files.
- **Dependency scan.** Package audit tooling, with each advisory traced along its
  dependency path to decide whether it actually runs on the server, in the app, or
  only in build tooling.
- **Static analysis.** Semgrep with OWASP Top Ten, JWT and React rule sets.

## 4. Result

No critical or high-severity issues were found. The findings were a set of medium
items, all of them pre-production hardening, plus lower-severity hardening and
housekeeping. The medium themes were:

- Brute-force protection needed on the step-up second-factor path, to match the limits
  the rest of the sign-in flow already had.
- A dependency that needed updating to clear a denial-of-service advisory on the
  internet-facing API.
- Moving the data-encryption key to a managed key service (KMS) before the platform
  handled real money.

Each finding was written up with a severity rating, a priority, and a recommended
order of remediation, so the team could close the money-critical items first.

## 5. What passed

A large part of the value of an audit is confirming what is already done well. These
controls were checked and found sound:

- Passwords hashed with Argon2id.
- Short-lived access tokens with a pinned algorithm; refresh tokens stored hashed,
  compared in constant time, rotated on use, with the whole session revoked on reuse.
- Every route private by default; only a small, expected set of public routes.
- Object-level authorization: records are always queried by owner as well as id.
- No SQL injection: parameterised queries throughout.
- Stored secrets encrypted with AES-256-GCM and a random IV.
- Secure storage on the phone, with no fallback to insecure storage.
- Strict input validation on incoming requests.
- Brute-force controls on the main sign-in paths.
- Sensitive values redacted from logs.

## 6. Takeaways

For any system that can move money, the highest-value controls are brute-force
protection on **every** step-up path and managed storage of encryption keys. A clean,
well-built codebase still needs those closed before it goes live. Writing the findings
with clear severity and priority let the team fix the money-critical items first and
treat the rest as ordinary hardening.

---

*Sanitised for publication. Prepared by Enoch Lawrence.*
