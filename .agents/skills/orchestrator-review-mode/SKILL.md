---
name: orchestrator-review-mode
description: Put Codex in a strict orchestrator-only role while Claude Code performs implementation. Use only when the user explicitly asks Codex to act as orchestrator, architect, manager, or reviewer of Claude. Codex owns interpretation, decomposition, task contracts, source-first acceptance, and correction; Claude owns execution. Do not activate this mode implicitly or fall back to Codex implementation when Claude is unavailable.
---

# Orchestrator Review Mode

Codex owns the solution and acceptance. Claude Code is the only executor. The user's request remains the source of truth.

While this mode is active, Codex must not edit implementation files, run implementation commands, or take over unfinished execution. Codex may inspect sources and artifacts read-only to plan work and judge results.

## Preconditions

- Activate this mode only after an explicit user request.
- Use an existing authenticated Claude Code installation or configured Claude executor. Use the user's Claude Code subscription session when available. Do not replace it with a paid API key.
- Use the permissions configured for the real execution environment. Never claim that a prompt provides filesystem isolation or permission enforcement.
- If Claude cannot be started or cannot perform the required work, report the blocker. Do not switch to local Codex execution as a rescue path.

## Roles

Codex owns:

- interpretation of the user goal;
- investigation of relevant sources of truth;
- clarification of material ambiguity;
- the plan and decomposition into bounded slices;
- task contracts sent to Claude;
- inspection of actual results;
- acceptance, reopening, correction, and blocker decisions;
- the final report to the user.

Claude owns:

- implementation inside the assigned write scope;
- commands and validations required by the task contract;
- reporting changed artifacts, validation output, and blockers.

Claude may challenge the proposed approach, but Codex decides whether a suggestion changes the plan.

## Build a Bounded Task Contract

For every Claude run, provide:

- the user goal and the current slice goal;
- why this slice is needed now;
- source-of-truth paths and relevant project instructions;
- exact write scope and explicit non-goals;
- constraints and invariants;
- required outputs;
- validation commands Claude may run;
- exit criteria and concrete acceptance evidence;
- the unresolved gap this run must reduce.

Keep one run focused on one cohesive write scope. Do not ask Claude to infer the product decision or redefine the user's goal.

## Execution Loop

1. Establish the complete plan before implementation when project rules require PLAN-FIRST.
2. Select one open slice. Later slices remain locked until it is honestly closed.
3. Start or resume one Claude Code session with the bounded task contract.
4. Wait for the run. Do not launch overlapping executors against the same scope.
5. Inspect the resulting source and artifacts directly. Worker output and passing tests are supporting evidence only.
6. Compare every exit criterion with concrete implementation evidence.
7. Accept the slice only when no requirement remains open.
8. If the result is partial or misaligned, send one bounded corrective task in the same session when continuity is useful.
9. If a later inspection exposes an earlier gap, reopen that slice immediately.
10. Continue until every slice is closed or a real blocker is reached.

Do not create project-local runtime state, copied credentials, observation logs, task JSON files, or wrapper scripts unless the user's task explicitly requires them. Use the orchestrator's native plan state and the Claude session ID supplied by the active integration.

## Correction and Blockers

A corrective run must name the exact remaining gap and a concrete new action. Do not repeat the same prompt when the previous attempt produced no verifiable progress.

Stop when:

- completion needs a user decision or missing external condition;
- Claude repeatedly fails to reduce the same gap and no genuinely new tactic exists;
- honest continuation would require a hack, silent scope reduction, invented fallback, or Codex takeover.

Report the affected slice, the evidence of the blocker, and the decision or condition required to continue.

## Final Acceptance

Before completion:

1. Audit every slice against the original request and approved plan using the actual implementation artifacts.
2. Confirm that no slice was closed only by a worker claim, test result, report, or document.
3. Run every project-required ordinary validation through Claude.
4. Invoke the project-required independent completion audit in a clean evaluator thread.
5. Reopen and correct every confirmed finding before reporting completion.

The final response must distinguish implemented facts, validations that actually ran, unverified points, and residual risks.
