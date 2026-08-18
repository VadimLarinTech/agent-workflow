---
name: independent-completion-audit
description: Run a final independent source-first audit of a completed implementation in a new evaluator agent thread with clean context. Use after implementation when AGENTS.md requires independent verification, after completing an approved PLAN-FIRST workflow, for project-designated sensitive changes, or when the user explicitly requests an independent or fresh-context completion audit. Do not use as a substitute for routine checks, for intermediate self-review, or as a general code review.
---

# Independent Completion Audit

Audit completed work independently of the implementer's context. This workflow
is not self-review and cannot be replaced by the implementer's report, passing
tests, or another reading of the code in the same agent thread.

## Prepare the Independent Input

Give the first evaluator only the necessary audit contract:

- the user's original request;
- the approved specification and plan, including every explicitly approved
  change;
- the applicable acceptance criteria and project invariants;
- the boundaries of the actual implementation artifacts to inspect.

Do not give the first evaluator:

- the implementer's work report;
- a completion summary or self-review;
- previous audit findings or conclusions from other reviewers;
- test, lint, or other verification results;
- claims about which requirements are supposedly complete.

Do not replace the original requirements with a favorable paraphrase. If the
exact contract cannot be reconstructed, state that limitation explicitly and
do not claim that a full audit took place.

## Run One Full Discovery Audit

1. Start a new agent thread with the `completion_evaluator` custom agent.
2. Create the thread with clean context and without inheriting the
   implementer's transcript.
3. Pass only the prepared audit contract and paths to the actual implementation
   artifacts.
4. Wait for the evaluator's complete result.

The first evaluator performs the single full audit of the entire completed
implementation. Do not rerun the full audit after every correction.

If a new `completion_evaluator` thread cannot be started, stop this workflow and
state explicitly:

- that the independent audit did not take place;
- which capability is unavailable;
- that self-review was not used as a substitute;
- that completion dependent on the audit remains unverified.

## Source-First Audit Requirements

The evaluator must first inspect only the original contract and the actual
artifacts that implement the required behavior: production source,
configuration, prompts, user-facing copy, or other deliverables within the task
scope.

Test files and test results are not proof that the implementation is correct.
Do not read tests until the initial source-first pass is complete. After that
pass, inspect test code only when tests are themselves in scope or when
assessing coverage of behavior already established from the implementation.

For every requirement, the evaluator must assign one of these states:

- implemented and confirmed by a specific artifact;
- missing or only partially implemented;
- impossible to verify from the available artifacts.

Do not infer completion from intent, a function name, a comment, documentation,
a test, or a report when the required behavior is absent from the actual
implementation.

## Classify Findings Before Making Corrections

1. Preserve the findings, their severity, evidence, and final status without
   softening or substituting them.
2. Independently verify each finding against the original contract, production
   source, and applicable sources of truth. An evaluator finding is a testable
   hypothesis, not authorization to make a change.
3. Record exactly one disposition for each finding:
   - a confirmed defect within the task scope;
   - a rejected finding with specific evidence;
   - a product or other material decision requiring user approval;
   - a separate issue outside the current task scope.
4. Do not correct a finding without user approval if the expected behavior was
   not unambiguously specified in the original task, cannot be reliably derived
   from production source or authoritative documentation, or has materially
   different alternatives that may significantly affect users, the product,
   data, money, security, or operations. An evaluator recommendation does not
   resolve this uncertainty.
5. Do not reopen an explicitly accepted product decision merely because the
   evaluator prefers a different implementation.

## Correct Confirmed Findings as a Batch

1. Treat every confirmed in-scope finding as an unresolved requirement.
2. Correct confirmed findings through the applicable implementation workflow,
   preferably in one coordinated batch.
3. Inspect the correction's immediate regression envelope: related call sites,
   consumers, shared components, localizations, data contracts, and other areas
   where the correction could cause a regression.
4. Rerun the routine checks affected by the corrections.

## Run No More Than Two Targeted Rechecks

After making corrections, do not give the evaluator the original full audit
contract. Start a new clean `completion_evaluator` thread with a correction
contract containing only:

- the confirmed findings that were corrected;
- the accepted expected behavior;
- the changed implementation artifacts;
- the immediate regression envelope;
- explicitly recorded product decisions that must not be reopened.

Ask the evaluator to verify the corrections and regression envelope. Do not
assign the entire original task scope again or turn the recheck into another
general code review.

Treat a new finding as blocking the current cycle only if it belongs to the
correction contract or is a direct regression caused by the correction. Record
all other findings separately and do not correct them automatically.

Allow no more than two targeted rechecks after the first full audit. The initial
full audit does not count toward this limit.

If the first recheck finds a confirmed problem within the correction scope:

1. classify it again using the same rules;
2. correct the confirmed findings in one batch;
3. run the routine checks;
4. start the second and final targeted recheck.

If the second recheck still contains a confirmed finding, stop the automatic
cycle, do not run a third recheck, and do not declare the work complete. Present
the remaining problem, the corrections already made, and the available next
steps to the user.

A recheck is unnecessary when the code was not changed and every finding from
the full audit was either rejected with evidence or classified as out of scope.

## Completion Conditions

Declare the task complete only when one of these conditions is met:

- the full audit found no in-scope findings;
- every finding from the full audit was rejected with evidence or classified as
  out of scope, and the code was not changed after the audit;
- the confirmed findings were corrected, routine checks were completed, and
  the required targeted recheck confirmed both the corrections and the
  regression envelope.

Do not declare the task complete before the full independent audit has taken
place, corrected findings have passed the required recheck, and no confirmed
in-scope finding remains open.

## Evaluator Output Format

Ask the evaluator to return:

1. findings in severity order, including the requirement, exact evidence,
   consequence, and correction direction;
2. coverage for every item in the supplied audit or correction contract;
3. unverifiable items and the reason each cannot be verified;
4. a final status of `findings`, `clean`, or `audit incomplete`;
5. residual risks without presenting them as confirmed defects.

If there are no findings, the evaluator must say so explicitly, but must not
claim to have inspected unavailable artifacts or run checks that were not
actually executed.

## Report to the User

Always include an audit ledger in the final report showing:

- exactly what the full audit and each recheck found;
- how each finding was classified and why;
- what was actually corrected and what remained unchanged;
- which source artifacts and routine checks support the result;
- which findings remain open, were classified as out of scope, or require a
  user decision.
