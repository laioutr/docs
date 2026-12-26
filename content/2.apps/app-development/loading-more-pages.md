---
title: Loading More Pages
description: How a block adds the next or the previous page of its query to the list in place, with useEntityQueryControls.
seo:
  title: Loading More Pages
  description: How a block adds the next or the previous page of its query to the list in place, with useEntityQueryControls.
sitemap:
  loc: /apps/app-development/loading-more-pages
  lastmod: 2026-12-25
  changefreq: monthly
  priority: 0.9
---

::since-version{version="0.94.0" packages="@laioutr-core/orchestr, @laioutr-core/frontend-core" changelog="orchestr"}
::

::note
Up to Orchestr 0.101 the composable was called `useOrchestrQueryState`. The old name is deprecated since 0.102.0 and still works.
::

A page link replaces the list with another page. A "load more" control keeps the list and adds the next page below it. The composable `useEntityQueryControls` gives a block the state and the controls of the list that one of its query props holds. The [Load more and Load previous blocks](#the-load-more-and-load-previous-blocks) of Laioutr UI use it.

This page builds on [Consuming Query Fields](/apps/app-development/consuming-query-fields), which describes the query prop itself.

## Quick start

```vue [components/BlockProductLoadMore.vue]
<script setup lang="ts">
const props = defineProps<{ products?: ClientEntitySet }>();

const { loadMore, hasMore, isLoadingMore, loadMoreError, nextPageHref } = useEntityQueryControls(() => props.products);
</script>

<template>
  <a v-if="hasMore" :href="nextPageHref" :aria-busy="isLoadingMore" @click.prevent="loadMore()">Load more</a>
  <p v-if="loadMoreError">The products did not load. Try again.</p>
</template>
```

Bind the block to the same query as the block that shows the list. The press adds the next page to that list, and the URL takes the new page number.

## What it returns

Give the composable the prop as the section or the block got it, as a getter. It returns:

::field-group{title="EntityQueryControls"}
  :::field{name="loadMore" type="() => Promise<void>"}
  Loads the page after the last loaded page into the list, then writes that page number to the URL with `router.replace`. The promise also resolves when the load fails: read `loadMoreError`.
  :::

  :::field{name="loadPrevious" type="() => Promise<void>"}
  Loads the page before the first loaded page into the list. The URL does not change.
  :::

  :::field{name="hasMore" type="ComputedRef<boolean>"}
  The server has a page after the last loaded page.
  :::

  :::field{name="hasPrevious" type="ComputedRef<boolean>"}
  The server has a page before the first loaded page. This is the case when a visitor opens a list on a later page.
  :::

  :::field{name="isLoadingMore / isLoadingPrevious" type="ComputedRef<boolean>"}
  A load in that direction is in progress.
  :::

  :::field{name="loadMoreError / loadPreviousError" type="ComputedRef<unknown>"}
  The error of the last load in that direction that failed, until the next load in that direction starts. The list keeps the pages it had.
  :::

  :::field{name="nextPageHref / previousPageHref" type="ComputedRef<string | undefined>"}
  The URL of the page after the last loaded page, or before the first loaded page. Undefined when the list has no such page. Read them in a template or in the setup function: they read the route of the app.
  :::

  :::field{name="emptyCase, lastPageHref, withoutFiltersHref" type="ComputedRef"}
  Why the page shows no entity, and the links out of it. See [When the list is empty](/apps/app-development/consuming-query-fields#when-the-list-is-empty). Since Orchestr 0.103.0.
  :::
::

## How the list grows

- `loadMore()` and `loadPrevious()` add one page to the list. Every block bound to the same query then gets all loaded pages in its prop: `entities` can hold more entities than the limit of the query, and `pagination` starts at the first loaded page and ends at the last one.
- Each entity is in the list one time.
- After `loadMore()`, the URL names the last loaded page. A reload or a shared link opens that page, and `loadPrevious()` then adds the pages before it.
- A page link, a filter change or a sort change starts the list again with one page.
- Before the first load, the prop holds the page that the URL names, as without the composable.

A prop from a link, a single-entity prop, a text template and an entity property always read the page that the URL names.

## When there are no controls

Then every value of a load is `false` or `undefined`, and a load does nothing:

- **The block passed a copy of the prop.** Pass the prop itself: `useEntityQueryControls(() => props.products)`.
- **The query has no page size.** It needs a limit in the request (the limit of the Studio binding, or `[l]` in the URL) or a `defaultLimit` on its query token. Without either, every page number reads the same entities. See [Queries](/frontend/orchestr/queries).
- **The offset of the query starts no page**, for example an offset of 10 with a limit of 24.

## Links without JavaScript

Render the control as a link to `nextPageHref` and call `loadMore()` on a plain click, as in the quick start. Without JavaScript, and for a click with a modifier key, the link opens the next page as a normal page. The server renders that page, so a search engine can follow it.

## Content that must stay when a page loads

`loadMore()` changes the page number in the URL. Content that uses the full path as a key would build again. Use a key without the query string instead, such as `route.path`.

The auto-import `withoutPageParams` is deprecated since Orchestr 0.102.0 and leaves the auto-imports in a later release.

## The Load more and Load previous blocks

Laioutr UI has two blocks for product lists. Bind each one to the same product query as the product listing block.

- **Load more** goes below the listing. It shows how many products are loaded of how many there are, and a button that adds the next page. It disappears after the last page.
- **Load previous** goes above the listing. It shows only when the list starts after page 1, for example when a visitor opens `?p=3`. The products that the visitor looks at stay in place while the page above them loads.

Both show an error line after a failed load, tell a screen reader the result, and keep the keyboard focus on the control. The components behind them are [`LoadMore`](/laioutr-ui/ui-kit/form/loadmore) and `LoadPrevious` in ui-kit.

## On the wire

A load sends the page number of the query, for example `{ "page": 3, "limit": 24 }`, or `{ "page": 3 }` for a query with no limit. The server computes the offset from the limit, or from the `defaultLimit` of the token. See [Wire Format → Pagination](/frontend/orchestr/wire-format#pagination).
