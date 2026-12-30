---
title: Server-Side Rendering (SSR) and Caching
description: How the Laioutr frontend uses SSR, how to enable CDN caching with route rules, and how to handle multi-market setups and personalized content.
seo:
  title: Server-Side Rendering (SSR) and Caching
  description: How the Laioutr frontend uses SSR, how to enable CDN caching with route rules, and how to handle multi-market setups…
sitemap:
  loc: /frontend/features/ssr-and-caching
  lastmod: 2026-12-25
  changefreq: monthly
  priority: 1.0
changelogKeys:
  - keepOutOfRouteCaches
  - useOrchestrStore
  - cachedNotFoundPage
  - sharedCachePages
  - entryScript
  - pageChunks
  - prefetch
  - precompressAssets
docsSync:
  verified: 2026-12-22
  commit: 7a08e527ef95
  sources:
    - packages/kit/src/routeCache/keepOutOfRouteCaches.ts
    - packages/core-types/src/rc/RcCoreConfig.ts
    - packages/frontend-core/src/module.ts
    - packages/kit/src/hooks/laioutrImports.ts
    - packages/frontend-core/src/runtime/server/lib/cacheablePages.ts
    - packages/kit/src/definitionModules/definitionModulesPlugin.ts
    - packages/frontend-core/src/runtime/server/lib/sharedCacheHeader.ts
    - packages/kit/src/definitionModules/readSharedCache.ts
  entries:
    - frontend@0.93.0#new-keepoutofroutecachesroutes-keeps-the-server-routes-of-a-mo
    - frontend@0.93.0#a-broad-caching-route-rule-of-the-project-no-longer-reaches-th
    - orchestr@0.93.0#breaking-useorchestrstore-no-longer-returns-a-pinia-store-it-r
    - frontend@0.78.0#a-storefront-can-answer-requests-for-paths-that-no-route-kno
    - frontend@0.83.0#a-storefront-answers-requests-for-unknown-paths-from-a-404-p
    - frontend@0.82.0#a-project-can-split-its-browser-javascript-by-page-type-set
    - frontend@0.58.0#control-how-the-storefronts-own-javascript-reaches-the-brow
    - frontend@0.66.1#configentryscripthints-accepts-with-entry-for-projects
    - frontend@0.49.0#a-pages-render-config-is-now-cacheable-and-it-arrives-befo
    - frontend@0.50.0#compress-the-builds-javascript-and-css-ahead-of-time-by-wh
    - frontend-core@0.97.0#a-project-can-let-a-shared-cache-a-cdn-or-a-reverse-proxy-in

    - frontend-core@0.99.1#with-configpagechunks-on-an-app-can-replace-another-apps-sec
---

The Laioutr frontend is a Nuxt 3 app with **SSR enabled by default** and **no HTTP caching configured out of the box**. The server renders HTML for every request, hydrates on the client, and you opt in to CDN caching by adding route rules.

---

## Caching pipeline overview

Data passes through **three caching layers** before reaching the user:

```mermaid
flowchart LR
    A["Orchestr Entity Cache<br/>(Server)"] --> B["HTTP / CDN Cache<br/>(Edge)"] --> C["Orchestr Client Store<br/>(Browser)"]
```

| Layer                     | Where                     | What it caches                                                  | Configured via                                                                                      |
| ------------------------- | ------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| **Orchestr Entity Cache** | Nitro server (in-process) | Query, link, and component resolver results at the entity level | Per-handler `strategy`, `ttl`, `buildCacheKey` (see [Orchestr Caching](/frontend/orchestr/caching)) |
| **HTTP / CDN Cache**      | CDN edge or reverse proxy | Full HTML responses and API JSON responses                      | `Cache-Control` headers via `routeRules` or middleware                                              |
| **Orchestr Client Store** | Browser (in memory)       | Entity component data already loaded during the session         | Automatic; no configuration needed                                                                  |

::note
Orchestr's cache operates at the **entity component level**, not at the HTTP request level. Two different pages referencing the same product entity share cached component data on the server. This is separate from Nuxt's built-in `useFetch` / `useAsyncData` caching.
::

---

## Actions and SSR

When a component reads an action with [`useActionQuery`](/frontend/orchestr/actions#query), the action runs **once on the server** during SSR and the result is **transferred to the client** via the serialized payload. A fresh answer needs no second call on client hydration. With `server: false`, the browser calls the action after the hydration instead.

---

## Enabling CDN caching

To have a CDN cache SSR responses, send **Cache-Control** headers via **route rules**. A typical starting point:

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  routeRules: {
    // Default: short CDN TTL for HTML, no browser cache
    '/**': {
      headers: { 'Cache-Control': 'public, max-age=0, s-maxage=15, must-revalidate' },
    },
    // Don't cache session-specific pages
    '/checkout/**': { headers: { 'Cache-Control': 'private, no-store, no-cache' } },
    '/cart': { headers: { 'Cache-Control': 'private, no-store, no-cache' } },
    '/login': { headers: { 'Cache-Control': 'private, no-store, no-cache' } },
  },
});
```

::tip
You can also define the same rules under `nitro.routeRules` if you prefer to keep Nitro config separate. The behaviour is identical.
::

**TTL guidance:**

- **HTML** — keep TTL short (15-60 seconds) so new deploys propagate quickly and users don't get stale asset references.
- **Static assets** (JS, CSS, images) — long TTL (1 year) with cache-busting filenames; Nuxt handles this automatically.

### Caching API responses

Your own server routes can also be cached by the CDN. Add `routeRules` for those paths with an appropriate `Cache-Control` header. Do not cache mutation endpoints or routes that return user-specific data.

The Orchestr endpoints (`/api/orchestr/...`) cannot be cached with route rules. Each answer depends on the body of the request, and an action runs for one visitor. Orchestr adds its own route rule for these paths, with `cache`, `swr` and `isr` off and `Cache-Control: private, no-store`. A broad rule such as `'/**': { isr: 3600 }` does not reach them, so you do not need a rule of your own to exclude them. Orchestr caches the results of queries on the server itself. See [Orchestr Caching](/frontend/orchestr/caching).

Frontend Core does the same for its own endpoints that answer one caller: `/api/frontend/session` and the paths below it, `/api/frontend/preview-verify`, `/api/frontend/redirect-resolve`, the analytics ingest path, `/api/laioutr/**` and `/api/public/**`. Each has a route rule with `cache`, `swr` and `isr` off and `cache-control: private, no-store`. A rule of your own for a narrower path still decides for that path.

### Overriding from a module

In your module's setup, extend `nuxt.options.routeRules` to add cache rules for routes your module registers. Merge with existing rules rather than overwriting the whole object so other modules' rules are preserved.

### Keeping a module's routes out of route caches

::since-version{version="0.93.0" packages="@laioutr-core/kit" changelog="frontend"}
::

A project can cache its pages with one rule for `'/**'`. That rule also matches the server routes of your module. Nitro's route cache then takes each of them, for every method: the handler gets no request body and no cookie, and one answer is stored for each URL. For a route that answers one visitor, depends on the body of the request, or receives a webhook, that stored answer is wrong for the next caller.

Call `keepOutOfRouteCaches(routes)` from `@laioutr-core/kit` in the setup of your module, with each such route:

```ts [src/module.ts]
import { defineNuxtModule } from '@nuxt/kit';
import { keepOutOfRouteCaches } from '@laioutr-core/kit';

export default defineNuxtModule({
  setup() {
    keepOutOfRouteCaches(['/api/my-app/session', '/api/my-app/webhooks/**']);
  },
});
```

The helper adds one route rule for each given route when Nitro reads its config, so the rule also answers the rules that other modules add:

- `cache`, `swr` and `isr` are `false`.
- `cache-control` is `private, no-store`. The header reaches each answer whose handler sets no `cache-control` of its own.
- A project rule for exactly the same path keeps its other keys, such as `cors` or other headers, and loses `cache`, `swr`, `isr` and its `cache-control`.
- A project rule for a narrower path is not changed and still decides for that path.

The second argument is the Nuxt instance. It defaults to `useNuxt()`, so the call needs no argument inside `setup`.

### Edge caching on Laioutr Cloud

Laioutr Cloud serves every storefront through Cloudflare's edge, on its assigned hostnames and on a custom domain alike. The edge stores a response only when the response's own headers allow it, and it keeps a separate copy per hostname, path and query string.

| Request or response | What the edge does |
| --- | --- |
| No cache header | Not stored. Images, fonts and PDFs from `public/` are the exception: the edge keeps them for a day. |
| `s-maxage`, or `max-age` without `s-maxage` | Stored for that many seconds. |
| `stale-while-revalidate=<seconds>` | After the lifetime ends, the edge serves the stored copy for that many seconds more and refreshes it in the background. This needs a number, and the header must not contain `s-maxage` or `must-revalidate`. Otherwise the next visitor waits for the refresh. |
| An `isr`, `swr` or `cache` route rule | Stored for the rule's lifetime. See [`isr` rules on Laioutr Cloud](#isr-rules-on-laioutr-cloud) and [`swr` and `cache` rules on Laioutr Cloud](#swr-and-cache-rules-on-laioutr-cloud). |
| `private` or `no-store` | Not stored. |
| `Set-Cookie` in the response | Not stored. The cookie reaches the visitor. |
| `Authorization` in the request | The edge neither serves a stored copy nor stores the answer. |
| A path under `/api/laioutr/` or `/api/public/` | Never stored, whatever the header says. |
| `Vary` | See [Using `Vary` headers](#using-vary-headers). |
| Query string | Part of the key, including `utm_*` parameters and click ids such as `gclid`. A link with tracking parameters fills a copy of its own, so its first request reaches your storefront. |
| A promotion to production | Clears the edge cache of your production hostnames. |

### `isr` rules on Laioutr Cloud

An `isr` route rule caches the route at the edge, as it does on Vercel. Nitro does not store the page itself, so the page takes no space in the project's shared cache.

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  routeRules: {
    '/**': { isr: 3600 },
    '/api/**': { isr: false },
  },
});
```

| `isr` value | What the edge does |
| --- | --- |
| Seconds, such as `3600` or `{ expiration: 3600 }` | Serves the stored copy for that many seconds. For 31 days after that, it still serves the stored copy at once and refreshes it in the background. Only a request after those 31 days waits for a new render. |
| `true`, `{}` or `{ expiration: false }` | Keeps the copy for up to a year. A promotion to production clears it on your production hostnames. |
| `false` or `0` | Nothing. The response's own headers decide, as the table above describes. |

Browsers receive `Cache-Control: public, max-age=0, must-revalidate`, so they ask the edge again on every visit and always get its current copy. While the edge's copy is within its lifetime, the edge answers that question with `304 Not Modified`, and the browser shows the page it already has.

The edge stores responses with status 200, 301, 302, 307, 308, 404 and 410, the same list as Vercel. Under `isr: true`, a 404 also stays until the next promotion, as it stays until the next deployment on Vercel. The edge does not store a response when:

- the request method is not `GET` or `HEAD`, or the status is not in the list above. A server error is never stored.
- the `Cache-Control` contains `private`, `no-store` or `no-cache`, as the response to a preview link does.
- the handler sets its own `Cache-Control`. That header then decides, as the table above describes. A `Cache-Control` from the same route's `headers` rule is not the handler's own, and `isr` replaces it.
- the request comes from the Studio preview frame.
- the render calls `setResponseCachedDownstream(event, false)` to say that it answers one visitor (see [Orchestr Caching](/frontend/orchestr/caching)).
- the response sets a cookie, or the request carries `Authorization`.
- the handler throws an error, for example with `createError`.

`allowQuery` has no effect on Laioutr Cloud, and the build logs a warning for it. The edge keeps a copy per full query string, as the table above describes. The build also warns about an `isr` value it cannot read, and the edge does not cache that route.

::note
When a route has an `isr` rule and an `swr` or `cache` rule, `isr` decides the lifetime, as on Vercel.
::

### `swr` and `cache` rules on Laioutr Cloud

An `swr` or `cache` route rule caches the route at the edge, the same way as `isr`. Nitro does not store the page, so the page takes no space in the project's shared cache. Code that asks whether a route is cached, such as `getRouteRules(event).cache`, still sees the rule.

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  routeRules: {
    '/': { swr: 60 },
    '/stores/**': { cache: { maxAge: 300 } },
  },
});
```

| Rule | What the edge does | What the browser receives |
| --- | --- | --- |
| `swr: 60`, or `cache: { swr: true, maxAge: 60 }` | Serves the stored copy for 60 seconds. For 31 days after that, it still serves the stored copy at once and refreshes it in the background. | `public, max-age=0, must-revalidate` |
| `cache: { swr: true, maxAge: 60, staleMaxAge: 300 }` | The same, but it refreshes in the background only for 300 seconds after the lifetime. A later request waits for a new render. | `public, max-age=0, must-revalidate` |
| `swr: true`, or `cache: { swr: true }` | The same as `swr: 1`, because Nitro's default `maxAge` is one second. | `public, max-age=0, must-revalidate` |
| `cache: { maxAge: 300 }`, without `swr` | Serves the stored copy for 300 seconds. The next request after that waits for a new render. | `max-age=300`, the header Nitro itself sends. The browser keeps the page for at most 300 seconds after the edge stored it. |
| `cache: true`, `cache: {}`, or a value the build cannot read | Nothing, and the build logs a warning. | No header from the rule |

A `staleMaxAge` of `0` or `-1` also gives the full 31 days.

Nitro keeps no copy, so every render that reaches your storefront sees the real request. The market comes from the real hostname, a preview link shows its draft at once and is never stored, the Studio preview frame gets its editor, and every `POST` runs. The edge stores the same statuses and skips the same responses as for `isr`, listed above.

Each header in a rule's `cache.varies` goes into the response's `Vary` header, except `host` and `x-forwarded-proto`, which the edge key already holds. The edge then keeps a copy per value of that header, as [Using `Vary` headers](#using-vary-headers) describes.

`defineCachedFunction` and `defineCachedEventHandler` in your own server code still store their results in the shared cache. Hashed build files under `/_nuxt/` keep their own one-year lifetime under a catch-all rule such as `'/**': { swr: 60 }`.

::caution
The render receives the visitor's cookies and request headers, and the edge gives that render to every visitor of the URL. A server render that reads a cookie or a header to change the page for one visitor must send `Cache-Control: private`, or show that part on the client as described in [Handling personalized and time-sensitive content](#handling-personalized-and-time-sensitive-content). The same holds for `isr`.
::

---

## Multi-market and locale cache keys

If your frontend serves **multiple markets, languages, or domains**, the CDN must store separate cached entries for each variant. Without this, a German user could receive HTML cached from a French request.

Laioutr resolves the market and the language from the request's hostname and path prefix, and from nothing else. Laioutr Cloud and Vercel include both in every cache key, so separate markets need no further setup there.

### Locale-prefixed routes

When locales are part of the URL path (e.g. `/de/products/...`, `/fr/products/...`), the CDN naturally caches them as separate entries since the URL differs. You can still define per-locale route rules:

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  routeRules: {
    '/de/**': {
      headers: { 'Cache-Control': 'public, max-age=0, s-maxage=60, must-revalidate' },
    },
    '/fr/**': {
      headers: { 'Cache-Control': 'public, max-age=0, s-maxage=60, must-revalidate' },
    },
  },
});
```

### Domain-based multi-market

When each market is served from a different domain (e.g. `shop.de`, `shop.fr`), Laioutr Cloud and Vercel keep a separate copy per hostname. Most other CDNs do the same. Verify this with your CDN provider, in particular when one distribution serves several domains: its cache key must include the host.

### Using `Vary` headers

A `Vary` header makes a CDN keep a separate copy for each value of the request headers it names. Use it only for a header that your render reads, and only when that header has few distinct values. Laioutr's own market resolution reads neither `Accept-Language` nor a custom header such as `X-Market`, so a `Vary` on them only splits the cache.

| `Vary` names | Laioutr Cloud | Vercel |
| --- | --- | --- |
| `Accept` | A copy per exact header value | Part of the cache key by default |
| `Accept-Encoding` | Cached as usual | Part of the cache key by default |
| `Cookie` or `*` | Not stored | Not stored |
| Any other header, such as `Accept-Language`, `User-Agent` or `X-Market` | A copy per exact header value. A request without the header gets its own copy, and `de` and `DE` are two copies. | A copy per value |

Each new value fills a copy of its own, so its first request reaches your storefront. A header with many values, such as `User-Agent`, therefore sends most requests to your storefront. Put such a difference into the URL, or render that part on the client as described in [Handling personalized and time-sensitive content](#handling-personalized-and-time-sensitive-content).

### Server-side caching with `swr` and `cache` rules

::since-version{version="0.75.1" packages="@laioutr-core/frontend-core" changelog="frontend"}
::

The rules above only send headers, and a CDN does the caching. Outside Laioutr Cloud, an `swr` or `cache` route rule makes Nitro store the rendered page itself, and its keys work differently:

- Nitro renders a cached route with **only the request headers listed in `cache.varies`**, and stores the page under its URL plus those headers. No other header reaches that render: not the cookies, not `Accept-Language`.
- `@laioutr-core/frontend-core` adds `host` and `x-forwarded-proto` to `varies` on every caching rule. Each market domain therefore gets its own stored page, and `useRequestURL()` keeps the `https` scheme behind a proxy.
- If your render reads another header, list it yourself. The `swr` shorthand cannot carry `varies`, so write the rule as a `cache` object.
- A preview link's render is stored too, under its own URL. See [Content preview](/frontend/features/content-preview).
- Send the same header in `Vary` as well. The rule's `Cache-Control` lets a CDN store the page too, and without `Vary` the CDN keeps one copy for every value.

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  routeRules: {
    '/': {
      cache: { swr: true, maxAge: 60, varies: ['accept-language'] },
      headers: { Vary: 'Accept-Language' },
    },
  },
});
```

Every listed header becomes part of the key, so the cardinality warning above applies here as well: never list `cookie` or any other header that differs per visitor.

On Laioutr Cloud, Nitro stores nothing for these rules and the render sees every request header. The headers in `varies` go into `Vary` for you, and the same cardinality warning applies to the edge's copies. See [`swr` and `cache` rules on Laioutr Cloud](#swr-and-cache-rules-on-laioutr-cloud).

---

## Stored 404 page

::since-version{version="0.78.0" packages="@laioutr-core/frontend-core" changelog="frontend"}
::

A scanner or a crawler can request hundreds of paths that no route knows, and each one costs a full render of the 404 page. The storefront therefore keeps the 404 page that it rendered for such a path, and answers the next unknown paths from that copy. From `@laioutr-core/frontend-core` 0.83.0 this is on by default. Before 0.83.0, a project turns it on with `"cachedNotFoundPage": true`.

- Each server instance keeps its own copy in memory, one per domain and language of the project, for 10 minutes. After that, the next unknown path renders the 404 page again.
- Only a path that matches no route takes part. A product or a category that no longer exists still renders its 404 page at its own URL.
- Only a `GET` or `HEAD` request that accepts HTML and carries no `Cookie` and no `Authorization` header takes part. A preview link never does.
- A request with a query string gets the stored copy, but its own render is never stored.
- A render is not stored when it sets a cookie, sends `Cache-Control` with `private` or `no-store`, or calls `setResponseCachedDownstream(event, false)` (see [Orchestr Caching](/frontend/orchestr/caching)).
- The response header `x-laioutr-404` is `hit` when the answer came from the copy, and `miss` when the render fills a copy.

Turn it off when your 404 page differs per request: a page variant chosen per visitor through the [`select-page-variant` hook](/frontend/features/hooks#page-renderer), or content chosen by request headers. With the stored page, every visitor gets the version that one request rendered, for up to 10 minutes. A change to the 404 page that you publish in Studio also shows only after that time.

```json [laioutrrc.json]
{
  "config": {
    "cachedNotFoundPage": false
  }
}
```

The storefront reads the project file at build time, so the change applies with the next deployment. The environment variable `NUXT_LAIOUTR_CACHED_NOT_FOUND_PAGE` (`true` or `false`) overrides the file for one deployment. Under `nuxt dev` the stored page is off unless the project file sets it to `true`, so an edit to the 404 page shows at once.

---

## Pages a shared cache keeps until the next deployment

::since-version{version="0.97.0" packages="@laioutr-core/frontend-core" changelog="frontend"}
::

An imprint, an "about us" page or a landing page built only from static sections renders the same HTML for every visitor until the next deployment. Set `sharedCachePages` in the `config` section of `laioutrrc.json`, and the storefront answers these pages with a `Cache-Control` header that lets a shared cache (a CDN, or a reverse proxy in front of the storefront) keep them. The cache then answers without the storefront running.

```json [laioutrrc.json]
{
  "config": {
    "sharedCachePages": true
  }
}
```

The setting is off by default, and only the value `true` turns it on. The storefront reads it from the project file at build time, and no environment variable overrides it. A stored page reaches every visitor of its path, for up to a year, and only a deployment ends the stored copies. That is why a project has to say so itself.

### Which pages qualify

A page qualifies when all of this holds:

- The page declares no query, and none of its variants does.
- No global section of the project declares a query. One query in one global section leaves every page of the project out.
- No variant of the page renders a section or block whose definition sets `rendering.sharedCache` to `false`, directly or through a global section it references.
- The page is not the 404 page (page type `core/404`).

Two pages scoped to different markets can answer the same path. That path qualifies only when both pages do.

### What the storefront sends

For a qualifying page, the storefront sends this header:

```http
Cache-Control: public, max-age=0, must-revalidate, s-maxage=31536000, stale-while-revalidate=2678400
```

The browser asks again on every visit, and a shared cache reads `s-maxage`.

The header is written after the render, so the response itself can still keep the page out. The storefront sends no shared-cache header when:

- the request is not a `GET` or `HEAD` request,
- the status is anything other than 200, 404, 410, 301, 302, 307 or 308,
- the response sets a cookie,
- the response sends `Vary` with a header other than `Accept-Encoding`,
- the response already carries a `Cache-Control` header, for example `private, no-store` on a [content preview](/frontend/features/content-preview) URL,
- the request comes from the Studio preview frame,
- the render called `setResponseCachedDownstream(event, false)` (see [Orchestr Caching](/frontend/orchestr/caching)).

A route that carries an `isr`, `cache` or `swr` rule of its own keeps that rule and its lifetime.

### Keeping a section or block out

A section or block that fetches during the render, or that reads anything belonging to one visitor, declares `rendering: { sharedCache: false }` in its definition. Every page that renders it is then left out. A hero banner that greets a signed-in customer by name is such a section:

```vue [app/sections/SectionHeroBanner.vue]
<script lang="ts">
export const definition = defineSection({
  component: 'SectionHeroBanner',
  rendering: { sharedCache: false },
  studio: { label: 'Hero Banner' },
  slots: [],
  schema: [],
});
</script>
```

The build reads the flag from the `.vue` file, before anything of the app runs. Write the definition as an object literal passed to `defineSection` or `defineBlock`, with `component` as a string and `sharedCache` as `true` or `false`. The build cannot follow a spread, a variable in place of `rendering`, a re-exported definition or a `<script src>`.

::warning
One definition that the build cannot read leaves every page of the project out of the shared cache. The build warns with `No page of this build may be kept by a shared cache:`, followed by the file, the line and the reason.
::

---

## Handling personalized and time-sensitive content

For CDN caching to work, the SSR HTML for a given URL (and locale/market) must be the same for every user. Move personalized or session-specific content to the client:

- Wrap personalized UI (cart count, wishlist, "Hello, {name}") in `<ClientOnly>` or guard it with `import.meta.client` / `onMounted`.
- Show a **skeleton placeholder** with matching dimensions to avoid layout shift.
- For **time-sensitive data** (stock levels, live prices), either shorten the TTL for those routes or fetch the data client-side after hydration so the cached HTML stays stable.
- Load that data with `loading: 'deferred'` on [`useEntityQuery`](/frontend/orchestr/queries#running-a-query-from-a-component) or [`useActionQuery`](/frontend/orchestr/actions#query). The server render then does not run it, and the browser runs it after the hydration.

---

## In-memory client store

The third caching layer lives in the browser. When Orchestr returns entity data during a page load, resolved **entity components** are stored in the **client store of Orchestr**.

::warning
Since Orchestr 0.93.0 the client store is no Pinia store. `useOrchestrStore()` returns a plain object: the Pinia API of the store (`$patch`, `$subscribe`, `$onAction`, `$state`, `storeToRefs(useOrchestrStore())`) no longer exists, and the server render hands its answers to the browser in `nuxtApp.payload.orchestr` in a private format, no longer in `nuxtApp.payload.pinia.orchestr`. See [Client store](/frontend/orchestr/client-store) for the composables that replace `useOrchestrStore()`, which is deprecated since 0.102.0.
::

### How it works

Consider a typical shopping flow. You browse a **product listing page** where each product card loads entity components (title, image, price). When you click through to a **product detail page**, the client store already has those components. They render immediately while the PDP fetches remaining components (description, stock, reviews).

```mermaid
sequenceDiagram
    participant Browser
    participant Store as Orchestr Client Store
    participant Server as Nitro / Orchestr

    Note over Browser: User views PLP
    Browser->>Server: Fetch product list (title, image, price)
    Server-->>Browser: Entity component data
    Browser->>Store: Store title, image, price per entity

    Note over Browser: User clicks product → PDP
    Browser->>Store: Check for stored components
    Store-->>Browser: title, image, price (instant)
    Browser->>Server: Fetch missing components (description, stock, reviews)
    Server-->>Browser: Remaining entity data
    Browser->>Store: Store description, stock, reviews
```

**Key characteristics:**

- **Automatic** — no configuration needed.
- **Entity-component granularity** — cache key is entity identifier + component type. Pages sharing the same entity share cached data.
- **Session-scoped** — lives in browser memory, not persisted to storage.
- **No eviction**: the store keeps every entry it receives until the page is reloaded. A newer answer for the same entity component replaces the stored one.

::tip
Design your sections to use the same canonical component types (e.g. `product-title`, `product-image`) across listing and detail pages to maximize cache hits.
::

---

## Entry script loading

The first page view downloads the storefront's JavaScript bundle and, by Nuxt's default, a set of
`prefetch` and `modulepreload` hints for the chunks around it. On a slow mobile connection those
hints compete with the hero image before the first paint. The `entryScript` block in the `config`
section of your project's `laioutrrc.json` controls both. Without it, the entry script stays where
Nuxt puts it and only the prefetch links and the entry's own preload leave the head. A faster first
paint is the opt-in below:

```json [laioutrrc.json]
{
  "config": {
    "entryScript": {
      "loading": "after-paint",
      "hints": "siblings"
    }
  }
}
```

| Setting | Values | Default | Effect |
|---|---|---|---|
| `loading` | `eager`, `after-paint` | `eager` | `eager` keeps the entry script in the head. `after-paint` removes it and requests it from a small inline script after the window `load` event and the next animation frame, so its bytes stop competing with the largest image. In a hidden tab or a page inside a frame, such as the Studio preview, the inline script requests it at once. |
| `hints` | `all`, `siblings`, `with-entry`, `none` | `siblings` | `siblings` drops the prefetch links and the entry's own preload but keeps the preloads for the chunks the entry imports, so those are still discovered while the page parses and interactivity does not move. `with-entry` (frontend-core 0.66.1 and later, only with `loading: "after-paint"`) takes those preloads out of the head too, and the inline script requests them together with the entry, so they stop competing with the first paint and are still in flight before the entry needs them. Under `eager` it acts as `siblings`, and the build warns. `none` drops every hint, so the imported chunks also stop competing with the first paint, but interactivity comes around a second later on a slow connection, because the entry then discovers those chunks itself. `all` keeps Nuxt's output. |

Measured on the reference storefront's homepage under mobile throttling, against Nuxt's own head:
`loading: "after-paint"` took the largest contentful paint from 4,018 to 3,226 ms with Time to
Interactive unchanged. `hints: "none"` with the script eager took 900 ms off the largest
contentful paint and added about 1.2 s to Time to Interactive.

With `loading: "after-paint"`, `hints: "with-entry"` measured on another storefront's homepage made
the first paint about 0.6 s earlier than `siblings`, and Vue hydrated at the same time. That holds
while the imported chunks are smaller than the entry, because they now download alongside it. A
project whose imported chunks outweigh its entry should measure before it switches.

The build checks both values. An unknown value logs a warning, and the build uses the default for that setting. A project with [`pageChunks`](#page-chunks) on always gets `{ "loading": "after-paint", "hints": "with-entry" }`, and the build warns when that replaces another value.

The setting applies to production builds only. To restore Nuxt's own head without changing the
project file, set both environment variables `NUXT_PUBLIC_LAIOUTR_ENTRY_SCRIPT_LOADING=eager` and
`NUXT_PUBLIC_LAIOUTR_ENTRY_SCRIPT_HINTS=all` on the deployment. The resolved value is on the public
runtime config as `useRuntimeConfig().public.laioutr.entryScript`.

---

## Page chunks

::since-version{version="0.82.0" packages="@laioutr-core/frontend-core" changelog="frontend"}
::

By default the browser build registers every section and block in the entry chunk. Set `pageChunks` in the `config` section of `laioutrrc.json` to split their JavaScript by page type instead:

```json [laioutrrc.json]
{
  "config": {
    "pageChunks": true
  }
}
```

- A section or block that only one page type renders loads with that page type.
- Code that several page types share loads from a shared chunk.
- A section or block that no page renders loads only when the Studio preview asks for it.
- Stylesheets stay where they are, so the storefront looks the same. The server build does not change.

The setting is off by default and applies to Vite production builds only. `nuxt dev` keeps importing each component whole, so an edit is still hot-replaced. It also sets [`entryScript`](#entry-script-loading) to `{ "loading": "after-paint", "hints": "with-entry" }`, because the browser would otherwise preload the shared chunks before the first paint. The chunks follow the pages in the rc, so an edit to the rc can change them, and returning visitors then download them again.

If a chunk fails to load during hydration or a navigation, for example because a deployment removed it, the page reloads at the URL the visitor was on or heading to. A page that has already settled does not reload, so a visitor who is filling in a form keeps what they typed.

### Sections and blocks that cannot be split

With the setting on, the browser registers each section and block from its `definition` alone, and the component itself loads from its chunk. A file that cannot be split safely stays whole in the entry chunk, and the build warns with its path, the line and the reason. `nuxt dev` lists these files when it starts, in every project: as information without the setting, and as a warning with it.

The build stops with an error that names the import chain in three cases, because the storefront would otherwise fail at startup:

- A module that a definition imports leads back to its own component. Break the cycle, or turn `pageChunks` off.
- A manual chunk of another module claims code that needs a page chunk, which puts the page chunk on a static import cycle. Remove that manual chunk, or turn `pageChunks` off.
- A definition is built from itself. This happens where an app replaces the file of another app's section or block with one that builds on the original's `definition`, and the replacement's own import of the original is replaced too. Make sure that import still reaches the original, or turn `pageChunks` off. The build stops on this since frontend-core 0.99.1; before, such a storefront built without an error and no JavaScript ran in the browser.

---

## Render config prefetching

Resting on or tabbing to a `<NuxtLink>` loads the target page's render config into the Nuxt payload. Opening that page then costs no request for the config at all, on a first visit as much as on a return.

The config is cacheable in its own right: its URL carries a hash of the project configuration, so both the CDN and the browser keep the response until an edit changes that hash.

`frontend-core:link:intent` fires on the same signal, so an app can warm its own work for the page a visitor is heading to. See [Hooks](/frontend/features/hooks).

### The query of the page subject

::since-version{version="0.105.0" packages="@laioutr-core/frontend-core" changelog="frontend"}
::

When the render config is there, the storefront also loads the query that the page type marks with [`pageSubject`](/frontend/features/pagetypes): the product of a product page, or the category of a listing page. A click then joins the running request or finds the answer, so the visitor waits a shorter time. The other queries of the page start with the click.

Each product or category that a visitor rests on costs one query request, also when the visitor does not open it. An answer that the browser already has sends no request.

The storefront loads the config but not the query in these cases:

- The link goes to a different market or language.
- The link only scrolled into view, in a project that prefetches in the viewport.
- The page is still hydrating.
- The storefront runs inside Studio.

### Turning prefetching off

::since-version{version="0.49.0" packages="@laioutr-core/frontend-core" changelog="frontend"}
::

`<NuxtLink>` prefetches on hover and focus, not when a link enters the viewport, because each prefetch also loads a render config. To choose another trigger, set `experimental.defaults.nuxtLink.prefetchOn` in your `nuxt.config.ts`.

Set `prefetch` to `false` in the `config` section of `laioutrrc.json` to turn off each kind of prefetch: the render config, the query of the page subject, and the route, layout and middleware chunks that Nuxt loads. The plugins for them are then not bundled, so the storefront makes no speculative request at all. The first navigation to a page is then slower, in exchange for fewer requests. The default is `true`.

```json [laioutrrc.json]
{
  "config": {
    "prefetch": false
  }
}
```

---

## Compressed static assets

::since-version{version="0.50.0" packages="@laioutr-core/frontend-core" changelog="frontend"}
::

A production build compresses the storefront's static assets ahead of time, in the way the deployment host allows:

- On Vercel, whose CDN compresses static assets on the fly at a low brotli quality, the build writes a brotli file at the highest quality next to each JavaScript and CSS file of the build, and adds routes that serve those files to browsers that accept brotli. If a file of that set cannot be compressed, the build warns and adds no routes, so the CDN compresses the files as before.
- Where Nitro serves the public directory itself, as the `node-server` and `node-cluster` presets do, Nitro does not compress on the fly. There the build sets Nitro's `compressPublicAssets` to brotli and gzip, so every static asset leaves the server compressed. An explicit `nitro.compressPublicAssets` in your config, including `false`, stays as you set it.

Both are on by default. To turn them off, set `precompressAssets` in the module options:

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  laioutr: { precompressAssets: false },
});
```

---

## Quick reference

| What                        | Where                                             | Default                                            |
| --------------------------- | ------------------------------------------------- | -------------------------------------------------- |
| **SSR**                     | `nuxt.config.ts` → `ssr`                          | `true` (Nuxt default)                              |
| **HTML caching**            | `routeRules` → `headers['Cache-Control']`         | Not set                                            |
| **API response caching**    | `routeRules` for `/api/**` or per-handler headers | Not set                                            |
| **Multi-market cache keys** | Hostname or URL-based locale prefix               | Built in: hostname and path                        |
| **Orchestr data cache**     | Per-handler `strategy`, `ttl`, `buildCacheKey`    | See [Orchestr Caching](/frontend/orchestr/caching) |
| **Stored 404 page**         | `laioutrrc.json` → `config.cachedNotFoundPage`    | On from frontend-core 0.83.0, off under `nuxt dev` |
| **Shared cache pages**      | `laioutrrc.json` → `config.sharedCachePages`      | Off                                                |
| **Client store**            | Automatic, in memory for the session              | Always on                                          |
| **Entry script**            | `laioutrrc.json` → `config.entryScript`           | `eager`, `siblings`                                |
| **Page chunks**             | `laioutrrc.json` → `config.pageChunks`            | Off                                                |
| **Link prefetching**        | `laioutrrc.json` → `config.prefetch`              | On, on hover and focus                             |
| **Precompressed assets**    | `nuxt.config.ts` → `laioutr.precompressAssets`    | On in production builds                            |
