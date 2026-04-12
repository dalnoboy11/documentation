# CLAUDE.md

This file provides guidance for AI assistants working in the HACS documentation repository.

## Repository Overview

This is the documentation site for **HACS (Home Assistant Community Store)**, published at https://hacs.xyz. It is built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) and hosted on Cloudflare Pages.

---

## Tech Stack

- **Static site generator**: [MkDocs](https://www.mkdocs.org/) with [Material theme](https://squidfunk.github.io/mkdocs-material/)
- **Python version**: 3.13 (see `.python-version`)
- **Key dependencies** (`requirements.txt`):
  - `mkdocs-material[imaging]==9.7.0`
  - `mkdocs-macros-plugin==1.5.0`
- **Linting**: [codespell](https://github.com/codespell-project/codespell) via pre-commit
- **CI**: GitHub Actions (`.github/workflows/actions.yml`) — runs lint then build on PRs and pushes to `main`

---

## Development Workflow

### Setup

```bash
scripts/setup        # Installs system dep (libcairo2) + pip deps from requirements.txt
```

### Local Preview

```bash
scripts/develop      # Runs: mkdocs serve  →  http://localhost:8000 (auto-reloads)
```

### Build

```bash
scripts/build        # Runs: mkdocs build  →  output in build/
```

### Devcontainer

The repo ships a `.devcontainer.json` using `mcr.microsoft.com/devcontainers/python:3.13`. Opening in VS Code will prompt to reopen in container; `scripts/setup` runs automatically on creation.

---

## Repository Structure

```
.
├── mkdocs.yml                    # MkDocs config: theme, plugins, extensions, nav
├── requirements.txt              # Python dependencies
├── .python-version               # Python 3.13
├── .pre-commit-config.yaml       # codespell hook
├── .devcontainer.json            # VS Code devcontainer config
├── scripts/
│   ├── setup                     # Install deps
│   ├── develop                   # mkdocs serve
│   └── build                     # mkdocs build
├── source/                       # All site content (docs_dir in mkdocs.yml)
│   ├── index.md                  # Home page
│   ├── docs/
│   │   ├── use/                  # End-user documentation
│   │   ├── publish/              # Documentation for HACS content publishers
│   │   ├── contribute/           # Contributor/developer documentation
│   │   ├── faq/                  # Frequently asked questions
│   │   └── help/                 # Help & support
│   ├── assets/
│   │   ├── images/               # All images (logos, banners, screenshots)
│   │   │   └── screenshots/      # UI screenshots (dark/light pairs)
│   │   └── stylesheets/
│   │       └── extra.css         # Custom CSS
│   ├── includes/
│   │   └── abbreviations.md      # Auto-appended abbreviation definitions
│   ├── overrides/                # MkDocs Material theme HTML overrides
│   │   ├── 404.html
│   │   ├── partials/             # header, footer, content partials
│   │   └── templates/            # home.html
│   ├── hooks/
│   │   ├── shortcodes.py         # Custom <!-- hacs:... --> shortcode handler
│   │   └── html_tag_modifier.py  # Adds target="_blank" to external links; lazy-loads images
│   └── macros.py                 # Jinja2 macros for UI string lookups
└── .github/
    ├── workflows/actions.yml     # CI: lint + build
    ├── dependabot.yml            # Auto-update pip (daily) and Actions (weekly)
    └── ISSUE_TEMPLATE/config.yml
```

---

## Content Conventions

### Page Frontmatter

Every page must begin with a YAML frontmatter block:

```yaml
---
title: Page Title (shown in sidebar and browser tab)
description: "A brief summary of the page content"
---
```

### Navigation

The full site navigation is declared in `mkdocs.yml` under the `nav:` key. When creating a new page, add it to the appropriate section in `nav:`.

### Adding New Pages

1. Create a `.md` file under `source/docs/<section>/`.
2. Add the frontmatter block (title + description).
3. Register it in `nav:` in `mkdocs.yml`.

### Internal Links

Use relative-to-docs paths (absolute from `source/`):

```markdown
[Config Flow](/docs/contribute/backend.md)
```

### External Links

Use the full URL:

```markdown
[MkDocs Material](https://squidfunk.github.io/mkdocs-material/)
```

### Referencing Images

Use paths relative to `source/`:

```markdown
![alt text](/assets/images/filename.png)
```

External links automatically get `target="_blank" rel="noopener"` and images get `loading="lazy"` via the `html_tag_modifier` hook.

---

## Screenshots

- **Resolution**: 1440×900 pixels fullscreen
- **Format**: PNG
- **Themes**: Always provide both dark and light variants
- **Location**: `source/assets/images/screenshots/<feature>/`
- **Naming**: `light.png` / `dark.png` using lowercase with underscores

Example:
```
source/assets/images/screenshots/core/config_flow/init/dark.png
source/assets/images/screenshots/core/config_flow/init/light.png
```

---

## Custom Macros (`source/macros.py`)

Uses `mkdocs-macros-plugin`. On first run, translations are fetched from the HACS and Home Assistant frontends and cached in `.cache/translations/`.

### Available macros (use in `.md` files as Jinja2 expressions):

```jinja
{{ hacsui("some.translation.key") }}     # Lookup key from HACS frontend translations
{{ coreui("some.translation.key") }}     # Lookup key from HA core frontend translations
```

If a key is not found, the macro raises a `ValueError` — this will fail the build. Always verify translation keys exist before using them.

---

## Custom Shortcodes (`source/hooks/shortcodes.py`)

HTML comment syntax, processed during page rendering:

```html
<!-- hacs:my <redirect_slug> title="Link Label" -->
```

Renders a My Home Assistant redirect link. Example:

```html
<!-- hacs:my hacs title="Open HACS" -->
```

Produces:
```html
<a href='https://my.home-assistant.io/redirect/hacs/' target='_blank' rel='noreferrer noopener'>Open HACS</a>
```

---

## Abbreviations (`source/includes/abbreviations.md`)

This file is auto-appended to every page via the `pymdownx.snippets` extension. It defines abbreviations like:

- `HACS` → Home Assistant Community Store
- `Integrations` → previously called "custom components"

Add new global abbreviations here.

---

## Linting

Pre-commit runs `codespell` with these settings:
- Ignores the word `hass` (Home Assistant abbreviation)
- Skips `yarn.lock` and `.yarn/*`

Run manually:
```bash
pre-commit run --all-files
```

---

## CI Pipeline

Defined in `.github/workflows/actions.yml`:

1. **lint** job: runs `pre-commit` (codespell)
2. **build** job (depends on lint): runs `scripts/setup` then `scripts/build`

Both jobs trigger on PRs to `main`/`next` and pushes to `main`.

---

## Branches

- `main` — production branch, deployed to https://hacs.xyz
- `next` — staging/pre-release branch

All documentation contributions should target `next` unless it is a critical fix to `main`.

---

## Key Constraints

- **Do not** add pages to `source/docs/` without registering them in `mkdocs.yml` nav (the build uses `strict: true` and will warn on omitted/not-found files).
- **Do not** use absolute URLs for internal links — use docs-relative paths.
- **Always** provide both `dark.png` and `light.png` variants for screenshots.
- **Always** include `title` and `description` frontmatter on every page.
- Translation macro keys must exist in the fetched JSON — verify before use.
- The `mkdocs.yml` `strict: true` setting causes builds to fail on link/anchor warnings.
