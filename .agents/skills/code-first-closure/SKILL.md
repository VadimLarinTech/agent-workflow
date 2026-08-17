---
name: code-first-closure
description: Execute an already defined plan or checklist through a strict source-first closure loop. Use when implementation scope is fixed and Codex must complete one item at a time, audit each item against actual code and artifacts rather than reports or green tests, reopen incomplete work, and stop at a real blocker instead of hiding gaps or inventing workarounds.
---

# Code-First Closure

Execute an existing plan to real closure. Do not use this skill to invent or expand the plan.

## Input

Treat the user-approved plan, fixed checklist, normative implementation document, and explicitly agreed changes as the binding execution scope.

Before implementation, turn each item into concrete acceptance criteria that can be checked in source code or produced artifacts.

## Core Rule

Do not accept completion by report.

Tests, logs, summaries, and tool output are supporting evidence. The implementation and its concrete artifacts are the primary evidence.

## Closure Loop

For each plan item:

1. Select one current item.
2. Derive its hard acceptance criteria from the approved scope and user requirements.
3. Implement the item.
4. Audit that item against the actual source and artifacts without relying on the implementation summary.
5. Keep the item open if the audit finds a missing part, mismatch, shortcut, scope drift, weakened user nuance, or unnecessary complexity.
6. Fix every confirmed finding.
7. Repeat the source-first audit.
8. Move on only when the item has no remaining findings.

Do not advance while the current item is only partially closed.

## Hard Acceptance

Reject criteria such as:

- looks done;
- probably works;
- tests pass;
- the report says it is complete.

Require evidence such as:

- the requested behavior exists in the implementation;
- every required branch and contract field is covered;
- user-facing documentation matches the implemented behavior when relevant;
- no finding remains for the current item after direct inspection.

Tighten any criterion that cannot be checked concretely.

## Source-First Audit

For every item, verify:

- the exact requirement is present in the source or deliverable;
- no required part is missing;
- no behavior was silently softened;
- documentation does not claim more than the implementation provides;
- the change did not expand into unrelated scope or overengineering;
- important user constraints were not flattened into a generic substitute.

Passing tests cannot close a finding that remains visible in the implementation.

## Reopen Rule

If later work exposes a gap in an item already marked complete, reopen that item immediately. Later progress does not compensate for an earlier incomplete requirement.

## Blocker Rule

Stop when honest closure requires a missing user decision, unavailable condition, external change, hidden scope reduction, hack, or repeated blind retry.

When blocked:

- do not imitate progress;
- do not invent workaround behavior;
- do not mark the item almost complete;
- do not advance to the next item;
- report the exact blocker, why it prevents honest completion, and what input or condition is required.

## Final Closure

Before declaring the task complete, run one whole-task source-first audit against the original approved scope and every agreed change.

The task is complete only when:

- every required item has no remaining finding;
- no reopened item remains unresolved;
- no blocker is being hidden;
- no required behavior exists only in a report, test, document, or assumption.

Use plain status language:

- `not complete` while a finding remains;
- `complete` only after source-first closure;
- `blocked` when continuation needs a decision or missing condition.
