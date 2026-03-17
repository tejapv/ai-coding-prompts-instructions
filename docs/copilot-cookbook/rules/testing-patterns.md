# Testing Patterns

This instruction governs test structure, naming, isolation, and coverage priorities.

## Instruction source

- Source file: `.github/rules/testing-patterns.md`

## What this instruction covers

The file specifies:
- Arrange-Act-Assert structure.
- Descriptive naming conventions.
- Test type expectations (unit, integration, end-to-end).
- Isolation rules to prevent flaky tests.
- Coverage priorities for business logic, errors, and edge cases.
- Do/Don't guidance for practical test quality.

## Why it matters

It helps Copilot produce reliable tests that are maintainable and behavior-focused instead of brittle or overly implementation-coupled.

## When it applies

Apply during new feature work, bug fixes, refactors, and code review whenever tests are created or modified.

## Key guidance

- Use clear AAA flow in every test.
- Keep tests independent and deterministic.
- Favor behavior validation over implementation detail assertions.
- Cover happy paths, edge cases, and error paths.
- Keep tests fast and meaningful.

## Developer implications

Developers should provide component boundaries, critical scenarios, and test type expectations so Copilot can generate targeted tests instead of broad generic suites.

## Example scenario

After fixing filtering behavior in `list_items`, you need tests for boundary values and combined query filters.

## Example usage with Copilot

```text
Apply `.github/rules/testing-patterns.md` with `.github/prompts/test-writing.md`.

Target:
- .github/examples/demo_fastapi.py:list_items

Cover:
- happy path
- min_price boundary conditions
- invalid query input handling
```

## Related prompts or instructions

- [Test Writing](../prompts/test-writing.md)
- [Bug Fix](../prompts/bug-fix.md)
- [Refactoring](../prompts/refactoring.md)
- [Coding Practices](coding-practices.md)

## Notes

- This instruction complements prompt-driven testing workflows.
- Generated tests still require review for correctness and maintainability.
