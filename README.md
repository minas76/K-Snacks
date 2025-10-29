# K-Snacks — Shopify theme (mirrored to shopify_theme_373 structure)

This folder contains the K‑Snacks Shopify theme adapted into the repository structure used by the tutorial repo `shopify_theme_373`.

Contents:
- `assets/` — branding CSS
- `layout/` — `theme.liquid`
- `sections/` — homepage sections (hero, about, store-info, newsletter)
- `snippets/` — navigation and footer
- `config/` — `settings_schema.json` for theme settings
- `templates/` — `index.json` homepage template
- `docs/` — style guide

You can upload this folder as a theme zip to your Shopify store, or run the Shopify CLI in this directory:

```bash
# from this directory
shopify auth login
shopify theme dev --store k-snacks-7639.myshopify.com
```

Repository adapted from `kaw393939/shopify_theme_373` and rebranded for the K‑Snacks project.
