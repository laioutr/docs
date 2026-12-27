---
title: Product Listing Grid
description: Responsive grid of product tiles for category, search, and brand listing pages.
playground:
  name: ProductListingGrid
  base: ui-blocks-productlistinggrid
  defaultStory: default
  height: 460px
changelogKeys: [ProductListingGrid]
seo:
  title: Product Listing Grid
  description: Responsive grid of product tiles.
sitemap:
  loc: /laioutr-ui/shop/product-listing-grid
  lastmod: 2026-12-27
  changefreq: monthly
  priority: 1.0
links:
  - label: Figma
    icon: i-simple-icons-figma
    to: https://www.figma.com/design/92moLelAY8lh8mI0rhCGzy/laioutr-UI?node-id=14795-155216&t=D15GraY4m5o14KTa-4
    target: _blank
docsSync:
  verified: 2026-12-27
  commit: f652de90f1d3
  sources:
    - packages/ui-app/src/runtime/app/block/BlockProductsListing.vue
    - packages/ui-app/src/runtime/app/analytics/useProductListView.ts
    - packages/ui-app/src/runtime/app/analytics/useSearchResultsView.ts
    - packages/canonical-types/src/analytics/ecommerce/view-item-list.event.ts
    - packages/ui-app/src/runtime/app/utils/productListItems.ts
    - packages/orchestr/src/runtime/app/imports/useEntityQueryControls.ts
    - packages/ui-app/src/runtime/app/shared-mappers/productTileMapper.ts
    - packages/ui/src/runtime/components/ProductListingGrid/ProductListingGrid.vue
  entries:
    - "@laioutr-app/ui@2.40.0#viewsearchresults-viewitemlist-and-selectitem-carry-a"
    - "@laioutr-app/ui@2.40.1#the-product-slider-and-the-product-listing-read-their-answer"
    - "@laioutr-app/ui@2.42.0#a-search-or-listing-page-reports-viewsearchresults-and"
    - "@laioutr-app/ui@2.43.0#viewsearchresults-and-viewitemlist-now-carry-where-the-s"
    - "@laioutr-app/ui@2.28.0#sectionproductdetail-and-blockproductslisting-can-emit-s"
    - "@laioutr-app/ui@2.20.0#the-product-tile-pins-a-variant-in-its-link-only-when-the"
    - "@laioutr-app/ui@2.18.0#a-productdetail-url-that-names-several-option-values-opens"
    - "ui@2.46.0#breaking-a-product-grid-with-no-products-shows-an-empty-stat"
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

## Empty state

::since-version{version="2.46.0" packages="@laioutr-core/ui, @laioutr-app/ui" changelog="ui"}
::

Fill the `empty` slot to show something in place of the grid while `products` is empty. The content of the default slot, which sits above the grid, stays. Without the slot, an empty grid shows no message.

The Product Grid block (`BlockProductsListing`) fills the slot with an [`EmptyState`](/laioutr-ui/ui-kit/general/emptystate) under the heading "No products found". The text and the link follow the reason the list shows no products, which the block reads from [`useEntityQueryControls`](/apps/app-development/loading-more-pages):

| Reason | Text | Link |
| --- | --- | --- |
| The visitor's filters leave no product | "Try fewer filters, or reset them all." | "Reset all filters", to the list without the visitor's filters |
| The page number is past the last page | "This page is past the end of the list." | "Go to the last page" |
| The list has no products, and the visitor set no filter | "There are no products to show here." | None |

A filter fixed in the block's query does not count as the visitor's. When the query failed, the block shows no empty state, so an outage does not read as "No products found".

On a page past the end, the Pagination, Load More and Load Previous blocks that are bound to the same query show nothing.

### Texts for your own locale

The texts sit under `productListing.empty` in the UI Kit messages. A locale you define in full with `defineLocale<Messages>` needs all five of them. A locale you build with `extendLocale` shows the texts of the locale it extends until you translate them. The English texts are:

```ts [locale/en.ts]
productListing: {
  empty: {
    heading: 'No products found',
    sublineFiltered: 'Try fewer filters, or reset them all.',
    sublinePastEnd: 'This page is past the end of the list.',
    sublineEmpty: 'There are no products to show here.',
    lastPage: 'Go to the last page',
  },
},
```

The link that resets the filters uses the existing text `filter.resetAll`.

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

## Structured data in the Product Grid block

::since-version{version="2.28.0" packages="@laioutr-app/ui" changelog="ui"}
::

On a category page (`ecommerce/product-listing-page`) or a product search page (`ecommerce/product-search-page`), the Product Grid block adds a schema.org `CollectionPage` and an `ItemList` of the products it shows to the page's structured data, for Google's product carousel. Each entry names the product, its product page URL, image, brand and offer. A product without a name or without a price above zero is left out. Positions continue after the products of earlier pages. On any other page type the block emits nothing.

The block's "Emit product list structured data" checkbox switches it. It is on for a block added in Studio. A block saved before the checkbox existed has no value for it and emits nothing until you tick the box. [Schema.org](/frontend/seo/schema-org) lists everything a page emits.

## Product links

The tiles of the Product Grid block link to the product page. A link names a variant in `?variant=` only when the connector authored the product's default variant (`ProductDefaultVariant.origin` is `authored`): by the variant's id, or by its option values when the connector names no id. A default the connector derived, for example from stock, stays out of the link, so a product keeps one URL while its sizes sell out. A connector that declares no origin counts as derived. The Product Slider blocks and sections build their tile links the same way.

On the product page, `?variant=` with a variant id opens that variant. With option values it opens the first variant that carries all of them, so `?variant=Red&variant=XL` opens the red variant in XL. Without `?variant=`, the page opens the product's default variant.

## API Reference

::component-meta{:name="ProductListingGrid"}
::
