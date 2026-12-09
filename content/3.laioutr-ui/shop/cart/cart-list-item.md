---
title: Cart List Item
description: Single line item row inside the cart with image, title, quantity picker, price, and remove action.
playground:
  name: CartListItem
  base: ui-blocks-cartlistitem
  defaultStory: default
  height: 460px
seo:
  title: Cart List Item
  description: Single line item row inside the cart.
sitemap:
  loc: /laioutr-ui/shop/cart/cart-list-item
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui/src/runtime/components/CartListItem/CartListItem.vue
    - packages/ui/src/runtime/components/CartListItem/CartListItem.stories.ts
    - packages/ui-app/src/runtime/app/connected-components/ConnectedCartSheet.vue
    - packages/ui-app/src/runtime/app/shared-mappers/subscriptionPlanLabel.ts
    - packages/ui-kit/src/runtime/app/types/locale.ts
    - packages/ui-kit/src/runtime/app/locale/en.ts
  entries:
    - "@laioutr-core/ui@2.37.0#a-storefront-can-read-subscription-plans-productvariantsub"
    - "@laioutr-core/ui@2.16.0#the-cart-sheet-marks-a-line-whose-merchandise-cannot-be-boug"
---

## Overview

`CartListItem` is the line-item row used inside `CartSheet` and any cart detail view. It renders the product image, brand, title, optional subtitle, a `QuantityPicker`, the line price (with optional strikethrough and unit price), and applied discount or voucher badges.

Props are flat rather than wrapped in a `line` object: `itemId`, `image`, `title`, `price`, plus optional `brand`, `brandHref`, `subtitle`, `strikethroughPrice`, `unitPrice`, `quantity`, `quantityLoading`, `quantityPicker`, `discount`, `voucher`, `flags`, and `href`. The component emits `itemQuantityChange` with the new quantity number when the picker changes, and `itemDelete` when the row's delete control fires.

Auto-import tag: `<LCartListItem>`.

## Key Business & UX Benefits

- Inline quantity picker lets shoppers adjust orders in place, reducing the drop-off that comes from cart edits feeling slow.
- Strikethrough and unit-price slots help shoppers confirm exactly what they're paying for, lowering returns from misread prices.
- Single row component slots into mini-cart sheets, dedicated cart pages, and order summaries, so cart UI stays consistent everywhere shoppers see it.
- Inline discount and voucher badges show applied promotions on the line itself, keeping the savings story attached to the product.

## Feature List

::features
---
items:
  - "Flat prop surface (itemId, image, title, price, quantity, ...) so the row plugs directly into any cart-store shape"
  - "Inline QuantityPicker emits itemQuantityChange with the new quantity number, ready for optimistic cart updates"
  - "itemDelete event fires when the row's delete control is hit, leaving the actual removal call to the parent store"
  - "Inline discount and voucher badges keep applied promotions visible on the line they affect"
  - "Themed via design tokens and a BEM root class for per-row overrides on dark or branded backgrounds"
---
::

## Subscription lines

::since-version{version="2.37.0" packages="@laioutr-core/ui" changelog="ui"}
::

When a line is bought as a subscription, pass its plan as `subscriptionLabel`, for example "Every 2 weeks". The row shows it under the title and subtitle, in the same style as the subtitle. Leave it out for a one-time purchase.

```vue
<CartListItem
  item-id="line-1"
  :image="image"
  title="Product Title"
  subtitle="Red, 80x80 cm"
  subscription-label="Every 2 weeks"
  :price="{ amount: 1999, currency: 'EUR' }"
/>
```

## Sold-out lines

::since-version{version="2.16.0" packages="@laioutr-core/ui, @laioutr-core/ui-kit" changelog="ui"}
::

A line can stay in the cart while its merchandise can no longer be bought. Set `isSoldOut` on such a line: the row shows an "Out of stock" badge under the title and carries a `data-unavailable` attribute on its root element, so you can style the whole row, for example dim it. The quantity picker, price and delete control stay as they are, so the shopper can still remove the line.

:component-code{name="LCartListItem" story-id="ui-blocks-cartlistitem--sold-out"}

The cart sheet sets `isSoldOut` for you: a line counts as sold out when its availability status is `outOfStock`.

The badge text comes from the translation key `cart.itemSoldOut`. The built-in languages (English, German, French, Spanish, Italian, Dutch and Polish) include it. If your project ships its own UI language file, add `cart.itemSoldOut` to it, since the key is required.

## API Reference

::component-meta{:name="CartListItem"}
::
