---
title: Load More
description: Explicit-click pagination control that pairs a Load More button with a loaded-vs-total progress indicator and a back-to-top link.
playground:
  name: LoadMore
  base: ui-kit-molecules-loadmore
  defaultStory: default-case
  height: 460px
jiraIssueId: LUI-70
seo:
  title: Load More
  description: Explicit-click pagination control combining a Load More button with progress indicator.
sitemap:
  loc: /laioutr-ui/ui-kit/form/loadmore
  lastmod: 2026-12-25
  changefreq: monthly
  priority: 1.0

---

## Overview

LoadMore is an explicit-click pagination control for product listing pages. It renders `loadedCount` of `totalCount`, a progress bar tracking that ratio, an action button that emits `load-more` when clicked, and a back-to-top link below. There is no scroll listener and no auto-load: the consumer wires the click event to its own fetch logic. In a block, [`useEntityQueryControls`](/apps/app-development/loading-more-pages) gives the values for every prop.

With `href`, the button is a link to the next page: a plain click emits `load-more` and the page stays, while a click with a modifier key, or a page without JavaScript, opens the link.

The button and progress bar hide when `hasMore` is `false`. Without `hasMore`, they hide when `loadedCount >= totalCount`.

`LoadPrevious` is the same control for the page before the first loaded page, with `hasPrevious` in place of `hasMore`.

## Key Business & UX Benefits

- An explicit click button keeps the footer reachable, so links to support, policies, and trust signals stay discoverable on long catalogs.
- A visible progress indicator gives customers a sense of how much catalog remains, reducing the "no end in sight" feeling of infinite scroll.
- The back-to-top link in the same control lets shoppers reset to the top of the listing without scrolling manually.
- Leaving fetch logic in the consumer (via the `load-more` event) keeps the component reusable across product, review, and order-history listings without forking.

:::tip
Pro-Tip from Larry: Wire `@load-more` to `loadMore()` of `useEntityQueryControls` and pass `isLoadingMore` as `loading`, so a second click during the load does nothing.
:::

## Feature List

::features
---
items:
  - "`loadedCount` and `totalCount` props drive a built-in `ProgressBar`, so the indicator stays in sync with the data without extra wiring"
  - "`@load-more` event fires when the user clicks the action button, leaving fetch logic in the consumer's store"
  - "Auto-hides the button and progress bar when `hasMore` is `false`, or without `hasMore` when `loadedCount >= totalCount`, so the control disappears at the end of the list"
  - "`href` makes the button a link to the next page, so the list works without JavaScript and a modifier-key click opens the page"
  - "`invalid` and `errorMessage` show an error line after a failed load"
  - "`statusText` tells a screen reader the result of a load, and the keyboard focus stays on the control during and after the load"
  - "Built-in back-to-top link lets shoppers jump to the top of the listing without a separate component"
  - "`buttonVariant` (typed as `ButtonVariant`) and `buttonText` let consumers match the kit's CTA style and copy"
  - "`loading` flag forwards to the button's spinner state, and a click during the load emits nothing"
  - "Optional `entityName` localizes the displayed entity ('products', 'reviews', etc.) without forking the component"
---
::

## API Reference

::component-meta{:name="LoadMore"}
::
