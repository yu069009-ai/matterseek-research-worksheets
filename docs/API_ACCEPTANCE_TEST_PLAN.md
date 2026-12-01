# MatterSeek API and one-time quota acceptance test plan

**Purpose:** Internal acceptance criteria for a proposed production entitlement.  
**Status:** Test plan only. No claim that the production backend currently implements or passes these tests.

## Target policy

Each user receives one lifetime allowance of 10 successful inference uses. Forward prediction and inverse design share the same account-level balance. The allowance does not reset daily.

## Required backend properties

- Server-side identity and authorization.
- One canonical account-level quota shared across all product entry points.
- Atomic reservation/decrement to prevent concurrent overspend.
- Idempotency key per logical inference request.
- A confirmed failed inference releases its reservation.
- Duplicate retries with the same idempotency key do not consume another use.
- Audit trail with user, request ID, mode, timestamp, outcome and quota delta.
- No client-side secret or privileged API key exposure.
- Rate limiting and abuse protection independent of the 10-use entitlement.
- Migration preserves any existing user balance and records the migration.

## Acceptance cases

| Case | Starting balance | Operation | Expected balance |
|---|---:|---|---:|
| A | 10 | One successful forward request | 9 |
| B | 9 | One successful inverse request | 8 |
| C | 10 | Four successful forward + six successful inverse requests | 0 |
| D | 0 | Eleventh successful-use attempt | Request blocked; 0 |
| E | 10 | Confirmed failed inference | 10 after release |
| F | 10 | Retry same idempotency key | One logical charge only |
| G | 1 | Two concurrent successful requests | At most one succeeds; never negative |
| H | 10 | Use from web and desktop entry points | Same shared balance |
| I | 4 | Next calendar day | Remains 4; no reset |
| J | Existing user with prior balance | Policy migration | Balance preserved or explicitly reconciled |

## Evidence required for production sign-off

1. OpenAPI/Swagger specification with authentication, request/response schemas, units, error codes and versioning.
2. Staging and production environment identifiers.
3. Automated test logs for every case above.
4. Database transaction or equivalent atomicity evidence.
5. Idempotency and retry test results.
6. Security review confirming credentials remain server-side.
7. Product owner and engineering sign-off.
8. A production smoke test using an approved test account, with logs proving shared balance across forward and inverse paths.

## Release gate

Do not advertise the one-time 10-use entitlement as active until all critical tests pass in production and the responsible product/engineering owner signs the acceptance record. This document is a test plan, not proof of implementation.
