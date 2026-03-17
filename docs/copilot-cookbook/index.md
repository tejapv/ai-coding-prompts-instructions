# Copilot Cookbook Overview

This cookbook/reference explains how to use the repository's Copilot assets as a practical working system.

## What this is

This documentation set translates source assets in `.github/` into developer-facing usage pages:
- `.github/prompts/` and `.github/setup-assistant.md` as task-oriented prompt workflows
- `.github/rules/` as instruction/rules references that guide style, quality, and constraints
- `.github` reference guides that explain customization and operating model

## Intended audience

Developers using GitHub Copilot while editing this repository's prompt/rules kit or applying the kit in downstream projects.

## How to use this site

1. Start with a task in the Prompts section.
2. Open related Rules pages to apply constraints and standards.
3. Use References when customizing placeholders (for example `{{LANGUAGE}}` and `{{FRAMEWORK}}`).
4. Reuse Templates when documenting newly added prompt or rule files.

## Prompt vs instruction/rule in this repo

- A prompt is a task workflow you invoke in Copilot Chat (for example bug fixing, refactoring, migration).
- An instruction/rules file defines constraints, conventions, and quality expectations that shape Copilot output across tasks.

Both are designed to work together: prompts drive the work, rules constrain and refine the result.
