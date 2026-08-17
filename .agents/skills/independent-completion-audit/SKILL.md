---
name: independent-completion-audit
description: Run a final source-first audit of completed work in a new read-only completion_evaluator agent thread with clean context. Use after an approved PLAN-FIRST implementation, for project-designated sensitive changes, or when the user explicitly requests an independent or fresh-context completion audit. Do not use instead of ordinary checks, for intermediate self-review, or as a general code review.
---

# Independent Completion Audit

Audit completed work independently of the implementation thread. A self-review, implementation summary, or green test run cannot replace this workflow.

## Build the Audit Contract

Give the evaluator only what it needs to judge the work:

- the user's original request;
- the approved specification and plan, including explicitly agreed changes;
- applicable acceptance criteria and project invariants;
- exact paths to the implementation artifacts in scope.

Do not give the evaluator:

- the implementer's completion summary or self-review;
- test, lint, or validation results;
- findings or conclusions from earlier reviewers;
- claims about which items are complete.

Do not replace the original requirements with a favorable summary. If the exact contract cannot be reconstructed, state the limitation and do not claim that a complete audit occurred.

## Start a Clean Evaluator

1. Start a new agent thread using the project-scoped custom agent `completion_evaluator`.
2. Do not inherit the implementation transcript.
3. Pass only the audit contract and artifact paths.
4. Wait for the evaluator's full result.

Never reuse an evaluator thread for a later audit pass. Never assign the final audit to an agent that implemented or previously reviewed the work.

If a clean `completion_evaluator` thread cannot be started, stop this workflow and report that:

- the independent audit did not occur;
- the required capability is unavailable;
- self-review was not used as a substitute;
- completion that depends on the audit remains unconfirmed.

## Require a Source-First Review

The evaluator must inspect the contract and the actual production source, configuration, prompts, user-facing copy, or other deliverables in scope before considering tests.

Tests and test results are not proof that the implementation is correct. The evaluator may inspect test code only after the source-first pass, and only when tests are themselves a deliverable or their coverage must be assessed separately.

For every requirement, the evaluator must mark one state:

- confirmed by a concrete artifact;
- missing or only partially implemented;
- not verifiable from the available artifacts.

Do not infer completion from a name, comment, intention, document, test, or report when the required behavior is absent from the implementation.

## Process the Result

1. Preserve the evaluator's findings, severity, evidence, and status without softening them.
2. Check disputed findings against the contract and source. Reject one only with concrete contrary evidence and record that reason.
3. Treat every confirmed finding as an open requirement.
4. Fix confirmed findings through the applicable implementation workflow.
5. Repeat any ordinary checks affected by the fix.
6. Start another clean `completion_evaluator` thread with the original audit contract and updated artifacts. Do not include findings from the previous pass.
7. Repeat until a clean audit or an honest blocker.

Do not declare completion while a confirmed finding remains or the required independent audit has not occurred.

## Required Evaluator Output

Request:

1. findings ordered by severity, with the violated requirement, exact `file:line` evidence, impact, and correction direction;
2. coverage for every specification or plan item;
3. items that could not be verified and why;
4. final status: `findings`, `clean`, or `audit incomplete`;
5. residual risks kept separate from confirmed defects.

A clean result must not claim access to unavailable artifacts or checks that were never run.
