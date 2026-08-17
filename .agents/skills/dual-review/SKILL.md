---
name: dual-review
description: Have Claude independently challenge a Codex-authored implementation plan before it is presented to the user. Use for multi-file, architectural, risky, or otherwise consequential plans when a second model can expose missed requirements or harmful design choices. Review plans only. Do not implement, use for trivial changes, or invoke when the user has supplied a binding final plan or declined external review.
---

# Dual Review

Use Claude as a second reviewer of a plan written by Codex. Codex retains ownership of the user request, project context, final plan, and every acceptance decision.

## Preconditions

- Draft the plan from the user's actual request and the project's sources of truth.
- Use an existing authenticated Claude Code installation or configured Claude tool. Use the user's Claude Code subscription session when available. Do not fall back to a paid API key.
- Keep the review read-only. With Claude Code CLI, use non-interactive output and `--permission-mode plan`; do not grant edit tools or bypass permissions.
- If Claude is unavailable, unauthenticated, times out, or returns no usable result, stop the review. Do not fabricate a second opinion or silently present the plan as dual-reviewed.

## Prepare the Reviewer Input

Provide:

- the original user request;
- the proposed plan;
- relevant project constraints and source-of-truth paths;
- material decisions, risks, and acceptance criteria;
- permission to inspect only the exact relevant source when plan-level evidence is insufficient.

Do not send a favorable summary in place of the request. Do not ask Claude to redesign the task without regard to the user's decisions.

## Review Contract

Tell Claude to review only. It may inspect relevant files with read-only tools, but it must not edit files or execute the implementation.

Require a structured response with:

- `verdict`: `APPROVED` or `NEEDS_REVISION`;
- `issues`: concrete `critical` or `major` problems, each with the violated requirement, evidence or missing evidence, likely harm, and a proposed correction;
- `suggestions`: optional non-blocking improvements kept separate from issues.

Use `APPROVED` only when no critical or major issue remains. Do not invite style preferences, naming debates, speculative abstractions, or changes without concrete impact.

When using Claude Code CLI, keep the returned session ID so the same reviewer context can be resumed for the second round.

## Evaluate the Review

For each issue, Codex must choose one outcome:

- `ACCEPT`: revise the plan and state what changed;
- `REJECT`: keep the plan and cite the project evidence that makes the issue inapplicable;
- `PARTIAL`: adopt the valid part and explain the exact boundary.

Do not accept a finding merely because Claude raised it. Do not reject one without evidence.

## Second Round

If the first verdict is `NEEDS_REVISION`, resume the same Claude session with:

- Codex's decision on every issue;
- the revised plan;
- a request to check whether accepted corrections are present and whether the revision introduced a new critical or major issue.

Run no more than two review rounds in total. If disagreement remains, present it to the user instead of looping or hiding it.

## Output

Present:

1. the final implementation plan;
2. a compact review history with the round count, raised issues, Codex's accept/reject/partial decisions, Claude's final verdict, and any unresolved disagreement.

This skill ends at plan review. Wait for the user's approval before implementation.
