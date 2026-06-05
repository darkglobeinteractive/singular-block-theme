# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build Commands

```bash
npm run watch        # Development mode with file watching
npm run build-dev    # One-time development build
npm run build-prod   # Production build (minified)
```

Webpack outputs to `assets/` — three bundles: `public.min.js`, `defer.min.js`, and `admin.min.js`, plus their corresponding CSS files. The `assets/` directory is git-ignored; always run a build after pulling changes.

## Architecture Overview

This is a classic (non-FSE/block-template) WordPress theme that uses ACF Pro for custom blocks and Webpack for asset bundling. PHP templates handle the page structure; Webpack compiles SCSS and JS from `src/` into `assets/`.

### Asset Pipeline

**Entry points** (`webpack.config.js`):
- `public` — main frontend bundle: `src/scss/public.scss` + `src/js/global.js` + block/pattern JS
- `defer` — deferred JS only: Modaal and Accessible Slick (loaded with `strategy: defer` in WP)
- `admin` — backend bundle: `src/scss/admin.scss` + `src/js/acf-api.js`

**SCSS structure** (`src/scss/`):
- `utility/` — `_globals.scss`, `_mixins.scss`, `_functions.scss` (imported first into every bundle)
- `public/` — component-level partials (buttons, menus, banners, color-palette, etc.)
- `admin/` — wp-editor and admin styles
- `animations/` — GSAP animation styles (disabled by default; enable in `webpack.config.js`)

### Custom ACF Blocks (`blocks/`)

Each block lives in its own subdirectory containing:
- `block.json` — block registration metadata (name uses `acf/` prefix)
- `[block-name].php` — ACF render template
- `[block-name].scss` — block-specific styles

Blocks are registered in `blocks/blocks.php` via `register_block_type()`. Block category slugs (`client-full-width-blocks`, `client-pattern-blocks`) and titles must be updated per-client.

Shared block SCSS is imported from:
- `blocks/blocks-public.scss` → compiled into the `public` bundle
- `blocks/blocks-admin.scss` → compiled into the `admin` bundle

### PHP Structure

- `functions.php` — theme setup, script/style enqueueing, shared hooks; optional includes are commented out
- `inc/singular-functions.php` — reusable PHP helpers (see below)
- `inc/` — optional feature files; enable by uncommenting their `include()` in `functions.php`
- `templates/` — reusable PHP template partials (banners, pagination, post items, vcard, etc.)
- `block-patterns/` — block pattern registration and JS
- `acf-json/` — ACF field group JSON sync files; these must stay committed

### Key PHP Helpers (`inc/singular-functions.php`)

| Function | Purpose |
|---|---|
| `singular_assemble_link()` | Builds `<a>` tag from ACF link field object |
| `singular_attribute_builder()` | Assembles `class=` or `style=` attribute strings from arrays |
| `singular_color_palette_class()` | Maps hex color to WP editor color palette CSS class |
| `singular_debug()` | Dev-only debug output block for ACF fields |
| `singular_random_id()` | Generates random alphanumeric IDs for block instances |
| `singular_theme_filemtime()` | Returns file modification time for cache-busting enqueued assets |
| `singular_youtube_thumbnail()` | Extracts max-res thumbnail URL from YouTube oEmbed code |

### Bundled Libraries (`libs/`)

All third-party libraries are vendored locally — do not use CDN imports for these:
- **mmenu** (v9.3) — mobile navigation
- **Modaal** (v0.4.4) — accessible modal dialogs
- **Accessible Slick** (v1.0.1) — accessible carousel/slider
- **GSAP + ScrollTrigger** — animation (disabled by default; uncomment in `webpack.config.js` to enable)

jQuery is declared as an external (`window.jQuery`) — it comes from WordPress core, not the bundle.

### Optional Features

Several features are disabled by default and enabled by uncommenting lines:

- **Comments removal** — `inc/remove-comments.php` in `functions.php`
- **WYSIWYG customizations** — `inc/wysiwyg-customizations.php`
- **Shortcodes** — `inc/shortcodes.php`
- **Custom post admin columns** — `inc/custom-post-columns.php`
- **GSAP animations** — `src/scss/animations.scss` + `src/js/animations.js` in `webpack.config.js`
- **Counter Up** — `src/js/counterup.js` in `webpack.config.js` (requires GSAP)

### Required WordPress Plugins

- **Advanced Custom Fields PRO** — required; all custom blocks depend on it
- Filebird, Yoast SEO, ACF Content Analysis for Yoast SEO, Redirection, Wordfence (see README.md for setup notes)

### ACF JSON Sync

The `acf-json/` directory holds local copies of all ACF field group definitions. After editing field groups in the WordPress admin, the updated JSON files should be committed to keep the repo in sync.
