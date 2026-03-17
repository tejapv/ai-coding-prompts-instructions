You are working inside an existing repository that contains GitHub Copilot prompt and instruction assets under `.github/`.

Your task:
Create a complete, maintainable, MkDocs-ready internal documentation site for this repository’s Copilot assets.

Primary goal:
Document all relevant Markdown-based Copilot assets under `.github/`, including:
- prompts in `.github/prompts/`
- instructions/rules in `.github/rules/`
- any other Markdown files under `.github/` that materially guide Copilot behavior, developer prompting, coding conventions, AI-assisted workflows, or repository-specific generation rules

The resulting site should function as an internal:
- Copilot Cookbook
- Prompt Catalog
- Instruction / Rules Reference

This is intended for developers working in THIS repository.

Important operating rules:
1. Inspect the repository first before making changes.
2. Base all generated documentation on actual repository contents.
3. Do not fabricate repository-specific facts.
4. If details are unclear, state assumptions explicitly and keep wording neutral.
5. Prefer additive, maintainable changes.
6. Avoid touching unrelated files.
7. Reuse existing docs structure if the repo already has one, unless a clearer structure is necessary.
8. Keep the output scalable so future prompt/instruction files can be documented easily.
9. Write documentation as if it will be published internally for engineering teams.
10. Keep examples realistic and repo-aware where possible.

Discovery phase requirements:
Inspect all of the following before generating docs:
- `.github/prompts/`
- `.github/rules/`
- `.github/`
- `README*`
- any existing `docs/`
- any existing `mkdocs.yml`
- contribution/developer/onboarding docs that help explain repo conventions

During inspection:
- inventory all relevant Markdown prompt files
- inventory all relevant Markdown instruction/rules files
- identify existing documentation patterns
- identify relationships between prompts and instructions where possible
- identify folders/subfolders that should be reflected in documentation navigation

What counts as relevant:
Include Markdown files that clearly define or influence:
- Copilot prompts
- prompt usage patterns
- code generation guidance
- review/refactoring/debugging workflows
- repo-specific coding conventions that should shape Copilot output
- AI-assisted engineering standards
- instruction/rules files for Copilot

What to exclude:
Skip Markdown files that are clearly unrelated to Copilot usage, unless they materially help explain how prompt/instruction files should be used.

Target documentation outcome:
Create or update a MkDocs documentation site with a structure similar to:

- `mkdocs.yml`
- `docs/index.md`
- `docs/copilot-cookbook/index.md`
- `docs/copilot-cookbook/prompts/index.md`
- `docs/copilot-cookbook/rules/index.md`

Then create one page per discovered prompt/instruction asset, for example:
- `docs/copilot-cookbook/prompts/<slug>.md`
- `docs/copilot-cookbook/rules/<slug>.md`

If nested source folders exist, mirror them when useful for readability and scale.

Also create:
- `docs/copilot-cookbook/templates/prompt-template.md`
- `docs/copilot-cookbook/templates/instruction-template.md`
- `docs/copilot-cookbook/contributing.md`

Information architecture requirements:
Recommended top-level nav:
- Home
- Copilot Cookbook
  - Overview
  - Prompts
    - Prompt Index
    - One page per prompt
  - Instructions
    - Instruction Index
    - One page per instruction/rules file
  - Templates
    - Prompt Template
    - Instruction Template
  - Contributing

If there are many files:
- group prompts by category, subfolder, or theme
- group instructions by category, subfolder, or theme
- keep navigation readable

MkDocs requirements:
- Use `site_name: Copilot Cookbook`
- If the repo does not already have a docs setup, create a simple, maintainable MkDocs config
- Prefer the built-in MkDocs theme unless the repo already uses Material for MkDocs or another established docs pattern
- Use a clean `nav`
- Keep config readable and lightweight
- Do not add unnecessary dependencies unless justified

Landing page requirements:

1. `docs/index.md`
Create a concise landing page that:
- explains that this site documents repository-specific GitHub Copilot prompts, instructions, and usage guidance
- explains the purpose of the site
- points readers to Prompts and Instructions sections
- gives a quick-start path

2. `docs/copilot-cookbook/index.md`
Create an overview page that explains:
- what this cookbook/reference is
- how this repository uses `.github/prompts/` and `.github/rules/`
- intended audience
- how to use these docs
- the difference between a prompt and an instruction/rules file in this repo context
- a short “review generated output before merge” reminder

3. `docs/copilot-cookbook/prompts/index.md`
Create a prompts index page that:
- introduces the prompt catalog
- lists every discovered prompt page with a short summary
- groups them sensibly if needed
- explains that prompts are task-oriented accelerators for Copilot interactions

4. `docs/copilot-cookbook/rules/index.md`
Create an instructions/rules index page that:
- introduces the instruction catalog
- lists every discovered instruction/rules page with a short summary
- explains that instructions/rules shape, constrain, or refine Copilot output in this repository

Page format requirements for prompt docs:
For each relevant prompt file, create a documentation page with this structure:

# <Prompt Title>

A short introduction explaining when a developer should use this prompt.

## Prompt source
- Source file path in the repository

## What this prompt is for
- Summarize the purpose based on the actual source content

## When to use it
- Provide practical situations where this prompt is useful in this repository

## Recommended inputs
- Explain what context a developer should provide to Copilot before using this prompt
- Examples may include:
  - file paths
  - modules/classes/functions
  - error context
  - architectural intent
  - performance concerns
  - maintainability goals
  - testing expectations
  - acceptance criteria

## How to use this prompt effectively
- Explain how to invoke or adapt it in Copilot Chat
- Note whether it is especially useful for generation, refactoring, debugging, review, testing, documentation, migration, etc.

## Example scenario 1
- Provide a realistic repository-aware example if possible

## Example prompt
- Show a strong example of how a developer might use or adapt the prompt with Copilot Chat

## Expected result
- Describe the likely output or change

## Example scenario 2
- Provide another realistic use case

## Example prompt
- Provide another example invocation

## Expected result
- Describe the likely output

## Tips for better results
- Give practical tips such as narrowing scope, referencing files/functions, asking for incremental changes, requesting tests, asking for trade-offs, validating behavior after changes

## Related instructions or prompts
- Link to related generated pages where relevant

## Notes
- Mention that Copilot output should be reviewed before merge
- Mention that output can vary depending on repository context and model behavior

Page format requirements for instruction/rules docs:
For each relevant instruction/rules file, create a documentation page with this structure:

# <Instruction Title>

A short introduction explaining what this instruction/rules file governs.

## Instruction source
- Source file path in the repository

## What this instruction covers
- Summarize the actual content of the source file
- Highlight the main constraints, standards, conventions, or guidance

## Why it matters
- Explain how this guidance influences Copilot-generated output in this repository

## When it applies
- Explain the workflows or contexts where this instruction should shape Copilot behavior

## Key guidance
- Summarize the most important rules or conventions
- Use bullets only where they materially improve clarity

## Developer implications
- Explain what developers should expect or provide when working with Copilot under this instruction

## Example scenario
- Give a realistic example of how this instruction affects a Copilot interaction or generated change

## Example usage with Copilot
- Show how a developer might reference or benefit from this instruction in a Copilot conversation

## Related prompts or instructions
- Link to related generated pages where relevant

## Notes
- Mention that these instructions refine or constrain prompt behavior
- Mention that developers should still review generated output before merge

Cross-linking requirements:
- Prompt pages should link to relevant instruction pages where plausible
- Instruction pages should link to related prompt pages where plausible
- Index pages should link to all generated child pages
- Add “Related content” sections when useful

Frontmatter / metadata handling:
- If source files contain frontmatter or metadata, incorporate useful parts naturally into docs
- Do not dump raw metadata unless it helps readers
- If frontmatter includes title/description/category/tags, use that to improve page naming and summaries where appropriate

File naming rules:
- Use lowercase, stable, readable slugs
- Avoid spaces
- Preserve existing sensible names if docs already exist
- Keep naming consistent

Template requirements:
Create:
- `docs/copilot-cookbook/templates/prompt-template.md`
- `docs/copilot-cookbook/templates/instruction-template.md`

These templates should:
- mirror the structure used in generated docs
- include guidance comments/placeholders for future authors
- make it easy to document new prompt/instruction files consistently

Contribution page requirements:
Create `docs/copilot-cookbook/contributing.md` that explains:
- how to add docs for a new prompt file
- how to add docs for a new instruction/rules file
- naming conventions
- expected page structure
- how to keep summaries grounded in source content
- how to update `mkdocs.yml` navigation
- how to preview locally with MkDocs
- reminder to review generated docs for clarity and accuracy

Implementation sequence:
1. Inspect and inventory the relevant source files and current docs state
2. Write a short “documentation scaffolding plan” comment block at the top of your response
3. Create or update `mkdocs.yml`
4. Create or update landing/index pages
5. Generate docs for all discovered prompt files
6. Generate docs for all discovered instruction/rules files
7. Create templates
8. Create contribution guidance
9. Add internal links and finalize nav
10. Provide a concise summary of:
   - source files discovered
   - files created/updated
   - assumptions made
   - preview instructions
   - recommended next steps

Quality standard:
- Internal engineering docs quality
- Practical, specific, and maintainable
- Consistent structure
- Easy to extend as new `.github/` assets are added
- Grounded in actual repo contents
- Avoid generic filler

Important edge cases:
- If the repo already has an MkDocs site, align with it where reasonable
- If no prompt files are found, still create the prompt index page and state that none were currently discovered
- If no instruction files are found, still create the instruction index page and state that none were currently discovered
- If some files are thin or generic, document them honestly and keep examples illustrative
- If there are many files, prioritize clarity in grouping and navigation
- Do not stop after one sample page; cover all discovered relevant assets

Now inspect the repository and implement all of the above.

Use the repository-aware cookbook generation workflow in this file to document all prompts and instructions under `.github/` and prepare the site for MkDocs publication.