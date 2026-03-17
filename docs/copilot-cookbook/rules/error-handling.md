# Error Handling

This instruction governs error taxonomy, propagation, response shape, and recovery patterns.

## Instruction source

- Source file: `.github/rules/error-handling.md`

## What this instruction covers

The file outlines:
- Core principles (specific errors, context-rich reporting, fail fast).
- Language-level error patterns and propagation expectations.
- Framework/API error response conventions.
- Validation/database/external-service error handling concerns.
- Recovery strategies (retry/backoff, partial failure handling).
- Anti-patterns to avoid (swallowing errors, generic handling, uncontextualized logs).

## Why it matters

It helps Copilot produce safer, diagnosable failure behavior and consistent client-facing errors instead of ad hoc exception handling.

## When it applies

Apply during bug fixes, API implementation, integration work, and reviews involving failure paths or resilience concerns.

## Key guidance

- Catch and raise domain-relevant errors with context.
- Do not suppress errors you cannot handle meaningfully.
- Keep API error responses consistent and safe for clients.
- Use retries/timeouts/fallbacks for external dependencies where appropriate.
- Log failures with enough context for debugging without exposing sensitive data.

## Developer implications

Developers should provide boundary contracts (error format, status code policy, retry rules) so Copilot-generated error handling remains consistent with team expectations.

## Example scenario

A handler in demo code returns inconsistent error payloads across endpoints. This rule should steer Copilot toward a uniform error contract and explicit validation failures.

## Example usage with Copilot

```text
Use `.github/rules/error-handling.md` while refactoring `.github/examples/demo_fastapi.py`.

Requirements:
- Consistent error response shape
- Explicit validation failures
- Contextual logging for unexpected errors
```

## Related prompts or instructions

- [Bug Fix](../prompts/bug-fix.md)
- [Feature Implementation](../prompts/feature.md)
- [Test Writing](../prompts/test-writing.md)
- [Coding Practices](coding-practices.md)

## Notes

- This instruction constrains prompt output by defining failure-handling quality bars.
- Developers must review generated behavior and security implications before merge.
