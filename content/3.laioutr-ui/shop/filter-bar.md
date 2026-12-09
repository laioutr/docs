---
title: Filter Bar
description: Inline filter strip for product listing pages with current filters, sort, count, and an open-all-filters trigger.
playground:
  name: FilterBar
  base: ui-blocks-filterbar
  defaultStory: default
  height: 460px
seo:
  title: Filter Bar
  description: Inline filter strip for product listing pages.
sitemap:
  loc: /laioutr-ui/shop/filter-bar
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
aliases:
  - /laioutr-ui/shop/filters
links:
  - label: Figma
    icon: i-simple-icons-figma
    to: https://www.figma.com/design/L5EsT6m0VoOXsqqDHXtCe3/laioutr-SHOP?node-id=82-217205&m=dev
    target: _blank
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui/src/runtime/components/FilterBar/FilterBarControls.vue
    - packages/ui/src/runtime/components/FilterBar/types.ts
    - packages/ui/src/runtime/components/FilterBar/FilterBar.stories.ts
    - packages/ui-app/src/runtime/app/block/BlockFilterBar.vue
    - packages/ui-kit/src/runtime/app/locale/en.ts
  entries:
    - "@laioutr-core/ui@2.24.0#filterbar-accepts-showsortinglabel-which-renders-a-tran"
    - "@laioutr-app/ui@2.24.0#the-filter-bar-block-has-a-new-sorting-label-option-which"
---

## Overview

`FilterBar` is the inline filter chrome that sits above (or below) a `ProductListingGrid`. It surfaces the current filters as removable chips, the result count, the sort selector, and a button that opens the full [`FilterOffCanvas`](/laioutr-ui/shop/filter-off-canvas) sheet. Set `sticky` so the bar stays in reach while shoppers scroll long lists.

Pair `FilterBar` with `FilterOffCanvas` so casual filtering happens inline (chip removal, sort change) while deep filtering happens inside the sheet.

Auto-import tag: `<LFilterBar>`.

## Key Business & UX Benefits

- Active-filter chips with one-click remove keep the current search context visible, helping shoppers refine results instead of starting over.
- Sticky mode keeps sort and filter controls reachable on long listing pages, which is where shoppers typically narrow results before clicking into a PDP.
- Inline result count gives instant feedback on every filter change so shoppers know whether they're zeroing in or filtering too tightly.
- Pairs cleanly with the off-canvas sheet so casual chip-removal stays inline and deep filtering moves to a focused surface.

:::tip
Pro-Tip from Larry: Pair `FilterBar` (inline summary) with `FilterOffCanvas` (the off-canvas sheet) so casual filtering happens inline and deep filtering happens in the sheet.
:::

## Feature List

::features
---
items:
  - "Active-filter chips with one-click remove so shoppers refine the search without retyping or backing out"
  - "Inline result count updates with every filter change, giving instant feedback before shoppers commit to a click"
  - "Sticky mode keeps sort and filter controls within reach on long listing pages where most refinement happens"
  - "Open-all-filters trigger hands off to FilterOffCanvas for deep faceting, so the bar stays uncluttered"
  - "Sort selector integrated alongside the chips so sort and filter share one chrome rather than two separate strips"
---
::

## Sorting label

::since-version{version="2.24.0" packages="@laioutr-core/ui" changelog="ui"}
::

Set `showSortingLabel` to put a "Sort by" label in front of the sorting select. The text comes from the `filter.sortBy` locale message, so it follows the storefront's language. The label shows only while `availableSorting` has options: a bar with nothing to sort by renders neither the select nor the label.

::component-code{:name="LFilterBar" story-id="ui-blocks-filterbar--with-sorting-label"}
::

In Studio, the Filter Bar block offers the same option as the `Sorting label` checkbox. It is off by default and appears only once `Sorting` is ticked, so existing filter bars look unchanged.

## API Reference

::component-meta{:name="FilterBar"}
::
