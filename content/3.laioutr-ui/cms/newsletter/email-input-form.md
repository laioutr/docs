---
title: Email Input Form
description: Email field and submit button for newsletter signup. Generic enough for footers, popups, or dedicated newsletter sections.
playground:
  name: EmailInputForm
  base: ui-kit-molecules-emailinputform
  defaultStory: default
  height: 460px
seo:
  title: Email Input Form
  description: Email field and submit button for newsletter signup.
sitemap:
  loc: /laioutr-ui/cms/newsletter/email-input-form
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
aliases:
  - /laioutr-ui/cms/newsletter/inputnewsletter
changelogKeys:
  - EmailInputForm
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui-kit/src/runtime/app/components/EmailInputForm/EmailInputForm.vue
    - packages/ui-kit/src/runtime/app/components/EmailInputForm/EmailInputFormDisplay.vue
    - packages/ui-kit/src/runtime/app/components/EmailInputForm/types.ts
    - packages/ui-app/src/runtime/app/composables/useNewsletterSubscription.ts
    - packages/ui-kit/src/runtime/app/components/Input/Input.vue
  entries:
    - "@laioutr-core/ui-kit@2.36.0#breaking-emailinputform-no-longer-simulates-a-submission-i"
---

## Overview

`EmailInputForm` is the email-capture field and submit button used inside `NewsletterRegistration`, `PopUpNewsletter`, and standalone footer signups. The form is accessible and validation-ready, with optional placeholder and label.

`EmailInputFormDisplay` is the display sub-component. Use it to separate the form chrome from the success or empty state when you need finer control over rendering.

Both accept a `variant` prop (`'subtle' | 'outline' | 'plain'`), forwarded to the underlying [`Input`](/laioutr-ui/ui-kit/form/input). Left unset, the field takes the `Input` default, `outline`. Pick `plain` when the signup sits on an already-colored surface, such as a footer or popup, so the email field uses the plain `Input` styling.

## Submitting the email

::since-version{version="2.36.0" packages="@laioutr-core/ui-kit" changelog="ui"}
::

`EmailInputForm` sends nothing itself. When the visitor submits a valid address, it emits `submit` with the email. Your handler runs the request and sets the `state` prop, which the form only displays:

| `state` | What the form shows |
| --- | --- |
| `initial` (default) | The email field and submit button |
| `loading` | The loading message |
| `success` | The success message |
| `error` | The error message and a button to try again |
| `already-registered` | The neutral message and a button to start over |

The buttons in the `error` and `already-registered` states emit `reset`. Set `state` back to `initial` there to show the field again. An empty or invalid address shows a validation message under the field and emits no `submit`.

```vue
<EmailInputForm :state="state" @submit="subscribe" @reset="state = 'initial'" />
```

::warning
Before 2.36.0 the form showed success after a second without sending the address anywhere. A form without a `submit` handler now stays on the field.
::

In a Studio storefront, the Newsletter Signup section and the Newsletter Pop-up block send the address through the [`newsletter/subscribe` action](/frontend/api-reference/newsletter/actions) and set `state` from its answer. A storefront with no app that implements the action shows the error state.

## Key Business & UX Benefits

- One signup field drops into footers, popups, and dedicated sections, so the same primitive grows the subscriber list everywhere it appears.
- Built-in accessibility and validation reduce drop-off on the highest-friction step of marketing acquisition.
- Splitting form chrome from the success state via the display sub-component gives teams full control over post-signup messaging.
- Editors place the form anywhere in Studio, opening signup placements that engineering would otherwise have to ticket.

:::tip
Pro-Tip from Larry: Drop `EmailInputForm` in the footer so signup is always available without a separate page.
:::

## Feature List

::features
---
items:
  - "Email field plus submit button reused inside NewsletterRegistration, PopUpNewsletter, and standalone footer signups"
  - "Accessible and validation-ready out of the box, with optional placeholder and label"
  - "EmailInputFormDisplay sub-component separates form chrome from success or empty states for finer rendering control"
  - "Drops into any layout, so the same primitive grows the subscriber list everywhere it appears"
  - "Editors place the form anywhere in Studio without engineering tickets"
---
::

### LEmailInputForm

::component-meta{:name="EmailInputForm"}
::

### LEmailInputFormDisplay

::component-meta{:name="EmailInputFormDisplay"}
::
