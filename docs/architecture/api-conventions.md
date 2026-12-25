# API conventions

- REST prefix: /api/v1; use resource nouns and standard HTTP methods.
- Validate body, query, and path inputs.
- Derive tenant identity from authenticated membership, not untrusted client tenant IDs.
- Use cursor pagination and idempotency keys for side effects.
- Return stable machine-readable error codes; never expose stack traces, secrets, raw prompts, or infrastructure details.
- Authenticate WebSockets and authorise every subscription; scope topics to business and user permissions.
- Validate and version event payloads.
- Generate OpenAPI in development; restrict or intentionally publish in production.

Example error:
```json
{"error":{"code":"VALIDATION_ERROR","message":"The request could not be processed.","requestId":"request-id","details":[]}}
```
