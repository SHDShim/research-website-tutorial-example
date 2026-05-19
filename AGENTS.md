# AGENTS.md

## Project Scope

This repository is a tutorial-ready template for a personal academic research
website. Keep the site anonymous by default and avoid adding identifying names,
institutions, domains, photographs, or CV files unless the user explicitly asks.

## Content Model

- Treat `_data/profile.yml` as the main source of truth.
- Keep the public site as a single page unless the user requests additional
  pages.
- Use concise academic wording suitable for a CV-style profile.
- Preserve sections for bio, research interests, projects, publications,
  conference abstracts, and GitHub software.

## Development

- The site uses Jekyll for GitHub Pages compatibility.
- Keep dependencies minimal.
- Do not edit generated files in `_site`.
- Run `bundle exec jekyll build` after structural changes when possible.

## Repository-Local Skills

- Keep tutorial skills in `skills/*/SKILL.md`.
- Skills must be generic and must not include personal names, institution names,
  private URLs, credentials, or machine-specific paths.
- Review skills for privacy before presenting this repository as a public
  tutorial template.
