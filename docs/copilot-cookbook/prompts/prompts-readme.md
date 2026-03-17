# Prompt Catalog Reference

Use this reference page when you need orientation on how the prompt directory is organized and intended to be used.

## Prompt source

- Source file: `.github/prompts/README.md`

## What this prompt is for

This source file is a catalog/usage guide, not an executable task prompt. It describes available prompt templates, customization philosophy, and usage patterns for referencing templates in Copilot chats.

## When to use it

Use it when:
- Onboarding to the prompt set.
- Choosing the right prompt template for a task.
- Aligning team conventions for template customization.

## Recommended inputs

When discussing this catalog with Copilot, provide:
- Which prompt you intend to use.
- Your target stack and unresolved placeholder variables.
- Whether you need quick setup or manual customization guidance.

## How to use this prompt effectively

Treat this file as navigation/context, then move to a task prompt page (`bug-fix`, `feature`, `test-writing`, etc.) for actual execution instructions.

## Example scenario 1

A new maintainer wants to understand which template to use for a bug workflow versus a migration workflow.

## Example prompt

```text
Use `.github/prompts/README.md` to compare available templates and recommend the best one for:
1) fixing a runtime bug
2) planning a schema migration

Then show the minimum required variables for each selected prompt.
```

## Expected result

Copilot should identify relevant templates and summarize required inputs for each workflow.

## Example scenario 2

A team wants a checklist for customizing all prompt templates for a TypeScript stack.

## Example prompt

```text
Based on `.github/prompts/README.md`, outline a step-by-step plan to customize all prompt templates.
Use `.github/setup-assistant.md` as the primary method.
```

## Expected result

Copilot should provide an ordered customization workflow and quality checks for each template.

## Tips for better results

- Use this file for orientation, not execution.
- Follow links to task prompts for concrete instructions.
- Pair with setup-assistant for one-file customization.
- Keep examples stack-specific when adapting templates.
- Review cross-references to rules for constraints.

## Related instructions or prompts

- [Prompt Catalog](index.md)
- [Setup Assistant](setup-assistant.md)
- [Rules Catalog Reference](../rules/rules-readme.md)
- [Customization Guide](../references/customization-guide.md)

## Notes

- This file complements prompt templates by explaining catalog usage.
- Copilot-generated interpretations should still be validated before merge.
