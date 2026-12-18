---
title: Actions
description: Understanding the basics of Orchestr actions
seo:
  title: Actions
  description: Understanding the basics of Orchestr actions
sitemap:
  loc: /frontend/orchestr/actions
  lastmod: 2026-12-18
  changefreq: monthly
  priority: 1.0
changelogKeys:
  - useFetchAction
docsSync:
  verified: 2026-12-18
  commit: 38371a10ebc4
  sources:
    - packages/orchestr/src/runtime/app/imports/useFetchAction.ts
    - packages/orchestr/src/runtime/shared/imports/actionErrorOf.ts
    - packages/orchestr/src/runtime/server/lib/providers/providerSelection.ts
    - packages/orchestr/src/runtime/server/lib/action/actionAvailability.ts
    - packages/orchestr/src/runtime/app/imports/fetchAction.ts
    - packages/orchestr/src/runtime/types/userland/ActionHandler.ts
    - packages/core-types/src/rc/RcProviderConfig.ts
    - packages/frontend-core/src/module.ts
  entries:
    - orchestr@0.84.0#isactionavailabletoken-tells-a-component-without-a-requ
    - orchestr@0.83.0#a-typed-error-an-action-handler-throws-reaches-the-browser-w
    - orchestr@0.80.0#provider-selection-who-does-what-projects-can-configure
    - orchestr@0.98.0#breaking-usefetchaction-types-data-as-nuxts-useas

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

Actions can be called from the frontend using the `useQueryAction` or `useMutationAction` composables. These use [pinia-colada](https://pinia-colada.esm.dev/) under the hood. You can observe and react to their lifecycle using [Nuxt runtime hooks](/frontend/features/hooks#orchestr-client-hooks).

### Query

Uses pinia-colada's [`useQuery`](https://pinia-colada.esm.dev/guide/queries.html) method. You will have access to typed data through the `data` property. All other properties from the pinia-colada's `useQuery` method are available as well. You can pass a second argument to pass typed input to the action.

Queries are executed immediately when the component is mounted or when the input changes.

```typescript [app/get-customer-orders.ts] twoslash
import { useQueryActionMock as useQueryAction } from '@laioutr-core/orchestr/types';
// ---cut---
import { AddressGetAllAction } from '@laioutr-core/canonical-types/ecommerce';

// Hover over `data` to see the type of the data
const { data, isLoading } = useQueryAction(AddressGetAllAction);
```

### Mutation

Uses pinia-colada's [`useMutation`](https://pinia-colada.esm.dev/guide/mutations.html) method.

Mutations are preferred over queries when you want to execute an action on an event like a button click.

```vue [app/components/newsletter-form.vue] twoslash
<script setup lang="ts">
import { ref } from 'vue';
import { useMutationActionMock as useMutationAction } from '@laioutr-core/orchestr/types';
// ---cut---
import { SubscribeAction } from '@laioutr-core/canonical-types/newsletter';

const { mutate: subscribeNewsletter, isLoading } = useMutationAction(SubscribeAction);
const email = ref('')
</script>

<template>
  <form @submit.prevent="subscribeNewsletter({ email })">
    <input v-model="email" />
    <button :disabled="isLoading">
      Subscribe to newsletter
    </button>
  </form>
</template>
```

### Typed Errors

::since-version{version="0.83.0" packages="@laioutr-core/orchestr" changelog="orchestr"}
::

A typed error an action handler throws reaches the browser with its `code`. The auto-imported `actionErrorOf(error, ErrorClass)` checks a rejection from `fetchAction` or `useMutationAction` against that code. It returns `{ data }` with the error's data when the codes match, and `undefined` otherwise.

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

The `fetchAction` function is the bare-bone function that makes a post-request to orchestr to execute an action. It returns the decoded response or throws on error. There is no caching or other features built-in.

```typescript twoslash
import { fetchActionMock as fetchAction } from '@laioutr-core/orchestr/types';
import { SubscribeAction } from '@laioutr-core/canonical-types/newsletter';
// ---cut---
const response = await fetchAction(SubscribeAction, {
  email: 'test@example.com'
});
```

#### useFetchAction

The `useFetchAction` composable is a wrapper around the [`fetchAction`](#fetchaction) function. It provides the same functionality as the `fetchAction` function but uses the [`useAsyncData`](https://nuxt.com/docs/api/composables/use-async-data) composable under the hood in order to fetch data only once when running on the server.

```typescript twoslash
import { useFetchActionMock as useFetchAction } from '@laioutr-core/orchestr/types';
import { SubscribeAction } from '@laioutr-core/canonical-types/newsletter';
// ---cut---
const { data, error } = await useFetchAction(SubscribeAction, {
  email: 'test@example.com'
});
```

`data` and `error` hold Nuxt's empty value until they are set, which is `null` on Nuxt 3. `data` is empty until the action answers and stays empty when the action fails, so check it before you read a field of the output.

::warning
**Breaking in orchestr 0.98.0.** `useFetchAction` types `data` as `useAsyncData` does. Before, the type said the output was always there, and TypeScript now reports code that reads `data.value` without a check.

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

`fetchAction` takes `{ app }` as its third argument, and `useMutationAction` and `useQueryAction` take `app` in their options. The call then runs that app's handler. When the app has no handler for the action, Orchestr picks the handler as it would without `app`. A call that names an app never switches an action that is off back on.

```ts [app/composables/subscribe.ts]
import { SubscribeAction } from '@laioutr-core/canonical-types/newsletter';

await fetchAction(SubscribeAction, { email: 'jane@example.com' }, { app: 'my-crm-package' });

const { mutate } = useMutationAction(SubscribeAction, { app: 'my-crm-package' });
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
const { mutateAsync, isLoading } = useMutationAction(SubmitJobApplicationAction);

const pickResume = (event: Event) => {
  resume.value = (event.target as HTMLInputElement).files?.[0];
};
</script>

<template>
  <form @submit.prevent="mutateAsync({ email, resume: resume! })">
    <input v-model="email" type="email" />
    <input type="file" accept="application/pdf" @change="pickResume" />
    <button :disabled="isLoading">Apply</button>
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
