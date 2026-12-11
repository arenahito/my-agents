---
name: review-loop
description: Use for explicit requests to iterate review, fixes, and re-review until actionable findings are resolved in code, plans, documents, or other artifacts. Ordinary review requests do not trigger automatic fixes.
---

# Review Loop

An explicit loop request authorizes in-scope fixes. It does not authorize
unrelated changes or external actions. For review only, assess a single review
and report findings with proposed fixes. Skip all edits and rechecks, including
when reviewing locally.

## Independent review

Give a fresh reviewer the current artifact or diff, scope, intended outcome,
focus areas, requirements, constraints, and established design decisions.
Use a clean context. Keep earlier reviewer conclusions and rejection history
with the parent so they do not bias independent assessments.

Request read-only findings with severity, location, evidence, impact, and a
brief fix direction. The parent decides which findings to accept and owns
implementation and verification.

## Review cycle

1. Request a full review of the current scope.
2. Assess the findings. Finish if this full review requires no changes and
   no necessary decisions remain open, even on the first pass.
3. Fix and verify accepted issues together. Ask the same reviewer to recheck
   the fixes and affected nearby behavior. Share relevant dispositions with
   that reviewer. Assess new evidence and repeat focused fixes and rechecks
   until the accepted issues are resolved.
4. After changes, return to step 1 with a fresh reviewer. A focused recheck
   alone cannot complete an independent review loop.

If independent agents are unavailable, disclose the limitation. Unless the
user requires independent review, review, fix, and recheck locally until no
validated in-scope issues or necessary decisions remain. Never describe a
local review as independent.

## Decide what warrants another change

- Judge each finding against current requirements, evidence, and realistic
  impact. Prefer removing unnecessary complexity when it resolves the cause.
  Optional polish and personal preferences do not extend the loop.
- Track rejected and out-of-scope findings with short reasons. Reopen settled
  findings only for material new evidence. Reviewer agreement is unnecessary.
- If reviews repeat or contradict each other, resolve the conflict against
  the requirements before editing again. When evidence cannot settle a
  required decision, ask the user. Report blocked work as unresolved.

## Report

State whether the initial review, a fresh review after fixes, or a local
review established the result. Summarize fixes, verification, relevant
rejections, and any unresolved or out-of-scope issues.
