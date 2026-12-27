---
title: Actions
description: Understanding the basics of Orchestr actions
seo:
  title: Actions
  description: Understanding the basics of Orchestr actions
sitemap:
  loc: /frontend/orchestr/actions
  lastmod: 2026-12-25
  changefreq: monthly
  priority: 1.0
changelogKeys:
  - useActionQuery
  - useActionMutation
  - defineActionToken
  - useQueryAction
  - useMutationAction
  - useFetchAction
docsSync:
  verified: 2026-12-25
  commit: ae514bbcbe14
  sources:
    - packages/orchestr/src/runtime/app/imports/useActionQuery.ts
    - packages/orchestr/src/runtime/app/imports/useActionMutation.ts
    - packages/orchestr/src/runtime/app/actionData/actionStore.ts
    - packages/orchestr/src/runtime/app/utils/invalidator.ts
    - packages/core-types/src/orchestr/actionToken/ActionToken.ts
    - packages/orchestr/src/runtime/app/imports/useFetchAction.ts
    - packages/orchestr/src/runtime/server/lib/providers/providerSelection.ts
    - packages/orchestr/src/runtime/server/lib/action/actionAvailability.ts
  entries:
    - orchestr@0.84.0#isactionavailabletoken-tells-a-component-without-a-requ
    - orchestr@0.83.0#a-typed-error-an-action-handler-throws-reaches-the-browser-w
    - orchestr@0.80.0#provider-selection-who-does-what-projects-can-configure
    - orchestr@0.98.0#breaking-usefetchaction-types-data-as-nuxts-useas
    - orchestr@0.100.0#breaking-actions-get-a-composable-to-read-them-and-one-to-ca
    - frontend-core@0.100.0#breaking-actions-get-a-composable-to-read-them-and-one-to-ca

---

Orchestr actions are the core building blocks for interacting with external services. They can be used to subscribe to newsletters, create orders, or any other action that requires interaction with an external service.

## Tokens

An action-token is a string that uniquely identifies an action. Additionally, it contains type-metadata for the action like the input and output-types. In practice this makes the action-token a contract between the frontend and the backend for executing a server-side request.

Each action-token can be implemented in an app-package by an [Action Handler](#action-handler) and can be used in frontend components using the action-composables (See [Frontend Usage](#frontend-usage)).

### Canonical Tokens

A canonical action-token is a pre-defined token that is part of the `@laioutr-core/canonical-types` package. This package contains action-tokens for common actions like subscribing to a newsletter, creating an order, or retrieving customer orders.

You can find a list of canonical action-tokens on the [Canonical Actions](/frontend/api-reference/ecommerce/actions) page.

### Custom Tokens

Sometimes you might want to create a custom action-token that is not part of the canonical-types package. This can be done by creating a new action-token and implementing an [Action Handler](#action-handler) for it.

Input and output of an action are defined using the `zod` library. This allows for type-safety and validation of the input and output data. Both input and output are optional and will default to `undefined`.

```typescript [shared/tokens/newsletter/custom.action.ts] twoslash
// @errors: 2589 2345
import { z } from 'zod/v4';
import { defineActionToken } from '@laioutr-core/core-types/orchestr';

// It is recommended to use a namespace like `my-package/` to avoid conflicts with other packages.
export const CustomAction = defineActionToken('my-package/newsletter/custom-action', {
  input: z.object({
    email: z.string(),
  }),
  output: z.object({
    status: z.enum(['success', 'error']),
  }),
});
```

::tip
Place token files in `src/runtime/shared/` so both server handlers and frontend code can import the same token reference. See [Runtime layout](/apps/app-development/coding-standards#runtime-layout) for the full directory convention.
::

### Stale Time and Invalidation

::since-version{version="0.100.0" packages="@laioutr-core/orchestr, @laioutr-core/core-types" changelog="orchestr"}
::

An action-token can also say how long an answer stays fresh, and which other data a successful call makes old. Both options are optional:

| Option | Description |
| --- | --- |
| `staleTime` | Milliseconds after an answer until a read of this action with [`useActionQuery`](#query) is stale. `0`: at once. `Infinity`: never. Not set: `5000`. |
| `invalidates.entityQueries` | The query-tokens whose answers a successful call makes old. |
| `invalidates.actionQueries` | The action-tokens whose answers a successful call makes old. |

The canonical action that removes items from the cart names the query that reads the cart:

```ts [canonical-types/src/lib/ecommerce/cart/remove-items.action.ts]
export const CartRemoveItemsAction = defineActionToken('ecommerce/cart/remove-items', {
  // Each cart that a page or a component shows has the new contents when the call resolves.
  invalidates: { entityQueries: [GetCurrentCartQuery] },
  input: z.array(z.string()),
  // ...
});
```

The targets apply when you call the action with `useActionMutation`, `fetchAction` or the deprecated `useMutationAction`. A read with `useActionQuery`, `useQueryAction` or `useFetchAction` does not apply them. After a successful call, a named query or action read that a page or a component shows fetches again at once. It keeps its old values until the new ones arrive. Data that nothing shows only becomes stale, so its next use asks the server. A failed call makes nothing old.

## Action Handler

Orchestr actions are defined using the `defineOrchestr.actionHandler` method. This method takes an action-token for type-safety and a handler function that will be called when the action is executed. The handler function will receive the input-data of the action-token and must return the output-data of the action-token.

```typescript [server/orchestr/newsletter/subscribe.ts] twoslash
import { defineOrchestrMock as defineOrchestr } from '@laioutr-core/orchestr/types';
declare const subscribeToNewsletter: (email: string) => Promise<void>;
// ---cut---
import { SubscribeAction } from '@laioutr-core/canonical-types/newsletter';

// Export the return-value as default to register it automatically
export default defineOrchestr.actionHandler(SubscribeAction, async ({ input }) => {
    await subscribeToNewsletter(input.email);
    return { status: 'success' as const };
});
```

Technically, each registered action acts as an http POST handler on the server. The path is computed, using the action-token name. E.g. `ecommerce/auth/register` will be available at `POST /api/orchestr/action/ecommerce/auth/register`.

The route refuses with 403 any request a browser sends from another site (`Sec-Fetch-Site: cross-site` or `same-site`), so call actions from the storefront's own origin or from a server.

The action response is encoded as a [turbo-stream](https://github.com/jacob-ebey/turbo-stream) response, which is a superset of JSON. This means that any data-type supported by turbo-stream can be returned. This includes regular objects and arrays but also Dates, Maps, Sets, etc.

The client adds `clientEnv` to every request. The server resolves it into the object your handler receives, carrying the request's `market`, `language`, and `isPreview` — see [Client Environment](/frontend/orchestr/client-env). You can shape what the browser sends with the [`orchestr:client-env:modify` hook](/frontend/features/hooks#client-environment).

```typescript [server/orchestr/newsletter/subscribe.ts] twoslash
import { defineActionHandlerMock as defineActionHandler } from '@laioutr-core/orchestr/types';
declare const getLanguageByLocale: (locale: string) => string;
// ---cut---
import { AuthRegisterAction } from '@laioutr-core/canonical-types/ecommerce';

// Alternatively, you can use the shortcut `defineActionHandler`
export default defineActionHandler(AuthRegisterAction, async ({ clientEnv }) => {
  const userLanguage = getLanguageByLocale(clientEnv.language.code);
  // ...
});
```

### Middleware

Middleware is a way to intercept and modify the input, output or context of an action. It is a way to add additional functionality to an action without having to modify the action-handler.

See [Middleware](middleware) for more information.

### Work that outlasts the request

An action handler answers within the request. Work that takes longer, or that must not get lost when a pod
stops, belongs in a task: start it from the handler with `startTask()` and answer at once. See
[Tasks](/apps/app-development/tasks).

### Error Handling

If executing an action on the server fails, an error should be thrown. You can either just throw a generic `Error` object or use one of the error-classes from the `@laioutr-core/orchestr/*` package.

```typescript [server/orchestr/cart/add-items.ts] twoslash
import { defineActionHandlerMock as defineActionHandler } from '@laioutr-core/orchestr/types';
// ---cut---
import { CartAddItemsAction, ProductNotFoundError } from '@laioutr-core/canonical-types/ecommerce';

export default defineActionHandler(CartAddItemsAction, async ({ input }) => {
  throw new ProductNotFoundError('product-123');
});
```

For custom actions, you can also create your own error-classes using the [`ebec`](https://github.com/tada5hi/ebec/tree/master/packages/ebec) or supplementary [`@ebec/http`](https://github.com/tada5hi/ebec/tree/master/packages/http) package.

::tip
For the pattern of mapping raw backend errors (Shopify `userErrors`, Shopware error payloads) into canonical Laioutr errors before throwing, see the [Translating vendor errors](/frontend/orchestr/recipes/translating-vendor-errors) recipe.
::

::code-group
```typescript [ActionHandler.ts] twoslash
import { defineActionHandlerMock as defineActionHandler } from '@laioutr-core/orchestr/types';

import { BaseError } from 'ebec';
import { NotFoundError } from '@ebec/http';

declare class CustomNotFoundError extends NotFoundError {}
declare class CustomGeneralError extends BaseError {}
// ---cut---
import { CartAddItemsAction } from '@laioutr-core/canonical-types/ecommerce';
import { PreconditionFailedError } from '@ebec/http';

export default defineActionHandler(CartAddItemsAction, async ({ input }) => {
  throw new CustomNotFoundError('product-123');
  // => 404 Not Found
  
  throw new CustomGeneralError();
  // => 500 Internal Server Error

  throw new PreconditionFailedError('Custom message');
  // => 412 Precondition Failed

  throw new Error('Regular error object');
  // => 500 Internal Server Error
});
```

```typescript [CustomNotFoundError.ts] twoslash
// @useDefineForClassFields: false
// ---cut---
import { NotFoundError } from '@ebec/http';

/** A custom error-class, returning a 404 response. Accepts a productId as data. */
export class CustomNotFoundError extends NotFoundError {
  override data!: { productId: string };
  constructor(productId: string){
    super({ message: 'My custom not found error' });
    this.data = { productId };
  }
}
```

```typescript [CustomGeneralError.ts] twoslash
import { BaseError } from 'ebec';

/** A custom error-class, returning a 500 response. */
export class CustomGeneralError extends BaseError {
  constructor(){
    super({ message: 'Something unknown went wrong here' })
  }
}
```
::

## Frontend Usage

Read an action with `useActionQuery`, and call an action that changes something with `useActionMutation`. Both are auto-imported. You can observe the calls with [Nuxt runtime hooks](/frontend/features/hooks#orchestr-client-hooks).

### Query

::since-version{version="0.100.0" packages="@laioutr-core/orchestr" changelog="orchestr"}
::

`useActionQuery(token, input, options)` reads an action as reactive data. The input can be a value, a ref or a getter. When it changes, the composable calls the action for the new input.

The booking section of the calendar app reads the free times of the month the visitor looks at, and only once a service is chosen:

```ts [app-calendar/src/runtime/app/sections/BookingFlow.vue]
const slotsQuery = useActionQuery(
  CalendarSlotsAction,
  () => {
    const span = monthSpan(shownMonth.value);
    // The month the customer looks at, from today on: earlier days have no free times to ask for.
    return { serviceId: service.value?.id ?? '', from: span.from < today.value ? today.value : span.from, to: span.to };
  },
  { enabled: () => inBrowser.value && !!service.value && (step.value === 'time' || step.value === 'details') }
);
const slotsUnavailable = computed(() => !!slotsQuery.error.value || slotsQuery.data.value?.available === false);
```

It returns:

| Field | Description |
| --- | --- |
| `data` | The answer for the current input. While the current input has no answer yet, the answer shown last. `undefined` before the first answer. |
| `status` | `'pending'`, `'success'` or `'error'`, for the current input. |
| `isFetching` | `true` while a request for the current input runs, also one in the background. |
| `error` | The error of the last request for the current input, until a later answer comes. |
| `refresh()` | Calls the action again now, also when the answer is fresh. Never rejects. |

An error never throws, also not in the server render: check `error`. A failed request keeps the earlier `data`.

The options:

| Option | Default | Description |
| --- | --- | --- |
| `enabled` | `true` | A boolean, ref or getter. While it is `false`, the composable sends no request by itself and the data shown last stays. `refresh()` still calls the action. |
| `staleTime` | from the token | Milliseconds until the answer is stale for this component. |
| `refetchOnFocus` | `true` | Fetch a stale answer again when the visitor comes back to the tab. |
| `refetchOnReconnect` | `true` | Fetch a stale answer again when the browser is online again. |
| `loading` | `'non-blocking'` | With `'deferred'`, the server render does not call the action, and the browser calls it after the hydration. Up to Orchestr 0.104 this was `server: false`, which still works and is deprecated. |
| `app` | | The [app whose handler answers](#naming-the-app-per-call). |

Components that read the same token, input and app share one answer and one request. In a component, the server render calls the action and hands the answer to the browser, so the hydration needs no request for a fresh answer.

A stale answer stays on the screen. The browser fetches it again in the background when the visitor comes back to the tab, when the browser is online again, and when another component starts to read it.

::warning
The server render puts the answer into the HTML of the page. For an action whose answer belongs to one visitor, such as their account, pass `loading: 'deferred'` on every page that a shared cache may store. See [SSR and Caching](/frontend/features/ssr-and-caching#handling-personalized-and-time-sensitive-content).
::

### Mutation

::since-version{version="0.100.0" packages="@laioutr-core/orchestr" changelog="orchestr"}
::

Use `useActionMutation(token, options)` to call an action on an event, such as a button click or a submitted form.

```vue [app/components/newsletter-form.vue]
<script setup lang="ts">
import { SubscribeAction } from '@laioutr-core/canonical-types/newsletter';

const { mutate: subscribeNewsletter, isPending } = useActionMutation(SubscribeAction);
const email = ref('');
</script>

<template>
  <form @submit.prevent="subscribeNewsletter({ email })">
    <input v-model="email" />
    <button :disabled="isPending">
      Subscribe to newsletter
    </button>
  </form>
</template>
```

It returns:

| Field | Description |
| --- | --- |
| `mutateAsync(input)` | Calls the action and resolves with its output. Rejects with the error of the action. |
| `mutate(input)` | The same call without a promise. It never rejects: the error is in `error`. |
| `status` | `'idle'`, `'pending'`, `'success'` or `'error'`, of the last call. |
| `isPending` | `true` while the last call runs. |
| `data`, `error` | The output or the error of the last call, `undefined` until there is one. |
| `pendingInputs` | The inputs of this action that still wait for their answer, from every component. See [Optimistic Changes](/frontend/orchestr/optimistic-changes#mark-what-still-waits). Since Orchestr 0.104.0. |
| `reset()` | Goes back to `idle`. A call that still runs no longer changes the state. |

`mutateAsync` resolves, and `isPending` ends, when the action has answered and everything the call [makes old](#stale-time-and-invalidation) and a page or a component shows has settled. A cart that the page or a component with `useEntityQuery` shows is therefore up to date when `await mutateAsync(...)` returns. When one of those fetches fails, the call still resolves, because the action itself succeeded.

#### Show the result before the server answers

With the `optimistic` option, the page shows the change at the click and goes back when the action fails. With `collect`, several quick calls become one request. [Optimistic Changes](/frontend/orchestr/optimistic-changes) describes both.

```ts
const { mutate: removeItems } = useActionMutation(CartRemoveItemsAction, {
  optimistic: (itemIds, layer) => itemIds.forEach((itemId) => layer.removeEntity('CartItem', itemId)),
});
```

#### Add targets for one call

The `invalidates` option adds targets to those of the token. It takes an object, or a function that gets the input and the output of the call:

```ts
const { mutateAsync } = useActionMutation(CartAddItemsAction, {
  invalidates: { actionQueries: [{ token: CustomerGetCurrentAction }] },
});
```

An action target is `{ token, input, app }` or `'all'`. Leave out `input` to reach every input of the token, and `app` to reach every app. A target for entity queries is `{ token }`, `{ queryId }`, `{ entity: { entityType, id } }` for every query whose answer holds this entity, or `'all'`.

#### Make action reads old from other code

`invalidateActionQueries(target)` does the same from any code that has the Nuxt app context. It resolves when the reads that a component shows have settled, and it never rejects. Without a target it reaches every action read.

```ts
await invalidateActionQueries({ token: CustomerGetCurrentAction });
```

### Typed Errors

::since-version{version="0.83.0" packages="@laioutr-core/orchestr" changelog="orchestr"}
::

A typed error an action handler throws reaches the browser with its `code`. The auto-imported `actionErrorOf(error, ErrorClass)` checks a rejection from `fetchAction` or `useActionMutation` against that code. It returns `{ data }` with the error's data when the codes match, and `undefined` otherwise.

```ts [app/utils/submit-review.ts]
import {
  CreateReviewAction,
  InvalidFieldError,
  ReviewAlreadyExistsError,
} from '@laioutr-core/canonical-types/ecommerce';
import type { ActionTokenInputOf } from '@laioutr-core/core-types/orchestr';

export const submitReview = async (input: ActionTokenInputOf<typeof CreateReviewAction>) => {
  try {
    await fetchAction(CreateReviewAction, input);
    return { success: true };
  } catch (error) {
    if (actionErrorOf(error, ReviewAlreadyExistsError)) return { success: false, message: 'Already reviewed' };

    const invalid = actionErrorOf(error, InvalidFieldError);
    if (invalid) return { success: false, field: invalid.data.field };

    throw error;
  }
};
```

The browser receives a serialized copy of the server's error, so `instanceof` never matches across the request. `actionErrorOf` compares the static `code` of the class you pass with the code of the error the server threw. The canonical errors, such as `ReviewAlreadyExistsError`, carry both. A custom error class works the same way when it declares a `static readonly code` and passes that code to its constructor. An error without a code, such as a plain `Error`, never matches.

### Other Composables

#### fetchAction

The `fetchAction` function is the bare-bone function that makes a post-request to orchestr to execute an action. It returns the decoded response or throws on error. It does not cache the answer. After a successful call it fetches again what the token [makes old](#stale-time-and-invalidation), and it resolves when the data that a page or a component shows has settled.

```typescript twoslash
import { fetchActionMock as fetchAction } from '@laioutr-core/orchestr/types';
import { SubscribeAction } from '@laioutr-core/canonical-types/newsletter';
// ---cut---
const response = await fetchAction(SubscribeAction, {
  email: 'test@example.com'
});
```

### Deprecated Composables

::warning
**Breaking in Orchestr 0.100.0.** `useQueryAction`, `useMutationAction` and `useFetchAction` are deprecated and no longer use Pinia Colada or `useAsyncData`. They run on the new composables and return fewer fields. `useQueryAction` and `useMutationAction` also take fewer options.
::

| Deprecated | Use | What the old name still takes and returns |
| --- | --- | --- |
| `useQueryAction` | [`useActionQuery`](#query) | Options `app` and `enabled`. Returns `data`, `error`, `status`, `asyncStatus`, `isLoading`, `isPending`, `refetch()` and `refresh()`. |
| `useMutationAction` | [`useActionMutation`](#mutation) | Option `app`. Returns `mutate`, `mutateAsync`, `reset`, `status`, `asyncStatus`, `isLoading`, `data` and `error`. |
| `useFetchAction` | [`useActionQuery`](#query) | Option `app`. Returns `data`, `error`, `status`, `pending`, `refresh()` and `execute()`. |

A call of `useQueryAction` that passes an option of `useActionQuery`, such as `staleTime`, moves to the new name:

```ts
// Before
const { data } = useQueryAction(SearchOrders, input, { staleTime: 60_000 });

// After
const { data } = useActionQuery(SearchOrders, input, { staleTime: 60_000 });
```

The callbacks `onMutate`, `onSuccess`, `onError` and `onSettled` of `useMutationAction` no longer exist, also not in `useActionMutation`. Await `mutateAsync` in a `try`/`catch`, or use the [runtime hooks](/frontend/features/hooks#orchestr-client-hooks).

Some fields have another name or meaning in the new composables:

- `isLoading` of `useQueryAction` is `isFetching` in `useActionQuery`, and `isLoading` of `useMutationAction` is `isPending` in `useActionMutation`.
- `refetch()` of `useQueryAction` is `refresh()` in `useActionQuery`. The old `refresh()` calls the action only when its answer is stale.
- `status` of `useMutationAction` is `'pending'` before the first call. In `useActionMutation` it is `'idle'`.
- `error` is `null` without an error in the old composables, and `undefined` in the new ones.

#### useFetchAction

You can still `await` this composable. The promise resolves when the first call has settled, and it never rejects.

```ts
import { AddressGetAllAction } from '@laioutr-core/canonical-types/ecommerce';

const { data, error } = await useFetchAction(AddressGetAllAction, undefined);
```

::warning
`useFetchAction` and `useQueryAction` now read like `useActionQuery`: in the browser, they call the action again when its answer is stale and the visitor comes back to the tab or the browser is online again. Use them for actions that only read. An action that changes something, such as a newsletter subscription, belongs in `useActionMutation` or `fetchAction`.
::

`data` and `error` are `null` until they are set, and both are read-only. The `clear()` method of `useAsyncData` no longer exists. `useActionQuery` has no writable `data` and no `clear()` either: keep a `ref` of your own for a value that you change, and call `refresh()` to get a new answer. `data` is empty until the action answers and stays empty when the action fails, so check it before you read a field of the output.

::warning
**Breaking in orchestr 0.98.0.** `useFetchAction` types `data` as empty until the action answers. Before, the type said the output was always there, and TypeScript now reports code that reads `data.value` without a check.

```ts
// Before
const total = computed(() => data.value.total);

// After
const total = computed(() => data.value?.total);
```
::

## Action Availability

::since-version{version="0.84.0" packages="@laioutr-core/orchestr" changelog="orchestr"}
::

A deployment serves an action when an app implements it with an [Action Handler](#action-handler), the project's provider configuration does not switch it off, and the handler can run with the deployment's configuration. A call to an action the deployment does not serve fails with status 501.

`isActionAvailable` tells a component whether the deployment serves an action, so the component can leave out a control whose action would fail. It is auto-imported and makes no request: every page the server renders carries the list of served actions.

```vue [app/components/newsletter-teaser.vue]
<script setup lang="ts">
import { SubscribeAction } from '@laioutr-core/canonical-types/newsletter';

const canSubscribe = isActionAvailable(SubscribeAction);
</script>

<template>
  <NewsletterForm v-if="canSubscribe" />
</template>
```

The answer is the same for every visitor. Whether one visitor may call the action, for example a customer who is not logged in, is for the action's errors to say. On a page the server did not render, `isActionAvailable` answers `true` for every action, and a call to an action the deployment does not serve still fails with 501.

### Handlers that need configuration

A handler that cannot work without configuration a deployment may lack, such as an API credential, declares `isAvailable` in its options. Orchestr reads it once per process, so it must read configuration only, never the request.

```ts [server/orchestr/newsletter/subscribe.ts]
import { SubscribeAction } from '@laioutr-core/canonical-types/newsletter';

export default defineOrchestr.actionHandler(
  SubscribeAction,
  async ({ input }) => {
    // …
    return { status: 'success' as const };
  },
  { isAvailable: () => Boolean(useRuntimeConfig().myNewsletter.apiKey) }
);
```

While `isAvailable` answers `false`, `isActionAvailable` answers `false` for the action, and a call fails with 501 and `data.reason: 'handler-unavailable'`. Orchestr does not fall back to another app's handler for the same action. An `isAvailable` that throws counts as `false`.

## Choosing the App for an Action

::since-version{version="0.80.0" packages="@laioutr-core/orchestr" changelog="orchestr"}
::

Several installed apps can implement the same action. Without configuration, the handler with the highest `order` in its options runs (default 0), and a tie goes to the app registered last.

A project decides which app serves an action in its `laioutrrc.json`, under `config.orchestr.providers.actions`. A key is an exact action token or a namespace ending in `/*`. A value is the app id the app's Orchestr builder names in `.meta({ app })`, or `project` for handlers registered without `meta.app`. `false` in place of an app id switches the action off, so no app serves it.

```json [laioutrrc.json]
{
  "config": {
    "orchestr": {
      "providers": {
        "actions": {
          "newsletter/*": "my-crm-package",
          "newsletter/subscribe": false
        }
      }
    }
  }
}
```

An exact key beats a namespace, and a longer namespace beats a shorter one. Here `my-crm-package` serves every `newsletter/` action except `newsletter/subscribe`, which is off. A `*` anywhere but at the end of a `/*` key is invalid: the build logs an error and ignores the whole provider configuration, so no line of `config.orchestr.providers` applies.

- A call to an action that is off fails with 501, `data.reason: 'config-off'` and `data.configPath`, which names the line that switched it off (`actions.newsletter/subscribe`). `isActionAvailable` answers `false` for it.
- A configured app that does not implement the action does not serve it. Orchestr logs an error and picks the handler by `order` instead.
- `actionProviderLine(actions, token)` from `@laioutr-core/core-types/rc` (since `@laioutr-core/core-types` 0.91.0) returns the line that decides a token: `{ key, value, source }`, where `source` is `'exact'` or `'prefix'`, or `undefined` when no line matches.

### Naming the App per Call

`fetchAction` takes `{ app }` as its third argument, and `useActionMutation` and `useActionQuery` take `app` in their options. The call then runs that app's handler. When the app has no handler for the action, Orchestr picks the handler as it would without `app`. A call that names an app never switches an action that is off back on.

```ts [app/composables/subscribe.ts]
import { SubscribeAction } from '@laioutr-core/canonical-types/newsletter';

await fetchAction(SubscribeAction, { email: 'jane@example.com' }, { app: 'my-crm-package' });

const { mutate } = useActionMutation(SubscribeAction, { app: 'my-crm-package' });
```

## Files in Action Input

::since-version{version="0.75.0" packages="@laioutr-core/orchestr" changelog="orchestr"}
::

An action's input can carry files. Declare a field with `z.file()` in the action-token, alone or in an array. `.max()` and `.mime()` limit the size and the type, and the same schema validates in the browser and on the server.

```ts [shared/tokens/forms/job-application.action.ts]
import { z } from 'zod/v4';
import { defineActionToken } from '@laioutr-core/core-types/orchestr';

const document = z
  .file()
  .max(6 * 1024 * 1024)
  .mime(['application/pdf', 'image/jpeg', 'image/png']);

export const SubmitJobApplicationAction = defineActionToken('forms/job-application/submit', {
  input: z.object({
    email: z.email(),
    resume: document,
    attachments: z.array(document).max(5).default([]),
  }),
  output: z.object({ status: z.enum(['submitted']) }),
});
```

Pass the `File` from a file input like any other value. `fetchAction` and the composables built on it send the request as multipart as soon as the input holds a file. An input without files is sent as JSON, as before.

```vue [app/components/job-application-form.vue]
<script setup lang="ts">
import { SubmitJobApplicationAction } from '../../shared/tokens/forms/job-application.action';

const email = ref('');
const resume = ref<File>();
const { mutateAsync, isPending } = useActionMutation(SubmitJobApplicationAction);

const pickResume = (event: Event) => {
  resume.value = (event.target as HTMLInputElement).files?.[0];
};
</script>

<template>
  <form @submit.prevent="mutateAsync({ email, resume: resume! })">
    <input v-model="email" type="email" />
    <input type="file" accept="application/pdf" @change="pickResume" />
    <button :disabled="isPending">Apply</button>
  </form>
</template>
```

The handler receives `File` objects. It can forward them, or read them with `arrayBuffer()` or `stream()`.

```ts [server/orchestr/forms/job-application.action.ts]
import { defineOrchestr } from '#imports';
import { SubmitJobApplicationAction } from '../../../shared/tokens/forms/job-application.action';

export default defineOrchestr.actionHandler(SubmitJobApplicationAction, async ({ input }) => {
  const body = new FormData();
  body.set('email', input.email);
  body.set('cv', input.resume, input.resume.name);
  for (const file of input.attachments) body.append('attachments[]', file, file.name);

  await $fetch('https://ats.example.com/api/applications', { method: 'POST', body });
  return { status: 'submitted' as const };
});
```

::note
- **Size.** A request with files may carry at most 20 MiB, set by `orchestr.actionMultipartBodyLimit` in bytes. On Vercel, the platform refuses any request body over 4.5 MB. In both cases the action fails with status 413, which you can check with `error.status === 413`.
- **Type.** `.mime()` compares the type the browser declares, not the file's content. Read the file's first bytes in the handler when the type must be certain.
- **Blobs.** Wrap a `Blob`, for example from an image cropper, as `new File([blob], 'photo.jpg', { type: blob.type })`.
::

## Action Flow

The following diagram shows how an action flows through the system:

```mermaid
sequenceDiagram
    participant Client
    participant Orchestr
    participant Middleware as Middleware Chain
    participant Action as Action Handler

    Client->>Orchestr: Request<br>(Input & Client Env)
    Orchestr->>Middleware: Process Request
    Middleware->>Action: Execute
    Action-->>Middleware: Response
    Middleware-->>Orchestr: Process Response
    Orchestr-->>Client: Response<br>(Output)
```
