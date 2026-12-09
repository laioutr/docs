---
title: Caching
description: How Orchestr caches API data — query cache, link cache, and component cache. Configure strategies and cache keys for your own integrations.
links: []
seo:
  title: Caching
  description: How Orchestr caches API data — query cache, link cache, and component cache. Configure strategies and cache keys for…
sitemap:
  loc: /frontend/orchestr/caching
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/orchestr/src/runtime/server/imports/useCache.ts
    - packages/orchestr/src/runtime/server/lib/cache/types.ts
    - packages/orchestr/src/runtime/server/lib/cache/cacheReadCounters.ts
    - packages/orchestr/src/module.ts
    - packages/orchestr/src/runtime/server/lib/middleware/audience.ts
    - packages/orchestr/src/runtime/server/lib/query/queryRunner.ts
    - packages/orchestr/src/runtime/server/lib/query/queryMeta.ts
    - packages/shopify/src/runtime/server/shopify-helper/storeLocalization.ts
  entries:
    - orchestr@0.90.0#orchestr-records-the-audience-it-decided-for-a-request-on-e
    - orchestr@0.85.0#a-query-handler-can-return-typed-metadata-with-its-answer-d
    - orchestr@0.77.0#redisclientconfigapp-a-server-auto-import-next-to-user
    - orchestr@0.72.0#rediskeyprefixapp-a-server-auto-import-next-to-useredi
    - orchestr@0.61.0#every-cache-read-is-counted-as-opentelemetry-metrics-orche
    - orchestr@0.58.0#a-render-that-something-else-stores-now-skips-the-in-process
    - orchestr@0.57.0#cache-entries-can-be-invalidated-by-tag-instead-of-waiting-o
    - orchestr@0.52.0#orchestrs-query-link-and-component-caches-run-on-a-new-cac

---

Orchestr caches results from query handlers, link handlers, and component resolvers so repeated requests skip external API calls. The cache layer is built on [unstorage](https://unstorage.unjs.io) (Nitro's storage abstraction), so you can swap drivers (in-memory, Redis, etc.) per environment.

By default, handlers are **not cached**. You opt in per handler by adding a `cache` property.

## Cache layers

Orchestr maintains four separate cache layers, all stored under the `cache:orch:i` namespace with different prefixes (`q`, `l`, `c`, `pi`):

| Layer           | Cached data                                                        | Key shape                                          | Configured on              |
| --------------- | ------------------------------------------------------------------ | -------------------------------------------------- | -------------------------- |
| **Queries**     | Query handler results (IDs, totals, filters, optional passthrough) | `{token}:{env}:{offset}-{limit}:{sort}:{filters}:{input}` | Query handler `cache` |
| **Links**       | Link handler results, one entry per source entity                  | `{sourceType}:{sourceId}:{token}:{env}:{offset}-{limit}:{sort}:{filters}` | Link handler `cache` |
| **Components**  | Resolved entity components (per entity, per component)             | `{entityType}:{entityId}:{component}:{env}:{keySuffix?}` | Component resolver `cache` |
| **Page index**  | Enumerated pages, search results, counts, locate results           | `{tier}:{pageType}:{market}:{locale}:…`            | Page index `cache`         |

The page-index layer follows its own rules: it is on by default, keys itself from the resolved market and locale rather than from a `buildCacheKey`, and serves stale while refreshing. See [Page Index caching](/frontend/orchestr/page-index#caching).

## The automatic client-env segment

Every cache key carries a segment derived from the [client environment](/frontend/orchestr/client-env), so a multi-language storefront can never serve cross-locale data:

```
{locale}:{currency}:{market}:{published|preview}
```

Those four values are digested into one short segment. It deliberately does **not** widen as `ClientEnv` grows, because a field added for some other reason would silently rotate every cache key.

### Adding a dimension of your own

When your responses vary on something those four do not cover — a customer group, a price list, a store selection — contribute a segment from a Nitro plugin:

```ts
// server/plugins/cacheKey.ts
export default defineNitroPlugin((nitroApp) => {
  nitroApp.hooks.hook('orchestr:client-env-key:build', ({ clientEnv, parts }) => {
    const group = clientEnv.custom?.customerGroup;
    if (group) parts.push(`cg:${group}`);
  });
});
```

One handler reaches every cache layer, because queries, links, component resolvers and the page index all digest the same segment.

Three things to know:

- **Handlers run synchronously.** A handler cannot await. Resolve the value into `clientEnv.custom` earlier in the request and read it here.
- **Contributions are sorted, then joined to the four base values.** Two plugins key the same entry whichever registers first, and no handler can drop the market and let two of them share an entry.
- **Registering a handler rotates every cache key** for that project at the next deploy. That is correct, because the responses now vary on a dimension they did not before, but the first requests after the deploy all miss.

Contribute only what the response actually varies on. Push a request id and every request keys its own entry, which is a cache that never hits.

### Per-handler suffixes

A handler that varies on something no other handler does appends a scalar instead — `buildCacheKey` for queries and links, `getKeySuffix` for component resolvers:

```ts
getKeySuffix: (clientEnv) => clientEnv.market.slug,
```

`getKeySuffix` **extends** the environment segment rather than replacing it, so a resolver can never accidentally drop the market and let two storefronts share an entry.

Return a scalar, never `clientEnv` itself: `market` and `language` are cyclic, so `JSON.stringify(clientEnv)` throws.

::caution
[Content preview](/frontend/features/content-preview) bypasses all three cache layers entirely — a preview request behaves as if every handler were `strategy: 'live'`, reading nothing and writing nothing. Unpublished content is never stored and can never be served to a shopper.
::

## Strategies for queries and links

Query and link handlers use the same cache config shape:

```ts
cache: {
  strategy: 'ttl' | 'swr' | 'live',
  ttl: '10 minutes',          // HumanTtl: number (seconds) or string ('1 day', '2h')
  staleMaxAge?: '2 hours',    // swr only; defaults to '24 hours'

  pages?: 'first' | 'all',            // default 'first'
  filters?: boolean | string[],       // default false

  buildCacheKey?: (args) => string | null | undefined,
  shouldBypassCache?: (args) => boolean,
  includePassthrough?: boolean,       // queries only

  tags?: (args) => string[],          // queries only; see Invalidation
  absentMaxAge?: '1 minute',          // queries only; how long a notFound() answer is kept
}
```

| Strategy | Behavior                                                                                                                                                 |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `live`   | No caching. Handler runs on every request.                                                                                                               |
| `ttl`    | Cached for a fixed duration using the storage driver's native TTL. Entry is evicted after expiry.                                                        |
| `swr`    | Cached for `ttl`, then served stale for `staleMaxAge` while the handler re-runs behind the response. A refresh that fails keeps the last good value until the stale window closes. |

An entry occupies storage for `ttl` plus `staleMaxAge`, so a long stale window trades footprint for a cache that survives an upstream outage. Two concurrent readers of one stale entry schedule a single refresh.

### Not-found answers

A query that answers `notFound()` is stored as an **absence** under its own key, so each page, sort and filter of a multi query keeps its own. A hit answers `notFound()` again without running the handler.

- `absentMaxAge` sets how long. The default is the shorter of `ttl` and one minute, so a slug that comes back as a new product is served within a minute. `0` stores nothing.
- An absence has no stale window. The query token tag and the tags the handler declares invalidate it as they do a positive entry, but no entity tag names it, because it holds no id.
- A stale entry whose refresh answers `notFound()` becomes an absence.
- Component absences keep their own default, the shorter of `ttl` and five minutes.
- When a component resolver reports the entity of a single query's answer as not found, orchestr removes that query's entry instead of keeping the dead id. Other instances keep their in-memory copy for up to 30 seconds.

### Which requests are cached

Orchestr caches the first slice of a listing, unfiltered, and nothing else. The tail of a listing is cold, and a filter combination is unbounded, so both are opted into rather than out of.

| Option | Default | Widen it with |
| ------ | ------- | ------------- |
| `pages` | `'first'` — only `offset === 0` | `'all'` |
| `filters` | `false` — unfiltered requests only | `true`, or an allowlist of filter ids |

An allowlist entry asserts that the filter's value set is **bounded**. A boolean availability filter is a good candidate. A price range is not — every bracket a shopper drags would mint an entry.

`shouldBypassCache` refuses a request the two options above would admit. It runs after them and can only narrow them. Widening them is always safe: Orchestr keys the full request shape either way, so a wider gate changes *whether* an entry is written, never *what* it is keyed by.

### Building the key yourself

You usually should not. Orchestr keys the token, the environment, the requested slice, the sorting, the filters, and — for queries — the token's input. A token declaring a single property keys on that property's value, so a `by-slug` key stays readable.

`buildCacheKey` replaces only the trailing input segment. Returning `null` or `undefined` still refuses the cache, but prefer `shouldBypassCache` for that — it says so without also claiming to build a key.

For a **link**, `buildCacheKey` runs once per source entity, and `args.entityIds` holds the one source its key is for. So returning `cacheKeys.forEntityIds(args.entityIds)` names that source rather than the request, and returning `null` refuses the cache for that source alone while its siblings stay cached.

### The component segment

A handler may return different data for different requested components: fewer entity components, a narrower upstream fetch, a smaller passthrough dump. So the components a request asks for are part of the key.

The segment is bounded by what the handler declares:

| Handler | Keyed by |
| ------- | -------- |
| No `provides`, no `includePassthrough` | nothing — the key is unchanged |
| `provides` | the requested components that appear in `provides` |
| `includePassthrough: true` | every requested component |

Two requests asking for different component sets therefore get their own entries, and neither evicts the other.

**The contract this rests on:** narrow your **stored** value only by the components you declare in `provides`, plus your passthrough dump where `includePassthrough` is set. Narrowing an upstream fetch by any other component is safe while that narrowing reaches nothing the cache keeps — a fragment that shapes only the passthrough of an uncached handler, for instance.

### Query cache example

```ts
export default defineMyAppQuery({
  implements: ProductsByCategorySlugQuery,
  cache: {
    strategy: 'ttl',
    ttl: '1 day',
    filters: ['filter.v.availability'],
  },
  run: async (args) => { /* ... */ },
});
```

### Link cache example

```ts
export default defineMyAppLink({
  implements: ProductVariantsLink,
  cache: {
    strategy: 'ttl',
    ttl: '1 day',
  },
  run: async (args) => { /* ... */ },
});
```

### One link entry per source entity

A link handler is called with a set of source ids, but the cache stores **one entry per source**. An
entry therefore serves every later request whose set contains that source, so a listing that scrolls,
re-sorts or searches asks the handler only for the sources it has not seen. A partial hit costs one
batch read and one handler call, exactly as a full miss does.

The key opens with the source entity's type and id — the same address the component cache uses — so
one prefix reaches everything cached about an entity in either layer.

Three consequences for a handler author:

- **Your handler never builds the id segment.** The runner keys the source itself.
- **A subset call is normal.** `entityIds` holds what the cache could not answer, which is often
  fewer ids than the request carried. Resolve those and return links for them.
- **`validate` judges one source.** The response it receives holds that source's link, so `links`
  has one entry or none.

A source your handler returns no link for is stored as an absence, so it is asked for once rather
than on every request. Downstream it still arrives as `{ sourceId, targetIds: [] }`.

::warning
**A cached link handler's `passthrough` writes reach a consumer only on a cache miss.** A hit skips
the handler, so the writes never happen, and a partial hit makes them cover only the sources it had
to resolve. A consumer reading the token cannot tell either case from a handler that wrote nothing.

That is fine where the consumer resolves the data itself and treats the token as a shortcut. It is
silently wrong where the token is the consumer's **only** source — that consumer returns nothing on
every hit.

So: if a resolver depends on a link's passthrough, either the link cannot be cached, or the link
should carry the data itself. A handler that returns `entities` and declares them with `provides`
puts them in the cached entry, where they survive a hit. Reading from `passthrough` is unaffected.
::

### Passthrough and query cache

When a query handler stores data in `passthrough` that component resolvers depend on, set `includePassthrough: true`. The cache then stores and restores the passthrough dump alongside the query result. If a cached entry was stored without passthrough but the current request needs it, the cache returns a miss so the handler re-runs. Because that dump is narrowed by `requestedComponents`, an entry carrying one is keyed by the request's full component set. See [The component segment](#the-component-segment).

### Visitor metadata and the request's audience

::since-version{version="0.85.0" packages="@laioutr-core/orchestr" changelog="orchestr"}
::

A query handler can return metadata beside its ids, keyed by tokens defined with `defineQueryMetaToken`. Each token names an `audience`:

- `'shared'`: the value is the same for every visitor, and the query cache keeps it.
- `'visitor'`: the value belongs to one visitor. Orchestr strips it before it writes the query cache entry, so it never reaches another visitor through a hit. A token defined without `audience: 'shared'` counts as `'visitor'`.

Orchestr also decides an audience for each request to its endpoints. A browser call is for its own visitor, and `fetchTurboStream` sends `x-orchestr-audience: visitor`. A render whose page is cached downstream sends `shared`, and a request that sends no header is `shared` too. A `shared` request gets the answer without the visitor values. In development, orchestr warns once per query and token when it leaves one out.

Since 0.90.0, the decision is on `event.context.orchestrAudience` (`'visitor'` or `'shared'`). Read it there from server code that needs to know whether a response reaches one visitor, rather than trusting the header, which any caller can send.

## Component cache

The component cache stores resolved entity components per entity ID and component name. On each request, Orchestr:

1. Checks the cache for all requested `(entityId, component)` pairs
2. Runs component resolvers only for missing pairs
3. Writes newly resolved components back to the cache

This means different components can have different TTLs (e.g. product names cached for a day, prices for 15 minutes).

### Configuration

```ts
export default defineMyAppComponentResolver({
  entityType: 'Product',
  provides: [ProductBase, ProductPrices, ProductMedia],
  cache: {
    ttl: '1 day',
    swr: false,               // optional: serve stale while refreshing
    staleMaxAge: '2 hours',   // swr only; defaults to '24 hours'
    getKeySuffix: (clientEnv) => clientEnv.market.slug,
    components: {
      prices: { ttl: '15 minutes' },
      visits: { ttl: '1 hour', autoInvalidate: false },
    },
  },
  resolve: async (args) => { /* ... */ },
});
```

| Option         | Description                                                                                                                                                                          |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ttl`          | Default TTL for all components from this resolver.                                                                                                                                   |
| `swr`          | When `true`, the entry stays servable past `ttl` while the resolver re-runs behind the response.                                                                                     |
| `staleMaxAge`  | How long that stale window lasts. Read only when `swr` is on. Defaults to `'24 hours'`.                                                                                             |
| `getKeySuffix` | Receives the resolved [`ClientEnv`](/frontend/orchestr/client-env) and returns a suffix appended to cache keys (e.g. market slug, channel). Same entity cached separately per suffix. Must not reference handler arguments, and must return a scalar. |
| `components`   | Per-component overrides. Keys are component names (e.g. `'prices'`), values override `ttl` and `swr`.                                                                                |
| `enabled`      | Set to `false` to disable caching for this resolver.                                                                                                                                 |
| `autoInvalidate` | Defaults to `true`. Set `false` for a value the platform does not own, so an upstream change to the entity leaves it alone. See [Invalidation](#invalidation).                    |

## Storage and drivers

Orchestr registers two storage namespaces:

- `cache:orch:i`: used by the three cache layers above
- `cache:orch:u`: for app-level cached helpers (see below)

Both are namespaces below `cache`, so a project that mounts one driver at `cache` covers them.
Mounting at the full path works too, and the paths are short deliberately: every key carries its
namespace, so a longer one is paid on every read and every write.

In development, both use **LRU in-memory** drivers (max 5000 entries). In production, configure a persistent driver (e.g. Redis) via Nitro storage config for durable or shared caching across instances.

### The Redis connection

::since-version{version="0.52.0" packages="@laioutr-core/orchestr" changelog="orchestr"}
::

When the cache runs on Redis, three server auto-imports give an app access to it for what the cache API does not cover, such as counters, sets and locks.

| Import | Returns |
| ------ | ------- |
| `useRedis()` | Resolves to the cache's own Redis client (`await useRedis()`), or to `undefined` unless the internal cache resolved a Redis mount. |
| `redisClientConfig(app)` | Since 0.77.0. `{ url, keyPrefix }` for an app that opens its own client, or `undefined` when `useRedis()` has no connection to give. |
| `redisKeyPrefix(app)` | Since 0.72.0, deprecated since 0.77.0. Use `redisClientConfig(app)?.keyPrefix`. It keeps working. |

`useRedis()` is the connection the cache itself uses. Ordinary request and response commands are fine on it. `subscribe` and blocking reads are not: they take the connection over and stop the cache working on that instance. Open your own client for those, with `redisClientConfig(app)`.

`redisClientConfig(app)` answers:

- `url`: the cache's connection URL, credentials included. Never log it or send it to the browser.
- `keyPrefix`: `<scope>:app-<app>:`, where the scope is the cache mount's key base, or `app-<app>:` when the mount has none. Write every key below it, through your client's own key prefix option where it has one.

`app` must be a string matching `[a-z0-9-]+`, or the call throws a `TypeError`.

Keep these in mind for keys below `keyPrefix`:

- A scoped connection, as on Laioutr Cloud, refuses keys outside the tenant's scope, but not orchestr's keys or another app's. Staying below `keyPrefix` is your job.
- Nothing deletes them, not even a cache clear, so give each key an expiry.
- The cache evicts under memory pressure and, on Laioutr Cloud, is not persisted. Keep nothing authoritative in it.

On Laioutr Cloud the connection also refuses `@dangerous` commands (`INFO`, `KEYS`, `FLUSHDB` and others), `FUNCTION`, `SCRIPT FLUSH`, `SCRIPT KILL`, and channels outside the tenant's scope. ioredis needs `enableReadyCheck: false`, because its ready check calls `INFO`.

The answer reflects the mounts at the time of the call. On Laioutr Cloud the cache is mounted by a Nitro plugin that can run after an app's own, so call it on first use, not in a plugin body. Open one client per process, lazily: each one is another connection per instance.

### Clearing the cache

```text
POST /api/laioutr/orchestr/clear-cache
```

Clears the internal caches and the userland cache's default namespace. Restrict access in production.

### Cache metrics

::since-version{version="0.61.0" packages="@laioutr-core/orchestr" changelog="orchestr"}
::

Every read of an orchestr cache store, userland stores included, is counted as OpenTelemetry metrics:

| Counter | Counts | Attributes |
| ------- | ------ | ---------- |
| `orchestr.cache.reads` | Keys read, by the layer that answered. A key found in neither layer is an `l2` miss. | `orchestr.cache.namespace`, `orchestr.cache.layer` (`l1` or `l2`), `orchestr.cache.outcome` (`hit` or `miss`) |
| `orchestr.cache.stale` | Keys served stale, by age or by an invalidation. Also counted as hits. | `orchestr.cache.namespace` |
| `orchestr.cache.invalidated` | Keys a tag counter disowned. Also counted as a stale hit or a miss, by the entry's stale policy. | `orchestr.cache.namespace` |

They cost nothing without an OTel metrics SDK. Turn them off with the module option, or at runtime with `NUXT_ORCHESTR_CACHE_METRICS=false`:

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  orchestr: {
    cacheMetrics: false,
  },
});
```

## Invalidation

A TTL says how long you accept being wrong. Invalidation says you are wrong **now**.

Every cache entry carries tags, and invalidating one bumps a counter that every entry holding that tag is judged against. The cost is one command whatever the tag reaches, so a tag on ten entries and a tag on ten thousand cost the same. An invalidated entry is still served, and refreshed behind the response — so an invalidation costs a visitor no latency, and a popular entry cannot start a stampede.

### What is tagged for you

Component and link entries carry the entity they describe. There is nothing to author:

```ts
await invalidateTags([entityTag('Product', 'gid://shopify/Product/123')]);
```

That reaches every cached component and every cached link for that product, in every market and language.

### What you declare

A query result is a list, and no key names the list it is. Say so:

```ts
export default defineMyAppQuery({
  implements: ProductsByCategorySlugQuery,
  cache: {
    ttl: '5 min',
    tags: (args) => [args.categorySlug],
  },
  resolve: async (args) => { /* ... */ },
});
```

```ts
await invalidateTags([listTag('winter-sale')]);
```

Declare a tag for the empty case as much as the full one: an empty listing is an entry like any other, and without a tag nothing but its TTL reaches it.

Every query entry also carries its own query token, whether or not you declared anything:

```ts
await invalidateTags([queryTokenTag('ecommerce/product/by-category-slug')]);
```

That is the coarse lever, and the only one that reaches a **creation** — a new entity matches no existing entry, so no entity tag names it.

Tag names carry one of three prefixes, so a name you mint can never collide with an entity id: `entity:` for one entity, `list:` for a name you declared, `query:` for a query token. An app minting its own uses its package segment, as `app-myapp:stock-feed` does below.

### The API

`invalidateTags(names)` bumps every name you give it. Three builders name what it bumps, so you never spell a prefix yourself:

| Builder | The entries that carry it |
| --- | --- |
| `entityTag(type, id)` | every component and link entry for one entity |
| `listTag(name)` | every query entry a handler tagged with that name |
| `queryTokenTag(token)` | every entry of one query token, in every environment |

All four are server auto-imports. Pass every name to **one** `invalidateTags` call rather than calling it per name: the batch goes to the backend as a single round trip, so an entity and its children cost the same as the entity alone.

It needs a shared cache backend: without one it warns and does nothing, because an in-memory cache is private to one instance and there is nothing to tell the others.

An app that owns its own cached data can mint its own names, prefixed with the app segment so nothing collides:

```ts
await invalidateTags(['app-myapp:stock-feed']);
```

### Opting out

A component the platform does not own has no relationship to the upstream entity. Refetching a locally computed score every time a price changes upstream costs your own origin and buys nothing:

```ts
components: {
  visits: { ttl: '1 hour', autoInvalidate: false },
}
```

That entry is then reachable only by its TTL, or by a tag you invalidate yourself.

### What invalidation does not reach

**The in-process tier.** Each instance keeps a copy in memory for up to 30 seconds, and no invalidation reaches it — so a change takes effect after that window rather than instantly. Checking a counter on a batch that memory already answered would close the window at the cost of the round trip that tier exists to avoid. A render whose HTML is cached downstream for longer must skip that tier, or it bakes the short window into the long one.

**A route that says it is cached already skips it.** Orchestr reads the route's own rules on every request, so `isr` and `cache` need no server code beside them:

```ts
// nuxt.config.ts
routeRules: {
  '/**': { isr: 3600 },
},
```

`swr` counts too, because Nitro turns it into a `cache` rule before it reaches the server. `cache: false` turns the skip back off, and `isr` is read on its own — a deployment preset acts on `isr` where Nitro acts on `cache`, so one never cancels the other.

Such a rule does not reach the Orchestr endpoints (`/api/orchestr/...`). Orchestr keeps them out of every route cache with a rule of its own, so a query or an action from the browser uses the in-process tier as usual.

Call `setResponseCachedDownstream` for a cache Nuxt has no rule for — a CDN configured outside the project, a reverse proxy in front of it:

```ts
setResponseCachedDownstream(event);
```

**Anything whose platform publishes no event.** Shopify has no webhook for navigation menus or for online-store Pages, so those stay bound to their TTL. Choose that TTL as the staleness you accept, because nothing else will shorten it.

## Userland cache

For data outside query/link/component results (e.g. aggregated counts, resolved SEO URLs, system config), use `useUserlandCache`. `clear-cache` clears its default namespace (`useUserlandCache()` with no argument) together with the orchestr cache; a store under a namespace of your own is not cleared by it, and its entries leave when their window closes. It returns a cache store for the namespace you name, kept below orchestr's own userland root, with the same in-process tier, stale windows and tags as orchestr's own layers.

```ts [server/shopify-helper/storeLocalization.ts]
import { useRuntimeConfig, useUserlandCache } from '#imports';

const STORE_LOCALIZATION = { maxAge: '1 day' } as const;

export const getCachedStoreLanguages = async (client: ShopifyStorefrontClient, country: string | undefined) => {
  const key = country ?? 'default';
  const { storeDomain } = useRuntimeConfig()['@laioutr-app/shopify'];
  const cache = useUserlandCache<string[]>(`shopify:${storeDomain}:localization:languages`);

  const hit = await cache.readOne(key, STORE_LOCALIZATION);
  if (hit && !hit.absent) return new Set(hit.value);

  const languages = await fetchLanguages(client, country);
  // Fire-and-forget: the write lands behind the response.
  cache.writeOne(key, [...languages], STORE_LOCALIZATION);
  return languages;
};
```

The value type on the call pins the whole namespace, so a read and a write cannot disagree about the shape stored under one key. The store holds JSON, so store a `Set` or `Map` as an array and rebuild it on read.

| Method | Description |
| ------ | ----------- |
| `readOne(key, options)` | One key. Resolves `undefined` when nothing is servable. A cached absence is a hit with `absent: true`, and a hit carries `stale` when it wants a refresh. |
| `read(requests)` | A batch of `{ key, options }`, in one round trip. Answers `hits`, `missing` and `stale`. |
| `writeOne(key, value, options)` | One key. Returns at once; the write runs behind the response. Pass `ABSENT` to store an absence. |
| `write(writes)` | A batch of `{ key, value, options }`, in one round trip. |
| `remove(keys)` | Deletes the keys. |
| `getKeys(prefix?)` | Every key the store holds under `prefix`. |

Every read and write takes entry options. `maxAge` is the fresh window, in seconds or a string such as `'1 day'`. `staleMaxAge` adds a window after `maxAge` in which a read still answers the entry, marked `stale`; the store does not refresh it by itself. `absentMaxAge` sets how long an absence is kept, and `tags` names the counters that [invalidate](#invalidation) the entry.

`@laioutr-core/orchestr/types` exports `CacheStore`, `TypedCacheStore`, `EntryOptions` and `ABSENT`, so a helper that takes the cache as a parameter can name what it receives.

Because the storage is unprefixed beyond that, a key you build here carries the environment or it does not distinguish one storefront's data from another's. The auto-imported `cacheKeys` gives you the same segments orchestr uses for its own keys; see [Userland cache patterns](/frontend/orchestr/recipes/userland-cache-patterns#building-the-segments-with-cachekeys).

For function-level caching with automatic key management, you can also use Nitro's `defineCachedFunction` with `base: ORCHESTR_CACHE_KEY_USERLAND`.

::tip
For two patterns that come up across every connector (fire-and-forget background writes via `event.waitUntil`, and multi-tenant cache key composition), see the [Userland cache patterns](/frontend/orchestr/recipes/userland-cache-patterns) recipe.
::
