# System architecture

```text
Operators -> Next.js web -> REST/WebSocket -> NestJS API (Fastify)
                                          |-- Auth, tenant context, policy
                                          |-- HeyTrua Core (TypeScript)
                                          |   |-- Conversation engine
                                          |   |-- Context/memory retrieval
                                          |   |-- Tool registry/permissions
                                          |   |-- Workflow coordination
                                          |   |-- LiteLLM adapter
                                          |-- BullMQ workers
                                          |-- PostgreSQL / pgvector
                                          |-- Redis / S3

Channel providers -> verified webhooks -> channel adapters
Voice -> LiveKit -> isolated Python agent -> Deepgram / ElevenLabs
                                      -> Twilio / Telnyx
```

**Web:** dashboard, administration, operator inbox, settings, reporting. Zustand for local state; TanStack Query for server state.

**API:** auth integration, REST, WebSockets, tenant-aware authorization, domain services, webhook ingress, OpenAPI.

**HeyTrua Core:** TypeScript module for conversation orchestration, context, model routing, schema validation, tool selection, policy enforcement, and audit. It is not a second backend.

**Voice:** Python LiveKit workload communicating through authenticated, versioned interfaces. It does not own business data or duplicate policy.

**Data/infra:** PostgreSQL is source of truth; pgvector supports retrieval; Redis supports cache/BullMQ; S3 stores approved files; Docker provides reproducible environments; Caddy is origin proxy; Cloudflare provides edge DNS/CDN.

Rules: adapters isolate vendors; tenant context scopes every query; webhooks are verified/idempotent; tool permissions are checked at execution; model output is validated; long-running work is not held in HTTP handlers. Temporal is deferred until justified.
