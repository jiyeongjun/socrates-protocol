---
name: socrates-setup
description: "Create or update repository coding instructions from the actual stack and code, with common, frontend, and backend guidance scoped to the right AGENTS.md files. Use when setting up or refining project coding rules, including full-stack monorepos. Not for application scaffolding, environment installation, or ordinary feature implementation."
---

# Socrates Setup

Set concise coding rules that fit the repository and keep implementation readable and changeable. This skill edits instructions; it does not implement the application.

## Inspect and choose scope

- Read existing project instructions, including applicable parent and nested files. Inspect manifests, relevant tooling, and representative code and tests before prescribing patterns. Respect repository discovery instructions.
- Honor a requested frontend or backend scope. For a full-stack request, identify shared rules and the boundaries of each application; do not infer backend ownership merely from a frontend API client.
- Distinguish established conventions, explicit user preferences, and missing evidence. Existing patterns are evidence, not permission to preserve a demonstrated defect. If the repository is empty, write stack-neutral rules from the agreed scope; do not select a framework, invent commands, or create application directories.
- Resolve only consequential conflicts or unknowns. Ordinary placement and wording choices are yours to make; a request to set up instructions authorizes those edits without another approval round.

## Select the relevant guidance

Read [common guidance](references/common.md) for shared principles. Read [frontend guidance](references/frontend.md) or [backend guidance](references/backend.md) only for the requested or evidenced scope; read both for full-stack work.

Treat these references as selection criteria, not a template to paste wholesale. Turn relevant principles into concrete rules using the repository's terminology, actual paths, and verified commands. Prefer composition and pure calculations, while keeping the main execution path easy to follow. Do not impose a fixed layer count, class hierarchy, component-per-function convention, or arbitrary function-length limit.

This is independent of Socrates Step: do not install step-by-step approval, mandatory test-first execution for every change, or a dependency on another skill. Preserve stricter existing requirements unless the user authorizes changing them.

## Integrate instructions

- Update the existing instruction files in place. Default to AGENTS.md; honor an explicitly chosen host format or established instruction source without creating competing copies.
- Put genuinely shared rules at the common ancestor and specialized rules at existing frontend/backend boundaries when that improves scope. Avoid repeating inherited rules. In a small single-app repository, one file may be sufficient; do not create empty directories for instruction placement.
- Preserve unrelated instructions, user edits, and existing authorization boundaries. Merge rules by meaning, including wording variants; refine an existing rule instead of appending another version. A repeated run should leave adequate instructions unchanged.
- Keep descriptions of current behavior distinct from preferred direction. If the user's preferred design differs from existing code, scope it to new or touched behavior and describe compatible boundaries; do not require a wholesale migration or competing architecture. Ask only when the conflict cannot be reconciled within the requested scope.
- Edit instruction documents only. Do not modify product code, tests, dependencies, tooling configuration, or global instructions, and do not commit or publish unless separately requested. A preview-only request produces a proposal without writes.

## Verify and report

Review the resulting diff for conflicting or duplicated rules, correct inheritance, preserved instructions, and unsupported stack or command claims. Check local paths and any referenced scripts. Do not run the application test suite solely to validate prose or claim checks that were not executed.

Report which instruction files changed, the meaningful project-specific choices, and material unknowns. Stop when the requested setup is complete.
