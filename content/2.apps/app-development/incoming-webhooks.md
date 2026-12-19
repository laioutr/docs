---
title: Incoming webhooks
description: Receive webhooks from an outside system on Laioutr Cloud and handle them in a task. Declare the webhook, its signature and its event in your app, register its address with the sender, and write the tasks that react.
seo:
  title: Incoming webhooks
  description: Declare an incoming webhook in a Laioutr app, verify its signature, turn each delivery into an event and handle it in a task.
sitemap:
  loc: /apps/app-development/incoming-webhooks
  lastmod: 2026-12-19
  changefreq: monthly
  priority: 1
changelogKeys:
  - incomingWebhookUrl
docsSync:
  verified: 2026-12-19
  commit: 40de6c85764c
  sources:
    - packages/core-types/src/webhooks/types.ts
    - packages/core-types/src/webhooks/limits.ts
    - packages/core-types/src/webhooks/names.ts
    - packages/frontend-core/src/runtime/server/imports/incomingWebhookUrl.ts
    - packages/frontend-core/src/runtime/lib/webhooks/catalogue.ts
    - packages/core-types/src/tasks/types.ts
    - packages/frontend-core/src/runtime/server/lib/tasks/hatchet/context.ts
    - packages/frontend-core/src/runtime/server/imports/analyticsIdentity.ts
    - packages/frontend-core/src/runtime/lib/tasks/testing/runTaskForTest.ts
---

## What an incoming webhook is

An outside system, such as a shop or a payment provider, calls a URL when something happens. On Laioutr Cloud your app
can receive such calls without a route of its own. You declare the **webhook**: how its calls are signed and which
event each call is. The platform receives the call, checks the signature and starts the [tasks](/apps/app-development/tasks)
that listen for that event, with the call's body as their input.

Your app writes no signature check and no route. A delivery that reaches your task is already verified.

Webhooks run only on Laioutr Cloud. On other hosting, [`incomingWebhookUrl()`](#get-the-address) gives `undefined`, and
your app keeps its own route for the sender.

## Declare a webhook

List a webhook folder in `registerLaioutrApp`, next to the task folders:

```ts [src/module.ts]
await registerLaioutrApp({
  name,
  version,
  orchestrDirs: [resolve('./runtime/server/orchestr')],
  taskDirs: [resolve('./runtime/server/tasks')],
  webhookDirs: [resolve('./runtime/server/webhooks')],
});
```

Each file in the folder holds one webhook, as its default export:

```ts [src/runtime/server/webhooks/orders.ts]
import { useRuntimeConfig } from '#imports';
import { myAppBuilder } from '../middleware/myAppBuilder';

export default myAppBuilder.webhook({
  name: 'orders',
  description: 'Order events of the catalogue system.',
  signature: {
    type: 'hmac',
    algorithm: 'sha256',
    encoding: 'hex',
    header: 'X-Signature',
    secret: () => useRuntimeConfig()['@acme/app-orders'].webhookSecret,
  },
  event: ['cat', 'orders.', ['get', 'headers.x-event-type']],
  deliveryId: ['get', 'headers.x-delivery-id'],
});
```

`myAppBuilder` is your app's builder from `defineOrchestr.meta(...)`, the same one your tasks use. Read
[the import trap](#avoid-an-import-cycle) before you write it.

| Option | Meaning |
| --- | --- |
| `name` | Lowercase words joined by `-`, up to 63 characters. The last part of the webhook's address. Unique in the build. |
| `description` | A sentence on what the webhook receives. It documents the declaration. |
| `signature` | How the sender signs a call. See [Signatures](#signatures). |
| `event` | A rule that gives the event of a delivery. See [Event and delivery id](#event-and-delivery-id). |
| `deliveryId` | Optional. A rule that gives the sender's id of a delivery, kept with it for tracing. |

## Signatures

A call whose signature is missing, wrong or stale is refused. For `standard-webhooks`, stale means the timestamp the sender signed is more than 5 minutes from the platform's clock. `hmac` signs no timestamp, so it has no such window. Choose the scheme your sender uses.

**`hmac`**: the sender signs the body with a shared secret and puts the signature in a header.

| Option | Values |
| --- | --- |
| `algorithm` | `'sha256'` or `'sha512'` |
| `encoding` | `'hex'`, `'base64'` or `'base64url'` |
| `header` | The request header that carries the signature. A leading `sha256=` or `sha512=` is dropped. |
| `secret` | A function that returns the secret. |

**`standard-webhooks`**: the sender follows [standardwebhooks.com](https://www.standardwebhooks.com). It signs with
`webhook-*` or `svix-*` headers and a `whsec_` secret. Give `{ type: 'standard-webhooks', secret }`.

`secret` is a function that returns the secret from your app's runtime config, as in the example above. Keep the secret
an app setting, so the person who installs your app sets it. The secret must be a string of 1 to 256 bytes. It never
goes into the build output.

## Event and delivery id

`event` and `deliveryId` are `@laioutr/expression` rules. They read an object with two members:

- `headers`: the request headers, with names in lower case. When a header is repeated, or its value contains a comma,
  the value is cut at the first comma and trimmed of whitespace.
- `body`: the JSON body of the call.

```ts
// One address for every topic: the event is `shop.` followed by the topic header.
event: ['cat', 'shop.', ['get', 'headers.x-topic']],
// The event is a field of the body.
event: ['cat', 'orders.', ['get', 'body.type']],
```

The rule must give a string of 1 to 255 printable ASCII characters. That string is the event key. Your tasks subscribe to
it with `on: { event }`, as for [events](/apps/app-development/tasks#events). Start the key with your app's name, so it
does not collide with another app's.

A delivery whose rule gives no valid key is dropped. See [What the sender gets back](#what-the-sender-gets-back).

## Handle a delivery in a task

The body of the call is the task's input. Declare a schema for the part you read.

```ts [src/runtime/server/tasks/trackOrder.ts]
import { z } from 'zod/v4';
import { myAppBuilder } from '../middleware/myAppBuilder';

export default myAppBuilder.task({
  name: 'track-order',
  description: 'Records a created order.',
  // The sender adds fields over time, so the schema accepts more than it names.
  input: z.looseObject({ id: z.number() }),
  on: { event: 'orders.created', manual: false },
  run: async (order, { trigger, log }) => {
    if (trigger.type === 'event') log.info('handling a delivery', { eventId: trigger.id });
    // Save by the order's own id, so a repeated delivery changes nothing.
    return { saved: order.id };
  },
});
```

Delivery is **at least once** and in **no guaranteed order**. Senders retry, and one event can arrive twice, or after a
later one. Make the task idempotent: deduplicate on a key from the body, such as the order's id and its update time, not
on the run.

### What started a run

`ctx.trigger` tells a task what started it:

| `trigger.type` | Members | Started by |
| --- | --- | --- |
| `'event'` | `name`, `id` | An event, such as a webhook delivery. |
| `'cron'` | `expression` | A cron of the task. |
| `'manual'` | none | **Run now**, `startTask()`, or a parent run. A direct run and a child run are `manual`. |

`trackServerAnalytics()` works inside a task, so a task can report an analytics event such as a purchase. A task has no
request, so a listener of the analytics hook gets no request event for it.

## Get the address

The sender needs the address where your storefront receives the webhook. `incomingWebhookUrl(name)` is a server
auto-import:

```ts
import { incomingWebhookUrl } from '#imports';

const url = incomingWebhookUrl('orders');
// 'https://hooks.laioutr.cloud/<storefront>/orders' on Laioutr Cloud, otherwise undefined
```

Register that address with the sender, for example when your app creates its subscription. It gives `undefined`:

- off Laioutr Cloud;
- for a name your build does not declare;
- when the secret is not usable: not set, not a string, longer than 256 bytes, or `secret()` throws. A warning in the
  server log names the webhook.

Where it gives `undefined`, keep receiving that webhook on your own route.

### Know which addresses are yours

`ownsIncomingWebhookUrl(url, name)` is `true` for the platform's receiving address of a webhook of that name, for **any**
storefront, not only the one that asks. It does not say the address is this storefront's.

This matters when your app reconciles the sender's subscriptions. The sender may list subscriptions that point at another
storefront's address, such as a copy of the shop used by a second environment. Do not delete a subscription only because
`ownsIncomingWebhookUrl` is `true` for it. Compare it with `incomingWebhookUrl(name)` to find the ones that belong to this
storefront.

## What the sender gets back

The sender sees these answers:

| Answer | When |
| --- | --- |
| `200` | The delivery is accepted. |
| `200`, and the delivery is dropped | The body is too large, is not a JSON object, or the event rule gives no valid key. A retry would fail the same way, so the sender is told it is done. |
| `401` | The signature is missing, wrong or stale. |
| `404` | The address is unknown. |
| `405` | The method is not `POST`. |
| `429` | The webhook receives more calls than its rate allows. |
| `400` | The body stopped before it was fully read. |
| `500` | A fault on the platform side. The sender retries. |

## Limits

- 6 webhooks per build.
- A secret of at most 256 bytes.
- A rule of at most 4,096 characters of JSON.
- A body of at most 126,976 bytes.
- A name of lowercase words joined by `-`, up to 63 characters.

## Build checks

The build checks every declaration. A refused one writes a warning in the build log: a bad name, too many webhooks, a
rule the engine cannot compile, or a rule that is too large, two webhooks with the same name, or a file whose default export is not a webhook definition. The build then goes on, but its manifest lists **no tasks and
no webhooks**. Read the build log after you add a webhook.

A built server that cannot load fails the build and names the error. The causes are an import cycle, an error thrown at
the top level of a file, and a missing module.

### Avoid an import cycle

A webhook file or a task file must not reach your app's builder through a module that imports server auto-imports, such
as `incomingWebhookUrl`. Those imports reach every webhook declaration. A declaration that imports a module which imports
the declarations closes a loop, and the server runs a file before the builder it calls exists.

The safe shape is a small builder module of its own, which imports nothing but the builder and your app's name:

```ts [src/runtime/server/middleware/myAppBuilder.ts]
import { defineOrchestr } from '#imports';

// Only the app's meta. No request chain, no import of a module that asks for a webhook address.
export const myAppBuilder = defineOrchestr.meta({ app: '@acme/app-orders', label: 'Orders' });
```

Webhooks and tasks build from `myAppBuilder`. Your request chain, which may call `incomingWebhookUrl()`, builds from it
separately. The Shopify app does this: its webhook and tasks use `middleware/shopifyBuilder.ts`, and its request chain is
a different module.

## Test a task

`runTaskForTest` takes an optional `trigger`, so you can test what a task does for an event:

```ts
await runTaskForTest(trackOrder, { id: 1 }, { trigger: { type: 'event', name: 'orders.created', id: 'delivery-1' } });
```

Without it, the test run is `manual`.
