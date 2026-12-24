# Skill: Storefront Architecture

> Build the page skeleton, section order, navigation and footer of an e-commerce storefront.
> Neutral, no framework, no Liquid/Shopify syntax. Mobile-first.

## When to use

- Starting a new storefront page from scratch.
- Adding a new page type (home, collection, product, cart, about, FAQ, journal, 404).
- Reviewing the section order or the navigation of an existing store.

## Core rules

1. Every page shares one layout: skip link, announcement bar, header, `<main id="main">`, footer, drawers, script.
2. Sections follow a fixed order. Do not reorder without a reason.
3. Navigation is data-driven: one menu source, rendered in the header (desktop) and in the mobile drawer.
4. The footer repeats on every page and holds the newsletter form.
5. One stylesheet, one script. No per-page CSS or JS.
6. Mobile-first: design for 320px first, then scale up.

## Page skeleton (required order)

```
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>…</title>
  <meta name="description" content="…">
  <link rel="stylesheet" href="/styles/main.css">
  <link rel="icon" href="/assets/favicon.svg" type="image/svg+xml">
</head>
<body class="template-…">
  <a class="skip-link" href="#main">Skip to content</a>
  <div class="announcement">…</div>
  <header class="site-header">…</header>
  <main id="main" class="main">… page body …</main>
  <footer class="site-footer">…</footer>
  <div class="overlay" data-overlay hidden></div>
  <aside class="cart-drawer" data-cart-drawer aria-hidden="true">…</aside>
  <aside class="menu-drawer" data-menu-drawer aria-hidden="true">…</aside>
  <div class="search-panel" data-search-panel aria-hidden="true">…</div>
  <script src="/scripts/app.js" defer></script>
</body>
</html>
```

## Section order by page type

### Home

1. Hero (image, eyebrow, H1, text, 2 CTAs)
2. Ticker / marquee (4 repeated groups)
3. Wave separator
4. Value bar (3 items)
5. Product section (4 items)
6. Wave separator
7. Story block (image + panel)
8. Process steps (3 items)
9. Wave separator
10. Product section (2 items, alt background)
11. Collage / shelf (3 images)
12. Wave separator
13. Newsletter band

### Collection

1. Collection hero (title, description, image)
2. Toolbar (filter toggle, sort, count)
3. Product grid (3 columns)
4. Empty note (hidden when items exist)
5. Filter panel (drawer)
6. Newsletter band

### Product

1. Product grid (media + info)
2. Related products (3 items)
3. Studio carousel (3 images)
4. SEO script (JSON-LD)

### Cart

1. Cart head (title, continue shopping)
2. Cart mount (drawer content mirrored)
3. Recommendations (4 items)
4. Newsletter band

### Static page (about, contact, FAQ)

1. Page head (H1, intro)
2. Page body
3. Newsletter band

## Navigation rules

- Desktop: horizontal `<nav class="nav-main">` with `<ul>`. Items with children use `<details class="nav-details">`.
- Mobile: hamburger button opens the menu drawer. Items with children use `<details class="menu-details">` with a back button.
- One menu source (`menus.main-menu`). Rendered in both places.
- Footer uses `menus.footer`.
- Skip link first, focusable, visible on focus.

## Header layout (grid)

```
grid-template-columns: 1fr auto 1fr;
```
Left: menu toggle (mobile) + nav (desktop). Center: brand. Right: search, account, cart.

## Footer (3 columns)

1. Brand + short text.
2. Explore links (footer menu).
3. Newsletter form ("Notes from the studio").

Bottom bar: copyright + location.

## Quotas

- Header height: 80px.
- Max page width: 1400px (`--page`).
- Gutter: 50px desktop, 20px mobile.
- Hero height: 640px desktop, 480px mobile.
- Section padding: 24px top, 56px bottom.
- Footer columns: 3 on desktop, 1 on mobile.

## Accessibility

- `<main id="main">` is the skip-link target.
- Header nav has `aria-label="Main menu"`.
- Cart/account/search buttons have `aria-label`.
- Cart count badge hidden when count is 0 (`hidden` attribute).
- Mobile drawer: `aria-hidden` toggled, focus moved on open.
- Escape closes all overlays.
- `:focus-visible` outline: 2px solid accent, offset 3px.

## Responsive (mobile-first)

- Base styles target mobile (320px).
- Breakpoints: 480px, 750px, 1024px, 1400px.
- Below 750px: hide `.nav-main`, show `.menu-toggle`.
- Header grid collapses to `auto 1fr auto` on mobile.
- Product grids: 1 column → 2 → 3 → 4.
- Footer: 3 columns → 1 column.

## Anti-patterns

- Do not put page-specific CSS in the global stylesheet under a page class only if it is truly page-specific; prefer reusable classes.
- Do not duplicate the header/footer markup per page; use one layout function.
- Do not render navigation from two different sources.
- Do not forget the skip link or the `#main` id.

## Checklist

- [ ] Skip link present and works.
- [ ] Header grid matches the spec.
- [ ] Mobile drawer opens/closes with Escape.
- [ ] Footer has 3 columns and a newsletter form.
- [ ] Section order matches the page type.
- [ ] One stylesheet, one script.
- [ ] No Liquid/Shopify syntax in the output.
