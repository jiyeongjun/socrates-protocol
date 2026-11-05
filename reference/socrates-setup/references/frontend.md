# Frontend coding guidance

Adapt responsibilities to the actual framework and rendering model. These are conceptual boundaries, not four mandatory files or layers per feature.

## Compose a user flow

- Prefer pure functions for calculations, input rules, data transformations, and display decisions. Keep these independent of rendering and external I/O when practical. Client validation improves interaction; the server remains responsible for authorization and authoritative validation.
- Keep request/response integration in the existing API or data-access boundary. Reuse the project's query/cache mechanism for server data instead of maintaining a second synchronized copy in local or global state.
- Use the framework's hooks, composables, stores, or equivalent mechanisms to coordinate state transitions, asynchronous actions, and effects. Choose the smallest suitable scope; do not introduce a backend-style service or class architecture merely for symmetry.
- Let UI components render data and connect accessible interactions. Simple local state, such as an open panel or input value, can stay with its component. Extract logic when complexity, independent testing, or reuse justifies the boundary, not simply because a component has logic.
- Avoid both giant orchestration hooks and a chain of pass-through wrappers. Keep the main user flow visible, with cohesive responsibilities and explicit data/event contracts. Use classes only when a concrete stateful integration or lifecycle benefits from them.

## Select relevant interaction rules

- Keep state near its consumers and derive values instead of storing redundant copies. Lift or share state only when ownership and consumers require it.
- Handle loading, empty, error, and success states for asynchronous flows. Guard duplicate submissions and stale or out-of-order responses where they affect correctness, using the existing data tooling when available.
- Reuse the design system and components. Preserve semantic HTML, labels, keyboard access, and appropriate focus behavior rather than replacing standard controls with visual imitations.
- Respect existing server/client rendering and data boundaries; do not move secrets or server-only dependencies into browser code.
- Verify user-observable behavior. For visual changes, inspect relevant screen sizes and important states; do not require new unit tests for every spacing or copy edit. Follow repository-required checks and accurately report unavailable browser verification.
- Apply memoization, caching, and other performance mechanisms for demonstrated need rather than by default.

Do not introduce a state library, design system, or architectural migration during instruction setup.
