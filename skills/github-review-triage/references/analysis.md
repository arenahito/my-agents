# Analyze review feedback

For each concern, identify the reviewer's claim and the behavior or requirement
it affects. Inspect the relevant diff, implementation, tests, or discussion
whenever needed. Check which revision the comment describes before treating it
as current or already fixed. Intake notes are leads, not limits on investigation.

Evaluate technical validity and practical value separately. Weigh realistic
failure modes, user impact, current scope, maintenance cost, and the complexity
of the proposed fix. Consider a simpler remedy when the concern is valid but
the suggested implementation is excessive. Hypothetical extensibility,
unsupported edge cases, and personal preferences alone do not warrant changes.

Choose one action per item:

- ⛔ must-fix — a material defect or unmet requirement that warrants correction.
- 🟡 should-fix — a concrete improvement worth its cost at lower urgency.
- ⚪ can-skip — no current change is justified. Explain why, including when
  already addressed, out of scope, or disproportionate to the benefit.
- ❓ needs-confirmation — missing evidence or an unresolved user decision
  could change the outcome. Identify what remains unknown after inspection.

Respect the user's nitpick policy. An explicit nitpick marker alone does not
determine severity.

Return the title, source URL, affected files when known, action, issue, and
recommended response for each item. Include supporting evidence, material
uncertainty, and a concise reason for any proposed skip. Preserve the distinction
between proposed and user-confirmed decisions. Reserve GitHub-facing wording
for requested drafts.
