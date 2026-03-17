# Code Review

Use this prompt when you want a structured Copilot-assisted review of code changes before merge.

## Prompt source

- Source file: `.github/prompts/code-review.md`
- Useful metadata: category `review`, version `1.0`

## What this prompt is for

This prompt enforces a review flow across correctness, language/framework conventions, security, performance, maintainability, and tests. It emphasizes actionable, prioritized feedback.

## When to use it

Use it when reviewing:
- Changes to prompt/rules templates in `.github/prompts/` or `.github/rules/`.
- Generated code edits from Copilot where reliability and regressions are concerns.
- Pull request diffs that require risk-based review.

## Recommended inputs

Provide Copilot with:
- `files_to_review` (paths or diff excerpts).
- `review_focus` (for example `security`, `performance`, or `all`).
- Context on intended behavior and acceptance criteria.
- Any known constraints (deadline, backward compatibility, no schema changes).

## How to use this prompt effectively

Ask Copilot to output findings ordered by severity and to separate must-fix issues from optional improvements. This prompt is best for review and quality control, not for full implementation.

## Example scenario 1

You updated `.github/prompts/feature.md` and `.github/prompts/test-writing.md` and want a consistency and quality pass.

## Example prompt

```text
@.github/prompts/code-review.md

files_to_review:
- .github/prompts/feature.md
- .github/prompts/test-writing.md
review_focus: all

Please flag must-fix issues first, then non-blocking improvements.
```

## Expected result

Copilot should return a structured review summary, specific file-level findings, and concrete remediation suggestions.

## Example scenario 2

A teammate refactored `.github/examples/demo_fastapi.py`; you need a focused performance and error-path review.

## Example prompt

```text
@.github/prompts/code-review.md

files_to_review: ".github/examples/demo_fastapi.py"
review_focus: "performance"

Also call out error-handling gaps and missing tests.
```

## Expected result

Copilot should identify hot-path and resilience risks, then recommend targeted changes and test coverage additions.

## Tips for better results

- Provide actual diffs or precise file ranges where possible.
- Ask for severity levels and rationale.
- Request one suggested patch per major finding.
- Ask for test gaps explicitly.
- Validate recommendations against project constraints before applying.

## Related instructions or prompts

- [Coding Practices](../rules/coding-practices.md)
- [Error Handling](../rules/error-handling.md)
- [Performance](../rules/performance.md)
- [Testing Patterns](../rules/testing-patterns.md)
- [Bug Fix](bug-fix.md)

## Notes

- Copilot review output is advisory and should be validated by developers.
- Findings can vary by model and context visibility.
