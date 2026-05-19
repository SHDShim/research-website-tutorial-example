---
name: add-news
description: Add a concise public update, announcement, or recent activity item to this academic research website while preserving privacy and the existing single-page content model.
---

# Add News

Use this skill when the user wants to add a short update, announcement, or
recent activity item to the personal academic website.

## Purpose

This skill is retained as a tutorial example for structured website updates.
The template is currently a CV-style single-page site, so news items should be
added only when the user asks for a news or updates section.

## Workflow

1. Ask whether the update should appear as a new visible section or as part of an
   existing section such as projects, abstracts, or software.
2. Keep wording concise and academic.
3. Avoid adding private information, unpublished sensitive details, internal
   meeting links, or names of collaborators unless the user explicitly provides
   public text.
4. Prefer editing `_data/profile.yml` for structured content.
5. If a new section is required, update both `index.md` and `styles.css` using
   the existing section patterns.
6. Build the site with:

   ```zsh
   bundle exec jekyll build
   ```

## Suggested News Fields

Use generic fields if a future `_data/news.yml` file is created:

```yaml
- date: 2026-05-19
  title: Brief update title
  summary: One or two sentences describing the public update.
  url: https://example.edu/
```

## Review Checklist

- No personal contact information beyond what the user asks to publish.
- No private group, student, grant, manuscript, or travel details.
- Dates use ISO format in data files when practical.
- External URLs are public and stable.
