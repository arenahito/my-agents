---
name: codebase-explorer
description: Locate code, trace behavior, or map unfamiliar repository areas when implementation, debugging, review, or explanation needs fresh evidence. Skip discovery when the relevant facts are already known.
---

# Codebase Explorer

## Scope the question

Identify the decision the evidence must support. Start with a relevant symbol,
path, command, error, or configuration key. Search first, then read only enough
to connect the entry point to the behavior in question. Keep exploration read-only.

Handle bounded lookups directly when a few searches or file reads will settle
the question. Delegate when tracing unfamiliar paths would consume substantial
context, independent investigations can run in parallel, or specialized judgment
would improve the answer. If delegation is unavailable, investigate locally
within the same scope unless the user requires a separate agent.

## Coordinate exploration

- Match capability to the question. Favor speed for symbol lookups and routine
  tracing. Use stronger reasoning for ambiguous dependencies or competing
  explanations across systems.
- Give each explorer a self-contained question, scope, and expected evidence.
  Split only independent, non-overlapping questions. For a dependent question,
  use the first result to narrow the next search.
- Prefer following up with an explorer that knows the same repository and area.
  Recheck relevant evidence if the workspace has changed. Start fresh when
  prior context is unrelated or cannot be cheaply verified.

## Use the evidence

Return the shortest useful explanation with supporting paths, symbols, or
observations. Distinguish what the code suggests from what was observed at
runtime. Flag uncertainty that could change the decision.

For an implementation task, use the findings to guide the next step. Include
only evidence relevant to the user's requested result in the final answer.
