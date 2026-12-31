---
name: Create Artifact
description: Generate a single-file HTML artifact presenting a project
---

# Create Artifact

Survey the current project and produce one self-contained HTML page that
presents it: what it is, how it is built, and how it fits together. These
pages are called project artifacts.

## Action

Decide between three actions:

* **Create new** — write a fresh artifact alongside any that already exist.
* **Update existing** — revise the current artifact in place, keeping its
  sections and structure.
* **Replace existing** — overwrite the current artifact from scratch.

When the request already states which one, do it without asking.

Otherwise ask, worded exactly as written here:

> Create a new project artifact, update the existing one, or replace it?

Rules:

* Treat the action as stated only when the request names it: "create a new
  artifact", "update the artifact", "replace it", "regenerate it from
  scratch". The skill's own name is not a statement of intent; a bare
  invocation with no further instruction still gets the question.
* Ask when the wording is ambiguous or could mean more than one action.
* Never reword the question to reflect what is already on disk, and ask
  even when the project has no artifact yet.
* Wait for the answer. Do not survey or write before it arrives.
* When nothing exists yet, update and replace both fall back to creating
  the first artifact, silently and without asking.

## Survey

Read before writing anything:

* README and other top-level documentation.
* Package manifests and lockfiles to identify the stack and dependencies.
* Entry points, then follow imports to find the real module boundaries.
* Directory layout, ignoring vendored and generated paths.
* Configuration files for build, test, lint, and deployment.
* Recent commits for the current direction of the project.

## Grounding

* Describe only what exists in the repository.
* Never invent features, modules, roadmap items, or metrics.
* Omit a section when the repository has no material for it.
* Do not describe intent the code does not support.
* Quote command names and paths exactly as they appear in the project.

## Artifact Rules

* One `.html` file, no build step, no bundler.
* Inline all CSS and JavaScript in `<style>` and `<script>` tags.
* No network requests: no CDN scripts, web fonts, or remote images.
* Use a system font stack and inline SVG only.
* Must render correctly when opened directly from disk.
* Responsive, with a readable layout at narrow widths.

## Appearance

* Follow the system light and dark preference. Never add a theme toggle and
  never store a theme choice.
* Set `color-scheme: light dark` on `:root` so scrollbars, form fields, and
  other native controls match the active scheme.
* Declare every color once as a custom property on `:root` for light, then
  override those same properties inside
  `@media (prefers-color-scheme: dark)`.
* Both schemes need readable text contrast and visible borders; do not let
  dark mode fall back to pure black on pure white.
* Inline SVG must inherit color through `currentColor` rather than
  hard-coded fills.

## Content

* Overview: what the project is, in two or three sentences.
* Stack: languages, frameworks, and notable dependencies.
* Structure: directory tree with a short role for each significant path.
* Modules: the key units of the codebase and what each one does.
* Flows: the primary paths through the system, start to finish.
* Commands: how to build, test, run, and lint.

Make it navigable rather than a wall of text: a section navigation plus
collapsible detail for structure and module listings.

## Output

* Keep every artifact inside a `.artifacts/` folder in the project root.
  Create the folder when it is missing.
* Name the file after what the artifact covers, unless the user names a
  path: the project name for a whole-project artifact, or the subject's
  name when it covers one part of it such as a subsystem, a package, or a
  flow. Use lowercase kebab-case and the `.html` extension. Fall back to
  `project.html` only when nothing in the repository gives an identifiable
  name.
* On create new, add a numeric suffix when that name is taken, such as
  `overview-2.html`.
* On update or replace, act on the artifact already in `.artifacts/`. Ask
  which one when there is more than one.
* Keep the folder out of version control without touching tracked files:
  add `.artifacts/` to `.git/info/exclude` when it is not already ignored,
  rather than to `.gitignore`.
* Never stage or commit an artifact.
* Report the written path when done.
