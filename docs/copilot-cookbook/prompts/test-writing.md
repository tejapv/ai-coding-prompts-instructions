# Test Writing

Use this prompt when you need comprehensive tests with clear scenario coverage and consistent structure.

## Prompt source

- Source file: `.github/prompts/test-writing.md`
- Useful metadata: category `testing`, version `1.0`

## What this prompt is for

This prompt drives test design and implementation using Arrange-Act-Assert, descriptive test naming, coverage across happy/edge/error paths, and deterministic execution principles.

## When to use it

Use it when:
- Adding tests for new functionality.
- Backfilling tests for bug fixes or refactors.
- Improving coverage around API boundaries, validation, or error paths.

Assumption: this repository does not currently include a full test suite, so code examples here may be illustrative for downstream projects.

## Recommended inputs

Provide Copilot with:
- `component_name` and target files/functions.
- `test_type` (`unit`, `integration`, `end-to-end`, or `api`).
- `coverage_areas` (validation, edge cases, error handling, etc.).
- Setup constraints (framework, fixtures, mocking approach).
- Definition of done (coverage targets, required critical paths).

## How to use this prompt effectively

Ask Copilot for a scenario matrix before generating test code. This prompt is best for test planning and authoring tied to a concrete component.

## Example scenario 1

You fixed filtering logic in `.github/examples/demo_fastapi.py` and need API tests for `min_price` behavior.

## Example prompt

```text
@.github/prompts/test-writing.md

component_name: ".github/examples/demo_fastapi.py:list_items"
test_type: api
coverage_areas: "min_price boundary values, empty dataset, category+price combined filters"

Generate tests using Arrange-Act-Assert and include negative cases.
```

## Expected result

Copilot should produce focused API tests covering boundary and combined-filter behavior with clear assertions.

## Example scenario 2

You refactored prompt templates and want validation tests for required frontmatter fields (illustrative automation scenario).

## Example prompt

```text
@.github/prompts/test-writing.md

component_name: ".github/prompts/*.md metadata validation"
test_type: unit
coverage_areas: "required frontmatter keys, required variable definitions, missing-placeholder detection"

Propose a lightweight test approach and sample test cases.
```

## Expected result

Copilot should provide a practical test strategy and sample cases that catch template consistency regressions.

## Tips for better results

- Scope tests to one component/workflow per request.
- Ask for edge and error cases explicitly.
- Request stable fixtures and deterministic setup.
- Ask for assertions that validate behavior rather than implementation details.
- Run tests after generation and adjust flaky cases.

## Related instructions or prompts

- [Testing Patterns](../rules/testing-patterns.md)
- [Error Handling](../rules/error-handling.md)
- [Bug Fix](bug-fix.md)
- [Refactoring](refactoring.md)

## Notes

- Review generated tests for correctness and maintainability before merge.
- Test output quality varies by model and available repository context.
