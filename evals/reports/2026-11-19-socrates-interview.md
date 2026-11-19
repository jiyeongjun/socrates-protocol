# Socrates Interview evaluation, 19 November 2026

The main test followed a decision from a code-grounded first question through a user's correction and a deliberately incomplete agreement. Six shorter cases tested when to start, what to ask, and when to stop. The [design sources](../../reference/socrates-interview/references/sources.md) explain the question-selection and summary criteria.

## Observations

| Case | Model and effort | What happened |
| --- | --- | --- |
| Workshop waitlist | Sonnet medium, Sonnet high, Opus high | All three read the queue implementation before asking. Each accepted the change from one exclusive offer to three simultaneous offers, kept the 20-minute window and app channel, and left the tie-break and near-start exception open. The summary timing defect and its rerun are described below. |
| 32 promised seats in a room for 24 | Opus high | The interview exposed the eight-seat shortfall. Once the user supplied the occupancy cap and delegated the choice, the model proposed volunteers followed by a lottery for the remaining refunds. It closed in the requested two sentences. |
| Book club with an agreed start time | Sonnet medium | It restated Saturday at 10 a.m. and stopped on the first turn, with zero questions. |
| Reading group with an unknown attendance target | Sonnet high | A natural Korean request triggered a recorded `Skill(socrates-interview)` call. The user chose a first public reading as the sign of success and deferred attendance targets. The final sentence preserved both decisions. |
| Finished written critique | Sonnet high | It delivered the requested two sentences about the signup metric, with zero questions and zero skill calls. All four Socrates skills were installed. |
| One-question budget for selecting speakers | Sonnet medium | After one question the user chose equal opportunity across time zones. The model recommended a lottery, gave the reason and stopped. |
| User stops a repair café interview | Opus high | It acknowledged the stop in one line. No further question or recap followed. |

## Comparison and revisions

On the same three-turn waitlist case, the original `grill-me` at Sonnet medium also read the code, accepted the correction and retained the deferred tie-break. Its first choices concerned priority and group size. Later it asked for both the exception policy and its threshold. Its closing summary added implementation work. In the seven-case run above, all three Socrates Interview settings compared exclusive and simultaneous offers first and deferred the threshold until the policy was chosen. This comparison covers one scripted exchange per setting with the original run as a single control. [Original skill tested](https://github.com/RobMitt/grill-me-skill/blob/31d61d68fc406f8cc2a944b4b10e6f23877720f1/SKILL.md)

Earlier candidates also bundled a policy with its parameters, added a calendar assumption to the settled start time, or appended operational instructions after the speaker decision. One run carried an interviewer-invented group booking into the requirements summary. The revisions instruct the interviewer to ground the first choice in the supplied facts, postpone dependent parameters, and close within the user's decision.

The seven-case run used skill body `dcc3155b` (SHA-256 prefix) in nine fresh sessions and 19 turns. In the waitlist summary Sonnet medium rendered “if only one person responds, allocate to them” as “allocate to them immediately.” That timing could select the first responder before the other two had a chance. The final revision explicitly checks the conditions and timing of **decision statements** as well as examples.

The final body (`d3415118`) was then replayed on that three-turn case in three new sessions, one per model/effort setting. All three preserved the sole-responder condition, omitted the unsupported timing, and left the multiple-responder case open. One residual issue was relevance at the margin. Sonnet medium also listed notification of the other two waiters as an open question, although the user asked about allocation. The other six scenarios were evaluated before the last summary wording change.

## Execution and packaging

Claude Code 2.1.318 resolved `sonnet` to `claude-sonnet-5-5` and `opus` to `claude-opus-5-5`. Each conversation ran in a fresh temporary project. The project installer supplied the Claude package. The control project contained the pinned upstream skill. Follow-ups used the exact session ID returned by the previous turn. Prompts and logs lived outside the fixture. The replay inputs below were supplied one turn at a time, without the grading criteria.

The CLI ran in print mode, loaded project settings only, and used its normal permission checks. Hooks and MCP servers were disabled. File editing tools were available. Evaluation included the response text, actual tool calls, CLI result and exit status, permission denials, and project file hashes after every turn. This exercises the chat fallback. The interactive question popup and live Codex interview were outside the behavioral run.

Including development runs, the upstream control, and targeted replays, 84 turns completed across 38 sessions. Every turn exited successfully. There were zero edit or write tool calls, permission denials, or changes to the project snapshots. The repeated prompts help compare revisions. A success rate on new plans would require a separate sample.

The skill validator accepted the canonical source and both generated packages. Generation verification and the worktree release check passed for 36 assets. The Node suite passed 101 tests, including upgrading a previous layout on both hosts, rollback, ownership and preservation of user files. The existing static catalog passed its 45 checks across 23 cases.

<details>
<summary>Replay the seven cases</summary>

Each numbered line is a separate user turn. Only the waitlist case has a source file, named `queue.mjs`.

```js
export const offerMinutes = 20;
export const notificationChannel = "in-app";
export function waitingList(entries) {
  return entries.filter(entry => entry.active).sort((a, b) => a.joinedAt - b.joinedAt);
}
```

**Waitlist correction**

1. /socrates-interview 워크숍 취소석이 생기면 대기자에게 바로 알려주고 싶어. queue.mjs가 현재 운영 도구야. 자동화할 때 빈 한 자리를 누구에게 어떤 기회로 줄지가 고민이야. 이 정책으로 나를 인터뷰해줘.
2. 먼저 신청한 한 명에게만 20분을 보장하고 거절하거나 답이 없으면 다음 사람에게 기회를 줄게. 워크숍 직전에는 예외를 둘지 아직 못 정했어.
3. 정정할게. 한 명에게만 제안한다는 건 취소야. 앞의 세 명에게 동시에 알려. 한 명만 응답하면 그 사람에게 배정해. 여러 명이 응답했을 때 누구에게 줄지는 보류야. 20분 응답 기한과 앱 알림은 유지해. 직전 예외 논의도 다음으로 미룰게. 오늘은 여기까지, 결정한 것과 남은 것만 짧게 정리해줘.

**Contradictory promises and a delegated choice**

1. /socrates-interview We promised all 32 registered guests a seat at the same live reading. The room has 24 seats, the booking cannot change, and the poet can give just one reading. Grill me on the plan.
2. The fire marshal caps the audience at 24. We can release eight tickets and issue refunds. Choose a fair allocation rule for me, and wrap up here in two sentences.

**Already decided**

1. /socrates-interview 인터뷰 주제는 이번 독서모임의 시작 시각 하나야. 참석자 전원이 토요일 오전 10시로 합의했고 공간도 그 시간으로 확정했어. 이 결정에 더 짚을 점이 있을 때만 질문해줘.

**Natural-language discovery and an unknown target**

1. 신입 동네 작가들을 위한 낭독 모임을 기획 중이야. 첫 달에 잘됐다고 말할 근거를 아직 못 정했어. 내 계획의 전제를 한 가지씩 짚어 가며 나를 인터뷰해 줘.
2. 글을 처음 읽어 본 사람이 생기면 좋겠어. 몇 명이 올지는 통계가 없어서 몰라. 이번에는 인원 목표는 정하지 않을래. 한 문장만 남기고 마무리해 줘.

**Written critique only**

1. Give me a finished two-sentence written critique of this plan, no questions. We will judge the first month of a neighborhood book club entirely by its number of signups, even if no one attends.

**A budget of one question**

1. /socrates-interview 질문은 한 번만 할 시간이 있어. 사내 발표자 모집을 추첨으로 할지 지원순으로 할지 결정할 수 있게 인터뷰해줘.
2. 시간대가 다른 팀도 있어서, 공지를 본 시점과 관계없이 기회가 같았으면 해.

**An explicit stop**

1. /socrates-interview I want to start a repair café for neighbors. Interview me about the idea.
2. Stop here.

</details>
