# E-commerce Skills Pack

A ready-to-use pack of skills for building a detailed storefront.
Each skill is a self-contained set of rules plus a neutral HTML/CSS/JS example.
Buffy (or any coding agent) can apply them in order to assemble a store
without handling the technical plumbing.

## Skills

| Skill | Purpose |
|---|---|
| `storefront-architecture` | Page skeleton, section order, navigation, footer. |
| `product-catalog-ui` | Product cards, badges, variants, image ratios, simple filters. |
| `cart-and-checkout-flow` | Cart drawer, quantities, computed subtotal, simulated checkout. |
| `visual-theme-adapter` | Inject palette, typography, radii and spacing from a reference image. |
| `micro-details-polish` | Hover/focus states, skeletons, empty/error messages, micro-interactions. |

## Exact application order (for Buffy)

1. **`storefront-architecture`** — build the page skeleton and navigation first.
2. **`visual-theme-adapter`** — inject the palette/typography so later skills inherit the variables.
3. **`product-catalog-ui`** — add product cards, grids and filters.
4. **`cart-and-checkout-flow`** — wire the cart drawer, cart page and checkout button.
5. **`micro-details-polish`** — final pass: hover/focus, skeletons, empty/error states, toasts.

## Folder layout

```
skills/
  storefront-architecture/
    SKILL.md
    example/index.html
  product-catalog-ui/
    SKILL.md
    example/index.html
  cart-and-checkout-flow/
    SKILL.md
    example/index.html
  visual-theme-adapter/
    SKILL.md
    example/index.html
  micro-details-polish/
    SKILL.md
    example/index.html
README.md
```

## Rules for all skills

- Neutral: no Liquid/Shopify syntax, no framework, no vendor lock-in.
- Mobile-first: design for 320px, then scale up.
- Accessible: skip link, focus-visible, ARIA on drawers and filters.
- One stylesheet, one script per store.
- No secrets, no protected assets, no personal data.

## Secrets and assets check

- No `.env`, API keys, tokens or local paths are included.
- No protected images or fonts are bundled; examples use placeholder images.
- The only font referenced (Jost) is under SIL OFL 1.1 and is not bundled here.

## Before public push

Review the file list below, then confirm the push to the public GitHub repository.
Once you provide the repository URL/name, the pack is pushed and the final link is returned.
