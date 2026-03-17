# Refactoring

Use this prompt when you need structural improvements while preserving behavior and delivery safety.

## Prompt source

- Source file: `.github/prompts/refactoring.md`
- Useful metadata: category `refactor`, version `1.0`

## What this prompt is for

This prompt defines a five-step refactoring method: understand current state, define target state, plan safe increments, execute gradually, and validate tests/behavior/performance.

It is oriented around readability, performance, modularity, and maintainability goals with explicit constraints.

## When to use it

Use it for controlled code cleanup and reorganization:
- Break apart large functions/files.
- Reduce duplication in templates.
- Improve naming and module boundaries.
- Modernize structure without changing external behavior.

## Recommended inputs

Provide Copilot with:
- `target_code` and exact file paths.
- `refactoring_goal` (`readability`, `performance`, `modularity`, `maintainability`).
- Explicit `constraints` (API contract, output format, no behavior drift).
- Required validations (tests, lint, performance checks).
- Any architectural intent that should be preserved.

## How to use this prompt effectively

Ask Copilot for an incremental plan first, then execute one change at a time with validations after each step. This prompt is best for refactoring and cleanup, not feature expansion.

## Example scenario 1

Refactor `.github/examples/demo_fastapi.py` so repeated response-building logic is centralized without changing endpoint behavior.

## Example prompt

```text
@.github/prompts/refactoring.md

target_code: .github/examples/demo_fastapi.py
refactoring_goal: maintainability
constraints:
- Keep all endpoint routes and response fields stable
- Preserve current error behavior
- Keep changes incremental and easy to review

Propose a safe step-by-step plan, then apply the first two steps.
```

## Expected result

Copilot should return an incremental plan, focused edits that reduce duplication, and explicit validation steps after each change.

## Example scenario 2

You want clearer structure in `.github/prompts/feature.md` while preserving frontmatter fields and intent.

## Example prompt

```text
@.github/prompts/refactoring.md

target_code: .github/prompts/feature.md
refactoring_goal: readability
constraints:
- Keep metadata keys and variables section intact
- Preserve workflow semantics
- Avoid removing required constraints/checklists

Refactor headings and wording for clarity, then summarize trade-offs.
```

## Expected result

Copilot should provide cleaner structure and wording, unchanged metadata intent, and a concise summary of improvements and trade-offs.

## Tips for better results

- Reference specific files/functions instead of broad directories.
- Ask for smallest safe steps with checkpoints.
- Request tests or validation scripts alongside each refactor batch.
- Ask for trade-off explanation (clarity vs complexity vs performance).
- Verify behavior before and after each step.

## Related instructions or prompts

- [Coding Practices](../rules/coding-practices.md)
- [Testing Patterns](../rules/testing-patterns.md)
- [Code Review](code-review.md)
- [Migration](migration.md)

## Notes

- Review all Copilot-generated refactors before merge.
- Output may differ across models and available repository context.
