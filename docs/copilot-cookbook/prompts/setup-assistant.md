# Setup Assistant

Use this prompt when customizing generic prompt/rules templates to a specific technology stack.

## Prompt source

- Source file: `.github/setup-assistant.md`
- Useful metadata: category `meta`, version `1.0`

## What this prompt is for

This meta prompt guides one-file-at-a-time customization by replacing `{{VARIABLE}}` placeholders and filling `[PLACEHOLDER]` sections with stack-specific guidance.

It supports both prompt files and rules files, and includes optional external references and team context inputs.

## When to use it

Use it when initializing or updating this starter kit for a concrete stack:
- Customize `.github/prompts/*.md` for a language/framework.
- Customize `.github/rules/*.md` with team conventions.
- Apply focused updates without editing the whole kit in one pass.

## Recommended inputs

Provide Copilot with:
- `target_file` (single file per run).
- `language` (required) and optionally `framework`, `database`, `orm`, `test_framework`, `package_manager`, `api_style`.
- `external_references` and `additional_context` when available.
- Any strict constraints (do not alter structure, preserve metadata).

## How to use this prompt effectively

Run it on one file at a time and explicitly request a completeness check for unresolved placeholders before accepting output.

## Example scenario 1

Customize the bug-fix prompt for a TypeScript + Express stack.

## Example prompt

```text
@.github/setup-assistant.md

target_file: "prompts/bug-fix.md"
language: "TypeScript"
framework: "Express.js"
database: "PostgreSQL"
orm: "Prisma"
test_framework: "Jest"
package_manager: "npm"
api_style: "REST"
additional_context: "Use async/await, centralized error middleware, request-id logging"
```

## Expected result

Copilot should return a stack-adapted version of the target file with placeholders resolved and framework-specific guidance filled in.

## Example scenario 2

Create a focused framework rule for DRF exception handling from external docs.

## Example prompt

```text
@.github/setup-assistant.md

target_file: "rules/framework-specific.md"
language: "Python"
framework: "Django REST Framework"
external_references: "https://www.django-rest-framework.org/api-guide/exceptions/"
additional_context: "All API errors must include error_code and request_id"
```

## Expected result

Copilot should generate a concrete rule draft with focused best practices and example patterns aligned to the provided context.

## Tips for better results

- Keep `target_file` narrow (one file per invocation).
- Provide concrete team conventions in `additional_context`.
- Ask Copilot to list unresolved placeholders (should be none).
- Request a short change summary for review.
- Validate the output against source file structure.

## Related instructions or prompts

- [Prompt Catalog Reference](prompts-readme.md)
- [Rules Catalog Reference](../rules/rules-readme.md)
- [Customization Guide](../references/customization-guide.md)

## Notes

- Generated customization output should be reviewed before merge.
- Results vary based on model quality and reference/context completeness.
