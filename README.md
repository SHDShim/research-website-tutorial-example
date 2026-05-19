# Personal Academic Website Template

This repository is a tutorial-ready Jekyll template for a personal academic
research website. It is designed for researchers who want a concise,
CV-oriented single-page site on GitHub Pages.

## Structure

Most content lives in `_data/profile.yml`. The page layout in `index.md`
renders the following sections:

- short bio
- research interests
- research projects
- selected publications
- conference abstracts
- GitHub software links

Key files:

- `_data/profile.yml`: editable profile, CV, publication, and software data
- `index.md`: single-page template
- `_layouts/default.html`: shared HTML shell and navigation
- `styles.css`: shared site styling
- `skills/*/SKILL.md`: tutorial skills for common Codex website workflows

## Local development (Jekyll)

1. Install dependencies:
   - `bundle install`
2. Serve the site locally:
   - `bundle exec jekyll serve`
3. Open:
   - `http://127.0.0.1:4000`

## Content maintenance

- Edit `_data/profile.yml` for routine updates.
- Keep publication and abstract citations in a consistent academic style.
- Replace placeholder URLs with real DOI, ORCID, Google Scholar, and GitHub
  links when preparing the public version.

## Tutorial Skills

The `skills/` directory contains anonymized Codex skill examples:

- `preview-website`: build, serve, and verify the local Jekyll site
- `add-news`: add public-facing website updates when a news section is needed
