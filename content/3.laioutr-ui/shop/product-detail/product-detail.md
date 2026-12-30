---
title: Product Detail
description: Two-column gallery and content layout for product detail pages.
playground:
  name: ProductDetail
  base: ui-sections-productdetail
  defaultStory: default
  height: 460px
seo:
  title: Product Detail
  description: Two-column gallery + content layout for product detail pages.
sitemap:
  loc: /laioutr-ui/shop/product-detail/product-detail
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui-app/src/runtime/app/section/SectionProductDetail.vue
    - packages/ui-app/src/runtime/app/context/ProductVariantContext.ts
    - packages/ui-app/src/runtime/app/context/ProductVariantContext.test.ts
    - packages/ui-app/src/runtime/app/shared-mappers/productTileMapper.ts
    - packages/canonical-types/src/structured-data/product.ts
    - packages/canonical-types/src/structured-data/offer.ts
    - packages/canonical-types/src/entity/Product/ProductDefaultVariant.ts
  entries:
    - "@laioutr-app/ui@2.18.0#a-productdetail-url-that-names-several-option-values-opens"
    - "@laioutr-app/ui@2.20.0#the-product-tile-pins-a-variant-in-its-link-only-when-the"
    - "@laioutr-app/ui@2.28.0#sectionproductdetail-and-blockproductslisting-can-emit-s"
---

## Overview

`ProductDetail` is the two-column PDP layout: gallery on one side, content on the other. Drop the gallery into the `#gallery` slot and assemble the right-hand buy-box yourself from atomic blocks like `ProductTitle`, `PriceInfo`, `BenefitsBox`, and `AddToCart` so each PDP can mix and match the blocks it needs.

Auto-import tag: `<LProductDetail>`.

## Key Business & UX Benefits

- Two-column gallery-and-content layout matches the PDP pattern shoppers expect across major retailers, so the page feels familiar from the first second.
- Slot-based composition lets each PDP mix the right blocks (gallery, title, price, benefits, add-to-cart) per category without forking the layout.
- Responsive structure scales the same blocks from mobile single-column to desktop two-column, removing the cost of running separate templates.
- Backend-agnostic shell composes with any commerce data source, so PDPs for ecommerce, marketplace, and B2B variants share one layout system.

## Feature List

::features
---
items:
  - "Two named slots ('#gallery' and '#content') for the classic PDP split, so each side is freely composed"
  - "Content slot accepts any mix of ProductTitle, PriceInfo, BenefitsBox, AddToCart, and category-specific blocks"
  - "Responsive layout collapses to a single column on mobile, no separate template required"
  - "Backend-agnostic shell so the same layout drives ecommerce, marketplace, and B2B PDPs"
  - "Works with any gallery component, including ProductImageGallery, in the gallery slot"
---
::

## In Studio

Editors build a product detail page with the `SectionProductDetail` section, labelled Product Detail in Studio. It renders `LProductDetail` for the product the page's product query returns, and its `gallery` and `content` slots take the product detail blocks.

### Variants in the URL

The `variant` query parameter picks the variant the page opens on. It takes a variant id (`?variant=<variant-id>`) or one or more option values (`?variant=Red&variant=XL`). The section resolves it in this order:

1. The variant whose id the parameter names.
2. The first variant that carries every option value the parameter names. Case and special characters do not matter. A URL naming one value opens the first variant carrying that value.
3. The product's default variant, by its id, or else the first variant matching the default's option values.
4. The first variant of the product.

A page opened without `?variant=` therefore shows the product's default variant. When a first visit carries a single `variant` value in the URL, the page replaces it with the id of the variant it opened on. After a click on a product tile, the page can open before its variants arrive: the value then stays in the URL as it is, and it selects the same variant. Once a shopper picks another variant, the URL's `variant` changes to that variant's id.

Product tiles in listings and sliders link to the product page with a `variant` parameter only when the connector marks the default variant as authored (`origin: 'authored'` on the product's `defaultVariant` component). The link then carries the variant's id, or its option values when the default names no id. A default the connector derives, for example from stock, stays out of the link, so a product keeps one URL when a size sells out.

### Structured data

::since-version{version="2.28.0" packages="@laioutr-app/ui" changelog="ui"}
::

The section's `Emit product structured data` checkbox adds schema.org product markup for search engines, such as Google's merchant listings. A product with two or more variants becomes a `ProductGroup` listing up to 100 variants, each with its own URL (`?variant=<variant-id>`), price, strikethrough price where it has a higher one, and stock status. A variant without a valid price is left out. A product with fewer than two variants becomes a single `Product`. The page itself is marked as an `ItemPage` whose main entity is that product. A product without a valid price gets no markup.

The checkbox is on for sections you add now. Sections saved before it existed have it off until you tick it in Studio.

## API Reference

::component-meta{:name="ProductDetail"}
::
