# Coding Practices

This instruction governs baseline coding conventions and repository hygiene expectations.

## Instruction source

- Source file: `.github/rules/coding-practices.md`

## What this instruction covers

The file defines practical conventions for:
- Logging levels and required context.
- Constants/configuration handling (including secret management).
- Module organization and single-responsibility structure.
- Comment/documentation discipline.
- Version-control habits (focused commits, clear messages).

## Why it matters

It sets consistent baseline behavior for Copilot-generated code so output is easier to review, maintain, and operate.

## When it applies

Apply it during implementation, refactoring, review, and template customization whenever Copilot proposes code or structural edits.

## Key guidance

- Use standard logging with appropriate levels and context.
- Prefer named constants and environment-driven configuration.
- Keep modules cohesive and avoid oversized files.
- Document intent ("why"), not obvious mechanics ("what").
- Keep commits focused and traceable.

## Developer implications

Developers should provide Copilot with project constraints (logging expectations, config boundaries, repository patterns) so generated output aligns with these conventions.

## Example scenario

While adding a new API handler, Copilot proposes hardcoded credentials and sparse logging. This rule set should redirect output toward environment-based config and contextual logs.

## Example usage with Copilot

```text
Apply `.github/rules/coding-practices.md` while updating `.github/examples/demo_fastapi.py`.

Constraints:
- No hardcoded secrets
- Add request-context logging
- Keep functions focused and readable
```

## Related prompts or instructions

- [Feature Implementation](../prompts/feature.md)
- [Refactoring](../prompts/refactoring.md)
- [Code Review](../prompts/code-review.md)
- [Error Handling](error-handling.md)

## Notes

- This instruction complements prompt workflows by setting shared standards.
- Developers should still review Copilot output before merge.
