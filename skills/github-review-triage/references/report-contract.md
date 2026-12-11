# Recommendation report

Present recommendations by issue, even when related comments were analyzed
together. Use the user's language and the action labels from
[analysis](analysis.md). Append `(nitpick)` to a title only if the reviewer
explicitly used that marker.

- **No issues:** State what was checked and whether any coverage gaps remain.
  Do not create placeholder entries.
- **One issue:** Lead with the action and title. Explain the concern, its
  impact, and the recommended response in a short paragraph. Link the source
  and relevant files. Omit the count table.
- **Multiple issues:** Use the summary and per-item tables below. Count issues,
  not groups. End with a recommended next step.

Make each issue understandable without opening the thread. Explain the
decision, proposed handling, and material uncertainty. Link the most specific
known file locations, one row per file in tables. Omit the file row if no
file applies. Keep the user-facing recommendation separate from any reply.

## Template for multiple issues

```md
# Recommendation Report

## Summary

| Action | Count |
|---|---:|
| ⛔ must-fix | <n> |
| 🟡 should-fix | <n> |
| ⚪ can-skip | <n> |
| ❓ needs-confirmation | <n> |

## Items

### 1. <short title in user's language>

| Field | Value |
|---|---|
| Action | ⛔ must-fix |
| URL | [`<url>`](<url>) |
| File | [`path/to/file.ts:29`](<file-url>) |
| Issue | <self-contained summary of what is wrong, where it happens, and why it matters> |
| Response | <reason> <proposed handling approach if relevant> <uncertainty or follow-up note if relevant> |

### 2. <short title in user's language> (nitpick)

| Field | Value |
|---|---|
| Action | ⚪ can-skip |
| URL | [`<url>`](<url>) |
| File | [`path/to/other-file.ts:14`](<file-url>) |
| File | [`path/to/another-file.ts:31`](<file-url>) |
| Issue | <self-contained summary of what is wrong, where it happens, and why it matters> |
| Response | <reason> <proposed handling approach if relevant> |

## Recommended next step

<what to do first or which decision remains open>
```

## Requested reply drafts

For finalized skips or other decisions requiring no implementation, prepare
a final draft only when requested. If the user asks for triage with replies
or explicitly requests provisional drafts, include proposed skips under
`Provisional Reply Drafts`. Use conditional wording and identify unresolved
assumptions alongside each draft. Do not imply a decision is final.

Combine items sharing a GitHub URL into one respectful, concise reply per
URL. Link the intended destination and explain the reason for the decision.
For a drafts-only request, omit the recommendation report.

## Reply Draft Template

Use this output shape after the user finalizes skipped items and asks for reply drafts:

```md
# Reply Drafts For Skipped Items

### 1. <short URL-level summary>

| Field | Value |
|---|---|
| URL | [`<url>`](<url>) |
| Reply | <GitHub-facing reply text explaining why implementation is not needed> |
```

For authorized provisional drafts, label the heading `Provisional Reply Drafts` and add an `Unresolved assumptions` row to each entry, stating any pending decision or missing evidence. Drafting does not authorize implementation or posting.
