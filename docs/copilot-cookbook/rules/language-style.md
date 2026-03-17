# Language Style Template

This instruction template governs language-specific style, naming, typing, and design guidance.

## Instruction source

- Source file: `.github/rules/language-style.md`

## What this instruction covers

The source is a comprehensive style template with placeholders for:
- Language-specific globs and references.
- Formatting and naming conventions.
- Type-system guidance and examples.
- Design principles and ecosystem best practices.
- Cross-references to other rules.

Assumption: this file is intentionally generic until customized for a concrete language.

## Why it matters

It establishes consistent language idioms for Copilot output, reducing style drift and review churn.

## When it applies

Apply when introducing or enforcing language-level conventions in prompts, rule customizations, or generated code.

## Key guidance

- Fill all placeholder sections with concrete language standards.
- Link to official style/type/documentation references.
- Keep examples realistic and idiomatic.
- Align with related error-handling, testing, and performance rules.

## Developer implications

Developers should provide target language, preferred style guide, and team-specific constraints so Copilot can generate precise conventions.

## Example scenario

You need a TypeScript style rule that enforces strict typing and specific naming conventions before customizing other templates.

## Example usage with Copilot

```text
Customize `.github/rules/language-style.md` for TypeScript.

Requirements:
- strict mode assumptions
- explicit public return types
- interface/object naming conventions
- links to official docs
```

## Related prompts or instructions

- [Setup Assistant](../prompts/setup-assistant.md)
- [Coding Practices](coding-practices.md)
- [Error Handling](error-handling.md)
- [Testing Patterns](testing-patterns.md)

## Notes

- This file complements broader rules by defining language-specific detail.
- Review generated standards before adoption to avoid conflicting conventions.
