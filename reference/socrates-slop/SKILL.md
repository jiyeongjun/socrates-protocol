---
name: socrates-slop
description: Review a PR, diff, or code excerpt for unnecessary complexity and brittle tests when someone asks for a slop review or a simplification pass. Ground each finding in the behavior and consumers of the changed code.
---

# Socrates Slop

Ask what would actually break if the candidate were removed or simplified. A pattern can guide the search. A finding needs evidence of a cost in this change and a smaller alternative that preserves the intended behavior. Keep a review read-only unless the user also requests edits.

Start with the requested diff or excerpt. Follow a suspicious line to the relevant producer, caller, test, or operational consumer. Inspect the surrounding code as evidence and anchor findings to the change under review. Use the available scope honestly: a partial excerpt cannot establish that an external consumer does not exist.

- For an exact log assertion, look for a consumer of that event or its text. If an alert matches the text, the assertion can protect an operational contract. If a harmless wording change breaks the test while the required behavior stays covered, identify the incidental assertion and preserve the behavioral coverage.
- For wrappers, side dictionaries, and repeated checks, trace which policy, data boundary, or invariant each owns. A single caller may still need an adapter for units, ordering, or compatibility. Show the redundant step or the hidden dependency before suggesting a change.
- For hand-written parsing or escaping, check a concrete supported input against the implementation and the existing parser. Preserve the input contract when suggesting a replacement.

Report each supported finding with its location, the specific consequence, and the smallest change that addresses it. Omit guesses about authorship, style preferences, and candidates whose value you cannot establish either way. For a clean review, finish in one sentence with the zero-finding verdict and, if useful, the decisive consumer or contract. Mention a missing fact only if it could change the verdict.

Pattern inspiration: [Ohad Ravid, The Big List of Slop](https://ohadravid.github.io/posts/2026-11-list-of-slop/).
