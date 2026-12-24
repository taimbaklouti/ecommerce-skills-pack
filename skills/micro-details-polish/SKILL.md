# Skill: Micro-Details Polish

> Hover/focus states, loading skeletons, empty/error messages and micro-interactions.
> Neutral, no framework, no Liquid/Shopify syntax. Mobile-first.

## When to use

- Final pass on a storefront before launch.
- Adding loading states to async content.
- Handling empty carts, empty collections, 404 and errors.
- Improving keyboard and focus behaviour.
- Adding small transitions and toasts.

## Hover states

- Image hover: `transform: scale(1.03)` over `0.5s ease`.
- Button hover: background shift via `transition: background-color 0.2s var(--ease), color 0.2s var(--ease)`.
- Link hover: underline or color change; keep it subtle.
- Card hover: only the image scales; do not move the whole card.

## Focus states

- Global: `:focus-visible { outline: 2px solid var(--accent); outline-offset: 3px; }`.
- Skip link: hidden off-screen, visible on focus (`left: 10px; top: 10px`).
- Drawer close button: focus moves into the drawer on open.
- All interactive elements reachable by Tab in a sensible order.

## Loading skeletons

Use animated placeholder blocks while async data loads:

```css
.skeleton {
  background: linear-gradient(90deg, var(--bg-2) 25%, var(--bg) 50%, var(--bg-2) 75%);
  background-size: 200% 100%;
  animation: skeleton 1.4s ease infinite;
  border-radius: var(--radius);
}
@keyframes skeleton {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}
```

- Disable the animation under `prefers-reduced-motion: reduce`.
- Match the skeleton shape to the final content (same height/width).
- Show skeletons for product grids, search results and cart lines.

## Empty states

Every list must have an empty state:

- Empty cart: heading + "Continue shopping" link + account block.
- Empty collection filter result: "No pieces match these filters." with `data-empty`.
- Empty search: "No pieces match …" in the predictive panel.
- 404 page: big "404" + "Page not found" + "Continue shopping" button.

## Error messages

- Form field error: red text under the field, shown via `.has-error` class on the wrapper.
- Toast: bottom-center, 2.6s duration, `role="status"`.
- Newsletter: "Please enter a valid email address." with `.is-error` class.

## Micro-interactions

- Toast on add-to-cart: "Added to cart" (or "You are on the studio list.").
- Cart count badge pulses or updates instantly on change.
- Drawer slides in with `transform: translateX(0)` over 0.25s.
- Overlay fades in.
- Quantity buttons disable at min/max.
- Variant chip shows " — sold out" for unavailable options.

## Accessibility

- Toast has `role="status"` and `aria-live="polite"`.
- Error text is associated with its field via proximity (or `aria-describedby`).
- Reduced motion: disable all animations and transitions.
- Focus outline visible on all interactive elements.
- Empty/error states are announced (use `role="status"` where appropriate).

## Responsive (mobile-first)

- Touch targets: minimum 44×44px.
- Toast: full width with margins on mobile, auto width on desktop.
- Skeletons: same responsive grid as the real content.

## Quotas

- Toast duration: 2600ms.
- Animation durations: 0.2s (UI), 0.4s (images), 0.5s (card image).
- Max 1 toast at a time.
- Skeleton animation: 1.4s loop.

## Anti-patterns

- Do not leave a blank space where content failed to load; show a skeleton or an error.
- Do not use `alert()`; use a toast.
- Do not animate layout properties (width/height); animate transform/opacity only.
- Do not forget `prefers-reduced-motion`.
- Do not hide focus outlines.

## Checklist

- [ ] Hover states on images and buttons.
- [ ] Focus-visible outline global.
- [ ] Skeletons for async content.
- [ ] Empty states for cart, filters, search, 404.
- [ ] Form errors inline + toast.
- [ ] Reduced motion respected.
- [ ] No Liquid/Shopify syntax.
