# Security baseline

**Identity:** Better Auth; explicit business membership/roles; server-side authorization; secure HTTP-only cookies and CSRF protections.

**Tenant isolation:** trusted membership context; tenant predicates on every tenant-owned query; tests for cross-tenant reads, writes, deletes, exports, search, and WebSockets. PostgreSQL RLS may add defence in depth, not replace application authorization.

**Integrations:** protect credentials; restrict worker access; verify webhook signatures/timestamps; replay protection; idempotent ingestion; rotation/revocation procedures.

**Data:** minimise personal data; define retention/deletion; redact logs; protect backups/object storage; separate environment credentials.

**Operations:** dependency and secret scanning; incident response and restore procedures; periodic access reviews.
