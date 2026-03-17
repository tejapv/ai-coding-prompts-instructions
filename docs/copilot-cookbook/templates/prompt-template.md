# Prompt Documentation Template

Use this template when documenting a new prompt file (typically from `.github/prompts/` or another prompt-like Markdown asset in `.github/`).

## Authoring notes

- Base content on actual source file text.
- Extract useful frontmatter fields naturally (name/category/version/variables).
- Mark assumptions explicitly when source is generic or placeholder-heavy.
- Keep examples realistic and repository-relevant where possible.

## Template

````markdown
# <Prompt Title>

<Short introduction explaining when to use this prompt.>

## Prompt source

- Source file: `<repo path>`
- Useful metadata: `<category/version/etc. if relevant>`

## What this prompt is for

<Purpose summary based on source content.>

## When to use it

<Practical usage situations.>

## Recommended inputs

<What context to provide to Copilot.>

## How to use this prompt effectively

<Invocation/adaptation guidance and best-fit workflow type.>

## Example scenario 1

<Realistic scenario.>

## Example prompt

```text
@<prompt path>
<input values and constraints>
```

## Expected result

<Likely output/change from Copilot.>

## Example scenario 2

<Second realistic scenario.>

## Example prompt

```text
@<prompt path>
<input values and constraints>
```

## Expected result

<Likely output/change from Copilot.>

## Tips for better results

<Practical techniques: narrow scope, request tests, ask trade-offs, incremental changes, validate behavior.>

## Related instructions or prompts

<Links to related prompt/rule docs.>

## Notes

- Review Copilot output before merge.
- Output may vary by model and repository context.
````
