---
title: Loading States
description: How a page opens with the data the browser already has, how a section or block marks the data it does not wait for, and how it shows what is still on the way.
seo:
  title: Loading States
  description: How a page opens with the data the browser already has, how a section or block marks the data it does not wait for, and how it shows what is still on the way.
sitemap:
  loc: /apps/app-development/loading-states
  lastmod: 2026-12-27
  changefreq: monthly
  priority: 0.9
docsSync:
  verified: 2026-12-27
  sources:
    - packages/core-types/src/orchestr/loading.ts
    - packages/orchestr/src/runtime/types/client/ReadState.ts
    - packages/orchestr/src/runtime/app/imports/defineClientQueryHandler.ts
    - packages/orchestr/src/runtime/app/engine/readState.ts
    - packages/frontend-core/src/runtime/app/lib/page/opening/needOf.ts
    - packages/frontend-core/src/runtime/app/lib/page/opening/useEarlyPage.ts
    - packages/frontend-core/src/runtime/app/lib/page/opening/visibleParts.ts
---

::since-version{version="0.105.0" packages="@laioutr-core/orchestr, @laioutr-core/frontend-core" changelog="orchestr"}
::

A visitor clicks a product tile. The browser already has the name, the brand, the price and the cover image of that product, because the tile shows them. The product page can open with this data at once, and the rest follows with the answer of the server.

Your sections and blocks decide how much of the page the visitor sees at the click. Mark each part of the data that the page does not need to wait for:

```ts
{
  type: 'query',
  name: 'product',
  label: 'Product',
  entityType: 'Product',
  singleEntity: true,
  components: [ProductBase, ProductInfo, { token: ProductRating, loading: 'non-blocking' }],
}
```

## What shows at the click

A click on a link opens the new page as soon as one of its sections has all the data it waits for. The page then shows from the top down to the first section or block that still needs data. That part and everything below it follow when the data is there, so nothing moves down while the visitor reads. Inside a section, each slot follows the same rule.

The page waits for all its data, with no early part, in these cases:

- the first visit, which the server renders
- back and forward, and a URL with a hash, because the scroll position needs the full height of the page
- a page with more than one variant, because a rule can read page data to select the variant
- a page none of whose sections has known data, or that could only show placeholders
- the preview in Studio and the content preview

## Mark what the page does not wait for

`loading` works on a component, on a link and on a whole query field:

```ts
{
  type: 'query',
  name: 'product',
  label: 'Product',
  entityType: 'Product',
  singleEntity: true,
  components: [ProductBase, { token: ProductMedia, loading: 'non-blocking' }],
  links: {
    'ecommerce/product/variants': {
      entityType: 'ProductVariant',
      components: [ProductVariantBase, ProductVariantPrices],
      loading: 'non-blocking',
    },
  },
}
```

| `loading` | A click on a link | The server render |
| --- | --- | --- |
| `'blocking'` (default) | The section or block shows when the value is there. | Has the value. |
| `'non-blocking'` | The section or block shows without the value. | Has the value. |

The mark counts for the section or block that sets it. When a second block on the page asks for the same component without the mark, that block waits and the first one does not.

`'eager'` and `'lazy'` are old names of `'blocking'`, and both still work.

## Show what is on the way

A marked component or link can be missing, so its type includes `undefined`. The entity says in `states` how far it is, under the name of the component or the link:

```vue [blocks/BlockProductRating.vue]
<script setup lang="ts">
const props = defineProps(definitionToProps(definition));

const rating = computed(() => props.product?.components.rating);
const isOnTheWay = computed(() => props.product?.states.rating.status === 'pending');
</script>

<template>
  <RatingSummary v-if="rating" :rating="rating.average" :reviews-count="rating.count" />
  <div v-else-if="isOnTheWay" class="rating-placeholder" aria-hidden="true" />
</template>
```

| `status` | Meaning |
| --- | --- |
| `'pending'` | The value is on the way. |
| `'success'` | The value is there, also in `data`. |
| `'absent'` | The server answered, and there is no value. |
| `'error'` | The value did not load. `error` has the reason, and `data` the value from before, when there is one. |

Read the value first and the status only when there is no value. Give the placeholder the height of the finished content: the blocks below it then stay in their place when the value arrives.

## A query field that the page does not wait for

With the mark on the query field, the prop itself is the state, and the entities are in its `data`. A breadcrumb section uses this, because it stands above the product and would hold back the whole page:

```ts
{
  type: 'query',
  name: 'query',
  label: 'Data',
  entityType: 'BreadcrumbItem',
  components: [BreadcrumbItemBase],
  loading: 'non-blocking',
}
```

```ts
const items = computed(() => props.query?.data?.entities ?? []);
```

With `singleEntity`, `data` is the entity. `status` is `'absent'` when the query answers `notFound()`, or when a query with `singleEntity` finds no entity. The prop is `undefined` only when no query is bound in Studio.

## Name the entities of a query

The browser holds the product of a tile, but it does not know that the query of the product page will answer with it. A client query handler says so. Laioutr UI has one for `ProductBySlugQuery`. Add one for each query of your own that a list can prepare, in a client plugin:

```ts [src/runtime/app/plugins/clientQueryHandlers.client.ts]
import { BlogPostBySlug } from '@laioutr-core/canonical-types/blog';

export default defineNuxtPlugin(() => {
  defineClientQueryHandler(BlogPostBySlug, ({ input, cache }) => {
    const post = cache.bySlug('BlogPost', input.slug);
    return post ? [post.id] : 'defer';
  });
});
```

Return `'defer'` when the browser does not know the entity. The page then waits for the server. `cache` has the reads of [`useEntityCache`](/frontend/orchestr/client-store#read-stored-entities-with-useentitycache).

The server answers the query in every case, and its answer replaces what the handler named. When the server names a different entity, the page shows that one. The last handler for a query wins, so your app can replace the one of Laioutr UI.

## Check your sections and plugins

A page that opens early shows a section before the answer of the server. Three habits that worked before can now show old or missing data.

### Request each component that you read

A section or block that reads `product.components.media` must have `ProductMedia` in its own schema. A block that relies on the request of the block above it can now render before that component is there.

### Read props in a computed

A `setup` function runs once. The answer of the server can replace the price that a tile gave, and a link that is missing at first arrives later:

```ts
// Reads one time: the variants that arrive later never show.
const variants = props.product?.links['ecommerce/product/variants']?.entities ?? [];

// Follows the answer.
const variants = computed(() => props.product?.links['ecommerce/product/variants']?.entities ?? []);
```

The same holds for a function that you give the product to. Pass a getter, such as `() => props.product`, and read it with `toValue` inside a `computed`.

### Follow the page subject in a plugin

On a page that opens early, the Nuxt hook `page:finish` runs before the answer of the server. A plugin that needs the entity of the page follows [`usePageSubject()`](/frontend/features/pagetypes#read-the-page-subject-in-an-app) in its place. One that reads the title of the page listens to [`frontend-core:page:ready`](/frontend/features/hooks#page-ready).

## Related

::card-group
  :::card{title="Schema fields" to="/apps/app-development/schema-fields#query"}
  Declaring a query field with its components and links.
  :::

  :::card{title="Consuming Query Fields" to="/apps/app-development/consuming-query-fields"}
  Filters, sorting and pagination of a query prop.
  :::

  :::card{title="Queries" to="/frontend/orchestr/queries#running-a-query-from-a-component"}
  Running a query of your own from a component, with the same states.
  :::
::
