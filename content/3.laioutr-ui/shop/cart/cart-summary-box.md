---
title: Cart Summary Box
description: Subtotal, shipping, and total summary block for the cart.
playground:
  name: CartSummaryBox
  base: ui-blocks-cartsummarybox
  defaultStory: default
  height: 460px
seo:
  title: Cart Summary Box
  description: Subtotal, shipping, and total summary block.
sitemap:
  loc: /laioutr-ui/shop/cart/cart-summary-box
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui/src/runtime/components/CartSummaryBox/CartSummaryBox.vue
    - packages/ui/src/runtime/components/CartSummaryBox/CartSummaryBox.stories.ts
    - packages/ui-app/src/runtime/app/shared-mappers/cartSummaryCost.ts
    - packages/ui-app/src/runtime/app/connected-components/ConnectedCartSheet.vue
  entries:
    - "@laioutr-core/ui@2.31.0#cartsummarybox-takes-totaltaxincluded-with-false-the-total"
    - "@laioutr-core/ui@2.31.0#cartsummarybox-and-priceinfo-no-longer-show-prices-as-exclud"
---

## Overview

`CartSummaryBox` is the totals block at the bottom of `CartSheet` and the standalone cart page. It shows the subtotal, optional applied discount, shipping, and total, plus a tax label next to the total ("VAT included", or "VAT excluded" for a net total) and a primary checkout button. Values are formatted through the active locale so currency symbols and decimal separators stay correct across markets.

Props are flat: `subtotalPrice`, `totalPrice` (both required), plus optional `discount`, `shippingPrice`, `isShippingFree`, `cartHref`, `loading`, `taxIncluded`, and `totalTaxIncluded`. The component emits `removeDiscount` when the shopper hits the remove control on the applied coupon row.

Auto-import tag: `<LCartSummaryBox>`.

## Net and gross prices

::since-version{version="2.31.0" packages="@laioutr-core/ui" changelog="ui"}
::

Two optional props say whether the prices include tax. Leave a prop unset when you don't know: only an explicit `false` switches to the net wording.

| Prop | With `false` |
| --- | --- |
| `taxIncluded` (since 2.30.0) | The subtotal row shows, labelled "Subtotal (VAT excluded)" |
| `totalTaxIncluded` (since 2.31.0) | The total reads "VAT excluded" instead of "VAT included" |

Use `totalTaxIncluded: false` for a cart whose tax is added later, at checkout, such as a B2B cart with net line prices. The cart sheet sets it when the cart's line prices are net and the cart reports no tax amount. It also shows a shipping cost of zero as free shipping.

## Key Business & UX Benefits

- Transparent breakdown of subtotal, discount, and shipping sets correct expectations before checkout, cutting the unexpected-cost surprise that drives roughly half of cart abandonment.
- The tax label next to the total tells shoppers whether the price is final ("VAT included") or net ("VAT excluded"), so a B2B cart never labels a net total as gross.
- Locale-aware formatting renders the right currency symbol and decimal separator per market without per-country code paths.
- Shared totals component keeps the mini-cart, cart page, and checkout in sync, removing the risk of a price mismatch that erodes trust at the final step.

## Feature List

::features
---
items:
  - "Renders subtotal, applied discount, shipping, and total so shoppers see the full price breakdown before checkout"
  - "isShippingFree prop swaps the shipping line for a 'free' tag, matching how promotions are usually framed"
  - "Locale-aware formatting via the active market's currency and decimal separator with no per-country code paths"
  - "removeDiscount emit lets the parent store handle coupon removal, keeping cart mutations server-side"
  - "Primary checkout button is built in, with a loading state for in-flight cart-to-checkout calls"
---
::

## API Reference

::component-meta{:name="CartSummaryBox"}
::
