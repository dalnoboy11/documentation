# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

This is the source for the HACS (Home Assistant Community Store) documentation site published at https://hacs.xyz. It is a **MkDocs** project using the **Material for MkDocs** theme. Note that this repo contains *only documentation* — the HACS code itself lives in the separate `hacs/integration` repository.

## Commands

Setup installs the system dependency `libcairo2` (needed by the `social`/`imaging` plugins for card generation) and the Python requirements:

```bash
scripts/setup      # apt install libcairo2 + pip install -r requirements.txt
scripts/develop    # mkdocs serve — live-reload local preview
scripts/build      # mkdocs build — produces the static site in build/
```

Linting is run via pre-commit (this is the `lint` job in CI, and it must pass before the build job runs):

```bash
pre-commit run --all-files   # codespell spell-check (ignores the word "hass")
```

There is no test suite. `python -m 3.13` is the pinned runtime (`.python-version` / `runtime.txt`). `scripts/compress_images.py` is a one-off helper to optimize PNGs under `source/assets/images`.

## Build is strict — this matters

`mkdocs.yml` sets `strict: true` with link, anchor, and nav validation all set to `warn`/error. **A broken internal link, a missing anchor, an undefined macro, or a file missing from the `nav` will fail `scripts/build` (and CI).** When adding or moving pages you must update the `nav:` list in `mkdocs.yml`; new pages that should not appear in nav must be added to `not_in_nav`. Use links relative to the docs (`docs/...`) rather than absolute paths.

## Content structure

All site content lives under `source/` (set as `docs_dir`). Top-level documentation sections under `source/docs/` mirror the nav tabs:

- `use/` — end-user guide (download, configuration, repository types, entities, troubleshooting)
- `publish/` — guide for authors publishing custom elements (per repository type: integration, plugin, theme, template, etc.)
- `contribute/` — contributor docs (backend, frontend, devcontainer, translation)
- `faq/` and `help/`

Pages are Markdown with YAML frontmatter (`id`, `title`, `description`). Redirects for old/moved URLs are maintained in `source/_redirects` (Cloudflare Pages format) — add an entry here when you rename or move a page rather than breaking inbound links.

## Custom MkDocs extensions (read before editing content)

This project relies on three custom mechanisms wired up in `mkdocs.yml`. When writing docs you will encounter and should reuse them:

1. **Translation macros** (`source/macros.py`, via `mkdocs-macros-plugin`): `{{ hacsui('key') }}` and `{{ coreui('key') }}` inline the *actual* UI strings pulled live from the HACS frontend and Home Assistant frontend translation files (cached in `.cache/translations/`). This keeps the docs in sync with the real UI. `on_undefined: strict` means an unknown translation key raises and fails the build. Build requires network access on a cold cache to fetch these.

2. **`hacs:my` shortcode** (`source/hooks/shortcodes.py`): the HTML-comment form `<!-- hacs:my <redirect> title="..." -->` expands to a My Home Assistant deep link (`https://my.home-assistant.io/redirect/<redirect>/`). Titles routinely embed the translation macros above so the link text matches the live UI.

3. **HTML tag modifier hook** (`source/hooks/html_tag_modifier.py`): automatically adds `target="_blank" rel="noopener"` to external links and `loading="lazy"` to images during the build — do not add these attributes manually.

Abbreviations auto-appended to every page live in `source/includes/abbreviations.md`. Theme customizations (header/footer/404/home) are in `source/overrides/`.

## Conventions

- Spelling is enforced by codespell; the word "hass" is intentionally allowed.
- Branches: `main` is production; `next` is the staging/preview branch (Cloudflare Pages default `remote_branch`). PRs target `main` or `next`.
- Dependencies are kept current automatically by Dependabot — most commits in history are version bumps of the mkdocs plugins.
