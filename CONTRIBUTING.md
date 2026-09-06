# Contributing to Smart-ID Security Research

Developer-focused reference for the documentation site.

## Architecture

The site is built with VitePress and deployed to GitHub Pages via Actions. All content lives in markdown files under numbered section directories. The sidebar, nav, and build pipeline are configured in `docs/.vitepress/config.ts`.

### Key Design Decisions

- **Local search** (no third-party search API)
- **Clean URLs** enabled (`cleanUrls: true`)
- **Auto-generated sidebar** via `vitepress-sidebar` — new files appear automatically
- **Line numbers** enabled on code blocks
- **Dual theme** — github-light/github-dark for code blocks

## Commands

All commands run from the **repository root**, not from `docs/`:

```bash
npm ci                  # First time setup (CI uses the same command)
npm run docs:dev        # Dev server at localhost:5173/smart-id-security-research/
npm run docs:build      # Production build -> docs/.vitepress/dist/
npm run docs:preview    # Preview production build locally
```

Node.js 22 or newer is required (`engines.node` in `package.json`); CI uses the version pinned in `.nvmrc`.

## Adding Content

1. Create a `.md` file in the appropriate section directory
2. Add YAML frontmatter at the top:

```markdown
---
title: Document Title
description: One-sentence summary for SEO and link previews
---
```

3. The sidebar auto-populates via `vitepress-sidebar`. No manual sidebar config needed.
4. Update the section's `index.md` with a link and one-line description of the new document.

### Section Index Files

Each numbered directory has an `index.md` that serves as its overview page. These are listed in the sidebar and should be kept current when files are added or removed. They should describe the nature of the section's content and link to each document with a one-sentence summary.

## Sidebar Auto-Generation

`vitepress-sidebar` scans the `docs/` directory. Settings in `docs/.vitepress/config.ts`:

- `collapsed: false` — all sections expanded by default
- `capitalizeFirst: true` — titles derived from filenames get capitalization
- `includeRootIndexFile: true` — section `index.md` files appear in sidebar
- `useTitleFromFrontmatter: true` — frontmatter `title` overrides filename-derived title

Files appear in alphabetical order within each section. The `01-` through `07-` prefixes on directories ensure correct ordering.

## Internal Linking

Use relative paths to the `.md` file, matching the rest of the docs:

```markdown
[Good link](../01-core-research/smartid-security-analysis.md)
```

VitePress resolves those links and `cleanUrls: true` strips `.html` from the generated URLs.

## Frontmatter Conventions

| Field | Purpose | Required |
|-------|---------|----------|
| `title` | Page title in sidebar and `<title>` tag | Recommended |
| `description` | SEO description and link preview snippet | Recommended |
| `layout: home` | Only on `index.md` (the root landing page) | Special case only |

Without frontmatter, the sidebar derives titles from the first `#` heading in the document.

## Deployment Pipeline

`.github/workflows/deploy.yml` runs on pushes to `master`, pull requests targeting `master`, and `workflow_dispatch`:

1. Checkout (full history for `lastUpdated` timestamps)
2. Node.js setup using the version in `.nvmrc`, with npm caching
3. `npm ci --no-audit --no-fund`
4. `npm run docs:build`, with `VITEPRESS_BASE` populated from `actions/configure-pages` on non-PR builds
5. Build validation (`docs/.vitepress/dist/index.html` must exist)
6. Artifact upload of `docs/.vitepress/dist/` (non-PR builds only) and GitHub Pages deployment

Pull requests run the production build, including VitePress's dead-link check. Pushes to `master` update the live site automatically.

## Static Assets

Place images, favicons, and logos in `docs/public/`. They are copied to the site root under the configured base path:

- `docs/public/logo.svg` -> `/smart-id-security-research/logo.svg`
- `docs/public/favicon.ico` -> `/smart-id-security-research/favicon.ico`

The base path comes from `VITEPRESS_BASE` in CI (via `actions/configure-pages`), falling back to `/smart-id-security-research/` locally.

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| vitepress | ^1.6.0 | Static site generator |
| vitepress-sidebar | ^1.41.1 | Auto-generated sidebar from file structure |
| vue | ^3.5.43 | Runtime framework (VitePress dependency) |
| markdown-it-footnote | ^4.0.0 | Footnote support in markdown |
| typescript | ^5 | Type-checking for config files |
| @types/node | ^24 | Node type definitions |

`vite` is pinned to `^6.4.6` through `overrides` in `package.json` because VitePress 1.6.4 declares `vite: ^5` and would otherwise install vulnerable transitive Vite releases. Remove the override once VitePress declares support for Vite 6 within its own range.

Dependabot handles automated dependency updates using `.github/dependabot.yml` (weekly, grouped updates for the npm toolchain and GitHub Actions).
