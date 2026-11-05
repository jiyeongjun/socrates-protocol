# Backend coding guidance

Adapt these preferences to the backend's language, framework, and existing boundaries. They guide new or touched behavior; they do not mandate migrating existing architecture.

## Compose a use case

- Prefer a service that orchestrates a use case through components with cohesive responsibilities. The service makes execution order and cooperation explicit; calculations and domain rules belong in focused functions or components rather than an ever-growing orchestration method.
- Write calculations, validation rules, decisions, and transformations as pure functions where practical. Pass required values explicitly instead of reading databases, environment variables, or mutable globals inside the rule.
- Isolate database, network, messaging, and other effects behind explicit dependencies. A class component is useful when it groups related operations around injected dependencies or owns meaningful state or lifecycle. A simple function or module is sufficient for a small stateless adapter; external I/O alone does not require a class or interface.
- Compose responsibilities instead of building inheritance hierarchies. Do not split every function into a component or add a service that only forwards a call without clarifying a useful boundary.
- Let the use case determine transaction and consistency boundaries across components. Avoid independent component commits that accidentally break all-or-nothing behavior; use the project's transaction mechanism. Do not imply a database transaction can roll back an external API effect.

## Select relevant operational rules

- Validate external inputs at boundaries and enforce domain invariants consistently across entry points. Distinguish authentication from authorization and enforce access rules on the server.
- For operations exposed to retries, duplicate delivery, or concurrent execution, identify the required idempotency and consistency behavior. Do not prescribe distributed infrastructure for operations that do not need it.
- Preserve API and error contracts. Keep internal details out of public errors, and retain diagnostic context in logs without exposing secrets or sensitive personal data.
- Consider database query cost, timeouts, and external-call failure where they affect the use case. Optimize from evidence rather than adding caches or concurrency speculatively.
- Test pure rules with focused cases and verify orchestration and integration boundaries where failures could violate the contract. Mocking an adapter does not establish real database or external-service behavior.

Translate only applicable items into project instructions; retain established framework conventions unless the requested preference requires a scoped adjustment.
