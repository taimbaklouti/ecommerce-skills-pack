# Skill: Product Catalog UI

> Product cards, badges, variant chips, image ratios and simple filters for a storefront.
> Neutral, no framework, no Liquid/Shopify syntax. Mobile-first.

## When to use

- Building a collection page, a related-products block or a search result grid.
- Adding product cards to the home page.
- Implementing variant selection on a product page.
- Adding simple filtering and sorting to a collection.

## Product card (required structure)

```
<article class="product-card">
  <a class="product-card__media" href="/products/SLUG" aria-label="TITLE">
    <img src="/assets/images/FILE" alt="ALT" width="1024" height="1024" loading="lazy">
    <span class="product-card__badge" hidden>Sold out</span>
  </a>
  <div class="product-card__info">
    <h3 class="product-card__title"><a href="/products/SLUG">TITLE</a></h3>
    <p class="product-card__price">$00.00</p>
    <a class="button" href="/products/SLUG">Add to cart</a>
  </div>
</article>
```

## Rules

1. Image ratio is 1:1 (`aspect-ratio: 1 / 1`, `object-fit: cover`).
2. Image dimensions declared as `width="1024" height="1024"` to avoid layout shift.
3. Lazy-load all card images except the first row above the fold (`loading="eager"`).
4. "Sold out" badge: only when no variant has stock. Positioned top-left.
5. Price shows the first variant price. Updates on variant change on the product page.
6. Button label: "Add to cart" for single-variant products, "Choose options" for multi-variant.
7. Card text is centered. Title: 15px, weight 600. Price: 16px, weight 700, accent color.
8. Hover: image scales 1.03 over 0.5s. No other hover effects on the card.

## Variant chips (product page)

```
<div class="variant-list" role="group" aria-labelledby="variant-label-HANDLE">
  <button type="button" class="variant-chip" data-variant="0" data-variant-id="ID" aria-pressed="true">Option</button>
  <button type="button" class="variant-chip" data-variant="1" data-variant-id="ID" aria-pressed="false" disabled>Option — sold out</button>
</div>
```

- Chips are `<button>`, not links.
- Selected chip has `aria-pressed="true"`.
- Sold-out chips are `disabled` and show " — sold out".
- Clicking a chip updates price, stock text and submit button.
- Update the URL with `?variant=ID` via `history.replaceState`.

## Image ratios

| Use case | Ratio |
|---|---|
| Product card | 1:1 |
| Collection hero | 16:9 (1024×560) |
| Hero banner | 16:9 (1392×752) |
| Story image | 4:3 |
| Process step | 4:3 (376×280) |
| Studio carousel | 4:3 |

## Product grid quotas

- 4 columns: `repeat(4, 295px)` with `justify-content: space-between` (home).
- 3 columns: `repeat(3, 1fr)` (collection, search).
- 2 columns: `repeat(2, 1fr)` (vessels).
- Gap: 40px.
- Mobile (≤749px): 1 column → 2 columns at 480px → 3 at 750px → 4 at 1024px.

## Simple filters (collection page)

Filter panel is a drawer with three groups:

1. **Availability**: checkbox "In stock".
2. **Type**: one checkbox per product type.
3. **Price**: fixed bands — Under $60, $60–$100, $100 and up.

Plus a sort select: Featured, Price low→high, Price high→low, A–Z.

### Rules

- Filter changes apply on "Apply" button click, not on every checkbox change (desktop).
- On mobile, filters apply live as checkboxes change.
- Show a live count: "N products".
- Show an empty state when no items match.
- "Remove all" clears all checkboxes and re-applies.
- Sort and filter state live in `data-*` attributes on each grid item (`data-handle`, `data-price`, `data-title`, `data-type`, `data-stock`).

## Accessibility

- Card media link has `aria-label="TITLE"`.
- Product grid container has no special role; cards are `<article>`.
- Variant list has `role="group"` and `aria-labelledby`.
- Filter panel is an `<aside>` with `aria-label="Filter and sort"` and `aria-hidden` toggled.
- Sort `<select>` has a visible `<label>`.
- Empty state is a `<p>` with `data-empty`, hidden attribute toggled.

## Responsive (mobile-first)

- Cards: full width on mobile, 2 per row at 480px, 3 at 750px, 4 at 1024px.
- Filter panel: full-width drawer on mobile, side panel on desktop.
- Variant chips: wrap to multiple rows, gap 8px.
- Touch targets: minimum 44×44px.

## Anti-patterns

- Do not use `<div>` for cards; use `<article>`.
- Do not load all images eagerly.
- Do not put the filter logic in CSS; use JS on data attributes.
- Do not hide the price or the title.
- Do not use a framework-specific component; keep it HTML.

## Checklist

- [ ] Card uses `<article>` and 1:1 image.
- [ ] Lazy loading except first row.
- [ ] Sold-out badge conditional.
- [ ] Variant chips are buttons with aria-pressed.
- [ ] Filters have Apply + Remove all.
- [ ] Empty state present.
- [ ] No Liquid/Shopify syntax.
