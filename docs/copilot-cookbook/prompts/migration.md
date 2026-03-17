# Migration

Use this prompt for controlled schema/data/dependency/architecture migrations where safety, rollback, and verification are mandatory.

## Prompt source

- Source file: `.github/prompts/migration.md`
- Useful metadata: category `migration`, version `1.0`

## What this prompt is for

This prompt provides a risk-managed migration framework: analyze current/target state, choose migration strategy by type, prepare safeguards, execute with monitoring, and verify with post-migration checks.

## When to use it

Use it for any change that transitions system state:
- Schema or data transformations.
- Dependency upgrades with breaking changes.
- Architecture shifts requiring staged rollout and fallback.

In this repository, most direct usage is advisory/template work; operational migrations are typically executed in downstream application repositories.

## Recommended inputs

Provide Copilot with:
- `migration_type`, `source_state`, and `target_state`.
- Explicit rollback approach (`rollback_plan`).
- Operational constraints (downtime limits, traffic windows, compliance).
- Verification criteria (tests, metrics, success thresholds).

## How to use this prompt effectively

Ask Copilot for an execution checklist and rollback commands before requesting implementation details. This prompt is best for migration planning and execution governance.

## Example scenario 1

Illustrative: migrate a downstream service from one ORM version to another with potential schema changes.

## Example prompt

```text
@.github/prompts/migration.md

migration_type: dependency
source_state: "ORM v4 with legacy query APIs"
target_state: "ORM v5 with updated query APIs"
rollback_plan: "Pin previous version and run rollback migrations from backup snapshot"

Provide a staged migration plan with risk checkpoints and test gates.
```

## Expected result

Copilot should produce a phased migration plan, safety controls, verification steps, and rollback runbook guidance.

## Example scenario 2

You are standardizing this starter kit and need a migration plan for introducing a new prompt metadata field across all templates.

## Example prompt

```text
@.github/prompts/migration.md

migration_type: architecture
source_state: "Prompt templates with current frontmatter schema"
target_state: "Prompt templates including new required metadata field"
rollback_plan: "Revert field introduction and restore previous template versions"

Require backwards compatibility guidance for existing users.
```

## Expected result

Copilot should provide an incremental rollout strategy, compatibility guardrails, validation checks, and communication notes.

## Tips for better results

- Require explicit pre/during/post migration checklists.
- Ask for risk classification per step.
- Request measurable success criteria.
- Ask for rollback triggers, not just rollback steps.
- Validate all assumptions with maintainers before execution.

## Related instructions or prompts

- [Performance](../rules/performance.md)
- [Testing Patterns](../rules/testing-patterns.md)
- [Coding Practices](../rules/coding-practices.md)
- [Refactoring](refactoring.md)

## Notes

- Treat Copilot output as planning support; production migrations require human approval and operational review.
- Results vary by model and provided system context.
