# Feature Implementation

Use this prompt when implementing a new capability with explicit scope boundaries (data, business, or API layer).

## Prompt source

- Source file: `.github/prompts/feature.md`
- Useful metadata: category `feature`, version `1.0`

## What this prompt is for

This prompt drives structured feature delivery with clear architecture flow and scope control. It emphasizes separation of concerns, security, validation, and layer-specific output.

## When to use it

Use it for incremental feature work when you want Copilot to stay constrained to one layer at a time:
- Add or adjust a data model/migration.
- Implement service/business logic.
- Add API handlers/routes on top of existing logic.

Note: in this repository, most direct usage is template authoring; code examples are illustrative unless you are applying the kit to an application codebase.

## Recommended inputs

Provide Copilot with:
- `feature_name`, `requirements`, and `acceptance_criteria`.
- `implementation_scope` (`data`, `business`, or `api`).
- `affected_modules` and exact file paths.
- Constraints (backward compatibility, auth, performance, logging, tests).

## How to use this prompt effectively

Lock scope to one layer per invocation and request explicit dependencies for remaining layers. This prompt is strongest for greenfield or incremental implementation work.

## Example scenario 1

Illustrative: add order-cancellation support to the demo FastAPI app while keeping endpoint conventions consistent.

## Example prompt

```text
@.github/prompts/feature.md

feature_name: "Order cancellation endpoint"
requirements: "Allow canceling pending orders by ID and return updated status"
acceptance_criteria:
- Returns 404 for missing order
- Returns 409 if order is not cancelable
- Returns canceled order payload on success
implementation_scope: api
affected_modules:
- .github/examples/demo_fastapi.py

Keep controllers thin and document status codes.
```

## Expected result

Copilot should generate route/handler logic, boundary validation, and a concise summary of API-layer work plus follow-up dependencies.

## Example scenario 2

You are adapting the starter kit and want a new custom feature prompt template with cleaner layer separation.

## Example prompt

```text
@.github/prompts/feature.md

feature_name: "Template for async job processing feature"
requirements: "Define data, business, and API contract for queued jobs"
acceptance_criteria: "Each layer has explicit responsibilities and validation points"
implementation_scope: business
affected_modules:
- .github/prompts/feature.md

Preserve the existing template style and constraints sections.
```

## Expected result

Copilot should produce a focused business-layer draft with workflow logic, error handling points, and explicit next steps for data/API layers.

## Tips for better results

- Include non-functional requirements (security, performance, logging).
- Ask for a scope boundary statement at the top of output.
- Request tests or test plan per layer.
- Ask for dependency and sequencing notes.
- Validate architecture consistency before implementation.

## Related instructions or prompts

- [Coding Practices](../rules/coding-practices.md)
- [Error Handling](../rules/error-handling.md)
- [Performance](../rules/performance.md)
- [Test Writing](test-writing.md)

## Notes

- Copilot output should be reviewed for architecture and contract correctness before merge.
- Generated implementation detail varies by model and available context.
