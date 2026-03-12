# Project Guidelines

## Architecture
- This repository is a Shopify OS 2.0 theme with the standard split across `layout`, `templates`, `sections`, `snippets`, `assets`, and `config`.
- Prefer section-level changes in `sections/*.liquid` and shared rendering/helpers in `snippets/*.liquid`.
- Treat `sections/header-group.json` and `sections/footer-group.json` as editor-managed structure files.

## Build and Test
- Authenticate Shopify CLI before theme work: `shopify auth login`
- Run local theme development: `shopify theme dev`
- Pull remote editor changes before major edits: `shopify theme pull`
- Push changes to a draft theme: `shopify theme push`
- Publish only after validation: `shopify theme publish`

## Code Style
- Preserve Liquid and JSON formatting used in neighboring files.
- Keep edits scoped and avoid broad reformatting of templates or settings files.
- Use reusable snippets for repeated logic instead of duplicating Liquid across sections.

## Conventions
- Do not remove or break configurator-coupled files: `sections/configurator-iframe.liquid`, `snippets/cart-count.liquid`, and `snippets/product-scripts.liquid`.
- Prefer changing section behavior through schema/settings when possible, not hard-coded values.
- Expect frequent merge conflicts in `config/settings_data.json` and JSON templates when merchants edit in Shopify admin; pull first and reconcile carefully.
- Keep performance-sensitive styles in `assets/critical.css` strategy rather than inlining large CSS blocks in `layout/theme.liquid`.
