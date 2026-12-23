# Booking API test strategy and evidence plan

**Classification:** Synthetic portfolio artefact. The API uses `https://api.example.test/v1`, a reserved placeholder host; it is not live.

## Objective
Translate the API contract into observable acceptance tests covering validation, authentication, idempotency and provider failure behaviour.

## Test matrix
| ID | Scenario | Expected result | Evidence |
|---|---|---|---|
| API-001 | Valid request, token and unique key | 201 with booking representation | Defined; execution pending |
| API-002 | Missing traveller ID | 400 field-level validation | Defined; execution pending |
| API-003 | Malformed currency | 400 field-level validation | Defined; execution pending |
| API-004 | Missing bearer token | 401 | Defined; execution pending |
| API-005 | Insufficient permission | 403 | Defined; execution pending |
| API-006 | Same key and same payload | Original result; no duplicate | Defined; execution pending |
| API-007 | Same key with different payload | 409 conflict | Defined; execution pending |
| API-008 | Unknown booking ID | 404 | Defined; execution pending |
| API-009 | Provider unavailable | 503 or documented retryable error | Defined; execution pending |
| API-010 | Provider accepted but response timed out | Unknown/pending state; reconcile before retry | Defined; execution pending |

## Acceptance criteria
- Responses follow documented status codes and common error schema.
- Validation errors identify invalid fields without exposing secrets.
- Idempotency is deterministic within a documented retention window.
- Provider timeout cannot silently create a second booking.
- Logs include correlation IDs but exclude access tokens and sensitive traveller data.
- Contract tests validate response shapes against OpenAPI.

## Execution guidance
Import `03-postman/booking-api.postman_collection.json` and configure a controlled test environment only when a compatible server exists. Do not describe these cases as passed until an actual run report is captured.

## Evidence checklist
- [ ] OpenAPI lint/validation report
- [ ] Postman run export with secrets removed
- [ ] Positive and negative response examples
- [ ] Idempotency replay evidence
- [ ] Provider timeout/reconciliation evidence
- [ ] Defect and retest notes

**Disclosure:** examples and identifiers are synthetic. This document describes planned tests, not completed executions or production behaviour.
