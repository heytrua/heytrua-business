# Product requirements

## Foundation scope
The first milestone is a secure, observable platform foundation—not a complete production customer-service product.

Initial requirements: business workspace/tenant model; user identity and membership; roles and permissions; customer/channel/conversation/message models; inbound event API boundary; persisted conversation events and audit actions; operator dashboard foundation; health/readiness endpoints.

Later requirements: WhatsApp/Instagram/Facebook, email and telephony adapters; AI classification/retrieval/drafting/tool selection; CRM/calendar/sheets/meetings/tasks; LiveKit voice; analytics, usage controls, and billing.

## Non-functional requirements
- Tenant isolation on every operation.
- Authentication, role checks, secrets management, webhook verification, and auditability.
- Idempotent ingestion, bounded retries, and dead-letter handling.
- Structured logs, traces, metrics, and error reporting.
- Typed contracts, migration discipline, and automated checks.
- Data minimisation and defined retention/deletion before launch.

## Acceptance criteria
Developers can install and start local infrastructure; web/API have independent checks; configuration does not leak secrets; health checks expose no sensitive configuration; API is versioned/documented; tenant and permission rules are tested before real customer data.
