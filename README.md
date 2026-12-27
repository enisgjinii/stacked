# STACKED Shopify Theme

A custom, high-performance Shopify theme powering the STACKED storefront. Tailored for modern e-commerce with advanced components, modular sections, and integration-ready for custom apps like the 3D STACKED Configurator.

---

## 🚀 Features & Custom Sections

This theme contains numerous custom enhancements beyond standard Shopify templates:

- **Enhanced Media:** Shoppable videos (`ss-shoppable-video.liquid`), lookbook galleries, and interactive hotspots.
- **Dynamic UI:** Marquees, typewriters (`ss-typewriter.liquid`), scroll-based animations, and custom preloaders.
- **Conversion Tools:** Upsells (`ss-upsell-4.liquid`), delivery timers, countdowns, cart protection, and trust badges.
- **Rich Experiences:** Embedded music player, custom product editorials, and interactive collection filters.

---

## 🛠 Prerequisites

To develop and test this theme locally, you will need the Shopify CLI installed:

- [Ruby & Node.js](https://shopify.dev/docs/themes/tools/cli#requirements) environments.
- [Shopify CLI](https://shopify.dev/docs/themes/tools/cli/install) installed globally.

Ensure you are authenticated with the STACKED Shopify store:
```bash
shopify auth login
```

---

## 💻 Local Development

Work locally with a live-reloading preview mapped to your store's data:

### 1. Start the Dev Server
```bash
shopify theme dev
```
> This creates a temporary development theme on the Shopify store and provides a local URL (usually `http://localhost:9292`) where you can preview your changes with hot-reloading.

### 2. Pulling Live Changes
If merchants or other developers have made changes in the live theme editor, you should pull the latest `settings_data.json` and JSON templates:
```bash
shopify theme pull
```

---

## 📂 Theme Architecture

The directory structure follows standard Shopify OS 2.0 conventions:

- `assets/` - CSS (`critical.css`), global JavaScript, and static fonts/images.
- `blocks/` - Reusable app blocks including AI-generated specific blocks (`ai_gen_block_*.liquid`).
- `config/` - Storefront configuration schemas (`settings_schema.json`) and active settings (`settings_data.json`).
- `layout/` - Master layout files (`theme.liquid`, `password.liquid`).
- `locales/` - Translation and language JSON files.
- `sections/` - Core UI sections. Note the `ss-*` prefixed files which represent custom/premium section extensions (sliders, hotspots, trust badges, headers).
- `snippets/` - Granular Liquid includes (e.g., `cart-protection.liquid`, `seo-schema.liquid`, `product-scripts.liquid`).
- `templates/` - JSON configurations outlining the layout of specific pages (product, collection, cart, 404, etc.).

---

## 🚢 Deployment & Publishing

When you are ready to push your local changes to a remote theme:

### Push to an unpublished theme
To update an existing draft theme or create a new one:
```bash
shopify theme push
```
*(You will be prompted to select the target theme or create a new branch/theme.)*

### Publish to live
Once validated, you can publish a theme to be the live storefront:
```bash
shopify theme publish
```

---

## 🔗 Extensibility Notes

- **Configurator Integration:** This theme interfaces with the custom app `stacked-configurator`. Do not overwrite or remove `cart-count.liquid` or `product-scripts.liquid` without checking compatibility with the configurator payload.
- **CSS Strategy:** Core structural CSS is housed in `critical.css` to hit faster initial paints. Avoid dumping large utility classes directly into `theme.liquid`.
- **AI Blocks:** `ai_gen_block_*.liquid` are generated blocks. Standardize naming if moving these blocks into permanent production use.

---

## 🐛 Troubleshooting

**Preview not updating?**
- Restart the local server (`shopify theme dev`).
- Ensure no hard-cached `assets` are conflicting with Shopify's CDN caching. Append version filters (`?v={{ 'now' | date: '%s' }}`) to asset URLs during heavy styling phases.

**Git Conflicts in Templates?**
- Conflicts often occur in `.json` templates if a merchant changes the live store via the Theme Editor while a developer works locally. Always run `shopify theme pull` and coordinate before editing heavily used JSON templates.

---

## Author & maintainer

**Enis Gjini** — Full-Stack Engineer & founder of [ANEN Builds](https://anenbuilds.com)  
Kosovo · Available worldwide

I build software for products that don't fit into templates — real-time 3D configurators, custom commerce platforms, business software and AI-powered tools — from the first interface to the infrastructure behind it.

**STACKED Shopify Theme** is part of my project portfolio. See [AUTHOR.md](AUTHOR.md) for my full profile.

[GitHub](https://github.com/enisgjinii) · [Portfolio](https://enis-gjini.framer.website/) · [ANEN Builds](https://anenbuilds.com) · [LinkedIn](https://linkedin.com/in/enisgjinii) · [hello@enis.dev](mailto:hello@enis.dev)
