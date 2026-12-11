---
name: github-review-triage
description: Evaluate feedback linked from a GitHub pull request, review, or discussion URL. Use to decide what to fix or skip, prepare requested replies, or plan implementation follow-up.
---

# GitHub Review Triage

## Choose the scope

Follow the user's requested scope. A pull request URL can cover the whole PR.
A review link (`#pullrequestreview-…`), discussion link (`#discussion_r…`),
or PR conversation comment (`#issuecomment-…`) normally targets just that
review or discussion. Resolve unclear targets before fetching unrelated data.

Determine whether the user wants recommendations, reply drafts, implementation,
or a combination. Triage alone authorizes only read-only analysis. For follow-up
on finalized decisions, reuse relevant results and check for changes before
acting.

## Route the work

- Handle a small, self-contained comment directly. Use one capable agent for
  several related comments when that saves context or improves judgment.
- For a large review, have one intake agent group related concerns. Assign
  independent groups in parallel when useful. Keep raw threads with the
  agents doing the analysis and consolidate their item-level conclusions.
- Give each agent the target, relevant constraints, workspace if known,
  requested output, and only the context needed for its assignment. Choose
  sufficient reasoning and repository access for the actual question.
  When delegation is unavailable, process groups locally in manageable batches.

## Evaluate and report

1. Use [intake](references/intake.md) to identify the relevant issues.
   If there are none, report the result without starting analysis.
2. Apply [analysis](references/analysis.md) to each concern, including
   directly handled comments. Do not run builds, lint, or tests during triage.
3. Use the [report contract](references/report-contract.md) for recommendations
   and requested replies. Keep each recommendation tied to its source URL.

## Follow-up boundaries

- Implement only explicitly requested work after triage identifies the selected
  issues. Keep analysis agents read-only and use a separate implementation
  context for delegated fixes.
- Draft replies only on request. Drafting never authorizes implementation or
  posting. Post only a specific reply explicitly authorized by the user.
