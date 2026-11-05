# Common coding guidance

Select rules that matter here; omit rules already adequately expressed in inherited instructions.

- **KISS and YAGNI:** choose the simplest implementation that satisfies the current contract. Add an abstraction, configuration option, or dependency only for a demonstrated need; do not prebuild future extension points.
- **Composition and responsibility:** compose cohesive functions and components with explicit inputs, outputs, and dependencies. Separate responsibilities that change for different reasons when this reduces real friction. Apply SOLID as a judgment aid, not a requirement for interfaces, inheritance, or extra layers everywhere.
- **Pure core:** prefer pure functions for calculations, validation, decisions, and transformations. Keep network, storage, clock, randomness, and other effects at explicit boundaries when relevant. Avoid hidden mutation and dependencies; do not wrap trivial code just to satisfy a diagram.
- **Readable flow:** a reader should be able to follow the principal use case without hopping through pass-through wrappers. Use domain names and explicit control flow; abstraction is useful when it makes a responsibility clearer or confines change.
- **Local improvement:** reuse established patterns and preserve existing contracts and unrelated changes. Address demonstrated duplication, accumulating special cases, unclear state ownership, or change spreading across unrelated modules. Keep behavioral changes distinguishable from structural cleanup; do not turn a local fix into a redesign.
- **Proportionate verification:** check core rules, boundaries, and bug fixes with meaningful behavioral tests and relevant regressions. Verify refactors before and after. Follow required repository checks, but do not demand new tests for simple prose or styling changes or assertions that merely mirror implementation. Never weaken checks to conceal a failure; distinguish pre-existing, executed, skipped, and blocked results.

Include only commands and conventions supported by the repository. An absent test framework is an uncertainty to report, not permission to install one during instruction setup.
