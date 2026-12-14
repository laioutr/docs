---
title: Client Store
description: The client store of Orchestr in the browser and in the server render. Run queries, read their results, invalidate them, and read stored entities with useOrchestrStore and useOrchestrEntities.
seo:
  title: Client Store
  description: The client store of Orchestr in the browser and in the server render. Run queries, read their results, invalidate them, and read stored entities.
sitemap:
  loc: /frontend/orchestr/client-store
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 0.9
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/orchestr/src/runtime/app/stores/orchestr.ts
    - packages/orchestr/src/runtime/app/engine/facade.ts
    - packages/orchestr/src/runtime/app/imports/useOrchestrEntities.ts
    - packages/orchestr/src/runtime/app/imports/invalidateOrchestrQueries.ts
    - packages/orchestr/src/runtime/app/utils/orchestrFacade.ts
    - packages/orchestr/src/runtime/types/client/ClientQueryResult.ts
    - packages/orchestr/src/runtime/app/engine/pageQuery.ts
    - packages/frontend-core/test/fixtures/basic/pages/debug/orchestr-store.vue
  entries:
    - "@laioutr-core/orchestr@0.91.0#add-useorchestrentities-to-read-the-entities-that-the-or"
    - "@laioutr-core/orchestr@0.93.0#breaking-useorchestrstore-no-longer-returns-a-pinia"
    - "@laioutr-core/orchestr@0.94.0#a-list-can-load-more-pages-into-one-result-the-new-composab"
---

Every query that a page runs ends up in the **client store** of Orchestr. The page renderer of Frontend Core runs the queries of a page through it, and the query props of your sections and blocks read their results from it. You call the store yourself when a component runs a query of its own, such as a cart that you load in the browser only, or when something changes what a query would return.

The store exists once for each Nuxt app: once for each server render, and once in the browser. Two auto-imported composables give access to it:

| Composable | What it gives |
| --- | --- |
| [`useOrchestrStore()`](#useorchestrstore-queries-and-their-results) | Run queries, read their results, invalidate them. |
| [`useOrchestrEntities()`](#read-stored-entities-with-useorchestrentities) | Read entities and link ids that the store already has, with no request. |

To load more pages into a list, use `useOrchestrQueryState`, described in [Loading More Pages](/apps/app-development/loading-more-pages).

The page renderer and `useEntityQuery` fetch an old answer again when the visitor comes back to it. [Freshness](/frontend/orchestr/freshness) describes when.

## `useOrchestrStore()`: queries and their results

`useOrchestrStore()` returns a plain object (since Orchestr 0.93.0 it is no Pinia store) with these members:

| Member | Description |
| --- | --- |
| `executeQueries(queries, abortSignal?)` | Runs the queries. Resolves when each query has an answer or a failure. Rejects when the request fails, when `abortSignal` aborts, or when the answer of a query cannot be read. |
| `getClientQueryResult(query)` | The result of one query. Sends no request. |
| `getClientQueryList(query)` | The result of a query with each page that a list control loaded. Sends no request. |
| `getSubjectNotFound(query)` | Why the subject of a page does not exist, or `undefined`. |
| `invalidateQuery(queryId)` | Removes each result that a query with this id asked for. Sends no request. |
| `invalidateAllQueries()` | Removes each result and each not-found mark. Sends no request. |
| `entities` | Deprecated. Use [`useOrchestrEntities()`](#read-stored-entities-with-useorchestrentities). |
| `links` | Deprecated. Use [`useOrchestrEntities()`](#read-stored-entities-with-useorchestrentities). |

A query is a `QueryWireRequestQuery`: an `id`, a `queryName`, and optionally `app`, `arguments`, `filter`, `sort`, `pagination`, `components` and `links`. The [wire format](/frontend/orchestr/wire-format) describes each field.

This page from the Frontend Core test fixtures runs a query in the server render and reads its result:

```vue [frontend-core/test/fixtures/basic/pages/debug/orchestr-store.vue]
<script setup lang="ts">
import type { QueryWireRequestQuery } from '@laioutr-core/orchestr/types';

const store = useOrchestrStore();

const awaited: QueryWireRequestQuery = {
  id: 'awaited',
  queryName: FixtureSubjectBySlugQuery,
  arguments: { slug: 'alive' },
  components: [FixtureSubjectBase],
};

const view = computed(() => {
  const result = store.getClientQueryResult(awaited);
  if (result.status !== 'ok') return result.status;
  return result.entities[0]?.components.base?.name;
});

await store.executeQueries([awaited]);

const refresh = async () => {
  store.invalidateQuery('awaited');
  await store.executeQueries([awaited]);
};
</script>
```

### Reading a result

`getClientQueryResult(query)` returns a `ClientQueryResult` with a `status`:

| `status` | Meaning |
| --- | --- |
| `ok` | The result is a `ClientEntitySet`: `entities`, `pagination`, `entityType`, available sortings and filters, and the URL prefix of the query. |
| `loading` | A request for the query is in flight. |
| `not-found` | The query handler answered that the subject does not exist. |
| `error` | The store has no answer and no request is in flight: the query did not run yet, its request failed or was aborted, or an invalidation removed it. |

The read is reactive. Read it inside `computed` or a template, and it updates when the query settles, when a request ends with no answer, and when the answer of a different query changes one of its entities.

When the server answers a query with an error for the query as a whole, or its answer has no result for that query, and the query had no answer before, each reader of it, for each id and each set of components, reads `ok` with no entities until an invalidation removes it. When the query had an answer before, a reader that this answer covers keeps it, and only a reader that needs more reads `ok` with no entities. A request that fails before any answer arrives, such as a network failure or an abort, leaves no such mark: the readers read `error` and the next call asks again. After an error for one link or one component, only the readers that asked for that part read `ok` with no entities.

A result is read-only. The result, its list of entities, each entity and its map of components are frozen: a write to one of them throws, and so does an operation that changes the list in place, such as `entities.sort()`. Copy the list first. The value of a component is not frozen, but it is shared by every reader, so do not write to it.

An entity id that the server sends as a number is a string in a result.

### Equal queries share one result

Two queries with the same `queryName`, `app`, `arguments`, `filter`, `sort` and `pagination` have one result, whatever their ids and their components are. A second call waits for the request in flight. A call that asks for components that the earlier answer of this query did not ask for sends one more request, for what the earlier answer covered and for the new parts. This happens even when the store holds those components from a different query. A new link is different: when the store already holds that link, with the same list inputs and the asked components, for each entity of the result, no request is sent. Calls in the same tick share one request.

`invalidateQuery(id)` therefore removes the result for each query that is equal to the one with that id. A section that reads the same query under a different id has no data until the next call settles.

### Invalidating results

Call `invalidateQuery(queryId)` and then `executeQueries` again to load fresh data for one query, as the mini cart of Checkoutr does after a cart action:

```ts [app-checkoutr/src/runtime/app/blocks/CheckoutrMiniCart.vue]
const orchestr = useOrchestrStore();

const refresh = async () => {
  orchestr.invalidateQuery(query.id);
  await orchestr.executeQueries([query]);
  const result = orchestr.getClientQueryResult(query);
  if (result.status !== 'ok') return;
  cart.value = result.entities[0];
};
```

To drop every result, call `invalidateAllQueries()`, or the auto-imported shortcut `invalidateOrchestrQueries()`. Use it when something changes what every query would return but is not part of the queries themselves. Frontend Core already calls it when [content preview](/frontend/features/content-preview) is switched on or off, or its token changes.

An answer from before an invalidation does not come back. A request that fails leaves no `loading` result, and neither does one that you abort while no other caller waits for it: the next call asks again.

### Subject not found

`getSubjectNotFound(query)` tells a page why its subject does not exist:

| Value | Meaning |
| --- | --- |
| `{ source: 'query' }` | The query handler answered that the subject does not exist. |
| `{ source: 'component', entityId }` | A component resolver reported the first entity of the query as not found. |
| `undefined` | The subject exists, or the query has no answer yet. |

### `getClientQueryList(query)`

::since-version{version="0.94.0" packages="@laioutr-core/orchestr" changelog="orchestr"}
::

`getClientQueryList(query)` gives the result of a query with each page that a list control loaded: the entities of the pages in sequence, in one set, with an entity that two pages hold listed one time. For a list with one loaded page it is equal to `getClientQueryResult(query)`. Pass the query with the id of the list and the page of its last call: after `loadMore()` of `useOrchestrQueryState`, that is the page the URL now shows. The query of an earlier page, or an equal query under a different id, reads one page only. The list controls themselves are described in [Loading More Pages](/apps/app-development/loading-more-pages).

## Read stored entities with `useOrchestrEntities()`

::since-version{version="0.91.0" packages="@laioutr-core/orchestr" changelog="orchestr"}
::

`useOrchestrEntities()` reads the entities that the store already has. A read sends no request and is not reactive: it gives the state at the time of the call, so read again after a query settled.

| Method | Returns |
| --- | --- |
| `get(entityType, id)` | The entity with this type and id, or `undefined`. |
| `bySlug(entityType, slug)` | The entity of this type whose `base` component has this slug, or `undefined`. With more than one match, the first entity that the store got. |
| `linkedIds(entityType, id, linkName)` | The ids that one link of one entity points to, from each page of the link that the store has loaded, in the order the store got them, with no duplicate. |

An entity is `{ id, entityType, components }`. `components` holds only the components that a query loaded. It is the object of the store: do not change it.

None of the reads gives an entity that a resolver reported as not found, and `linkedIds` gives no such id.

```ts
const entities = useOrchestrEntities();
const product = entities.bySlug('Product', slug);
const variantIds = product ? entities.linkedIds('Product', product.id, 'ecommerce/product/variants') : [];
```

Use these reads in place of the deprecated store fields `entities` and `links`:

```ts
// before
const product = Object.values(useOrchestrStore().entities.Product ?? {}).find((entity) => entity?.components?.base?.slug === slug);

// after
const product = useOrchestrEntities().bySlug('Product', slug);
```

The fields still work. Each read gives a copy of the state at that time. The copy does not update, so do not change it, and read the field again after a query settled.

## The Nuxt app context

`useOrchestrStore()`, `useOrchestrEntities()` and `invalidateOrchestrQueries()` need the Nuxt app context, as each composable does. Call them in a setup function or a plugin. On the server, call them before the first `await` of a function, or inside `nuxtApp.runWithContext()`:

```ts [frontend-core/src/runtime/app/plugins/contentPreview.ts]
nuxtApp.runWithContext(() => invalidateOrchestrQueries());
```

The object that `useOrchestrStore()` returns, and the reads of `useOrchestrEntities()`, can run later.

## Server render and hydration

At the end of a server render, the store hands what its queries answered to the browser in the payload of the page, in a private format. The store in the browser takes it before its first read, so the hydration sends no request.

A call in the browser reads the answer of the server render when its query is equal, also with a different query id. When it asks for no component or link beyond what the equal query of the server render asked for, it sends no request. That holds until an invalidation removes that result: `invalidateQuery` with its id or the id of an equal query, `invalidateAllQueries()` or `invalidateOrchestrQueries()`.

::warning
A query whose answer belongs to one visitor (a cart, a customer) must not run in a server render that a shared cache stores. The browser would read that shared answer. Run such a query in the browser only, for example in `onMounted`. See [SSR and Caching](/frontend/features/ssr-and-caching#handling-personalized-and-time-sensitive-content).
::

## Migrating from Orchestr 0.92

Since Orchestr 0.93.0 the store is no Pinia store. Code that uses only the members in the [table above](#useorchestrstore-queries-and-their-results) keeps working. These no longer exist:

- The Pinia API of the store: `$patch`, `$subscribe`, `$onAction`, `$state`, and `storeToRefs(useOrchestrStore())`.
- The state fields `queryResults` and `notFoundEntities`.
- `nuxtApp.payload.pinia.orchestr`. Code that reads the old key gets `undefined`: with a guard it does nothing, and without one it throws and the render fails. The new payload key holds a private format, so do not read it.
- The plugin name `orchestr:restore-raw-containers`. Remove it from `dependsOn`.

If you removed an entity type from the payload to keep it out of the HTML of a cached page, remove that hook and run the query in the browser only:

```ts
// Before
nuxtApp.hook('app:rendered', () => {
  delete nuxtApp.payload.pinia.orchestr.entities.Cart;
});

// After
onMounted(() => useOrchestrStore().executeQueries([cartQuery]));
```

Also check code that writes to a result, sorts `entities` in place, keeps a reference to the `entities` or `links` field across a query, or calls the store after an `await` on the server. The sections above describe the current behaviour.
