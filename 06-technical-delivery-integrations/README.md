# Technical Delivery & Systems Integration

## Purpose
Demonstrate the coordination practices needed when a product change crosses services, APIs, suppliers or data boundaries.

## Technical delivery checklist
### Before build
- Confirm business flow and system context.
- Identify system-of-record ownership for each data element.
- Map API / service dependencies and external parties.
- Agree request, response, error and timeout behaviour.
- Clarify authentication, authorisation and data protection needs.
- Define observability, audit and support expectations.
- Capture non-functional requirements and acceptance tests.

### During build
- Track API contract and schema changes.
- Monitor dependencies and supplier readiness.
- Resolve requirement gaps with product and engineering.
- Keep test data, environments and access needs visible.
- Record decisions and version changes.

### Before release
- Validate happy paths and failure paths.
- Check retry and idempotency behaviour where relevant.
- Confirm monitoring, logs and alert ownership.
- Review operational runbook and rollback / recovery options.
- Confirm downstream consumers and release communication.

## Integration register
| Integration | Producer | Consumer | Contract / data | Dependency owner | Test status | Known risk |
|---|---|---|---|---|---|---|
| [Name] | [System] | [System] | [Payload / event] | [Owner] | [Status] | [Risk] |

## API review prompts
- Are endpoint, method, version and authentication defined?
- Are required and optional fields clear?
- Are validation errors consistent?
- Are pagination and rate limits documented?
- What happens on timeout or partial failure?
- Can a retry create a duplicate action?
- How are callbacks/webhooks authenticated and deduplicated?
- How is an uncertain transaction reconciled?
- What is logged, monitored and traceable?

## Example travel booking sequence
1. Client submits a booking request.
2. Orchestration layer validates input and policy.
3. Supplier availability / price is revalidated.
4. Booking request is sent with a unique idempotency key where supported.
5. Supplier response is mapped to a domain status.
6. Timeout or unknown response enters reconciliation rather than an unsafe blind retry.
7. Booking state and supplier reference are persisted and communicated.

This sequence is illustrative, not an implementation specification.
