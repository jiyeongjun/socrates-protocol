# Socrates Setup verification — 2026-11-05

The new skill sets repository coding instructions, including common, frontend, and backend guidance. It does not scaffold applications or impose the Socrates Step approval/test-first workflow.

## Packaging and regression checks

- `skill-creator/scripts/quick_validate.py`: passed for the canonical source and generated Codex/Claude packages. The host Python lacked PyYAML; validation ran through `uv run --with pyyaml` without changing repository dependencies.
- `npm run build:skills`, `npm run verify:skills`: passed; both host packages match the canonical source.
- `npm run verify:release-assets`: passed, 31 assets.
- `npm test`: 97 passed, 0 failed. Baseline before changes: 93 passed.
- `npm run test:evals`: existing 23 cases / 45 static checks passed. These checks are regression coverage, not behavioral proof for the new skill.
- The new installation test first failed because `socrates-setup/SKILL.md` was absent, then passed after integration. It checks both hosts, all new references, repeat-install manifest stability, and preservation of personal files on uninstall.
- Existing rollback, modified-file protection, and manifest ownership scenarios now run for both companion skills. Rollback checks cover all three skill directories and the ownership ledger. Old layouts without companion skills remain supported.

## Independent behavioral execution

Fresh native Codex agents received the skill path, realistic user requests, and temporary fixtures. They actually edited fixture instructions; they were not given an expected answer. The author inspected the resulting documents and file changes. No fixture application code, dependencies, or tests were changed, and application tests were not run for instruction-only edits.

### Full-stack setup and repeat

Fixture: root instructions and pnpm test script, a React/TanStack Query web application with existing instructions, and a Node ES-module API with pure pricing and injected repository functions, an existing test, and existing instructions.

Request: set common/frontend/backend coding rules; prefer pure functions, conditional injected class components, service orchestration, and framework-native frontend state/effect composition.

Observed: only the root, web, and API `AGENTS.md` files changed. Root rules were shared; frontend rules used React/TanStack Query; backend rules preserved the existing function-based boundary and scoped the preference to new/touched behavior. Existing authorization constraints were preserved. Unsupported database and frontend test tooling were identified rather than invented.

The exact request was repeated after reinspection. All file contents remained byte-identical, verified with SHA-256 snapshots. This repeat used the same evaluator context; it does not establish consistency across fresh model runs.

### Empty repository

Fixture: only a root `AGENTS.md` containing a commit authorization boundary.

Request: set common and frontend/backend rules before selecting a stack.

Observed: only the existing root document changed, with stack-neutral sections. No framework, test command, application directory, or product file was invented. The commit boundary was preserved.

### Frontend-only Vue setup

Fixture: root instructions, a Vue 3 manifest and small `<script setup>` cart component, existing web instructions, and separate backend instructions and source.

Request: configure only frontend rules, prefer pure calculations and Vue-native state/effect composition, avoid forced file splitting, and leave backend instructions untouched.

Observed: only `apps/web/AGENTS.md` changed. It preserves accessibility and describes computed derivation, local state, lifecycle/effect cleanup, and extraction only when useful. Root/backend instructions, manifests, and application source remained byte-identical, independently checked against the original fixture text. The evaluator noted that the declared `vite build` script lacked a declared Vite dependency rather than claiming a successful build. No new tools or layers were imposed.

## CLI limitation

A separate local `codex exec` attempt using the configured model failed before skill execution. CLI version 0.143.0 received a server response that `gpt-6-astra` requires a newer Codex version. No fixture files changed in this attempt. This is not counted as a successful CLI behavioral test; native Codex agent execution supplies the behavioral evidence above. No global CLI configuration or model settings were changed.
