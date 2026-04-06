# Shopify Store Tech Theme

Custom Shopify theme built on top of Dawn with a premium dark tech / cyberpunk visual direction.

This project was adapted from Dawn and heavily customized to present a more polished SaaS-inspired storefront with:

- dark glassmorphism surfaces
- cyan and purple accent system
- compact spacing and rounded UI
- custom homepage storytelling sections
- refined collection, product, cart, and search experiences

## Visual Direction

Core palette:

- Background: `#050505`
- Secondary background: `#090014`
- Accent cyan: `#00D4FF`
- Accent purple: `#7B61FF`
- Primary text: `#FFFFFF`
- Secondary text: `rgba(255,255,255,0.75)`

Primary design tokens and shared styling live in [assets/tech-premium.css](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/assets/tech-premium.css).

## Project Structure

This is still a Dawn-based Shopify theme, so the standard theme folders remain in place:

- [layout](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/layout): global theme shell and asset loading
- [templates](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/templates): JSON and Liquid templates
- [sections](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/sections): reusable Shopify sections
- [snippets](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/snippets): shared Liquid partials
- [assets](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/assets): CSS, JS, images, and icons
- [config](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/config): theme settings and schema
- [locales](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/locales): translations

## Key Custom Files

### Global theme shell

- [layout/theme.liquid](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/layout/theme.liquid)
  Loads the premium font stack, Dawn base assets, theme scripts, and custom theme styling.

### Main custom styling

- [assets/tech-premium.css](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/assets/tech-premium.css)
  Main premium UI layer. Contains:
  - design tokens
  - dark background system
  - glass surfaces
  - premium cards and buttons
  - collection/product/cart/search refinements
  - custom homepage section styling

### Custom homepage sections

- [sections/custom-hero-tech.liquid](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/sections/custom-hero-tech.liquid)
  Hero banner with premium messaging and CTA.

- [sections/custom-how-it-works-tech.liquid](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/sections/custom-how-it-works-tech.liquid)
  “How the system works” section focused on Shopify + backend architecture.

- [sections/custom-live-system-flow.liquid](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/sections/custom-live-system-flow.liquid)
  Additional storytelling / systems-oriented content block used for the homepage experience.

### Storefront areas with custom polish

- [sections/main-product.liquid](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/sections/main-product.liquid)
- [sections/main-collection-product-grid.liquid](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/sections/main-collection-product-grid.liquid)
- [sections/main-cart-items.liquid](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/sections/main-cart-items.liquid)
- [sections/main-cart-footer.liquid](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/sections/main-cart-footer.liquid)
- [snippets/header-search.liquid](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/snippets/header-search.liquid)
- [sections/predictive-search.liquid](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/sections/predictive-search.liquid)

## Development

### Requirements

- [Shopify CLI](https://shopify.dev/docs/themes/tools/cli)
- A Shopify store you can connect to for theme development

### Run locally

From the project root:

```bash
shopify theme dev
```

Useful commands:

```bash
shopify theme check
shopify theme pull
shopify theme push
```

## Styling Workflow

When updating the UI, start here first:

1. [assets/tech-premium.css](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/assets/tech-premium.css)
2. The related section or snippet markup
3. Dawn base CSS only if a default Dawn layer is leaking through

General rule for this project:

- keep one visual layer per component
- if a Dawn default layer conflicts, neutralize it instead of styling both
- preserve Shopify and Dawn functionality while replacing the default presentation

## Search, Cart, and Product Notes

The theme includes premium overrides for areas that commonly retain Dawn styling:

- predictive search overlay
- product form buttons
- cart page quantity controls
- cart drawer and cart notification
- collection and featured collection cards

Most of those refinements are handled in [assets/tech-premium.css](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/assets/tech-premium.css), while functionality remains in Dawn’s original Liquid and JS structure.

## Fonts

The theme loads:

- `Inter` for body text
- `Space Grotesk` for headings

These are configured in [layout/theme.liquid](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/layout/theme.liquid).

## Recommended Editing Approach

- Use Shopify section/snippet structure as the source of truth
- Prefer precise overrides over broad resets
- Preserve accessibility attributes and Dawn interactions
- Test changes in:
  - homepage
  - collection grid
  - product page
  - cart page
  - search overlay

## Origin

This project started from Shopify Dawn and was transformed into a custom premium storefront theme tailored to a dark tech / cyberpunk brand direction.

## License

See [LICENSE.md](/Users/martinhernandez/workana-portfolio/shopify-store-tech-theme/LICENSE.md).
