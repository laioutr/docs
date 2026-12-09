---
title: Product Slider
description: Section-level horizontally scrollable product collection with optional headline, scrollbar, and CTA.
playground:
  name: ProductSlider
  base: ui-sections-productslider
  defaultStory: default
  height: 460px
jiraIssueId: LUI-200
links:
  - label: Figma
    icon: i-simple-icons-figma
    to: https://www.figma.com/design/92moLelAY8lh8mI0rhCGzy/laioutr-UI?node-id=12175-374053&t=kWl7opPn708GdN7H-4
    target: _blank
seo:
  title: Product Slider
  description: Section-level horizontally scrollable product collection.
sitemap:
  loc: /laioutr-ui/shop/product-slider
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
aliases:
  - /laioutr-ui/shop/productslider
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui-app/src/runtime/app/block/BlockProductSlider.vue
    - packages/ui-app/src/runtime/app/section/SectionProductSlider.vue
    - packages/ui-app/src/runtime/app/analytics/useProductListView.ts
    - packages/ui-app/src/runtime/app/connected-components/ConnectedProductTileBasic.vue
    - packages/canonical-types/src/analytics/ecommerce/view-item-list.event.ts
    - packages/canonical-types/src/analytics/ecommerce/select-item.event.ts
  entries:
    - "@laioutr-app/ui@2.40.0#viewsearchresults-viewitemlist-and-selectitem-carry-a"
    - "@laioutr-app/ui@2.40.1#the-product-slider-and-the-product-listing-read-their-answer"
    - "@laioutr-app/ui@2.43.0#viewsearchresults-and-viewitemlist-now-carry-where-the-s"
---

## Overview

`ProductSlider` presents a product collection as a horizontally scrollable strip. It is the workhorse for cross-sells, related products, recently-viewed lists, and category highlights on home and landing pages. The content header carries a heading, a subline, and a single CTA button. Navigation buttons can sit at the top or the bottom of the strip, and an optional scrollbar gives shoppers extra browsing feedback on long collections.

For premium placements that need a banner image and richer per-tile chrome, reach for [`ProductSliderShowcase`](/laioutr-ui/shop/product-slider-showcase) instead.

Auto-import tag: `<LProductSlider>`.

## Key Business & UX Benefits

- Cross-sells, related products, and recently-viewed strips are proven AOV and discovery levers, all from one slider component.
- Horizontal strip surfaces a full collection without consuming the vertical real estate a grid demands, keeping more content above the fold.
- Top or bottom nav placement and the optional scrollbar let merchandising tune browsing feedback per page without code changes.
- Heading, subline, and single CTA give campaign teams a clear narrative slot above each strip, so collections sell themselves as a story.

:::tip
Pro-Tip from Larry: Use `ProductSlider` for cross-sells and related products so collections are visible without a full grid.
:::

## Feature List

::features
---
items:
  - "Horizontal strip layout shows a full collection without consuming the vertical space a grid demands"
  - "Content header carries a heading, subline, and single CTA so each strip reads as a campaign story"
  - "Navigation buttons can sit at the top or bottom of the strip, tuned per page without touching code"
  - "Optional scrollbar gives shoppers extra browsing feedback when collections run long"
  - "Drop-in for cross-sells, related products, recently-viewed lists, and home-page category highlights"
  - "Step up to ProductSliderShowcase when a placement needs a banner image and richer per-tile chrome"
---
::

## Analytics in Studio

The Product Slider block (`BlockProductSlider`) and the Product Slider section (`SectionProductSlider`) report `ecommerce/view_item_list` once at least half of the slider is on screen, with the slider's heading as `listName`. A click on a tile's link reports `ecommerce/select_item` with the product's position in the slider, counted from 1.

A slider sends no `offset`, `filter` or `sorting`, so a destination can tell it apart from a listing's own results.

### Result id

::since-version{version="2.40.0" packages="@laioutr-app/ui" changelog="ui"}
::

When the answer of the block's query carries a result id (the query meta token `QueryResultId`), the block sends it as `resultId` on both events, so an analytics destination can send it back to the provider that answered. The block reads it with [`queryMetaOf`](/frontend/orchestr/queries), so it needs `@laioutr-core/orchestr` 0.86.0 or later. The Product Slider section sends no `resultId`.

## API Reference

::component-meta{:name="ProductSlider"}
::
