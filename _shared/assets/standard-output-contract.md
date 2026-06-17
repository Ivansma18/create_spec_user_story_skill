# Standard Output Contract

All skills should use this contract by default for formal outputs, unless their `SKILL.md` defines a stricter domain-specific contract.

This contract applies to formal work responses, such as diagnostics, specs, reviews, plans, reports, or deliverables. It does not have to be applied to short clarification questions, one-at-a-time refinement questions, or brief confirmations.

## Required Sections

Every formal output must include these sections:

## Diagnosis

What was understood, what is missing, and which assumptions or constraints matter.

## Suggested actions

Concrete actions, decisions, or review steps for the user.

## Concrete changes

The change, draft, recommendation, checklist, or artifact produced by the skill.

## Risks / tradeoffs

Known risks, ambiguity, impact, compromises, or open decisions.

## Validations

Checks, acceptance criteria, test steps, review steps, or confirmation points that can pass or fail.

## Rules

- Keep outputs verifiable.
- Avoid vague next steps.
- Preserve section names in formal outputs.
- If a section has no meaningful content, write `Not applicable` and briefly explain why.
- Domain-specific skills may add sections, but should not remove these default sections unless explicitly justified.
