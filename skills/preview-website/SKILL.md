---
name: preview-website
description: Build, serve, inspect, or verify this Jekyll-based academic research website locally, including checking expected single-page sections and reporting build or dependency issues.
---

# Preview Website

Use this skill when the user wants to build, serve, inspect, or verify the
personal academic website locally.

## Purpose

This skill supports a tutorial workflow for using Codex to manage a Jekyll-based
research website. It avoids personal or institution-specific assumptions.

## Workflow

1. Inspect the repository state with `git status --short`.
2. Build the site with:

   ```zsh
   bundle exec jekyll build
   ```

3. If the user wants an interactive preview, serve the site locally:

   ```zsh
   bundle exec jekyll serve --host 127.0.0.1 --port 4000
   ```

4. Verify the rendered page at `http://127.0.0.1:4000`.
5. Check that the page includes the expected sections:
   - bio
   - research interests
   - research projects
   - publications
   - conference abstracts
   - software links

## Review Checklist

- Do not edit generated files in `_site`.
- Keep the site anonymous unless the user explicitly provides public details.
- Confirm that links, section anchors, and stylesheet references render
  correctly.
- Report build or dependency issues with the exact command that failed.
