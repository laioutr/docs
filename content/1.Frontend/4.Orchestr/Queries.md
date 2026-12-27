---
title: Queries & Links
description: Queries fetch entities by input (e.g. a slug or search term). Links resolve relationships between entities (e.g. product → variants). Together they form the read-side of Orchestr.
links: []
seo:
  title: Queries & Links
  description: Queries fetch entities by input (e.g. a slug or search term). Links resolve relationships between entities (e.g.…
sitemap:
  loc: /frontend/orchestr/queries
  lastmod: 2026-12-25
  changefreq: monthly
  priority: 1.0
docsSync:
  verified: 2026-12-25
  commit: ae514bbcbe14
  sources:
    - packages/core-types/src/orchestr/queryMetaToken/defineQueryMetaToken.ts
    - packages/orchestr/src/runtime/server/lib/query/queryMeta.ts
    - packages/orchestr/src/runtime/app/imports/queryMetaOf.ts
    - packages/orchestr/src/runtime/server/lib/query/queryRunner.ts
    - packages/orchestr/src/runtime/server/imports/runQuery.ts
    - packages/orchestr/src/runtime/app/imports/useEntityQuery.ts
    - packages/app-ai-commerce/src/runtime/server/orchestr/product/search.query.ts
    - packages/ui-app/src/runtime/app/shared-fields/blogPostsByTopicsFields.ts
  entries:
    - "@laioutr-core/orchestr@0.85.0#a-query-handler-can-return-typed-metadata-with-its-answer-d"
    - "@laioutr-core/orchestr@0.86.0#a-query-result-is-plain-data-again-it-passes-through-the-pa"
    - "@laioutr-core/orchestr@0.89.0#a-query-handler-that-cannot-answer-returns-passon-as-it"
    - "@laioutr-core/orchestr@0.89.0#an-apps-server-code-can-run-another-apps-query-with-runqu"
    - "@laioutr-core/orchestr@0.72.0#a-query-field-can-request-an-entity-component-as-optional"
    - orchestr@0.100.0#useentityquery-takes-options-and-reports-more-of-its-state-a
    - orchestr@0.102.0#three-names-complete-the-public-api-of-the-client-useentityq

---

A product page needs to load a product by its URL slug. A category page needs to list products belonging to that category. A cart needs to show the items it contains. **Queries** and **links** are how you teach Orchestr to fetch this data from your backend.

```mermaid
flowchart LR
    FE["Frontend"]
    O["Orchestr"]
    Q["Query Handler<br/>(by-slug)"]
    CR["Component Resolver(s)<br/>(base, prices, media)"]
    L["Link Handler<br/>(variants)"]

    FE -->|"product/by-slug<br/>{ slug: 'sneaker-pro' }"| O
    O --> Q
    Q -->|"id: 'product-123'"| O
    O --> CR
    O --> L
    CR -->|"component data"| O
    L -->|"variant ids"| O
    O -->|"assembled response"| FE
```

## Queries

A **query** takes structured input and returns one or more entity IDs. Orchestr then passes those IDs to [component resolvers](/frontend/orchestr/component-resolvers) to fetch the actual data.

### Defining a Query Token

Every query starts with a **token** — the contract between your app and the frontend. It declares the query name, entity type, input schema, and whether it returns a single entity or a list.

```ts twoslash
// src/runtime/shared/tokens/store-locator.ts
import { z } from 'zod/v4';
import { defineQueryToken } from '@laioutr-core/core-types/orchestr';

export const StoreBySlugQuery = defineQueryToken('store-locator/store/by-slug', {
  entity: 'StoreLocation',
  type: 'single',
  label: 'Store by slug',
  input: z.object({
    slug: z.string(),
  }),
});
```

::tip
Place token files in `src/runtime/shared/` so both server handlers and frontend code can import the same token reference. See [Runtime layout](/apps/app-development/coding-standards#runtime-layout) for the full directory convention.
::

For queries that return lists, set `type: 'multi'` and optionally provide a `defaultLimit` for pagination:

```ts twoslash
import { z } from 'zod/v4';
import { defineQueryToken } from '@laioutr-core/core-types/orchestr';
// ---cut---
export const StoreSearchQuery = defineQueryToken('store-locator/store/search', {
  entity: 'StoreLocation',
  type: 'multi',
  label: 'Store search',
  input: z.object({
    query: z.string(),
    radius: z.number().optional(),
  }),
  defaultLimit: 20,
});
```

::warning
The `input` schema is for query-specific parameters only (slugs, search terms). Don't include `page`, `limit`, `sort`, or filter selections. Orchestr injects those as separate `pagination`, `sorting`, and `filter` arguments to your handler. See [Handler arguments](#handler-arguments).
::

#### Query token fields

| Field          | Required | Description                                                                                     |
| -------------- | -------- | ----------------------------------------------------------------------------------------------- |
| `entity`       | yes      | The entity type this query returns (e.g. `'Product'`, `'Category'`).                            |
| `type`         | yes      | `'single'` for one result, `'multi'` for paginated lists.                                       |
| `label`        | yes      | Human-readable name, shown in Orchestr DevTools and Studio.                                     |
| `input`        | no       | Zod schema for the query input. Omit for queries with no parameters.                            |
| `defaultLimit` | no       | Default page size for `multi` queries. When set, `pagination` is always defined in the handler. |
| `description`  | no       | Longer description for documentation and tooling.                                               |

Set `defaultLimit` on a `multi` query that a page lists. Without it, a request with no limit has no page size: every page number reads the same entities, and [`useEntityQueryControls`](/apps/app-development/loading-more-pages) gives such a query no controls to load more.

### Writing a Query Handler

A query handler is a file in your app's `orchestr/` directory. It implements a query token and returns entity IDs.

Here is a single-entity query:

```ts
// src/runtime/server/orchestr/StoreLocation/by-slug.query.ts
import { StoreBySlugQuery } from '../../shared/tokens/store-locator';
import { defineMyAppQuery } from '../../middleware/defineMyApp';

export default defineMyAppQuery(
  StoreBySlugQuery,
  async ({ input, context, notFound }) => {
    const store = await context.storeApi.getBySlug(input.slug);

    if (!store) return notFound();

    return { id: store.id };
  },
);
```

And a multi-entity query with pagination, sorting, and filters:

```ts
// src/runtime/server/orchestr/StoreLocation/search.query.ts
import { StoreSearchQuery } from '../../shared/tokens/store-locator';
import { defineMyAppQuery } from '../../middleware/defineMyApp';

export default defineMyAppQuery({
  implements: StoreSearchQuery,
  run: async ({ input, context, pagination, sorting, filter }) => {
    const result = await context.storeApi.search({
      query: input.query,
      radius: input.radius,
      limit: pagination.limit,
      offset: pagination.offset,
      sorting,
      filter,
    });

    return {
      ids: result.stores.map((store) => store.id),
      total: result.total,
      availableSortings: [
        { key: 'distance', label: 'Distance' },
        { key: 'name', label: 'Name A-Z' },
      ],
      sorting: sorting ?? 'distance',
    };
  },
});
```

::tip
There are two syntax forms for `defineMyAppQuery`. The short form passes `(token, handlerFn)` directly — use it for simple handlers. The object form with `{ implements, run }` gives you access to additional options like `cache` and `order`.
::

### Handler arguments

| Argument              | Available       | Description                                                                               |
| --------------------- | --------------- | ----------------------------------------------------------------------------------------- |
| `input`               | always          | Parsed and validated query input, typed from the token's Zod schema.                      |
| `pagination`          | `multi` queries | `{ limit, offset, page }`. Always defined when the token sets `defaultLimit`.             |
| `sorting`             | `multi` queries | The requested sorting key, if any.                                                        |
| `filter`              | `multi` queries | Selected filters from the frontend.                                                       |
| `requestedComponents` | always          | Which components the frontend needs. Use this to skip expensive API fields.               |
| `requestedLinks`      | always          | Which links (and their nested components) the frontend needs.                             |
| `shouldLoad`          | always          | Helper to check if a component or link path is requested. Accepts a string or path array. |
| `passthrough`         | always          | Store for passing raw data to component resolvers, avoiding duplicate API calls.          |
| `context`             | always          | Middleware-provided context (API clients, config, etc.).                                  |
| `$entity`             | always          | Type-safe entity builder, same as in component resolvers.                                 |
| `notFound`            | always          | Return `notFound()` when the thing the input names does not exist.                        |
| `passOn`              | always          | Return `passOn()` to let another app answer. See [Passing on](#passing-on-to-another-app) |

`pagination` has the same shape when the request names a page and when it names an offset. For a page, Orchestr computes the offset from the limit of the request, or from the `defaultLimit` of the token. Each link in `requestedLinks` carries its `pagination` as `{ offset, limit }`, computed the same way with the `defaultLimit` of the link token, so a handler can load a link together with its query. A link with no pagination in the request has none.

### Returning results

**Single queries** return `{ id }` — the ID of the matching entity:

```ts
return { id: 'store-123' };
```

**Multi queries** return `{ ids, total? }` — an array of entity IDs and optionally the total count for pagination:

```ts
return {
  ids: ['store-1', 'store-2', 'store-3'],
  total: 42,
  availableSortings: [{ key: 'distance', label: 'Distance' }],
  availableFilters: [{ id: 'city', label: 'City', type: 'list', presentation: 'text', values: [{ id: 'berlin', label: 'Berlin', count: 12 }] }],
  sorting: 'distance',
};
```

Each `availableSortings` entry is `{ key: string, label?: string }`, where `key` is the value passed back in the `sorting` request. For the shape of the `filter` argument and the four `availableFilters` variants (list, boolean, range, intervals), see [Filters](/frontend/orchestr/filters).

### When nothing exists

Return `notFound()` when the thing that the input names does not exist — a slug no product has, a category that was deleted:

```ts
run: async ({ context, input, notFound }) => {
  const response = await context.queryStorefront(ProductBySlugQuery, { handle: input.slug });
  if (!response.product?.id) return notFound();
  return { id: response.product.id };
},
```

- **A single query** returns `{ id }`, `{ entity }` or `notFound()`. The `id` is required, so `{}` and `{ id: undefined }` do not typecheck.
- **A multi query** returns `notFound()` when the thing its input names does not exist, for example the category of "products by category slug". An empty list, `{ ids: [] }`, stays a normal result.
- `notFound()` is a normal answer, not an error. orchestr writes no error log for it, sends a `queryNotFound` chunk in place of the result, and runs no links and no component resolvers for the query.
- Do not throw a not-found error from a query handler. A thrown error reaches the page as an error, and the page answers 200 with empty sections.

On a page, a not-found answer of the page's subject query makes the page answer 404 — see [Page types](/frontend/features/pagetypes#the-page-subject). Any other query that answers `notFound()` gives its sections no data.

::note
A handler in a dist built against an older orchestr can still answer a single query with no id. orchestr treats that as before — an empty result, a page with status 200 and a cache entry with the full `ttl` — and logs a deprecation warning once per handler that names it.
::

### Query metadata

::since-version{version="0.85.0" packages="@laioutr-core/orchestr, @laioutr-core/core-types" changelog="orchestr"}
::

A query handler can return typed metadata beside its ids: a provider's own id for the answer, for example, that analytics events later send back to that provider. Each piece of metadata has a token. Define it with `defineQueryMetaToken`, a name, a Zod schema and an `audience`:

```ts [canonical-types/src/lib/core/result-id.meta.ts]
import { defineQueryMetaToken } from '@laioutr-core/core-types/orchestr';
import { AnalyticsResultId } from '../../analytics/shared/AnalyticsResultId';

export const QueryResultId = defineQueryMetaToken('resultId', {
  schema: AnalyticsResultId,
  audience: 'visitor',
});
```

The name may contain only letters, digits, `_`, `-` and `/`; any other name throws. `audience` is required:

| Audience    | Meaning                                                                                                                                                      |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `'visitor'` | The value belongs to one answer for one visitor. Orchestr's query cache stores the answer without it, and a page rendered for a shared cache gets none. |
| `'shared'`  | The value is the same for everyone, and caches keep it.                                                                                                      |

Return the values under `meta`, keyed by token, in any single or multi answer:

```ts [server/orchestr/product/search.query.ts]
return {
  ids: result.ids,
  total: result.total,
  ...(result.resultId === undefined ? {} : { meta: { [QueryResultId]: result.resultId } }),
};
```

In development, orchestr checks each value against its token's schema and leaves out a value the schema refuses, with a warning that names the handler. A key that no token defines is left out the same way. Production skips the schema check. A value always reaches the page as the handler returned it, so a schema that transforms or defaults a value is not applied.

In a component, read one value with the auto-imported `queryMetaOf(entitySet, Token)` (since 0.86.0). It is typed by the token's schema, and it answers `undefined` when the answer carries no value for the token, and always for the entity set of a link:

```ts
const resultId = queryMetaOf(props.products, QueryResultId); // string | undefined
```

A query result stays plain data: the metadata is a record on the entity set, so the result passes through the payload, `structuredClone` and `JSON.stringify` unchanged.

### Passing on to another app

::since-version{version="0.89.0" packages="@laioutr-core/orchestr" changelog="orchestr"}
::

When more than one app implements a query, a handler that cannot answer a request returns `passOn()`, the way it returns `notFound()`. Orchestr then runs the handler that would answer if this app were not there, with the same arguments, and that handler's answer is the query's answer. Its links, component resolvers and metadata come from the app that answered.

`passOn({ filter })` gives the next handler another filter, and `passOn({ filter: undefined })` gives it none. Without a `filter` key, the next handler gets the same filter.

```ts [server/orchestr/product/search.query.ts]
export default defineAiCommerceQuery({
  implements: ProductSearchQuery,
  order: ORDER_BELOW_OTHER_PROVIDERS,
  run: async ({ input, filter, passOn }) => {
    const query = input.query.trim();
    // A blank search is always the shop's.
    if (query === '') return passOn();

    // A filter from the shop's facets means only the shop can apply it.
    const { own, shop } = filtersByOwner(filter);
    if (shop) return passOn({ filter: shop });

    // ...
  },
});
```

- Nothing is cached for a pass-on. The next handler runs with its own middlewares and caches under its own key.
- Pass on before you write to `passthrough`: the next handler reads the same store.
- Each app that passes on is left out for the rest of the run. When every app passes on, the query fails with an error.

### Running another app's query

::since-version{version="0.89.0" packages="@laioutr-core/orchestr" changelog="orchestr"}
::

Your server code can run a query through whichever app implements it, for example to turn a slug into a product id through the project's commerce app. `runQuery(token, input, { event, clientEnv })` is auto-imported on the server:

```ts [server/lib/productIdOf.ts]
import { runQuery } from '#imports';
import { ProductBySlugQuery } from '@laioutr-core/canonical-types/ecommerce';
import type { ClientEnv } from '#orchestr/types';
import type { H3Event } from 'h3';

export async function productIdOf(slug: string, event: H3Event, clientEnv: ClientEnv): Promise<string | undefined> {
  try {
    const answer = await runQuery(ProductBySlugQuery, { slug }, { event, clientEnv });
    return 'entity' in answer ? answer.entity.id : answer.id;
  } catch (error) {
    console.warn(`[ai-commerce] the page's product could not be read: ${String(error)}`);
    return undefined;
  }
}
```

The query runs inside the current request, with its context, middlewares and cache, as if it had come over the wire asking for no components and no links. Orchestr parses `input` with the token's schema and uses the token's `defaultLimit` for the pagination. `runQuery` answers what the handler answered: `{ id }`, `{ entity }`, `{ ids }`, `{ entities }` or a not-found answer, which has no id. A handler that passes on is followed as on the wire. Some handlers throw for input that names nothing, so catch errors where a missing entity must not fail your own handler.

### Running a query from a component

::since-version{version="0.56.0" packages="@laioutr-core/orchestr" changelog="orchestr"}
::

A section usually gets its data from a query bound on the page. When the section decides the input itself, for example from its static props, run the query with the auto-imported `useEntityQuery`. Pass it a wire query, or a ref or getter that returns one:

```ts [ui-app/src/runtime/app/shared-fields/blogPostsByTopicsFields.ts]
import { BlogPostsByTopics } from '@laioutr-core/canonical-types/blog';
import { BlogPostBase, BlogPostMedia } from '@laioutr-core/canonical-types/entity/blog-post';
import { unwrapToken } from '@laioutr-core/core-types/orchestr';
import type { QueryWireRequestQuery } from '#orchestr/types';

export const buildBlogPostsByTopicsQuery = ({ id, topicSlugs, limit }: { id: string; topicSlugs: string[]; limit: number }) =>
  ({
    id,
    queryName: unwrapToken(BlogPostsByTopics),
    arguments: { topicSlugs },
    components: [BlogPostBase, BlogPostMedia],
    pagination: { offset: 0, limit },
  }) satisfies QueryWireRequestQuery;
```

```ts [ui-app/src/runtime/app/section/SectionContentGrid.vue]
const topicsQuery = computed(() => {
  if (topicSlugs.value.length === 0) return undefined;
  return buildBlogPostsByTopicsQuery({ id: 'content-grid:posts-by-topics', topicSlugs: topicSlugs.value, limit: props.limit });
});

const { data: topicPosts } = useEntityQuery(topicsQuery);
const blogPosts = computed(() => topicPosts.value?.entities ?? []);
```

`useEntityQuery` returns:

| Field | Description |
| --- | --- |
| `data` | The entities of the query. `undefined` while the first answer is pending, when the first request itself failed, with no query, and when the handler answers that the subject does not exist. When the query fails as a whole on the server and there is no earlier answer, it is an empty set: check `status` or `error` as well. |
| `status` | `'pending'`, `'success'`, `'absent'` or `'error'`. It stays `'pending'` with no query. It is `'absent'` when the handler answers `notFound()`, for example for the cart of a visitor who has none. |
| `isPending` | `true` while there is a query and it has no result and no error. |
| `isFetching` | `true` while a request for the query runs, also one in the background. |
| `error` | The error of the last request that this component started (its first load, a changed query or `refresh()`) when the request itself failed. Also the error of a query that failed as a whole on the server when there is no earlier answer. With an earlier answer, a query that fails on the server and a fetch in the background that fails keep that answer and do not set `error`. |
| `refresh()` | Fetches the query again now, also when its answer is fresh. |

While the query is `undefined`, nothing runs. The result lands in the Orchestr store like a page query's, so its entities are cached and shared, and by default the query runs once on the server and hydrates on the client.

The second argument takes two options:

| Option | Default | Description |
| --- | --- | --- |
| `staleTime` | from the query token | Milliseconds until the answer is stale for this component. |
| `loading` | `'non-blocking'` | With `'deferred'`, the server render does not run the query. On the first page the browser runs it after the hydration. |

When the answer is older than its stale time, which is the `staleTime` option or else that of the query token, `useEntityQuery` fetches it again in the background, for example when the tab becomes visible again. See [Freshness](/frontend/orchestr/freshness).

To request a component that may have no app serving it, list it as `{ token: Component, optional: true }` in `components`. The answer then leaves the component out instead of failing the query, and the typed result marks it as possibly `undefined`.

A component or a link with `loading: 'non-blocking'` has its state in `states` of the entity, as in a [query field](/apps/app-development/loading-states#show-what-is-on-the-way).

::warning
**Changed in Orchestr 0.105.0.** After `notFound()`, `status` is `'absent'`. It was `'success'` with an `undefined` result before, so a check such as `status === 'success' && !result` no longer finds this case. `data`, `loading` and the form `{ token }` are new in this version. The earlier names `result`, `server: false` (now `loading: 'deferred'`) and `{ name }` still work, and the first two are deprecated.
::

### Running a query outside a component

::since-version{version="0.100.0" packages="@laioutr-core/orchestr" changelog="orchestr"}
::

In a route middleware, a plugin or an event handler, use the auto-imported `fetchEntityQuery(query)`:

```ts
const cart = await fetchEntityQuery({
  id: 'cart',
  queryName: GetCurrentCartQuery,
  components: [CartBase],
});
const itemCount = cart?.entities[0]?.components.base?.totalQuantity ?? 0;
```

It reads the same [client store](/frontend/orchestr/client-store) as `useEntityQuery`: a fresh answer needs no request, and it waits for a new answer when the stored one is stale. Pass `{ force: true }` as the second argument to ask the server in any case. The promise resolves with `undefined` when the handler answers that the subject does not exist, and rejects when the request or the query as a whole fails.

## Links

A **link** defines a relationship between two entity types — for example, a Product has Variants, or a Category has Products. Links resolve to a list of target entity IDs for each source entity.

### Defining a Link Token

```ts twoslash
// src/runtime/shared/tokens/store-locator.ts
import { defineLinkToken } from '@laioutr-core/core-types/orchestr';

export const StoreEventsLink = defineLinkToken('store-locator/store/events', {
  label: 'Store Events',
  source: 'StoreLocation',
  target: 'StoreEvent',
  type: 'multi',
  defaultLimit: 10,
});
```

#### Link token fields

| Field          | Required | Description                                                         |
| -------------- | -------- | ------------------------------------------------------------------- |
| `source`       | yes      | The source entity type (e.g. `'Product'`).                          |
| `target`       | yes      | The target entity type (e.g. `'ProductVariant'`).                   |
| `type`         | yes      | `'single'` for one-to-one, `'multi'` for one-to-many relationships. |
| `label`        | yes      | Human-readable name for tooling.                                    |
| `defaultLimit` | no       | Default page size for `multi` links.                                |
| `description`  | no       | Longer description for documentation.                               |
| `nullable`     | no       | Whether the link can be absent for some source entities.            |

### Writing a Link Handler

Link handlers are files in your app's `orchestr/` directory. They receive source entity IDs and return the target IDs for each source.

```ts
// src/runtime/server/orchestr/StoreLocation/events.link.ts
import { StoreEventsLink } from '../../shared/tokens/store-locator';
import { defineMyAppLink } from '../../middleware/defineMyApp';

export default defineMyAppLink(
  StoreEventsLink,
  async ({ entityIds, context, pagination }) => {
    const results = await context.storeApi.getEvents(entityIds, {
      limit: pagination?.limit ?? 10,
    });

    return {
      links: results.map((result) => ({
        sourceId: result.storeId,
        targetIds: result.events.map((event) => event.id),
        entityTotal: result.totalEvents,
      })),
    };
  },
);
```

::warning
Make a single batched API call for all `entityIds`, not one call per id. Most backends support a list filter (e.g. `?id[]=1&id[]=2` for REST or `where: { id_in: [...] }` for GraphQL); use it. Per-id calls turn one product listing into N+1 backend round-trips and dominate response time.
::

Like query handlers, link handlers also support the object form with `{ implements, run, cache }` for additional configuration.

### Link handler arguments

| Argument      | Description                                                   |
| ------------- | ------------------------------------------------------------- |
| `entityIds`   | Source entity IDs to resolve links for.                       |
| `pagination`  | `{ limit, offset, page }` when the token sets `defaultLimit`. |
| `sorting`     | Requested sorting key.                                        |
| `filter`      | Selected filters.                                             |
| `passthrough` | Access data passed from query handlers.                       |
| `$entity`     | Type-safe entity builder for inline entity data.              |

### Returning link results

**Multi links** return an array of `{ sourceId, targetIds }` mappings:

```ts
return {
  links: [
    { sourceId: 'store-1', targetIds: ['event-1', 'event-2'], entityTotal: 5 },
    { sourceId: 'store-2', targetIds: ['event-3'], entityTotal: 1 },
  ],
};
```

Each multi-link entry can also include `availableSortings` and `availableFilters` for that specific source (using the same shape as multi-query responses). See [Filters](/frontend/orchestr/filters) for the filter format.

**Single links** return `{ sourceId, targetId }` (singular) per entry:

```ts
return {
  links: [
    { sourceId: 'product-1', targetId: 'brand-abc' },
  ],
};
```

## Caching

Both query and link handlers support caching with a `cache` property:

```ts
export default defineMyAppQuery({
  implements: StoreSearchQuery,
  cache: {
    strategy: 'ttl',
    ttl: '1 hour',
    buildCacheKey: ({ input, pagination }) =>
      `${input.query}-${pagination.limit}-${pagination.offset}`,
  },
  run: async (args) => { /* ... */ },
});
```

| Strategy | Behavior                                                                      |
| -------- | ----------------------------------------------------------------------------- |
| `ttl`    | Cache the result for a fixed duration.                                        |
| `swr`    | Stale-while-revalidate — serve stale data while refreshing in the background. |
| `live`   | Disable caching (useful to explicitly mark a handler as uncacheable).         |

The `buildCacheKey` function receives the handler arguments and must return a unique string key. Return `null` or `undefined` to skip caching for a specific request.

A `notFound()` answer is cached too, as an absence, for `absentMaxAge` — by default the shorter of `ttl` and one minute.

See [Caching](/frontend/orchestr/caching) for the full reference.

## Query Template Providers

A **query template provider** supplies valid input presets for a query token. Studio uses these to offer autocomplete when editors configure page queries (e.g. "pick a category for this listing page").

Register a provider using the builder's `queryTemplateProvider` shortcut:

```ts
// src/runtime/server/orchestr/Product/byCategoryId.template.ts
import { ProductsByCategoryIdQuery } from '@laioutr-core/canonical-types/ecommerce';
import { defineMyAppQueryTemplateProvider } from '../../middleware/defineMyApp';

export default defineMyAppQueryTemplateProvider({
  for: ProductsByCategoryIdQuery,
  run: async ({ input, context }) => {
    const categories = await context.api.listCategories({ term: input.term, limit: 50 });

    return categories.map((cat) => ({
      input: { categoryId: cat.id },
      label: cat.name,
    }));
  },
});
```

The handler receives an `input` object with an optional `term` (the search text the editor typed in Studio) and returns an array of `{ input, label }` objects. Each `input` must match the query token's Zod schema.

Like other handlers, query template providers are auto-discovered from the `orchestr/` directory and support middleware context via the builder pattern.

### Provide templates for id queries, not slug queries

When the editor picks a template, Studio stores its `input` in the page config once. That one value is shared by every market and every language the project serves.

The provider, however, runs in whatever language Studio is set to at the time. If your backend translates slugs per language (Shopify translates handles, for example), a provider that returns slugs stores the slug of that one language. The query then resolves only in that language, and in every other market it throws a not-found error or renders nothing.

So if the entities come from a system with translatable slugs, register the provider on the **by-id** token:

| Picking          | Provide templates for              | Not for                              |
| ---------------- | ---------------------------------- | ------------------------------------ |
| A category       | `ecommerce/product/by-category-id` | `ecommerce/product/by-category-slug` |
| A single product | `ecommerce/product/by-id`          | `ecommerce/product/by-slug`          |

Slug queries remain right for **route-bound** queries such as `route.params.slug` on a product or listing page. There each language's URL supplies its own slug, so nothing language-specific is stored.

::warning
**An id that no longer resolves is not an error.** A by-id query handler can return the id without asking the backend, and the component resolvers then load the entity by id. If the entity was deleted, or is not available in the current market, the resolvers return nothing for it. The page still renders, but a block bound to that query receives an entity without components (`{ id, components: {} }`), not `undefined`. Guard on a component the block needs, such as `v-if="product?.components.base"`, rather than on the entity itself.
::

## Advanced

### Inline Entity Data

Instead of returning just IDs, query handlers can return entity component data inline. Declare the components your handler provides via `provides`, then return `{ entity }` (single) or `{ entities }` (multi) with pre-built entity objects using the `$entity` helper.

```ts
export default defineMyAppQuery({
  implements: StoreBySlugQuery,
  provides: [StoreLocationBase, StoreLocationAddress],
  run: async ({ input, context, $entity }) => {
    const store = await context.storeApi.getBySlug(input.slug);

    return {
      entity: $entity({
        id: store.id,
        [StoreLocationBase]: { name: store.name, slug: store.slug },
        [StoreLocationAddress]: { city: store.city, zip: store.zip },
      }),
    };
  },
});
```

**How** `provides` **interacts with component resolvers:** Orchestr splits the frontend's requested components into two sets based on `provides`:

- Components listed in `provides` are extracted from the query handler's inline entity data and returned directly.
- All remaining requested components are forwarded to [component resolvers](/frontend/orchestr/component-resolvers) as usual.

If your query handler declares `provides: [StoreLocationBase]` but the frontend also requests `address` and `media`, only `address` and `media` go to component resolvers. The query handler's inline data takes precedence for the components it declares. You do not need to provide all components; provide only those your query already has data for, and let resolvers handle the rest.

Use this when your backend already returns component data as part of the query response (e.g. a search endpoint that includes product names and prices). If the data requires a separate API call per entity, let component resolvers handle it instead.

::tip
For the pattern of providing one ephemeral component (search-position, attribution token) inline from a query handler while resolvers continue providing everything else, see the [Analytics components from query handlers](/frontend/orchestr/recipes/analytics-from-query-handlers) recipe.
::

### Inline Entity Data on Links

Link handlers can return entity component data inline too. Declare the components your link provides via `provides`, then return `entities` (with synthetic IDs and the `$entity` helper) per source mapping. The breadcrumb pattern is the canonical use case: each breadcrumb item is a one-shot projection of the source product, so there is no point indirecting through a component resolver.

```ts
import { ProductBreadcrumbLink } from '@laioutr-core/canonical-types/ecommerce';
import { BreadcrumbItemBase } from '@laioutr-core/canonical-types/entity/breadcrumb-item';

export default defineMyAppLink({
  implements: ProductBreadcrumbLink,
  provides: [BreadcrumbItemBase],
  run: async ({ entityIds, context, $entity }) => {
    const products = await context.api.getProductsWithCategory(entityIds);

    return {
      links: products.map((product) => ({
        sourceId: product.id,
        entities: [
          $entity({
            id: `breadcrumb:${product.category.id}`,
            base: () => ({
              name: product.category.name,
              link: { type: 'reference', reference: { type: 'Category', slug: product.category.slug, id: product.category.id } },
            }),
          }),
          $entity({
            id: `breadcrumb:${product.id}`,
            base: () => ({
              name: product.title,
              link: { type: 'reference', reference: { type: 'Product', slug: product.slug, id: product.id } },
            }),
          }),
        ],
      })),
    };
  },
});
```

Prefix the synthetic IDs with the source token (e.g. `breadcrumb:${sourceId}`) so they cannot collide with real entity IDs.

When the linked entities are real and reusable elsewhere (variants, related products, items in a list), return `targetIds` instead and let component resolvers populate them. That path benefits from the component cache and lets other queries reuse the same entities.

### Passthrough Data

**Passthrough** lets query handlers forward raw backend data to component resolvers and link handlers, avoiding duplicate API calls. Data flows one way: query handler sets it, downstream handlers read it.

Define a typed token with `createPassthroughToken`, then use the `PassthroughStore` API:

```ts
// tokens/passthrough.ts
import { createPassthroughToken } from '#orchestr/passthrough';
export const storeFragmentToken = createPassthroughToken<StoreApiResponse>('store-fragment');

// query handler
export default defineMyAppQuery(
  StoreBySlugQuery,
  async ({ input, context, passthrough }) => {
    const store = await context.storeApi.getBySlug(input.slug);
    passthrough.set(storeFragmentToken, store);
    return { id: store.id };
  },
);

// component resolver
export default defineMyAppResolver(
  StoreLocationBase,
  async ({ entityIds, passthrough, context }) => {
    const cached = passthrough.get(storeFragmentToken);
    const store = cached ?? await context.storeApi.getById(entityIds[0]);
    return { /* ... */ };
  },
);
```

The `PassthroughStore` exposes four methods:

| Method    | Description                                    |
| --------- | ---------------------------------------------- |
| `set`     | Store a value under a typed token.             |
| `get`     | Retrieve the value, or `undefined` if not set. |
| `require` | Retrieve the value, or throw if not set.       |
| `has`     | Check whether a token has been set.            |

#### Where to define passthrough tokens

Place every `createPassthroughToken` call your app makes in one file (e.g. `server/const/passthroughTokens.ts`) and namespace each token with your app's package id. The built-in connectors use `@laioutr-app/<app-name>/<token-name>`:

```ts
// src/runtime/server/const/passthroughTokens.ts
import { createPassthroughToken } from '#imports';
import type { ProductFragment, CartFragment } from '../types/storefront.generated';

export const productsFragmentToken = createPassthroughToken<ProductFragment[]>(
  '@laioutr-app/shopify/productsFragment',
);

export const cartFragmentToken = createPassthroughToken<CartFragment>(
  '@laioutr-app/shopify/cartFragment',
);
```

Centralizing the tokens stops two handlers from declaring the same token with different types. The namespace prefix prevents id collisions when several connector apps run in the same project.

### The `shouldLoad` helper

When your backend supports selective field loading (e.g. GraphQL), use `shouldLoad` to skip fields the frontend did not request:

```ts
const response = await context.queryStorefront(ProductBySlugQuery, {
  handle: input.slug,
  // Check if a direct component is requested
  includeMedia: shouldLoad('media'),
  includeDescription: shouldLoad('description'),
});
```

`shouldLoad` also accepts a **path array** to check components requested on nested links. Pass link tokens and component tokens to walk the wire query's link tree: each element except the last navigates into a link, and the last element checks for a component (or link) at that level.

Here is a real-world pattern from a category query that conditionally includes product data depending on what the frontend requested:

```ts
import { CategoryProductsLink, ProductVariantsLink } from '@laioutr-core/canonical-types/ecommerce';

export default defineMyAppQuery(CategoryBySlugQuery, async ({ input, context, shouldLoad }) => {
  const response = await context.api.getCategoryBySlug(input.slug, {
    // Direct components on the category itself
    includeBase: shouldLoad(CategoryBase),
    includeMedia: shouldLoad(CategoryMedia),

    // Does the frontend want the CategoryProducts link at all?
    includeProducts: shouldLoad([CategoryProductsLink]),

    // Components on the linked products (one level deep)
    includeProductBase: shouldLoad([CategoryProductsLink, ProductBase]),
    includeProductPrices: shouldLoad([CategoryProductsLink, ProductPrices]),
    includeProductMedia: shouldLoad([CategoryProductsLink, ProductMedia]),

    // Two levels deep: variant components on linked products
    includeVariants: shouldLoad([CategoryProductsLink, ProductVariantsLink]),
    includeVariantBase: shouldLoad([CategoryProductsLink, ProductVariantsLink, ProductVariantBase]),
  });

  // ...
});
```

Since tokens are strings at runtime, you can also pass plain strings (`shouldLoad('media')`, `shouldLoad(['ecommerce/product/variants', 'base'])`), but using imported tokens gives you type safety and rename support.

## File Organization

All files inside the `orchestr/` directory registered with `registerLaioutrApp` are auto-loaded — every exported handler (query, link, component resolver, action) is automatically discovered and registered. No special file suffixes or naming conventions are required.

That said, the existing Laioutr apps use a convention of `.query.ts`, `.link.ts`, `.resolver.ts` suffixes to make the handler type obvious at a glance:

```text
src/runtime/server/orchestr/
├── Product/
│   ├── bySlug.query.ts
│   ├── search.query.ts
│   └── base.resolver.ts
├── Category/
│   ├── bySlug.query.ts
│   └── products.link.ts
├── StoreLocation/
│   ├── by-slug.query.ts
│   ├── search.query.ts
│   └── events.link.ts
└── plugins/
    └── zodFix.ts
```

The directory structure and file names are purely organizational — use whatever makes sense for your team.
