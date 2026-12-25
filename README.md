# HeyTrua Business

AI business assistant for customer communication and operations.

> **Status: foundation stage.** This repository establishes product direction, architecture, security principles, and starter application scaffolding. Planned integrations and production AI capabilities are not yet implemented.

## Product direction
HeyTrua helps businesses manage customer conversations, retain useful context, and complete approved workflows across messaging and voice channels. It is an assistant governed by business permissions—not an unrestricted chatbot.

## Technology
- Web: Next.js, React, TypeScript, Tailwind CSS, shadcn/ui
- State: Zustand, TanStack Query
- API: NestJS + Fastify, REST, WebSockets, OpenAPI
- Data: PostgreSQL, Drizzle ORM, pgvector
- Jobs/cache: Redis, BullMQ; Temporal later when justified
- AI: LiteLLM, TypeScript orchestration, Zod, Promptfoo
- Voice: LiveKit, LiveKit Agents, Deepgram, ElevenLabs
- Telephony: Twilio / Telnyx
- Auth/storage: Better Auth, S3-compatible storage
- Infrastructure: Docker, Caddy, Cloudflare
- Operations: GitHub Actions, OpenTelemetry, Sentry, Grafana

TypeScript owns product and business logic. Python is isolated to LiveKit voice-agent workloads initially.

## Layout
```text
apps/web/                 Next.js dashboard
apps/api/                 NestJS + Fastify API
services/voice-agent/     Isolated Python LiveKit agent
packages/contracts/       Shared contracts
docs/{product,architecture,security,engineering}/
infra/{docker,caddy}/
```

## Local setup
Requirements: Node.js 20+, pnpm 9+, Docker Compose. Python 3.11+ only for voice-agent work.
```bash
corepack enable
pnpm install
cp .env.example .env
docker compose -f infra/docker/compose.yml up -d
pnpm dev
```
See [development workflow](docs/engineering/development.md).

## Documentation
Product overview, requirements, roadmap, system architecture, data model, API conventions, AI safety, security baseline, and contributing guidance are in `docs/`.

## Principles
Human accountability; least privilege; tenant isolation; auditable actions; validated inputs and model outputs; idempotent workflows; replaceable provider adapters.
