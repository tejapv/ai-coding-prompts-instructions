# Rules Catalog Reference

This instruction reference explains how the rules directory is organized and how rule files should be customized and applied.

## Instruction source

- Source file: `.github/rules/README.md`

## What this instruction covers

This source file is a catalog and operating guide, not a single constraint file. It documents:
- Available rule files and their purpose.
- Customization workflow and priorities.
- Rules-vs-prompts separation of responsibilities.
- Best practices for keeping rules lean and non-redundant.

## Why it matters

It helps Copilot users apply the right rule set at the right time, reducing overlap and contradictory guidance.

## When it applies

Use this reference during onboarding, rule customization, and when defining which rules should shape a Copilot request.

## Key guidance

- Customize foundational rules first (`coding-practices`, `error-handling`, `testing-patterns`).
- Keep rules as context activators, not long tutorials.
- Avoid duplicating prompt-specific workflow content in rules.
- Use setup-assistant for one-file focused customization.

## Developer implications

Developers should consult this catalog before modifying rule files to maintain coherence and avoid redundant or conflicting standards.

## Example scenario

A maintainer plans to add a new framework rule and needs to decide whether to extend an existing file or create a focused rule template instance.

## Example usage with Copilot

```text
Use `.github/rules/README.md` to propose a rule customization plan for:
1) TypeScript language style
2) Express error handling
3) Testing conventions

Keep the plan lean and non-redundant with existing prompt templates.
```

## Related prompts or instructions

- [Rules Catalog](index.md)
- [Setup Assistant](../prompts/setup-assistant.md)
- [Prompt Catalog Reference](../prompts/prompts-readme.md)
- [Customization Guide](../references/customization-guide.md)

## Notes

- This catalog complements individual rules by defining how they should be used together.
- Copilot recommendations should still be reviewed before merge.
