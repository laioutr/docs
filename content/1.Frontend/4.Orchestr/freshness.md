---
title: Freshness
description: When the browser fetches the answer of a query again. Set the stale time of a query token with staleTime, or of all queries with the orchestr module option client.staleTime.
seo:
  title: Freshness
  description: When the browser fetches the answer of a query again, and how to set the stale time of a query token or of all queries.
sitemap:
  loc: /frontend/orchestr/freshness
  lastmod: 2026-12-10
  changefreq: monthly
  priority: 0.9
docsSync:
  verified: 2026-12-10
  commit: 74b6a54092d8
  sources:
    - packages/core-types/src/orchestr/queryToken/QueryToken.ts
    - packages/orchestr/src/module.ts
    - packages/orchestr/src/runtime/shared/const/staleTime.ts
    - packages/orchestr/src/runtime/app/utils/orchestrFacade.ts
    - packages/orchestr/src/runtime/app/engine/facade.ts
    - packages/orchestr/src/runtime/app/engine/engine.ts
    - packages/orchestr/src/runtime/app/imports/useEntityQuery.ts
    - packages/frontend-core/src/runtime/app/core/components/PageRenderer.vue
    - packages/frontend-core/src/runtime/app/lib/page/pageQueryObservers.ts
---

A visitor leaves a page open in a tab and comes back later. Or the visitor goes back to a page that the browser still has. The [client store](/frontend/orchestr/client-store) then shows the answers it got before. The **stale time** of a query decides when the browser fetches such an answer again.

The stale time is the number of milliseconds from an answer until that answer is old. An old answer stays on the screen. At the next trigger, the browser fetches the query again in the background, and the new values replace the old values when they arrive. The page shows no loading state for this fetch.

## When the browser fetches a query again

The browser fetches a query again when its answer is older than its stale time and one of these triggers occurs:

| Trigger | Example |
| --- | --- |
| The tab becomes visible again. | The visitor comes back from another tab or another app. |
| The page comes back from the back-forward cache. | The visitor goes back, and the browser shows the page it kept. |
| A page or a component shows the query again. | The visitor navigates back to a page whose answers the client store still has. A component with `useEntityQuery` mounts again. |

Only the queries of what the visitor sees now are fetched again: the queries of the current page, and the query of each mounted component that uses [`useEntityQuery`](/frontend/orchestr/queries#running-a-query-from-a-component). The queries of a page that the visitor left are not fetched again. The old queries of one trigger go to the server in one request.

A query whose answer is not old is not fetched. A query with no answer yet runs as it always does.

A list into which the visitor loaded more pages is fetched again as a whole, with each loaded page, in one request. See [Loading More Pages](/apps/app-development/loading-more-pages).

Nothing is fetched again in these cases:

- **In the server render.** The server answers each query one time for each render.
- **During the hydration.** The browser counts the stale time of an answer from the server render from the start of the app in the browser, not from the time of the server render. A page from a shared cache therefore sends no request for these answers when it loads, however old the cached page is.

## Set the stale time

### For one query token

Set `staleTime` on the query token. Each query of this token gets this stale time, whichever app answers it:

```ts
import { z } from 'zod/v4';
import { defineQueryToken } from '@laioutr-core/core-types/orchestr';

export const ProductStockQuery = defineQueryToken('my-app/product/stock', {
  entity: 'Product',
  type: 'single',
  label: 'Product stock',
  input: z.object({ productId: z.string() }),
  staleTime: 5_000,
});
```

| `staleTime` | The answer is old |
| --- | --- |
| `0` | at once: each trigger fetches the query again. |
| A number of milliseconds | after that time. |
| `Infinity` | never: the browser does not fetch the query again by itself. |
| Not set | after the time of the module option `client.staleTime`. |

### For all other queries

The module option `client.staleTime` sets the stale time of each query token that sets none. The default is `30000`, 30 seconds:

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  orchestr: {
    client: {
      staleTime: 60_000,
    },
  },
});
```

The environment variable `NUXT_PUBLIC_ORCHESTR_CLIENT_STALE_TIME` sets it at runtime. Both take the same values as `staleTime` on a token. With a value that is not a number of milliseconds from `0` up, the browser writes a warning to its console and uses `30000`.

To stop the fetches in the background for each query that sets no stale time of its own, set the option to `Infinity`.

A short stale time shows newer data and sends more requests to your backend: each visitor who comes back after the stale time sends one request.

## What a fetch in the background changes

- **The values change in place.** The sections keep the old values until the new answer arrives. No loading state shows.
- **A failure keeps the old answer.** When the request fails, or a link or a component that the old answer had fails, the old answer stays on the screen. The browser writes the error to its console. The answer stays old, so the next trigger tries again. There is no retry before that.
- **A not-found answer replaces the old answer.** When the query handler now answers that the subject does not exist, for example a product that the shop deleted while the tab was open, the sections of that query lose their data. The page does not redirect and does not show the 404 page. The next navigation to that URL does.

## Stale time and the server cache

The stale time decides when the browser asks the server again. The [cache of a query handler](/frontend/orchestr/caching) decides whether the server then asks your backend. A fetch in the background is a normal request: when the handler caches its answer, the server can answer from that cache, so the values change only when that cache has a newer answer.

## Queries that do not stay fresh

A query that your code runs with `useOrchestrStore().executeQueries()` is not fetched again by a trigger. To load fresh data for it, invalidate it and run it again, as [Invalidating results](/frontend/orchestr/client-store#invalidating-results) shows. For a query that a component shows, use `useEntityQuery`: it fetches an old answer again by itself.
