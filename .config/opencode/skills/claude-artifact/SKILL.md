---
name: Create Claude Artifact
description: Generate a single-file HTML artifact presenting a project
---

# Create Claude Artifact

Survey the current project and produce one self-contained HTML page that
presents it: what it is, how it is built, and how it fits together.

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

* Write to `claude-artifact.html` in the project root unless the user names
  a path.
* Report the written path when done.
* Mention adding the file to `.gitignore` when it should not be tracked.
