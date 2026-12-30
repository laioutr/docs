---
title: Client Store
description: What the browser keeps of the answers of your queries, and the composables that run a query, read stored entities, and fetch old answers again.
seo:
  title: Client Store
  description: What the browser keeps of the answers of your queries, and the composables that run a query, read stored entities, and fetch old answers again.
sitemap:
  loc: /frontend/orchestr/client-store
  lastmod: 2026-12-25
  changefreq: monthly
  priority: 0.9
changelogKeys:
  - useEntityCache
  - entityQueryOf
  - invalidateEntityQueries
  - fetchEntityQuery
docsSync:
  verified: 2026-12-25
  commit: 386a0f9eaea6
  sources:
    - packages/orchestr/src/runtime/app/imports/useEntityCache.ts
    - packages/orchestr/src/runtime/app/imports/entityQueryOf.ts
    - packages/orchestr/src/runtime/app/imports/fetchEntityQuery.ts
    - packages/orchestr/src/runtime/app/imports/invalidateEntityQueries.ts
    - packages/orchestr/src/runtime/types/client/EntityQueryTarget.ts
    - packages/orchestr/src/runtime/app/engine/entityReads.ts
    - packages/orchestr/src/runtime/app/stores/orchestr.ts
    - packages/orchestr/src/runtime/app/engine/facade.ts
    - packages/orchestr/src/runtime/types/client/ClientQueryResult.ts
    - packages/orchestr/src/runtime/app/engine/pageQuery.ts
  entries:
    - "@laioutr-core/orchestr@0.91.0#add-useorchestrentities-to-read-the-entities-that-the-or"
    - "@laioutr-core/orchestr@0.93.0#breaking-useorchestrstore-no-longer-returns-a-pinia"
    - "@laioutr-core/orchestr@0.94.0#a-list-can-load-more-pages-into-one-result-the-new-composab"
    - orchestr@0.102.0#three-names-complete-the-public-api-of-the-client-useentityq
    - orchestr@0.103.0#useentityquerycontrols-says-why-a-page-of-a-list-shows-no-en
---

Every query that a page runs ends up in the **client store** of Orchestr. The page renderer of Frontend Core runs the queries of a page through it, and the query props of your sections and blocks read their results from it. You call the store yourself when a component runs a query of its own, such as a cart that you load in the browser only:

```ts
import { GetCurrentCartQuery } from '@laioutr-core/canonical-types/ecommerce';
import { CartBase, CartCost } from '@laioutr-core/canonical-types/entity/cart';

const { data, status } = useEntityQuery(
  { id: 'cart', queryName: GetCurrentCartQuery, components: [CartBase, CartCost] },
  { loading: 'deferred' }
);
const cart = computed(() => data.value?.entities[0]);
```

The store exists once for each Nuxt app: once for each server render, and once in the browser. You reach it through auto-imported functions:

| You want to | Use |
| --- | --- |
| Show the data of a query in a component | [`useEntityQuery`](/frontend/orchestr/queries#running-a-query-from-a-component) |
| Run a query in a middleware, a plugin or an event handler | [`fetchEntityQuery`](/frontend/orchestr/queries#running-a-query-outside-a-component) |
| Load more pages of a query prop, or link to them | [`useEntityQueryControls`](/apps/app-development/loading-more-pages) |
| Build the URL of a query with another page, sorting or filter | [`entityQueryUrl`](/frontend/orchestr/url-query-params#building-urls-with-entityqueryurl) |
| Read the entity that the page is about | [`usePageSubject`](/frontend/features/pagetypes#read-the-page-subject-in-an-app) |
| Read an entity that some query already loaded | [`useEntityCache`](#read-stored-entities-with-useentitycache) |
| Load a part of the query behind a query prop yourself | [`entityQueryOf`](#the-query-behind-a-prop-with-entityqueryof) |
| Open a page with the entities that the browser already has | [`defineClientQueryHandler`](/apps/app-development/loading-states#name-the-entities-of-a-query) |
| Fetch data again after something changed | [`invalidateEntityQueries`](#invalidating-results) |

The page renderer and `useEntityQuery` fetch an old answer again when the visitor comes back to it. [Freshness](/frontend/orchestr/freshness) describes when.

## How the store keeps results

### A result is read-only

The result, its list of entities, each entity and its map of components are frozen. A write to one of them throws, and so does an operation that changes the list in place, such as `entities.sort()`. Copy the list first. The value of a component is not frozen, but every reader shares it, so do not write to it.

An entity id that the server sends as a number is a string in a result.

### Entities are shared between queries

A result updates when its query gets a new answer, and also when the answer of a different query changes one of its entities. A product tile and a product page therefore show the same price.

### Equal queries share one result

Two queries with the same `queryName`, `app`, `arguments`, `filter`, `sort` and `pagination` have one result, whatever their ids and their components are. A second call waits for the request in flight, and calls in the same tick share one request.

A call that asks for components that the earlier answer of this query did not ask for sends one more request, for what the earlier answer covered and for the new parts. This happens even when the store holds those components from a different query. A new link is different: when the store already holds that link, with the same list inputs and the asked components, for each entity of the result, no request is sent.

### When a query fails

When the server answers with an error for the query as a whole, a reader that had an answer keeps it. A reader with no earlier answer gets an empty set and an error: check `error` or `status` of `useEntityQuery` before you show "nothing found". After an error for one link or one component, only the readers that asked for that part get it empty. A request that fails before any answer arrives, such as a network failure, leaves no mark, and the next call asks again.

## Invalidating results

::since-version{version="0.100.0" packages="@laioutr-core/orchestr" changelog="orchestr"}
::

Most invalidations need no code. An action names the queries it makes old [in its token](/frontend/orchestr/actions#stale-time-and-invalidation), and a component can add targets [for one call](/frontend/orchestr/actions#add-targets-for-one-call). Call `invalidateEntityQueries(target)` when something else changed the data, for example a third-party widget that writes to the cart:

```ts
await invalidateEntityQueries({ token: GetCurrentCartQuery });
```

| Target | Reaches |
| --- | --- |
| `{ token }` | Every query with this query token. |
| `{ queryId }` | The query with this id, and each query equal to it. |
| `{ entity: { entityType, id } }` | Every query whose answer holds this entity, also through a link. |
| `'all'`, or no argument | Every query. |

A query that a page or a component shows is fetched again at once and keeps its values until the new ones arrive. Any other query only becomes stale, so its next use asks the server. The promise resolves when those fetches have settled, and it never rejects. For reads of actions, use [`invalidateActionQueries`](/frontend/orchestr/actions#make-action-reads-old-from-other-code).

## Read stored entities with `useEntityCache()`

::since-version{version="0.102.0" packages="@laioutr-core/orchestr" changelog="orchestr"}
::

`useEntityCache()` reads the entities that the store already has. A read sends no request. It is tracked, so a `computed` over it updates when the entity arrives or changes, also through the answer of another query:

```ts
const cache = useEntityCache();
const product = computed(() => cache.bySlug('Product', slug));
const variantIds = computed(() =>
  product.value ? cache.linkedIds('Product', product.value.id, 'ecommerce/product/variants') : []
);
```

| Method | Returns |
| --- | --- |
| `get(entityType, id)` | The entity with this type and id, or `undefined`. |
| `bySlug(entityType, slug)` | The entity of this type whose `base` component has this slug, or `undefined`. With more than one match, the first entity that the store got. |
| `linkedIds(entityType, id, linkName)` | The ids that one link of one entity points to, from each page of the link that the store has loaded, in the order the store got them, with no duplicate. |

An entity is `{ id, entityType, components }`. `components` holds only the components that a query loaded. It is the object of the store: do not change it. No read gives an entity or an id that a resolver reported as not found.

::tip
`get` follows one entity. `bySlug` and `linkedIds` walk the whole store, so they run again at each change of it. Prefer `get` where you know the id.
::

## The query behind a prop with `entityQueryOf()`

::since-version{version="0.103.0" packages="@laioutr-core/orchestr" changelog="orchestr"}
::

A section sometimes needs entities of its query prop that the page did not load, such as the last products of a slider that loops. `entityQueryOf(set)` gives a copy of the query that filled the prop. Give the copy an `id` and a `pagination` of its own, and load it:

```ts
const query = computed(() => entityQueryOf(props.products));
const { data: lastProducts } = useEntityQuery(() =>
  query.value && {
    ...query.value,
    id: `${query.value.id}~tail`,
    isRoot: false,
    pagination: { offset: 40, limit: 20 },
  }
);
```

It returns `undefined` for a set that no query gave: the set of a link of an entity, or a copy of a set.

## The Nuxt app context

These functions need the Nuxt app context, as each composable does. Call them in a setup function or a plugin. On the server, call them before the first `await` of a function, or inside `nuxtApp.runWithContext()`:

```ts
nuxtApp.runWithContext(() => invalidateEntityQueries({ token: GetCurrentCartQuery }));
```

The reads of `useEntityCache()` can run later.

## Server render and hydration

At the end of a server render, the store hands what its queries answered to the browser in the payload of the page, in a private format. The store in the browser takes it before its first read, so the hydration sends no request.

A call in the browser reads the answer of the server render when its query is equal, also with a different query id. When it asks for no component or link beyond what the equal query of the server render asked for, it sends no request.

::warning
A query whose answer belongs to one visitor (a cart, a customer) must not run in a server render that a shared cache stores. The browser would read that shared answer. Run such a query in the browser only: pass `loading: 'deferred'` to `useEntityQuery`. See [SSR and Caching](/frontend/features/ssr-and-caching#handling-personalized-and-time-sensitive-content).
::

## Deprecated names

::warning
**Deprecated in Orchestr 0.102.0.** The names on the left still work, and a later release removes them. Your editor marks them as deprecated.
::

| Deprecated | Use |
| --- | --- |
| `useOrchestrStore().executeQueries()` with `getClientQueryResult()` or `getClientQueryList()` | `useEntityQuery` in a component, `fetchEntityQuery` elsewhere |
| `useOrchestrStore().invalidateQuery(id)` | `invalidateEntityQueries({ queryId: id })` |
| `useOrchestrStore().invalidateAllQueries()`, `invalidateOrchestrQueries()` | `invalidateEntityQueries()` and `invalidateActionQueries()` |
| `useOrchestrStore().entities` and `.links`, `useOrchestrEntities()` | `useEntityCache()` |
| `useOrchestrStore().getSubjectNotFound(query)` | [`usePageSubject()`](/frontend/features/pagetypes#read-the-page-subject-in-an-app) |
| `useOrchestrQueryState` | `useEntityQueryControls` |
| `buildQueryUrl`, `navigateQuery` | `entityQueryUrl` |
| `result` of `useEntityQuery` (since 0.105.0) | `data` |
| `server: false` of `useEntityQuery` and `useActionQuery` (since 0.105.0) | `loading: 'deferred'` |

Two of them behave differently from their replacement:

- **The old invalidations remove the answer.** Its readers are empty until your next call of `executeQueries`. `invalidateEntityQueries` keeps the answer on the page until the new one comes, and fetches it by itself.
- **The old reads of entities are not tracked.** `useOrchestrEntities()` and the fields `entities` and `links` give the state at the time of the call.

A component that loads a cart by hand becomes shorter:

```ts
// Before
const orchestr = useOrchestrStore();
const cart = ref();
const refresh = async () => {
  orchestr.invalidateQuery(query.id);
  await orchestr.executeQueries([query]);
  const result = orchestr.getClientQueryResult(query);
  if (result.status === 'ok') cart.value = result.entities[0];
};
onMounted(refresh);

// After
const { data } = useEntityQuery(query, { loading: 'deferred' });
const cart = computed(() => data.value?.entities[0]);
```

The cart actions name the cart query in their token, so the second version also needs no call after "add to cart".

`useClientEnv`, `useRenderQueryToWire`, `withoutPageParams`, `fetchTurboStream`, `errorFromUnknown`, `isErrorLike` and `isSerializedError` are internal to Orchestr. They leave the auto-imports in a later release and have no public replacement.

::warning
**Breaking in Orchestr 0.102.0.** The Nuxt app no longer provides `$buildQueryUrl` and `$navigateQuery`. Call `entityQueryUrl` instead.
::

### Migrating from Orchestr 0.92

Since Orchestr 0.93.0 the store is no Pinia store. These no longer exist:

- The Pinia API of the store: `$patch`, `$subscribe`, `$onAction`, `$state`, and `storeToRefs(useOrchestrStore())`.
- The state fields `queryResults` and `notFoundEntities`.
- `nuxtApp.payload.pinia.orchestr`. The new payload key holds a private format, so do not read it.
- The plugin name `orchestr:restore-raw-containers`. Remove it from `dependsOn`.

If you removed an entity type from the payload to keep it out of the HTML of a cached page, remove that hook and run the query with `loading: 'deferred'`.
