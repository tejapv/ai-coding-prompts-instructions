# Framework-Specific Template

This instruction template governs how to define focused framework-specific guidance for a chosen use case.

## Instruction source

- Source file: `.github/rules/framework-specific.md`

## What this instruction covers

The source is a template file with placeholders for:
- File globs.
- A scoped framework topic/use case.
- Pattern overview, implementation approach, best practices, and anti-patterns.
- A focused example plus cross-references.

Assumption: because placeholders are unresolved in source, concrete standards depend on later customization.

## Why it matters

It allows teams to create narrow, high-signal rules (for example middleware patterns or exception handling) without bloating general rules files.

## When it applies

Apply when the generic rules are insufficient and Copilot needs targeted framework conventions for a specific workflow.

## Key guidance

- Keep scope tight to one framework concern.
- Use external references and team context when customizing.
- Document preferred patterns and explicit anti-patterns.
- Include a concise, focused example.

## Developer implications

Developers should provide framework, topic scope, references, and local conventions before asking Copilot to generate or apply this rule.

## Example scenario

You want a dedicated rule for Django REST Framework exception payload format with team-specific fields.

## Example usage with Copilot

```text
Use `.github/rules/framework-specific.md` as a base and customize it for:
- framework: Django REST Framework
- topic: API exception handling
- required fields: error_code, request_id

Generate a finalized rule file with no unresolved placeholders.
```

## Related prompts or instructions

- [Setup Assistant](../prompts/setup-assistant.md)
- [Error Handling](error-handling.md)
- [Coding Practices](coding-practices.md)
- [Customization Guide](../references/customization-guide.md)

## Notes

- This file is intentionally a template; customize before operational use.
- Developers should review generated rule text before merge.
