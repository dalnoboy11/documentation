# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the documentation site for [HACS (Home Assistant Community Store)](https://hacs.xyz), built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/). All content lives in `source/` and the site is published to `build/` on CI.

## Commands

```bash
scripts/setup    # Install dependencies (also installs libcairo2 system dep for image plugin)
scripts/develop  # Serve locally with live reload at http://127.0.0.1:8000
scripts/build    # Build static site to build/
```

Lint (spell-check via codespell):
```bash
pre-commit run --all-files
```

## Architecture

### Content (`source/docs/`)

Markdown pages under `source/` with navigation defined entirely in `mkdocs.yml` under the `nav:` key. The `not_in_nav` list excludes shared files (includes, glossary, screenshot README) from nav validation.

Main content sections:
- `docs/use/` — end-user guides (download, configure, repositories, troubleshooting)
- `docs/publish/` — guide for HACS repository authors
- `docs/contribute/` — contributor docs
- `docs/faq/` and `docs/help/` — support content

### Custom Python Hooks (`source/hooks/`)

Two MkDocs hooks registered in `mkdocs.yml`:

- **`shortcodes.py`** — processes `<!-- hacs:tag ... -->` comments in Markdown. Currently supports `<!-- hacs:my <redirect> title="..." -->` which emits a Home Assistant My link (`https://my.home-assistant.io/redirect/<redirect>/`).
- **`html_tag_modifier.py`** — post-processes rendered HTML to add `target="_blank" rel="noopener"` to external links and `loading="lazy"` to all images.

### Macros (`source/macros.py`)

MkDocs Macros plugin module providing two Jinja2 macros usable in any Markdown page:
- `{{ hacsui("translation.key") }}` — fetches translated UI strings from the HACS frontend repo
- `{{ coreui("translation.key") }}` — fetches translated UI strings from the Home Assistant core frontend

Translation files are fetched from GitHub on first run and cached in `.cache/translations/`. Delete this directory to force a refresh.

### Key Configuration

- `mkdocs.yml` `strict: true` — broken links and missing anchors fail the build
- Link validation is configured to warn (not fail) on unrecognized links and anchors, but `not_found` links fail
- `source/includes/abbreviations.md` — global abbreviations auto-appended to every page via `pymdownx.snippets`
- Python version pinned in `.python-version`

## Deployment

CI (`.github/workflows/actions.yml`) runs lint then build on PRs to `main`/`next` and pushes to `main`. Deployment to Cloudflare Pages uses env vars `SITE_URL`/`CF_PAGES_URL` and `CF_PAGES_BRANCH` (defaults to `next` branch for the remote).
