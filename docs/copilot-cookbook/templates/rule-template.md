# Rule Documentation Template

Use this template when documenting a new instruction/rules Markdown file (typically from `.github/rules/` or other rule-like files in `.github/`).

## Authoring notes

- Base summaries on the actual source file.
- Highlight key constraints and standards.
- State assumptions explicitly when the source is a generic template.
- Cross-link to related prompts where rule influence is obvious.

## Template

````markdown
# <Instruction Title>

<Short introduction explaining what this rule governs.>

## Instruction source

- Source file: `<repo path>`

## What this instruction covers

<Summary of main themes, constraints, and standards from source.>

## Why it matters

<How this rule influences Copilot output quality and consistency.>

## When it applies

<Where in workflows this guidance should be enforced.>

## Key guidance

<Most important conventions/rules. Use concise bullets only when helpful.>

## Developer implications

<What developers should provide or expect while using Copilot under this rule.>

## Example scenario

<Realistic case where this rule changes Copilot behavior.>

## Example usage with Copilot

```text
Apply `<rule path>` while working on `<files/task>`.
<constraints or focus areas>
```

## Related prompts or instructions

<Links to related prompt/rule docs.>

## Notes

- This rule complements and constrains prompt behavior.
- Review Copilot output before merge.
````
