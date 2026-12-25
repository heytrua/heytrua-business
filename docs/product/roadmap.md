# Roadmap

Dates and scope require estimation and validation.

## Phase 0 — Foundation
- [x] Repository and architecture documentation.
- [x] TypeScript-first service boundaries.
- [ ] Runnable web/API starters, CI, checks, local data services, migrations.

## Phase 1 — Workspace MVP
Tenant and membership model; authentication and roles; business profile; customer/conversation records; operator inbox; audit events.

## Phase 2 — Messaging and workflows
Channel adapters; verified webhooks; one channel end-to-end; delivery state/retries; human assignment; order/appointment primitives; calendar integration.

## Phase 3 — AI assistant
LiteLLM gateway; TypeScript conversation engine; PostgreSQL/pgvector retrieval; Zod output validation; permissioned tool registry; Promptfoo evaluation; approval for consequential actions.

## Phase 4 — Voice
Isolated Python LiveKit Agents; STT/TTS adapters; Twilio or Telnyx; call summaries; consent, recording, retention, and disclosure controls.

## Phase 5 — Scale
Temporal when durable workflows justify it; Grafana dashboards; usage metering, quotas, billing, and recovery planning.

Every phase requires security review, tenant-isolation tests, runbooks, acceptance criteria, and rollback behavior.
