# Skill: Cart and Checkout Flow

> Cart drawer, quantities, computed subtotal and a simulated/branchable checkout form.
> Neutral, no framework, no Liquid/Shopify syntax. Mobile-first.

## When to use

- Adding a cart to a storefront.
- Building the cart page or the cart drawer.
- Implementing quantity controls and subtotal calculation.
- Wiring a checkout form to a real backend later.

## Cart data model

Store cart lines in `localStorage` under a versioned key:

```
kc_cart_v1 = [{ handle: "mug", variant: 0, qty: 2 }, ...]
```

Each line references a product handle and a variant index. The catalog (product + variant data) is loaded separately from `/cart-data.json` so prices are never trusted from the client cart.

## Cart drawer (required structure)

```
<aside class="cart-drawer" data-cart-drawer aria-label="Cart" aria-hidden="true">
  <header class="drawer-head">
    <h2>Cart <span class="drawer-count" data-cart-count-label>• 0 items</span></h2>
    <button type="button" class="icon-btn" data-close-cart aria-label="Close cart">✕</button>
  </header>
  <div class="drawer-body" data-cart-body></div>
  <div class="drawer-foot" data-cart-foot hidden>
    <div class="drawer-total"><span>Subtotal</span><strong data-cart-subtotal>$0.00</strong></div>
    <p class="drawer-note">Shipping and taxes calculated at checkout.</p>
    <a class="button button--block" href="/cart">View cart</a>
  </div>
</aside>
```

## Empty state (drawer)

```
<div class="drawer-empty">
  <h3>Your cart is empty</h3>
  <a class="button" href="/collections/all">Continue shopping</a>
</div>
```

## Line item (drawer)

```
<div class="drawer-line">
  <a href="/products/HANDLE"><img src="IMAGE" alt=""></a>
  <div>
    <h3>TITLE</h3>
    <p class="price">VARIANT · $PRICE</p>
    <div class="drawer-line__row">
      <div class="qty">
        <button type="button" data-drawer-minus="INDEX" aria-label="Decrease quantity">−</button>
        <input type="number" value="QTY" min="1" max="20" data-drawer-qty="INDEX" aria-label="Quantity">
        <button type="button" data-drawer-plus="INDEX" aria-label="Increase quantity">+</button>
      </div>
      <button type="button" class="cart-remove" data-drawer-remove="INDEX">Remove</button>
    </div>
  </div>
</div>
```

## Cart page (required structure)

```
<section class="cart-page">
  <div class="page-width">
    <div class="cart-page__head"><h1>Your cart</h1><a href="/collections/all">Continue shopping</a></div>
    <div data-cart-page></div>
  </div>
</section>
```

Cart page renders rows + an order summary aside:

```
<div class="cart-layout">
  <div><div class="cart-table">…rows…</div></div>
  <aside class="cart-summary">
    <h2>Order summary</h2>
    <div class="cart-summary__row"><span>Subtotal</span><span>$0.00</span></div>
    <div class="cart-summary__row"><span>Shipping</span><span>Calculated at checkout</span></div>
    <div class="cart-summary__total"><span>Total</span><strong>$0.00 USD</strong></div>
    <button type="button" class="button button--block" data-checkout>Check out</button>
    <p class="cart-note">This is a demonstration storefront. No payment is taken.</p>
  </aside>
</div>
```

## Rules

1. Cart state lives in `localStorage`. Dispatch a `cart:change` CustomEvent on every mutation.
2. A single `sync()` function updates the badge count, the drawer and the cart page.
3. Quantities are clamped to 1–20. A quantity of 0 removes the line.
4. Subtotal is computed from the catalog (loaded from `/cart-data.json`), not from the cart line.
5. The drawer opens automatically after "Add to cart".
6. The checkout button is a button, not a link, in demo mode; it shows a toast "Demo storefront — checkout is not connected."
7. To branch to a real checkout: replace the `data-checkout` handler with a redirect to `/checkout` or a POST to your payment provider.
8. Empty cart shows an empty state with a "Continue shopping" link and a "Have an account?" block.

## Quantity controls

- Minus button disabled when qty ≤ 1.
- Plus button disabled when qty ≥ 20.
- Input `type="number"`, `min="1"`, `max="20"`, `inputmode="numeric"`.
- Changing the input re-clamps and re-syncs.

## Accessibility

- Drawer: `aria-label="Cart"`, `aria-hidden` toggled.
- Close button: `aria-label="Close cart"`.
- Quantity buttons: `aria-label="Increase/Decrease quantity"`.
- Remove button: visible text "Remove".
- Cart count badge: `hidden` when count is 0.
- Checkout button is a real `<button>`.

## Responsive (mobile-first)

- Drawer: full width on mobile (max 90vw), 360px on desktop.
- Cart page: single column on mobile, two columns (items + summary) on desktop.
- Quantity controls: minimum 44×44px touch targets.
- Summary aside sticks on desktop (`position: sticky; top: 20px`).

## Anti-patterns

- Do not trust prices from the cart; always recompute from the catalog.
- Do not store prices in `localStorage`.
- Do not auto-checkout; require an explicit click.
- Do not skip the empty state.
- Do not use a framework state manager; plain JS + CustomEvent is enough.

## Branching to a real backend

Replace these three points:

1. `addToCart()` → POST to `/api/cart/add`.
2. `readCart()` → GET `/api/cart`.
3. `data-checkout` handler → redirect to your payment provider (Stripe Checkout, Shopify, etc.).

Keep the UI identical; only the data layer changes.

## Checklist

- [ ] Cart persists in localStorage.
- [ ] `cart:change` event dispatched.
- [ ] Subtotal computed from catalog.
- [ ] Quantities clamped 1–20.
- [ ] Empty states present.
- [ ] Checkout button is a button (demo) or a real redirect (live).
- [ ] No Liquid/Shopify syntax.
