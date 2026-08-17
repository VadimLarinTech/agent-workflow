---
name: requirements-interview
description: Clarify requirements before specification and PLAN-FIRST through a focused interview. Use for a new product or architecture task when the problem, expected outcome, scope, material behavior, constraints, or testable acceptance criteria cannot be defined without guessing, or when the user explicitly asks for a requirements interview. Do not use for one isolated missing decision, a small obvious change, or an already complete specification.
---

# Requirements Interview

Turn an underdefined request into requirements that can be planned without material guesses. Do not start specification or planning while consequential uncertainty remains.

## Choose the Mode

- In pre-plan mode, clarify the requirements and return them to the main PLAN-FIRST workflow.
- In standalone mode, help the user define an idea, requirement set, or architecture decision without automatically producing a plan.

## Prepare the Interview

1. Reuse facts and decisions already established in the conversation.
2. For a project-grounded task, inspect the relevant sources of truth first. Do not ask the user for facts that can be established safely from the project.
3. Separate:
   - facts available from sources of truth;
   - decisions that belong to the user;
   - assumptions;
   - unknowns that could materially change the requirements or architecture.
4. Ask only about material gaps, such as:
   - the problem and intended user;
   - the observable outcome;
   - scope and non-goals;
   - product and technical constraints;
   - behavior choices with meaningful trade-offs;
   - testable acceptance criteria.
5. Do not turn obvious form fields, known project facts, or low-impact preferences into interview questions.

## Run the Interview

1. Ask one coherent batch of independent, material questions.
2. Explain briefly what decision each answer affects.
3. When real alternatives exist, state the concrete options and their important trade-offs. Recommend one only when the evidence supports it.
4. Keep dependent questions for a later round when they cannot be asked correctly yet.
5. After each round, update the working requirements and check whether any remaining uncertainty could materially change the specification or plan.

## Finish the Interview

Finish only when the following can be stated without material guessing:

- the problem and expected outcome;
- scope and non-goals;
- chosen behavior and constraints;
- testable acceptance criteria.

If material questions remain, list them plainly and do not move to planning.

In pre-plan mode, pass a compact requirements record into the main workflow. Do not request separate approval for this intermediate record. Present the specification and PLAN-FIRST plan together for one approval.

In standalone mode, end with a concise synthesis of the decisions, reasons, assumptions, and remaining unknowns. Do not create a plan unless the user asks for one.
