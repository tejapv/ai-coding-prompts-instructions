You are working inside an existing local repository.

This is a SECOND PASS on an already-generated MkDocs documentation site for repository-specific GitHub Copilot prompts and instructions.

Current assumption:
- A first-pass documentation scaffold already exists
- There is already a `mkdocs.yml`
- There is already a `docs/` folder
- There are generated pages for prompts and instructions/rules under something like:
  - `docs/copilot-cookbook/`
  - `docs/copilot-cookbook/prompts/`
  - `docs/copilot-cookbook/instructions/`

Goal:
Upgrade the existing documentation into a richer, more polished, easier-to-navigate internal docs site using Material for MkDocs conventions and a more scalable information architecture.

Important:
- This is an enhancement/refinement pass, not a greenfield scaffold pass
- Reuse and improve the existing generated content instead of recreating it from scratch
- Preserve content that is already good
- Improve structure, consistency, navigation, metadata, and readability
- Keep all changes additive and maintainable

Primary objectives:
1. Upgrade the MkDocs config to a high-quality Material for MkDocs setup
2. Improve navigation and information architecture
3. Improve index pages so they work as real section landing pages
4. Add page metadata/frontmatter where useful
5. Add tags/categories where appropriate
6. Improve internal cross-linking
7. Create reusable templates and contribution guidance for future prompt/instruction docs
8. Make the docs feel internally publishable and easy to scale

Inspect first:
1. Review the current `mkdocs.yml`
2. Review all files under `docs/`
3. Review source assets under:
   - `.github/prompts/`
   - `.github/instructions/`
   - other relevant `.github/` markdown files already documented
4. Identify weak spots in:
   - navigation
   - page consistency
   - cross-linking
   - duplication
   - naming
   - index usefulness
   - future maintainability

Then implement the upgrade.

Desired improvements:

A. MkDocs / theme upgrade
Update `mkdocs.yml` to use a polished Material for MkDocs configuration.
Use reasonable defaults only; avoid overengineering.

Target characteristics:
- Material theme
- search plugin enabled
- clean site_name
- repo_url/repo_name if they can be inferred safely from existing repo metadata; otherwise leave them out
- top navigation and/or section navigation as appropriate
- readable markdown extensions if useful
- support for tags if useful
- clean, maintainable nav

Do not assume unavailable plugins unless they are standard or clearly justified.
If you reference an optional plugin, add a note in the summary that it may need installation.

B. Better information architecture
Refine docs organization so it scales as the number of prompts/instructions grows.

Recommended structure pattern:
- `docs/index.md`
- `docs/copilot-cookbook/index.md`
- `docs/copilot-cookbook/prompts/index.md`
- `docs/copilot-cookbook/instructions/index.md`
- `docs/copilot-cookbook/templates/`
- `docs/copilot-cookbook/contributing.md`

If useful, add sub-groupings such as:
- prompts by category
- instructions by category
but only if justified by the repo contents

C. Improve landing pages
Upgrade all index pages so they are not just placeholders.

Expectations:
1. Home page:
   - clearly explains what the docs are
   - explains prompts vs instructions
   - links to major sections
   - gives a quick start

2. Copilot Cookbook overview:
   - explains how this repo uses `.github/prompts/` and `.github/instructions/`
   - explains how developers should use these assets with Copilot
   - includes a "start here" section
   - includes a section on reviewing AI-generated output

3. Prompts index:
   - group/list all prompt docs
   - add 1–2 sentence summaries per prompt page
   - optionally categorize by use case such as refactoring, debugging, generation, review, documentation, etc.

4. Instructions index:
   - group/list all instruction/rules docs
   - summarize what each governs
   - explain how instructions constrain or shape Copilot output

D. Improve page consistency
For each existing prompt page:
- normalize headings and structure
- improve intros
- improve scenario realism
- improve prompt examples
- add links to related instruction pages
- add tags/frontmatter if helpful

For each existing instruction/rules page:
- normalize headings and structure
- better summarize key guidance
- clarify developer implications
- add links to related prompts
- add tags/frontmatter if helpful

E. Add reusable templates
Create:
- `docs/copilot-cookbook/templates/prompt-template.md`
- `docs/copilot-cookbook/templates/instruction-template.md`

These should be clean authoring templates for documenting future assets.
They should include:
- recommended headings
- short writing guidance comments
- placeholders for source path, purpose, scenarios, examples, related links, and notes

F. Add contribution guidance
Create:
- `docs/copilot-cookbook/contributing.md`

This page should explain:
- how to add docs for a new `.github/prompts/*.md` file
- how to add docs for a new `.github/instructions/*.md` file
- naming conventions
- page structure expectations
- keeping summaries grounded in actual source file content
- updating navigation
- reviewing generated docs before publishing

G. Improve cross-linking
- Prompt pages should link to relevant instruction pages where applicable
- Instruction pages should link to related prompts where applicable
- Index pages should link to every generated child page
- Add “Related content” sections where useful

H. Optional metadata/frontmatter
If helpful for Material for MkDocs and the current content set, add YAML frontmatter to pages with fields like:
- title
- description
- tags

Only do this if it improves organization and consistency.
Do not add noisy metadata.

I. Content quality improvements
- Tighten weak prose
- Remove duplication
- Keep examples practical
- Avoid generic filler
- Make the docs read like a real internal engineering reference

J. Implementation safety
- Do not destroy good existing content
- Prefer incremental edits over wholesale rewrites
- Keep filenames stable where possible
- If renaming files improves clarity, update all links/nav references accordingly

Suggested `mkdocs.yml` direction:
Use Material for MkDocs with a clean setup suitable for internal technical docs.
Potentially include:
- theme:
    name: material
- plugins:
    - search
- markdown_extensions that improve readability
- nav grouped by section
- optional features only if they clearly improve usability

Do not assume advanced plugins are installed unless you also clearly note that requirement in the final summary.

At the top of your response:
- Provide a short “second-pass upgrade plan” comment block before making changes

After making changes:
Provide a concise implementation summary with:
1. files updated
2. files created
3. major improvements made
4. assumptions made
5. any dependencies introduced, such as `mkdocs-material`
6. how to preview locally
7. any recommended next third-pass enhancements

Quality bar:
- This should feel like a polished v2 of the docs site
- Strong internal engineering docs quality
- Scalable for many future prompt/instruction pages
- Clear enough that another developer can maintain it

Now inspect the existing repo and documentation, then implement this second-pass upgrade.