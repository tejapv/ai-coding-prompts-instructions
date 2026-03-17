# Bug Fix

Use this prompt when you need a controlled bug-fix workflow focused on root cause, minimal changes, and validation.

## Prompt source

- Source file: `.github/prompts/bug-fix.md`
- Useful metadata: category `bug-fix`, version `1.0`

## What this prompt is for

This prompt guides debugging in ordered steps: analyze behavior, identify root cause, implement the smallest effective fix, and validate with tests. It explicitly prioritizes root-cause correction over symptom patches.

## When to use it

Use it for failures where behavior differs from expectation and you need disciplined triage:
- Runtime/API bugs in demo or reference code (for example `.github/examples/demo_fastapi.py`).
- Regressions introduced while customizing templates.
- Validation, error-handling, or type-related defects in generated application code.

## Recommended inputs

Provide Copilot with:
- `component_name` and exact file path(s).
- `bug_description`, `expected_behavior`, and `actual_behavior`.
- Any stack trace/log snippet.
- Relevant constraints (no breaking API changes, preserve output shape).
- Testing expectations (new tests required, existing tests must pass).

## How to use this prompt effectively

Reference the prompt first, then give concrete reproduction detail and boundaries. This prompt is best for debugging and patching existing behavior, not for feature design.

## Example scenario 1

The `list_items` handler in `.github/examples/demo_fastapi.py` treats `min_price=0` as falsey and skips filtering.

## Example prompt

```text
@.github/prompts/bug-fix.md

component_name: ".github/examples/demo_fastapi.py:list_items"
bug_description: "Query parameter min_price=0 does not apply filtering logic"
expected_behavior: "min_price=0 should still run the price filter branch"
actual_behavior: "Filter branch is skipped because 0 is falsey"
error_message: "No exception; logic bug"

Constraints:
- Keep endpoint contract unchanged
- Add tests for min_price=0 and min_price>0
```

## Expected result

Copilot should propose a focused logic fix (for example explicit `is not None` check), plus regression tests and a brief root-cause explanation.

## Example scenario 2

A customized prompt file still contains unresolved placeholders and causes inconsistent Copilot output.

## Example prompt

```text
@.github/prompts/bug-fix.md

component_name: ".github/prompts/feature.md"
bug_description: "Template still contains unresolved placeholders after customization"
expected_behavior: "All stack-specific placeholders replaced"
actual_behavior: "Output includes raw {{VARIABLE}} markers"

Please isolate where replacement is incomplete and suggest a minimal correction workflow.
```

## Expected result

Copilot should identify unresolved placeholders, suggest minimal edits, and recommend checks to prevent recurrence.

## Tips for better results

- Narrow scope to one component/function per run.
- Ask for a reproduction checklist before proposing code.
- Request tests that would have caught the bug earlier.
- Ask for side-effect review in related modules.
- Validate behavior after changes with tests and manual smoke checks.

## Related instructions or prompts

- [Error Handling](../rules/error-handling.md)
- [Testing Patterns](../rules/testing-patterns.md)
- [Coding Practices](../rules/coding-practices.md)
- [Test Writing](test-writing.md)

## Notes

- Review Copilot-generated fixes before merge.
- Output quality varies by model and by repository context available in the chat.
