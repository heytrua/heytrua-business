# Initial data model

Conceptual proposal, not a final migration specification.

| Entity | Purpose |
|---|---|
| User | Human identity |
| Business | Workspace / tenant boundary |
| Membership | User role within a business |
| Customer | Customer identity |
| ChannelConnection | Provider account/configuration |
| Conversation | Customer communication thread |
| Message | Inbound/outbound event |
| Attachment | Stored media/file metadata |
| WorkflowRun | Business process state |
| ToolExecution | Proposed and actual tool action |
| KnowledgeDocument | Approved knowledge source |
| AuditEvent | Security and operations event |
| IntegrationCredential | Protected credential reference |

Tenant-owned records carry business_id and are scoped at repository/service boundaries. Use UTC timestamps, UUIDs, provider IDs distinct from internal IDs, and idempotency keys for inbound events and side effects. Keep secrets in a secret manager or protected encrypted storage. Define retention, deletion, export, and legal-hold behavior before production.

Vector retrieval must filter by business and document permissions before model context assembly. Revoking a source invalidates its chunks and embeddings.
