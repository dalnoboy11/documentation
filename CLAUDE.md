# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

This repository is the source for the HACS (Home Assistant Community Store) documentation site published at https://hacs.xyz. It is a static site built with **MkDocs** using the **Material for MkDocs** theme. It documents the HACS integration but does *not* contain the HACS application code itself (that lives at https://github.com/hacs/integration).

## Commands

- `scripts/setup` — install system dependency `libcairo2` (needed by the `social`/`imaging` plugin) and the Python requirements. Run once per environment.
- `scripts/develop` — `mkdocs serve`; live-reloading local preview at http://127.0.0.1:8000.
- `scripts/build` — `mkdocs build`; outputs the static site to `build/`.
- `pre-commit run --all-files` — runs the only configured linter, **codespell** (spell-checking). This is what CI's lint job runs.

Python 3.13 is required (`.python-version` / `runtime.txt`). There is no test suite — `mkdocs build` with `strict: true` is the de facto correctness check, so a clean build is the bar to clear before pushing.

## CI and deployment

- `.github/workflows/actions.yml` runs on PRs to `main`/`next` and pushes to `main`: a **lint** job (pre-commit) followed by a **build** job (`scripts/setup` then `scripts/build`).
- The default working branch for the site is `next` (see `remote_branch` in `mkdocs.yml`), and deployment is handled by **Cloudflare Pages** (the config reads `CF_PAGES_URL`/`CF_PAGES_BRANCH` env vars). Do not expect a GitHub Pages deploy step in this repo.

## Architecture and key conventions

Everything authored lives under `source/` (`docs_dir: source`, `site_dir: build`). `mkdocs.yml` is the single source of truth for site config, enabled extensions, and — importantly — the **`nav:` tree is hand-maintained**. New pages will not appear in navigation unless added to `nav:`. The top-level sections are **Use**, **Publish**, **Contribute**, **FAQ**, and **Help**, mirroring the directory layout under `source/docs/`.

`strict: true` plus the `validation:` block means broken internal links, missing anchors, and pages missing from nav will **fail the build**, not just warn in practice. Use relative links between docs. Files intentionally excluded from nav are listed under `not_in_nav` (e.g. `includes/*`, `glossary.md`).

The build extends MkDocs in three custom ways, all wired up in `mkdocs.yml`:

1. **Macros plugin** (`source/macros.py`, `include_dir: source/includes`) exposes two Jinja macros usable inside Markdown: `hacsui("key")` and `coreui("key")`. These resolve UI strings from the live HACS frontend and Home Assistant frontend `en.json` translation files, which are downloaded into `.cache/translations/` on first build. `on_undefined: strict` means an unknown translation key raises and **fails the build** — keys must exist upstream.

2. **Hooks** (`source/hooks/`):
   - `shortcodes.py` implements an `on_page_markdown` shortcode syntax `<!-- hacs:my <redirect> title="..." -->` that expands into a my.home-assistant.io redirect link. Adding new shortcodes means extending the `tag` dispatch in this file.
   - `html_tag_modifier.py` is a Markdown tree processor that forces external links to open in a new tab (`target="_blank"` + `rel="noopener"`) and adds `loading="lazy"` to images.

3. **Theme overrides** (`source/overrides/`, `custom_dir`) override Material partials (`header.html`, `footer.html`, `content.html`), the `home.html` template, and the 404 page.

Common shortcode/macro pattern seen throughout the docs, combining a `coreui` translation with a `my` link:
```markdown
In Home Assistant, go to <!-- hacs:my integrations title="**{{coreui('panel.config')}}** > **{{coreui('ui.panel.config.dashboard.devices.main')}}**" -->.
```

Other moving parts:
- `source/_redirects` is the Cloudflare Pages redirects file — update it (not server config) when moving or renaming pages so old URLs keep working.
- `source/includes/abbreviations.md` is auto-appended to every page (via `pymdownx.snippets`) to provide `*[ABBR]: definition` tooltips. Add site-wide abbreviations here.
- `scripts/compress_images.py` is a one-off helper to PNG-optimize images under `source/assets/images`; run it manually after adding screenshots.

## Conventions

- This is a documentation repo: changes are almost always Markdown content under `source/docs/`. When adding a page, also add it to `nav:` in `mkdocs.yml`.
- `codespell` ignores the word `hass` (Home Assistant shorthand); other misspellings will fail lint.
