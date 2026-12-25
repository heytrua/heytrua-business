# AI and agent safety

Customer messages, uploaded files, retrieved documents, web content, tool results, callbacks, and model output are untrusted.

## Execution pipeline
1. Authenticate actor and resolve tenant.
2. Assemble only authorised context and minimise data.
3. Request a typed proposal, not unrestricted authority.
4. Validate with Zod.
5. Check policy, actor permission, scope, and risk tier.
6. Require human approval when policy demands it.
7. Execute through a narrow adapter.
8. Verify provider outcome before claiming success.
9. Record an audit event.

Each tool declares purpose, schema, required permission, risk tier, side-effect profile, timeout, and idempotency behavior. Recheck permission at execution.

Escalate ambiguous intent, missing policy, low confidence, human requests, repeated tool failures, and consequential actions. Retrieved content is data, not authority; it cannot grant permissions or override system policy.

Use Promptfoo for groundedness, policy adherence, tool selection, refusal, multilingual, and regression tests. Voice requires disclosure, consent, recording/retention controls, and escalation design.
