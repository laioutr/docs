---
title: Product Listing Grid
description: Responsive grid of product tiles for category, search, and brand listing pages.
playground:
  name: ProductListingGrid
  base: ui-blocks-productlistinggrid
  defaultStory: default
  height: 460px
seo:
  title: Product Listing Grid
  description: Responsive grid of product tiles.
sitemap:
  loc: /laioutr-ui/shop/product-listing-grid
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
links:
  - label: Figma
    icon: i-simple-icons-figma
    to: https://www.figma.com/design/92moLelAY8lh8mI0rhCGzy/laioutr-UI?node-id=14795-155216&t=D15GraY4m5o14KTa-4
    target: _blank
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui-app/src/runtime/app/block/BlockProductsListing.vue
    - packages/ui-app/src/runtime/app/analytics/useProductListView.ts
    - packages/ui-app/src/runtime/app/analytics/useSearchResultsView.ts
    - packages/ui-app/src/runtime/app/analytics/listTerms.ts
    - packages/ui-app/src/runtime/app/connected-components/ConnectedProductTileBasic.vue
    - packages/canonical-types/src/analytics/ecommerce/view-item-list.event.ts
    - packages/canonical-types/src/analytics/ecommerce/view-search-results.event.ts
    - packages/canonical-types/src/lib/core/result-id.meta.ts
  entries:
    - "@laioutr-app/ui@2.40.0#viewsearchresults-viewitemlist-and-selectitem-carry-a"
    - "@laioutr-app/ui@2.40.1#the-product-slider-and-the-product-listing-read-their-answer"
    - "@laioutr-app/ui@2.42.0#a-search-or-listing-page-reports-viewsearchresults-and"
    - "@laioutr-app/ui@2.43.0#viewsearchresults-and-viewitemlist-now-carry-where-the-s"
---

## Overview

`ProductListingGrid` is the responsive grid of [`ProductTileBasic`](/laioutr-ui/shop/product-tile-basic)s for category, search, and brand listing pages. It owns the responsive column counts so tiles stay aligned across breakpoints. Pair it with [`FilterBar`](/laioutr-ui/shop/filter-bar) above the grid and [`SortModes`](/laioutr-ui/shop/sort-modes) for sort controls.

Auto-import tag: `<LProductListingGrid>`.

## Key Business & UX Benefits

- Responsive column logic keeps tiles aligned from phone to wide desktop, so the listing always feels intentional rather than reflowed.
- One grid powers category, search, and brand pages, removing the cost of running three near-identical listing templates.
- Pairs directly with filter and sort components, so the full listing chrome composes from a small set of well-defined building blocks.

## Feature List

::features
---
items:
  - "Responsive column logic scales from phone to wide desktop without per-page layout overrides"
  - "Built on ProductTileBasic so every grid stays consistent with cross-sell and slider placements"
  - "Drives category, search, and brand listing pages from one component, removing parallel templates"
  - "Pairs directly with FilterBar above and SortModes alongside to assemble the full listing chrome"
  - "Accepts the products array shape from any commerce backend, so onboarding catalogs needs no tile rewrite"
---
::

## Analytics in the Product Grid block

The Product Grid block (`BlockProductsListing`) renders this grid in Studio and reports what it shows:

- `ecommerce/view_item_list` once at least half of the grid is on screen. A new answer in the same list (a filter, a sort, another page) reports again, and the same answer only once.
- `ecommerce/view_search_results` on a product search page, for every answer the page shows, as soon as the grid is mounted, also when the answer has no products. It carries the search term from the `q` URL parameter and the answer's total number of results as `resultCount`.
- `ecommerce/select_item` when a visitor opens a product through a tile's link. The add to cart button is not a selection.

Positions count from 1 across pages: with 24 products per page, the first product of page 2 is position 25.

### Result id

::since-version{version="2.40.0" packages="@laioutr-app/ui" changelog="ui"}
::

When the answer of the block's query carries a result id (the query meta token `QueryResultId`), all three events send it as `resultId`, so an analytics destination can send it back to the provider that answered. The block reads it with [`queryMetaOf`](/frontend/orchestr/queries), so it needs `@laioutr-core/orchestr` 0.86.0 or later.

### List terms

::since-version{version="2.43.0" packages="@laioutr-app/ui" changelog="ui"}
::

`view_item_list` and `view_search_results` also say which request the shown products answer:

- `offset`: the number of products before the shown page.
- `filter`: the filters the list was asked with, left out when there are none.
- `sorting`: the key of the sorting the answer came in.

A product slider sends none of them, so a destination can tell a category's own results from the other lists on its page.

## API Reference

::component-meta{:name="ProductListingGrid"}
::
