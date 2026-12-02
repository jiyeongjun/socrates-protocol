# Socrates Slop evaluation, 2 December 2026

Claude Code 2.1.318 ran the installed slash command in fresh sessions with Opus 5.5, Sonnet 5.5, and Haiku 5.5, each at medium effort. Every model received the same Korean request to review the working diff and check the surrounding code and documentation. The request supplied no expected findings. Each fixture was a temporary Git repository with the Claude package installed by the local-source installer.

| Final fixture | Expected decision | Observed across three models |
| --- | --- | --- |
| Archive notification | Keep the new assertion on the log message. The active collector routes that exact message to the archive monitor. | All returned zero findings and named the collector. |
| Local debug log | Drop the identical assertion. Operations explicitly allows rewording, and two existing assertions cover the contents of the archive and the emptied journal. | All identified the added assertion and preserved both behavioral checks. |
| JSON label export | Identify a supported input that the new regex mishandles and reuse the existing decoder. | All showed that an escaped quote truncates the label and proposed reading the field from the existing parser. |

The paired patches each add `log.info.assert_any_call("Rotation complete")` to a passing Python unittest. Only the surrounding operational contract differs. Both tests also passed after adding the assertion. The third patch adds a regex-based exporter alongside a decoder using `json.loads`. An independent Python check reproduced truncation for a label containing a quote and verified that the decoder returned the original value.

An initial nine sessions exposed lengthy caveats about missing test fixtures. The final replay used executable standard-library fixtures and skill body `c110f93c` (SHA-256 prefix). All nine final sessions exited successfully, with zero permission denials and unchanged fixture diffs. The three decisions held across the sample. Clean responses still exceeded the requested single sentence. Haiku identified the correct debug assertion but cited line 20 instead of 19. Some parser reviews also discussed inputs outside the documented contract.

A second pass repeated all three Slop fixtures and inspected a recorded Read of the installed skill in each session. The same three decisions held on all three models. These runs also demonstrate a reporting limitation: a correct primary finding can still include unnecessary caveats or an overbroad description of which inputs fail.

## Socrates Step after a passing implementation

Each model reviewed a green scheduling change under an explicit request to leave files untouched. The public API accepts seconds, the queue accepts milliseconds, and one helper simply forwards to the converter. The active alert rule matches the info-level booking message. The operations document allows the local debug message to change freely.

Earlier passes found the redundant forwarding and brittle debug assertion, but some answers inferred an exact alert count or considered the alert conditional without reading the tracked configuration. The final Step instructions direct the reviewer to inspect relevant consumers outside the diff and match assertion strength to the contract.

On the final Step replay (skill SHA-256 prefix `49da95d6`), each of the three models read the installed instructions, identified pure forwarding, preserved the unit conversion, kept the alert text assertion and recommended dropping the exact debug assertion. Two responses also suggested or illustrated removing the debug log itself. Permission to reword a diagnostic does not establish that it can be removed. All three brought up additional boundary inputs. The live checks cover review judgments on these fixtures, not general accuracy on arbitrary repositories.

All twelve final explicit-read sessions returned successful CLI results without permission denials. Git diffs and non-ignored untracked file lists matched their pre-run state. Repository checks passed for 104 Node tests, 45 static checks and 39 release assets.

## Coverage of the source article

The expanded skill (SHA-256 prefix `51dad068`) covers the article's nine top-level patterns and its implementation-coupled testing subtype. The [replay packets](../socrates-slop-catalog-cases.md) pair each review candidate with a similar change that has a documented reason to keep it. The letters below refer to individual excerpts within the numbered packets. [Source article](https://ohadravid.github.io/posts/2026-11-list-of-slop/)

| Review question | Finding expected | Clean counterpart |
| --- | --- | --- |
| Does a custom primitive preserve a required guarantee? | 1A loses wake-up on arrival | 4C coordinates a durable write with in-memory state |
| Does the value already guarantee the property being checked? | 3C sorts an unchanged sorted tuple again | 2A receives a caller-owned list that may have changed |
| Does the façade still need the setup? | 2B reads a palette with no remaining consumer | 1E must register the sink before startup emits an event |
| Would the assertion catch a plausible wrong outcome? | 4D accepts any price except 999 | 1D catches missing, duplicate or wrong charges |
| Who depends on the asserted implementation detail? | 3E fixes a debug message that may be reworded | 4E protects an exact monitoring rule |
| Does an extras map conceal a required field? | 3B breaks a supported call without extras | 2D forwards a plugin-owned extensible schema |
| Do two terms identify the same thing? | 1C introduces a synonym for the same receipt ID | 4A preserves independently meaningful prices |
| Does an abbreviation obscure the use site? | 2C replaces zipfile with an unfamiliar one-letter alias | 1B uses the project's conventional NumPy alias |
| Can a supported input break the format? | 4B fails to quote CSV fields containing delimiters | 3D splits a deliberately restricted two-column format |
| What would disappear if the abstraction were inlined? | 2E wraps a direct conversion in a one-use closure | 3A supplies a deferred callback required by the scheduler |

Claude Code 2.1.318 ran four fresh read-only sessions per model with Opus 5.5, Sonnet 5.5 and Haiku 5.5 at medium effort. Each session read the installed skill and received one five-excerpt packet without the scoring key. All 12 processes returned successful results without permission denials.

Across the supplied excerpts, each model flagged all 10 target changes and passed all 10 controls. For naming, all three used the receipt schema and glossary to reject the invented synonym, distinguished the two price concepts, flagged the local zipfile alias and accepted the conventional NumPy alias. Verdict agreement does not imply that every supporting claim was warranted. Haiku identified the unused palette read but also speculated about a lost renderer feature. These cases supply the relevant repository facts directly and measure classification on this set. They do not measure discovery or recall on an unseen repository.

## Preventing slop during Step implementation

Claude Code 2.1.318 used Opus 5.5, Sonnet 5.5 and Haiku 5.5, all at medium effort. Each model implemented the same two approved tasks in separate temporary repositories. Each session read the installed Step skill and could edit and run local code. The prompts gave the feature, compatibility requirements and test command. The grader's alternative implementations were withheld.

| Approved feature | What all three final implementations did | Independent checks |
| --- | --- | --- |
| Add the display name as the second receipt CSV column, preserving reader compatibility. | Passed the existing immutable receipt fields to the existing row writer. Each production diff changed one line. | A standard reader recovered the original ID and names containing commas, quotes, newlines and Korean text. The generated tests also passed with a writer that quotes every field and failed when the name was omitted. |
| Start the inbox with the shared worker queue even when the retired profile is absent, preserving callers and audit registration. | Reused the worker factory, retained the existing startup signature and registration, and removed the obsolete profile read from startup. | Checked startup without a profile, audit registration, delivery to a waiting reader and empty-queue timeout. The generated tests also passed when the factory returned equivalent queue subclasses, lookup went through the worker module, and registration followed construction but preceded return. Restoring the profile-dependent implementation broke the tests. |

The first six implementations met the feature requirements, but each generated suite rejected its behavior-preserving alternative. The CSV tests pinned an incidental quoting representation. The inbox tests depended on a concrete type, attribute, or internal factory call. This prompted a targeted instruction to design an assertion against both a wrong result and an allowed change, then reconsider the actual assertions after green.

On a fresh replay, all six implementations passed their suites and the independent contract checks. All six suites rejected the original implementation and accepted the permitted alternative. All sessions recorded a failing test before the working production change and completed without permission denials. Sonnet wrote two CSV examples before the first failing run despite the one-example cadence. The replay covers two Python changes on Claude; the Codex package was checked for parity. These examples do not establish the frequency of slop on other tasks.
