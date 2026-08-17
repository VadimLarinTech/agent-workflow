# Agent workflow

A selection of the Codex instructions and workflows I use to build and run LetsWords.

- [AGENTS.md](AGENTS.md) contains the general project rules for agents working on LetsWords.
- [requirements-interview](.agents/skills/requirements-interview/SKILL.md) finds implicit requirements and material unknowns before planning starts. It checks the project for facts first and asks only questions whose answers can change the solution, leaving requirements that can be planned without guessing.
- [dual-review](.agents/skills/dual-review/SKILL.md) uses Claude as an independent second reviewer for larger or risky Codex plans. Claude looks for missed requirements and concrete design risks; Codex checks every finding against the project and owns the final plan.
- [code-first-closure](.agents/skills/code-first-closure/SKILL.md) runs an approved plan item by item and closes each one only after inspecting the actual code or deliverable. Passing tests and completion reports are not enough; gaps reopen the item, and a real blocker stops the workflow.
- [independent-completion-audit](.agents/skills/independent-completion-audit/SKILL.md) starts a new read-only Codex agent with a clean context and no implementation transcript. It checks the original requirements directly against the finished code and other deliverables, then reopens every confirmed gap.
- [orchestrator-review-mode](.agents/skills/orchestrator-review-mode/SKILL.md) keeps Codex in an orchestrator-only role and Claude as the sole executor. Codex defines bounded tasks and acceptance criteria, reviews the actual result, and sends corrections or stops on a blocker instead of taking over implementation.
