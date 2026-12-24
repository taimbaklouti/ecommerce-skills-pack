# Skill: Visual Theme Adapter

> Inject a palette, typography, radii and spacing from a reference image into a storefront.
> Neutral, no framework, no Liquid/Shopify syntax. Mobile-first.

## When to use

- The user gives a reference image (photo, screenshot, moodboard) and wants the store to match it.
- Re-theming an existing store without rewriting the markup.
- Building a new store whose look must follow a brand image.

## Core idea

All visual values live in CSS custom properties on `:root`. Changing the theme means changing those variables, nothing else. The markup and the component classes stay identical.

## Variable contract (required)

```css
:root {
  /* Palette */
  --bg: #f7f2e8;          /* page background */
  --bg-2: #ede4d6;        /* secondary surface */
  --ink: 35, 33, 29;     /* text color as RGB triplet (for alpha) */
  --text: rgb(var(--ink));
  --text-soft: rgba(var(--ink), 0.9);
  --accent: #38544c;     /* primary action color */
  --accent-2: #a7603f;   /* secondary accent */
  --label: #fbfaf6;      /* text on accent */
  --hairline: rgba(var(--ink), 0.12);

  /* Geometry */
  --page: 1400px;        /* max content width */
  --gutter: 50px;        /* horizontal padding */
  --radius: 3px;         /* corner radius */

  /* Motion */
  --ease: cubic-bezier(0.22, 0.61, 0.36, 1);
}
```

## Extraction steps (from a reference image)

1. **Dominant background**: pick the lightest, most neutral area → `--bg`.
2. **Secondary surface**: the next lightest tone (cards, panels) → `--bg-2`.
3. **Text color**: the darkest tone used for body text → `--ink` (as RGB).
4. **Primary accent**: the strongest saturated color used for buttons/links → `--accent`.
5. **Secondary accent**: a warmer or cooler supporting color → `--accent-2`.
6. **Label color**: the color of text placed on the accent (usually near-white or near-black) → `--label`.
7. **Hairline**: the text color at low alpha (0.08–0.15) → `--hairline`.

### Tools

- Use an eyedropper / color picker on the reference image.
- Reduce each picked color to its nearest hex.
- Keep saturation low for backgrounds, high for accents.

## Typography rules

- One family for headings and body (or two: one for headings, one for body).
- Declare weights: 400 (body), 500 (medium), 600 (headings), 700 (buttons).
- Base size: 16px, line-height 1.65, letter-spacing 0.06em.
- Headings: weight 600, line-height 1.127, letter-spacing 0.02rem.
- Use `font-display: swap` for self-hosted fonts.
- Provide a fallback stack: `'Family', 'Helvetica Neue', Arial, sans-serif`.

## Radii and spacing

- Radius: 0–4px for a sharp look, 8–12px for a soft look, 999px for pills.
- Spacing scale (use multiples of 4): 4, 8, 12, 16, 20, 24, 32, 40, 48, 64.
- Gutter: 20px mobile, 50px desktop.
- Section padding: 24px top, 56px bottom.
- Card gap: 40px.

## Injection method

1. Write the extracted values into `:root` in `main.css`.
2. Apply `font-family` to `body` and `h1–h4`.
3. Apply `--radius` to buttons, inputs, cards, drawers.
4. Apply `--gutter` to `.page-width`.
5. Apply `--page` to `.page-width` max-width.
6. Never hardcode a color, radius or spacing in a component; always reference a variable.

## Dark mode (optional)

- Duplicate the variable block under `@media (prefers-color-scheme: dark) { :root { … } }`.
- Swap `--bg`, `--bg-2`, `--ink`, `--text`, `--accent`, `--label`, `--hairline`.
- Keep `--page`, `--gutter`, `--radius` identical.

## Quotas

- Maximum 2 font families.
- Maximum 3 accent colors (primary, secondary, label).
- One radius value for the whole store (or two: small + large).
- One easing curve for all transitions.

## Accessibility

- Contrast: body text on background ≥ 4.5:1 (WCAG AA).
- Accent on background ≥ 3:1 for large text and UI components.
- Focus outline color = `--accent` (must contrast with both bg and accent surfaces).
- Reduced motion: disable animations when `prefers-reduced-motion: reduce`.

## Anti-patterns

- Do not hardcode colors in components.
- Do not use more than 2 fonts.
- Do not invent new variables per component; extend the contract instead.
- Do not extract colors from a low-quality or compressed image; ask for a better one.

## Checklist

- [ ] All colors live in `:root` variables.
- [ ] Fonts declared with `font-display: swap`.
- [ ] Radius and spacing reference variables.
- [ ] Contrast checked (≥ 4.5:1 body).
- [ ] Dark mode block present (if required).
- [ ] No hardcoded values in components.
- [ ] No Liquid/Shopify syntax.
