---
title: Product Tile (Basic)
aliases:
  - /laioutr-ui/shop/productcard
description: Versatile product tile for grids and sliders with brand, title, pricing, flags, swatches, and add-to-cart.
playground:
  name: ProductTileBasic
  base: ui-blocks-producttilebasic
  defaultStory: full-featured
  height: 500px
seo:
  title: Product Tile (Basic)
  description: Versatile product tile for grids and sliders.
sitemap:
  loc: /laioutr-ui/shop/product-tile-basic
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1
  videos: []
  images: []
jiraIssueId: LUI-53
links:
  - label: Figma
    icon: i-simple-icons-figma
    to: https://www.figma.com/design/92moLelAY8lh8mI0rhCGzy/laioutr-UI?node-id=11271-205258&t=t5p6T6f67QhRVCAN-4
    target: _blank
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui/src/runtime/components/ProductTileBasic/ProductTileBasic.vue
    - packages/ui-app/src/runtime/app/shared-mappers/productTileMapper.ts
    - packages/ui-app/src/runtime/app/shared-mappers/productTileMapper.test.ts
    - packages/canonical-types/src/entity/Product/ProductDefaultVariant.ts
  entries:
    - "@laioutr-core/ui@2.9.1#producttilebasic-accepts-an-optional-sizevariants-prop"
    - "@laioutr-core/ui@2.19.0#product-tiles-show-the-colour-swatches-of-the-product-they-r"
    - "@laioutr-app/ui@2.19.0#product-tiles-show-the-colour-swatches-of-the-product-they-r"
    - "@laioutr-app/ui@2.20.0#the-product-tile-pins-a-variant-in-its-link-only-when-the"
---

## Overview

`ProductTileBasic` is the building block for product listings: category pages, search results, and promotional sliders. It maintains a consistent height so grid columns line up, follows an accessible focus order, and emits an event instead of running cart logic itself, so it composes with any commerce backend. Price values are formatted through the `$money` helper for locale-aware output.

For editorial cards with mixed media, use `Card`. For category-promoting tiles, use `LinkTile`.

Drive `add-to-cart-loading` from your cart store so the spinner shows during an optimistic update.

Auto-import tag: `<LProductTileBasic>`.

## Key Business & UX Benefits

- One tile spec powers category, search, and slider placements, so every listing surface tells the same product story without per-page tile work.
- Consistent tile height keeps grids visually calm, which raises scan speed and the rate at which shoppers click into a PDP.
- Flag, swatch, and add-to-cart slots give merchandising room to highlight promos and color options on the tile, lifting conversion before the PDP visit.
- Locale-aware pricing via `$money` keeps every listing currency-correct, so the same tile ships across markets without per-country forks.

::tip
Pro-Tip from Larry: Drive `add-to-cart-loading` from your cart store so the spinner shows during the optimistic update.
::

## Feature List

::features
---
items:
  - Consistent tile height locks grid columns into clean rows so listings scan
    fast
  - Slots for flags, swatches, and add-to-cart give merchandising room to
    highlight promos and color options inline
  - Locale-aware pricing through the $money helper so every market gets the
    right currency and decimal format
  - add-to-cart-loading prop drives the spinner during optimistic cart updates,
    removing the double-tap risk
  - Emits cart events instead of mutating state directly, so analytics, A/B
    tests, and custom flows hook in cleanly
  - Accessible focus order tested across grids and sliders, so keyboard shoppers
    reach every tile predictably
---
::

## Size variants

::since-version{version="2.9.1" packages="@laioutr-core/ui" changelog="ui"}
::

`sizeVariants` lists the sizes a product comes in, one `{ value, label, disabled }` entry per size. The default tile renders no size picker from it: the prop is for a tile override that builds its own picker.

When the Product Grid or a Product Slider block or section fills the tile, the entries come from the product's size option group:

- `label` is the size value.
- `value` is the id of the variant the connector names for that size. A size without such an id is left out.
- `disabled` is `true` when the connector marks the size as not available. A size with unknown availability counts as available.

On a product with more than one option, the named variant is the connector's representative for that size, not the combination a shopper picked. A picker that spans several options needs the product's variants.

## Product link and colour swatches

In the same blocks and sections, `colors` takes the swatches of the product's colour option group. The tile's `href` links to the product page and names a variant in `?variant=` only when the connector authored the product's default variant (`ProductDefaultVariant.origin` is `authored`): by its id, or by its option values when it has no id. A derived default, for example the first variant in stock, stays out of the link, so the product's URL does not change as stock moves. In the same way, `selectedColor` marks the default variant's colour only for an authored default. The add-to-cart button is disabled when the default variant is out of stock.

## API Reference

::component-meta{:name="ProductTileBasic"}
::
