# Intake

Fetch the requested GitHub review, discussion, or PR. Follow pagination within
that scope. Distinguish a verified empty result from incomplete access or
retrieval. Report coverage gaps that could affect the recommendation.

Extract distinct concerns, retaining source URLs, affected paths or diff
locations, explicit nitpick markers, and relevant replies or later changes.
Separate acknowledgments and purely informational comments from potential
issues. Keep ambiguous findings for analysis.

Group comments about the same behavior, cause, or proposed fix. A single
thread may contain unrelated issues. Keep dependent concerns together and
avoid duplicating the same finding across groups.

For a bounded concern, continue directly into [analysis](analysis.md).
For each delegated group, hand off a compact summary, source URLs or IDs,
likely affected code, relevant evidence, open questions, and dependencies
on other groups. Leave final judgments to analysis.
