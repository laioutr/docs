---
title: Orchestr Wire Format
description: Detailed technical documentation of Laioutr's Orchestr API wire format and data structures
category: Essentials
order: 4
seo:
  title: Orchestr Wire Format
  description: Detailed technical documentation of Laioutr's Orchestr API wire format and data structures
sitemap:
  loc: /frontend/orchestr/wire-format
  lastmod: 2026-12-25
  changefreq: monthly
  priority: 1.0

---

The wire format is the HTTP protocol between the Orchestr client (running in the browser or during SSR) and the Orchestr server. All query and action traffic flows through two POST endpoints, encoded as [turbo-stream](https://github.com/jacob-ebey/turbo-stream) for streaming.

## Endpoints

| Purpose | Method | Path                                 | Response Content-Type |
| ------- | ------ | ------------------------------------ | --------------------- |
| Queries | POST   | `/api/orchestr/query`                | `text/x-script`       |
| Actions | POST   | `/api/orchestr/action/{actionToken}` | `text/x-script`       |

Both endpoints respond with `Cache-Control: no-cache`.

Orchestr serves a few side endpoints that are plain JSON rather than turbo-stream, because their callers are editor clients and the frontend's own head builder rather than the streaming query client:

| Purpose | Method | Path | Auth |
| ------- | ------ | ---- | ---- |
| [Page enumeration](/frontend/orchestr/page-index#endpoints) | POST | `/api/laioutr/orchestr/page-index/list` | Project secret |
| [Page lookup](/frontend/orchestr/page-index#endpoints) | POST | `/api/laioutr/orchestr/page-index/locate` | Project secret |
| [Page lookup](/frontend/orchestr/page-index#endpoints) | POST | `/api/orchestr/page-index/locate` | None |

They take the same untrusted `clientEnv` payload as the query endpoint and resolve it the same way.

## Query Request

The client sends a `QueryWireRequest` as a JSON POST body. It contains an array of queries, client environment data, and optional dev settings.

```json
{
  "queries": [
    {
      "id": "cp17r0j24ts002324tv1",
      "queryName": "productsByCategory",
      "arguments": { "categoryId": "shoes" },
      "components": ["Base", "Price", "Availability"],
      "links": {
        "Reviews": {
          "components": ["Base"],
          "pagination": { "page": 1, "limit": 10 }
        },
        "CrossSell": {
          "components": ["Base", "Price"],
          "links": {}
        }
      },
      "filter": { "color": ["red", "blue"], "inStock": true },
      "sort": "price:asc",
      "pagination": { "page": 2, "limit": 24 }
    }
  ],
  "clientEnv": {
    "marketId": "0190bad70001",
    "languageId": "0190bad70002",
    "locale": "en-US",
    "currency": "EUR",
    "isPreview": false,
    "custom": {}
  },
  "options": {
    "dev": {
      "enableTracing": false,
      "enableSummary": false,
      "disableCaching": false
    }
  }
}
```

`clientEnv` is the **wire** shape — the browser's claim about its environment, not what handlers receive. The server resolves `marketId` and `languageId` against the project's i18n config, verifies `previewToken` if one is present, and hands handlers a `ClientEnv` carrying full `market` and `language` objects. `locale` and `currency` are sent but not read by the server; they are derived from the resolved language and market. See [Client Environment](/frontend/orchestr/client-env) for both shapes and the trust boundary between them.

A [content preview](/frontend/features/content-preview) request adds the token, which is verified and then stripped before any handler runs:

```json
  "clientEnv": {
    "marketId": "0190bad70001",
    "languageId": "0190bad70002",
    "locale": "en-US",
    "currency": "EUR",
    "isPreview": true,
    "previewToken": "pvtk_3Qm…",
    "custom": {}
  }
```

Each query specifies exactly which `components` and `links` it needs. Links are recursive: a link can request its own components, nested links, filter, sort, and pagination. This tree structure lets the client declare its full data requirements in a single request.

### Pagination

The `pagination` of a query or a link names a page or an offset, never both:

| `pagination`                    | Reads                                                                                                                                  |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `{ "page": 2, "limit": 24 }`    | Page 2, counted from 1. The server computes the offset: `(page - 1) × limit`.                                                          |
| `{ "page": 2 }`                 | Page 2 at the `defaultLimit` of the query or link token. When the token has no `defaultLimit`, it reads as a request with no pagination. |
| `{ "offset": 48, "limit": 24 }` | The entities from offset 48.                                                                                                           |
| no `pagination`                 | The first page at the `defaultLimit` of the token, or no pagination when the token has none.                                           |

The server refuses a request with status 400 when a `pagination` names both `page` and `offset`, or when `page` is not a whole number from 1.

The Orchestr client sends page numbers: the page layer for the page in the URL, and `useEntityQueryControls` when a visitor loads more. The server applies the limit of the token, so a page in the URL reads the same entities on the server and in the client, whatever that limit is. Other callers can keep sending offsets.

A handler gets `{ offset, limit, page }` for both forms. See [Handler arguments](/frontend/orchestr/queries#handler-arguments).

Filter values support three shapes: a list of strings (`["red", "blue"]`), a boolean (`true`), or a range object (`{ "min": 10, "max": 50 }`).

## Query Response (Streamed Chunks)

The response is a turbo-stream of `QueryWireResponseChunk` objects. The server pushes chunks as data becomes available, so query results, entities, and link collections arrive incrementally.

Nine chunk types exist:

### `queryResult`

The top-level result for a query. Contains entity IDs (not full entities), pagination totals, and available filters/sortings.

```json
{
  "type": "queryResult",
  "id": "cp17r0j24ts002324tv1",
  "status": "ok",
  "entityType": "Product",
  "entityIds": ["0190bad79ec1", "0190bad79ec2"],
  "entityTotal": 73,
  "limit": 24,
  "availableSortings": [
    { "id": "price:asc", "label": "Price ascending" }
  ],
  "availableFilters": [],
  "errors": []
}
```

`availableSortings` and `availableFilters` carry the facet metadata returned by the query handler. See [Filters](/frontend/orchestr/filters) for the full shape of each variant.

### `entity`

A single entity with its resolved components. Entities are deduplicated across queries; the same entity ID appears only once.

```json
{
  "type": "entity",
  "id": "0190bad79ec1",
  "entityType": "Product",
  "components": {
    "Base": {
      "name": "Deko-Figur Dackel Dario",
      "sku": "UGI0075240"
    },
    "Price": {
      "price": 899,
      "priceNet": 840,
      "orgPrice": 1299
    }
  }
}
```

### `linkCollection`

Links between entities (for example, product reviews or cross-sell products).

```json
{
  "type": "linkCollection",
  "linkName": "Reviews",
  "sourceQueryPath": ["cp17r0j24ts002324tv1"],
  "sourceEntityType": "Product",
  "targetEntityType": "ProductReview",
  "links": [
    {
      "sourceId": "0190bad79ec1",
      "targetIds": ["review-1", "review-2"],
      "entityTotal": 250,
      "limit": 10
    }
  ]
}
```

### `queryNotFound`

Sent in place of `queryResult` when the query handler answers `notFound()`. `id` is the query id. No links and no component resolvers run for the query, so no `entity` or `linkCollection` chunk follows for it.

```json
{ "type": "queryNotFound", "id": "cp17r0j24ts002324tv1" }
```

### `entityNotFound`

Sent once all component resolvers of one entity type in one query or link finished. `ids` names the requested entities that are not found: an entity that a resolver of the app that produced its id reported, or an entity that at least one resolver reported and no resolver returned. Components served from the cache do not count as returned. No chunk is sent when no id is not found.

```json
{ "type": "entityNotFound", "entityType": "Product", "ids": ["0190bad79ec2"] }
```

The client store leaves these ids out of the query's and the links' entities. A later `entity` chunk for an id clears its mark.

::warning
A client built against an older orchestr does not know these two chunks. Deploy the server and the client together.
::

### `queryCompleted`

The last chunk of one query. Each chunk of that query came before it: its `queryResult` or `queryNotFound`, its `entity` chunks, its `linkCollection` chunks and its `error` chunks. The server sends it also for a query that failed. A request that the client aborts gets none.

```json
{ "type": "queryCompleted", "id": "cp17r0j24ts002324tv1" }
```

A client can settle the query at this chunk, while a slower query of the same request still runs. The client store ignores the chunk. A server before this addition sends none, so a client must also treat the end of the stream as the end of each query.

### `error`

`path` names where the error happened: the id of the query, then the names of the links that lead there. `error` has the details.

An error of component resolution also has `components`: the component names that failed for the entities at that path. Each other requested component of those entities is resolved. Two cases send it: a component resolver that failed, and a required component that no app serves.

```json
{
  "type": "error",
  "path": ["cp17r0j24ts002324tv1", "ecommerce/product/variants"],
  "components": ["availability"],
  "error": { "name": "Error", "message": "..." }
}
```

The client store marks the query of `path` as failed for each error chunk, with or without `components`. A server before this addition sends no `components`, and a required component that no app serves fails its whole query or link there.

### `trace`, `executionSummary`

Trace and summary chunks appear only when `options.dev.enableTracing` or `options.dev.enableSummary` is set in the request.

## Action Requests

Actions use a separate endpoint per action token. The POST body contains the action input (validated against the action's Zod schema) and the client environment.

```json
// POST /api/orchestr/action/addToCart
{
  "input": {
    "productId": "0190bad79ec1",
    "quantity": 1
  },
  "clientEnv": {
    "marketId": "0190bad70001",
    "languageId": "0190bad70002",
    "locale": "en-US",
    "currency": "EUR",
    "isPreview": false
  }
}
```

The response is a turbo-stream encoded value containing the action's return value (or `null` if the action returns `undefined`). Server errors return a standard HTTP error with a JSON body instead of a stream.

## Turbo-Stream Encoding

Both queries and actions use [turbo-stream](https://github.com/jacob-ebey/turbo-stream) for response encoding. Turbo-stream serializes JavaScript values (including `Date`, `Map`, `Set`, `BigInt`, and circular references) into a streamable text format.

On the server, `transformToTurboStream` pipes data through turbo-stream's `encode()`. On the client, `fetchTurboStream` decodes the response with `decode()`.

Query results, entities, and link collections are pushed as they resolve, so the client receives partial data before the full response completes.
