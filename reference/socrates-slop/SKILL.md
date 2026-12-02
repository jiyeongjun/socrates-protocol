---
name: socrates-slop
description: Review a PR, diff, or code excerpt for unnecessary complexity, misleading names, and brittle tests when someone asks for a slop review or a simplification pass. Ground each finding in the behavior and consumers of the changed code.
---

# Socrates Slop

Ask what would actually break if the candidate were removed or simplified. A pattern can guide the search. A finding needs evidence of a cost in this change and a smaller alternative that preserves the intended behavior. Keep a review read-only unless the user also requests edits.

Start with the requested diff or excerpt. Follow a suspicious line to the relevant producer, caller, test, or operational consumer. Inspect the surrounding code as evidence and anchor findings to the change under review. Use the available scope honestly: a partial excerpt cannot establish that an external consumer does not exist.

Consider each of the following where the change provides an opportunity. Trace the evidence before reporting. A single change can exhibit several patterns with the same root cause; report the underlying issue once.

| What to inspect | What would justify a finding? |
| --- | --- |
| Custom low-level building blocks | A class combines primitives to recreate a facility the project already has. Compare failure handling or resource ownership with the existing facility and name the guarantee that was lost. A specialized primitive can be appropriate when the existing one lacks a required property. |
| Repeated validation | Follow the value from its producer to its use. Rechecking an invariant on the same unchanged value can add work. Preserve checks at untrusted boundaries or after mutation. If callers keep rechecking because the result loses its guarantee, consider representing the validated state in the API. |
| Stale setup in a façade | Trace each dependency the façade still constructs through to its last consumer. Setup can survive a refactor solely because a test still expects it. Verify initialization side effects and lifecycle duties before suggesting removal. |
| Negative tests with weak assertions | Try an incorrect implementation against the assertion. If the wrong return value passes, identify the required outcome the example should pin down. A prohibited action such as a second charge is itself a meaningful negative contract. |
| Tests coupled to implementation details | Ask whether a behavior-preserving edit would break the assertion. Check alert rules, audit readers, or other consumers before calling a log, metric, or call sequence incidental. Preserve the properties those consumers actually require. |
| Hidden contracts in dictionaries | Follow a free-form key into its reader. A required key hidden in an extras map can turn a normal call into a late failure. Make the specific field explicit while preserving intentionally open extension metadata. |
| Synonyms for one domain concept | Follow the same value across its definition and callers. If the patch gives it a second name, show where readers must translate between terms and reuse the established vocabulary. Check domain definitions first: a quoted price and a settled price can legitimately differ. |
| Opaque abbreviations | Read the use site without the import or declaration beside it. Show what the abbreviation obscures, using neighboring code or the project glossary as evidence. Prefer the established spelling; familiar domain units, library aliases, and narrow loop indices can already be clear. |
| Ad hoc parsing or escaping | Try a concrete supported input, such as a quoted field containing a delimiter. Compare the result with the format's parser or serializer and preserve the documented input grammar. A simple delimiter split can be correct for a deliberately restricted format. |
| One-use abstractions | Inline the closure, wrapper, interface, or data holder mentally. Point to the extra hop and what it obscures if plain code conveys the same behavior. Keep any policy, boundary conversion, or required callback signature. |

Report each supported finding with its location, the specific consequence, and the smallest change that addresses it. Omit guesses about authorship, style preferences, and candidates whose value you cannot establish either way. For a clean review, finish in one sentence with the zero-finding verdict and, if useful, the decisive consumer or contract. Mention a missing fact only if it could change the verdict.

Pattern inspiration: [Ohad Ravid, The Big List of Slop](https://ohadravid.github.io/posts/2026-11-list-of-slop/).
