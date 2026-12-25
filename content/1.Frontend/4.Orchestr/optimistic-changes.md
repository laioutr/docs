---
title: Optimistic Changes
description: Show the result of an action on the page at the click, before the server answers, and send quick clicks as one request.
seo:
  title: Optimistic Changes
  description: Show the result of an action on the page at the click, before the server answers, and send quick clicks as one request.
sitemap:
  loc: /frontend/orchestr/optimistic-changes
  lastmod: 2026-12-25
  changefreq: monthly
  priority: 0.9
changelogKeys:
  - optimistic
  - collect
  - pendingInputs
  - mergeCartItemUpdates
docsSync:
  verified: 2026-12-25
  commit: 386a0f9eaea6
  sources:
    - packages/orchestr/src/runtime/app/imports/useActionMutation.ts
    - packages/orchestr/src/runtime/types/client/QueryLayerDraft.ts
    - packages/orchestr/src/runtime/app/engine/layers.ts
    - packages/orchestr/src/runtime/app/query-helpers/mutationQueue.ts
    - packages/orchestr/src/runtime/app/utils/pendingInputs.ts
    - packages/canonical-types/src/lib/ecommerce/cart/mergeCartItemUpdates.ts
    - packages/ui-app/src/runtime/app/connected-components/ConnectedCartSheet.vue
---

::since-version{version="0.104.0" packages="@laioutr-core/orchestr" changelog="orchestr"}
::

A shopper removes a line from the cart, and nothing happens for half a second while the shop system works. An **optimistic change** shows the result at the click. The page then takes over the answer of the server, or goes back when the action fails.

[`useActionMutation`](/frontend/orchestr/actions#mutation) takes the change as its `optimistic` option:

```ts
import { CartRemoveItemsAction } from '@laioutr-core/canonical-types/ecommerce';

const { mutate: removeItems } = useActionMutation(CartRemoveItemsAction, {
  optimistic: (itemIds, layer) => itemIds.forEach((itemId) => layer.removeEntity('CartItem', itemId)),
});
```

`removeItems([itemId])` hides the line at once in every place that shows it: the cart page, the mini cart, and the next page the shopper opens in the meantime.

## How long a change stays

The change lies over the data of the server. It does not write to the [client store](/frontend/orchestr/client-store) and sends no request of its own.

| What happens | What the page shows |
| --- | --- |
| The action succeeds. | The change, until each shown query that the action makes old has its new answer. Then that answer. |
| The action fails. | The earlier data again, at once. Other changes that still wait stay. |
| The shopper opens another page. | The change stays, and so does the request. |

The action must name the queries it makes old, in [`invalidates` of its token](/frontend/orchestr/actions#stale-time-and-invalidation) or of the call. Without one, the change goes as soon as the action answers, and the page shows the old data again. The canonical cart and wishlist actions name theirs.

## What you can change

The function gets the input of the call and a `layer` with these methods:

| Method | Effect |
| --- | --- |
| `updateEntity(entityType, id, change)` | Replaces components of an entity wherever it shows. |
| `removeEntity(entityType, id)` | Hides an entity in every result and link. For something that no longer exists, such as a cart line. |
| `addToResults(target, entity, at?)` | Adds an entity to the results of a query. `at` is `'end'` by default, or `'start'`. |
| `removeFromResults(target, entityType, id)` | Takes an entity out of the results of a query. |
| `addToLink(source, link, entity, at?)` | Adds an entity to a link of `source`, such as an item to a wishlist. |
| `removeFromLink(source, link, targetId)` | Takes an entity out of a link of `source`. |

`target` is `{ token }` or `{ queryId }`. `source` is `{ entityType, id }`.

`updateEntity` calls your function with the components the page shows now, and takes the ones you return:

```ts
layer.updateEntity('CartItem', itemId, ({ base }) => ({ base: { ...base, quantity } }));
```

Return new objects and do not write into the ones you get. Your function can run several times, so it must not have side effects.

::warning
Set the new value itself where you know it, as with `quantity` above. A change such as `count: base.count + 1` can count twice for a moment, because an answer can bring the new count before the change goes.
::

An entity that you add shows only in queries it is complete for. It needs each component that the query requires, and the query must ask for no link of it. A query that needs more shows the entity with the next answer, and in development the console says what is missing.

Prices are a case for the server. Discounts, taxes and shipping follow rules the browser does not know, so leave the totals as they are and mark them as loading instead.

## Mark what still waits

`pendingInputs` holds the input of each call whose answer the page does not have yet, oldest first:

```ts
const { mutate: updateItems, pendingInputs } = useActionMutation(CartUpdateItemsAction, { /* ... */ });

const isTotalOld = computed(() => pendingInputs.value.length > 0);
const changingItemIds = computed(() => new Set(pendingInputs.value.flat().map(({ itemId }) => itemId)));
```

It covers the calls of this action from every component, also from one on a page the shopper already left. `isPending`, `status`, `data` and `error` describe the last call of this component only.

## Send quick clicks as one request

A shopper presses "+" four times to buy five. With `collect`, the page shows each press and the server gets one request:

```ts
import { CartUpdateItemsAction, mergeCartItemUpdates } from '@laioutr-core/canonical-types/ecommerce';

const { mutate: updateItems } = useActionMutation(CartUpdateItemsAction, {
  collect: { wait: 500, merge: mergeCartItemUpdates },
  optimistic: (changes, layer) =>
    changes.forEach(({ itemId, quantity }) =>
      layer.updateEntity('CartItem', itemId, ({ base }) => ({ base: { ...base, quantity: quantity ?? base.quantity } }))
    ),
});
```

- `wait` is the number of milliseconds after the last call until the request goes out. Each call starts the wait again.
- `merge(first, next)` makes one input of the collected input and the new one. `mergeCartItemUpdates` keeps one change for each cart line.
- One request runs at a time, so the server gets the changes in the order the shopper made them.
- Every `mutateAsync` resolves or rejects with the request that carries its input.
- When the component unmounts, the collected input goes out at once.

::note
A page that the shopper closes or reloads within the wait loses the collected input. Keep `wait` short, and do not collect calls that must not get lost, such as placing an order.
::

## Related

::card-group
  :::card{title="Actions" to="/frontend/orchestr/actions#mutation"}
  Everything else about calling an action from a component.
  :::

  :::card{title="Client Store" to="/frontend/orchestr/client-store"}
  Where the answers live that a change lies over.
  :::
::
