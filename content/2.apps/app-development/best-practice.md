---
title: Best Practice
description: Best practices for developing Laioutr apps. Use Orchestr actions for client-server interactions such as form submissions, not your own server routes.
seo:
  title: Best Practice
  description: Best practices for developing Laioutr apps. Use Orchestr actions for client-server interactions such as form submissions, not your own server routes.
sitemap:
  loc: /apps/app-development/best-practice
  lastmod: 2026-12-22
  changefreq: monthly
  priority: 1.0

---

## Use Orchestr actions for client-server interactions

When the browser asks your server to do something, use an [Orchestr action](/frontend/orchestr/actions). This covers every contact form, sign-up, booking and lead submission, also when the handler only passes the data on to an external service such as HubSpot. Do not register your own server route and call it with `$fetch`.

To load the data a page shows, use a [query](/frontend/orchestr/queries).

### Why not your own route

A form that posts to its own route works, but the platform does not know the route exists. Take a contact form that forwards to a CRM: once bots find it, they fill the CRM with spam. If the form uses an action, the project turns on [bot protection](/frontend/features/bot-protection) by listing the action's token, with a provider app installed:

```json [laioutrrc.json]
{
  "config": {
    "botProtection": {
      "actions": ["my-app/contact/submit"]
    }
  }
}
```

The form's code does not change. A route gets the same protection only after you [add it by hand](/apps/app-development/bot-protection-providers#protecting-an-app-route), on the server and in the client code.

An action also gives you:

- input validated against the token's schema on the server, and typed input and output in the component
- a refusal of requests that a browser sends from another site
- [middleware](/frontend/orchestr/middleware), [typed errors](/frontend/orchestr/actions#typed-errors) and [client hooks](/frontend/features/hooks#orchestr-client-hooks)
- a handler the project can [replace or switch off](/frontend/orchestr/actions#choosing-the-app-for-an-action) in its configuration

### How to build it

Check the [canonical actions](/frontend/api-reference/ecommerce/actions) first. If none fits, define your own token:

```ts [shared/tokens/contact.ts]
import { z } from 'zod/v4';
import { defineActionToken } from '@laioutr-core/core-types/orchestr';

export const ContactSubmitAction = defineActionToken('my-app/contact/submit', {
  input: z.object({
    email: z.email(),
    message: z.string().trim().min(1).max(2000),
  }),
});
```

Call the external service in the handler, so its credentials stay on the server:

```ts [server/orchestr/contact/submit.action.ts]
import { defineOrchestr } from '#imports';
import { ContactSubmitAction } from '../../../shared/tokens/contact';

export default defineOrchestr.actionHandler(ContactSubmitAction, async ({ input }) => {
  await $fetch('https://crm.example.com/api/contacts', { method: 'POST', body: input });
});
```

Then call the action from your section or block:

```vue [app/sections/SectionContact.vue]
<script setup lang="ts">
import { ref } from 'vue';
import { useMutationAction } from '#imports';
import { ContactSubmitAction } from '../../shared/tokens/contact';

const email = ref('');
const message = ref('');
const { mutate: submitContact, isLoading } = useMutationAction(ContactSubmitAction);
</script>

<template>
  <form @submit.prevent="submitContact({ email, message })">
    <input v-model="email" type="email" required />
    <textarea v-model="message" required />
    <button :disabled="isLoading">Send</button>
  </form>
</template>
```

### When a server route is right

Register a route when something other than your own components calls it, or when the response is not data for a component:

- webhooks from another service
- OAuth callbacks and other URLs the browser navigates to
- files and feeds, such as a download or an XML export
- `GET` responses that a shared cache should keep, because actions are always `POST` requests

[Paths and routes](/apps/app-development/coding-standards#paths-and-routes) says which path each of them takes.

## Overview

An app should contain different parts that are responsible for different things.

- **Configuration**: The configuration is responsible for the configuration of the app. It is used to configure the app's settings.
- **Data**: The data is responsible for the data of the app. It is used to fetch the data from the app's source.
- **UI**: The UI is responsible for the UI of the app. It is used to display the data in the app's UI.
- **Logic**: The logic is responsible for the logic of the app. It is used to handle the logic of the app.
- **Integration**: The integration is responsible for the integration of the app. It is used to integrate the app with other apps.
- **Testing**: The testing is responsible for the testing of the app. It is used to test the app.
- **Documentation**: The documentation is responsible for the documentation of the app. It is used to document the app.