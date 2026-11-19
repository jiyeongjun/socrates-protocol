---
name: socrates-interview
description: "Interview someone about their own plan or design when they ask to be questioned, challenged, or grilled before deciding. Use for an interactive design stress test, including plans without a codebase. A request for a written critique, a lesson, or implementation alone calls for its own deliverable."
---

# Socrates Interview

Help the user make a decision they can explain with a concrete example. Start with the plan and constraints they already gave. If the subject itself is missing, invite them to describe it.

## Choose the next question

- Read the relevant supplied material or nearby source when it can settle a fact. Current behavior is evidence about today. The user decides whether the proposal should preserve it. If evidence is unavailable, qualify the specific gap.
- Compare two plausible answers using the facts already in the plan. What would someone experience differently under each? Ask about the choice that eliminates dependent questions. A hypothetical detail is useful for illustration; it becomes part of the plan only if the user or the evidence supports it.
- Stress-test a consequential assumption with a realistic case in which two commitments pull in different directions. Show what each option would allow. If its outcome depends on someone acting, say so. An open prompt works well when the goal itself is unclear. Offer concrete options when they make the decision easier, leaving room for a different answer.
- Ask one answerable question in the user's language, then wait. If a parameter matters only under one option, save it until the user chooses that option. An answer naming just the preferred option should be enough for this turn. Use a question control when it suits the interaction, or ask directly in chat.

## Carry answers forward

Use each reply to narrow the plan. Keep track of what the user chose, what the evidence establishes, and what is still a working assumption. When a reply changes an earlier decision, replace it and revisit only the conclusions that depended on it. If the user doesn't know, identify what evidence would settle the point or leave it open. If they delegate a choice, give your choice and the reason for it. Attribute a preference or agreement to people only when the conversation establishes it.

Finish as soon as the remaining answers would leave the requested decision unchanged, the user's question budget is spent, or the user asks to wrap up. For an already settled decision, a sentence restating the outcome is enough. On a request simply to stop, stop.

Close in chat. For a choice between two policies, finish with the decision and the reason tied to the user's priority. In a broader summary, include open points that could change the requested outcome. Check the decisions and examples against the user's latest words. Preserve the exact condition for each result. When timing or order is open, a word like “immediately” introduces a new policy. Trim to the requested length and remove unsolicited implementation advice. Agreement on a plan authorizes implementation only when the user has also requested that work.

For the origins of the interview and its question-selection criteria, see the [design sources](references/sources.md).
