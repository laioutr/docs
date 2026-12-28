---
title: Cart Sheet
description: Off-canvas mini-cart sheet that composes line items, summary, free-delivery progress, and the coupon accordion.
playground:
  name: CartSheet
  base: ui-features-cartsheet
  defaultStory: default
  height: 460px
seo:
  title: Cart Sheet
  description: Off-canvas mini-cart sheet.
sitemap:
  loc: /laioutr-ui/shop/cart/cart-sheet
  lastmod: 2026-12-28
  changefreq: monthly
  priority: 1.0
docsSync:
  verified: 2026-12-28
  commit: 0332cbccde4e
  sources:
    - packages/ui/src/runtime/components/CartSheet/CartSheet.vue
    - packages/ui-app/src/runtime/app/connected-components/ConnectedCartSheet.vue
    - packages/ui-app/src/runtime/app/shared-mappers/subscriptionPlanLabel.ts
    - packages/canonical-types/src/entity/CartItem/CartItemSubscription.ts
    - packages/ui-kit/src/runtime/app/locale/en.ts
  entries:
    - "@laioutr-core/ui@2.37.0#a-storefront-can-read-subscription-plans-productvariantsub"
    - drift@2026-12-28
---

## Overview

`CartSheet` is the off-canvas mini-cart shown when a shopper opens the cart from the header or after an add-to-cart action. It composes `CartListItem`s, a `CartSummaryBox`, a `FreeDeliveryProgress` indicator, and the `CartCouponCodeAccordion`. When the cart is empty, the sheet renders `EmptyStateCart` instead of the line-item list.

Auto-import tag: `<LCartSheet>`.

## Key Business & UX Benefits

- Off-canvas cart keeps shoppers on the page they were browsing, lifting conversion compared to a full cart-page redirect after every add-to-cart.
- Bundles free-delivery progress, coupon entry, and totals in one sheet so shoppers see every lever for raising basket value before they check out.
- Automatic empty-state swap with a shop-now CTA recovers traffic that would otherwise hit a dead-end cart and bounce.
- Single mini-cart contract covers desktop and mobile, removing the need for separate cart UIs and the QA cost that comes with them.

## Feature List

::features
---
items:
  - "Off-canvas sheet driven by v-model:open so the same header button opens it from any page"
  - "Auto-swaps to EmptyStateCart when the cart-content has no line items, no extra v-if needed"
  - "Bundles CartListItem rows, FreeDeliveryProgress, CartSummaryBox, and CartCouponCodeAccordion in one cart-content shape"
  - "paymentLogos in cart-content renders the accepted payment methods at the bottom so trust signals stay visible at checkout entry"
  - "Single event surface (item-delete, item-quantity-change, apply-coupon-code, remove-discount, checkout) keeps cart logic in your store"
  - "One contract drives both desktop and mobile mini-cart, removing the need for separate sheet templates"
---
::

## Subscription plans

::since-version{version="2.37.0" packages="@laioutr-core/ui" changelog="ui"}
::

`CartSheet` passes each line's props to `CartListItem`, so a line with a `subscriptionLabel` shows its plan in the sheet. The stock cart sheet of a Laioutr storefront fills it from the cart line's optional `CartItemSubscription` component: a plan with an interval reads as the localized `cart.subscriptionEvery.*` text ("Monthly") or `cart.subscriptionEveryInterval.*` text ("Every 2 weeks"), and a plan without one shows its name. Lines whose connector serves no subscription show no plan.

## API Reference

::component-meta{:name="CartSheet"}
::
