---
title: Freshness
description: When the browser fetches the answer of a query again. Set the stale time of a query token with staleTime.
seo:
  title: Freshness
  description: When the browser fetches the answer of a query again, and how to set the stale time of a query token.
sitemap:
  loc: /frontend/orchestr/freshness
  lastmod: 2026-12-25
  changefreq: monthly
  priority: 0.9
docsSync:
  verified: 2026-12-25
  commit: ae514bbcbe14
  sources:
    - packages/core-types/src/orchestr/queryToken/QueryToken.ts
    - packages/frontend-core/src/runtime/app/lib/page/pageQueryObservers.ts
    - packages/orchestr/src/runtime/app/actionData/actionStore.ts
    - packages/orchestr/src/runtime/app/engine/facade.ts
    - packages/orchestr/src/runtime/app/engine/engine.ts
    - packages/orchestr/src/runtime/app/imports/useEntityQuery.ts
    - packages/frontend-core/src/runtime/app/core/components/PageRenderer.vue
    - packages/frontend-core/src/runtime/app/lib/page/subject/useSubjectNotFound.ts
  entries:
    - orchestr@0.100.0#pages-and-useentityquery-keep-a-query-fresh-when-it-has-a-st
    - frontend-core@0.100.0#pages-and-useentityquery-keep-a-query-fresh-when-it-has-a-st
---

::since-version{version="0.100.0" packages="@laioutr-core/core-types, @laioutr-core/orchestr, @laioutr-core/frontend-core" changelog="orchestr"}
::

A visitor leaves a page open in a tab and comes back later. Or the visitor goes back to a page that the browser still has. The [client store](/frontend/orchestr/client-store) then shows the answers it got before. The **stale time** of a query decides when the browser fetches such an answer again.

The stale time is the number of milliseconds from an answer until that answer is old. A query has a stale time only when its query token or the component that reads it sets one. Without one, the browser keeps the answer and never fetches it again by itself. An old answer stays on the screen. At the next trigger, the browser fetches the query again in the background, and the new values replace the old values when they arrive. The page shows no loading state for this fetch.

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
| Not set | never, as with `Infinity`. |

A component can set its own stale time with the `staleTime` option of [`useEntityQuery`](/frontend/orchestr/queries#running-a-query-from-a-component). It takes the place of the stale time of the token for this component:

```ts
const { result, status } = useEntityQuery(wire, { staleTime: 60_000 });
```

A short stale time shows newer data and sends more requests to your backend: each visitor who comes back after the stale time sends one request.

## What a fetch in the background changes

- **The values change in place.** The sections keep the old values until the new answer arrives. No loading state shows.
- **A failure keeps the old answer.** When the request fails, or a link or a component that the old answer had fails, the old answer stays on the screen. The browser writes the error to its console. The answer stays old, so the next trigger tries again. There is no retry before that.
- **A not-found answer replaces the old answer.** When the query handler now answers that the subject does not exist, for example a product that the shop deleted while the tab was open, the sections of that query lose their data. When the query gives the subject of the page, the page then shows what a new visit to it shows: the redirect, the replacement page or the 404 page.

## Stale time and the server cache

The stale time decides when the browser asks the server again. The [cache of a query handler](/frontend/orchestr/caching) decides whether the server then asks your backend. A fetch in the background is a normal request: when the handler caches its answer, the server can answer from that cache, so the values change only when that cache has a newer answer.

## Queries that do not stay fresh

For a query that a component shows, use `useEntityQuery`: it fetches an old answer again by itself. In a middleware, a plugin or an event handler, `fetchEntityQuery` waits for a new answer when the stored one is old. A query that your code runs with the deprecated `useOrchestrStore().executeQueries()` is not fetched again by a trigger.

When the data changed and you do not want to wait for a trigger, [invalidate the query](/frontend/orchestr/client-store#invalidating-results).

## Freshness of action reads

An action that a component reads with [`useActionQuery`](/frontend/orchestr/actions#query) has a stale time too. It differs from queries in these ways:

- An action is stale after 5 seconds when neither its token nor the component sets a `staleTime`.
- The browser also fetches a stale answer again when it is online again.
- The age of an answer includes the time from the answer to the end of the server render. The time that a page spends in a shared cache does not count. With a very short stale time, the browser can therefore call the action again right after the hydration.
