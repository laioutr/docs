---
title: Consent Management
description: Laioutr's consent management abstraction gives you a single, provider-agnostic API for cookie and consent state. Use it to gate tracking and marketing scripts, and plug in your own consent provider or one of the ready-to-use apps.
seo:
  title: Consent Management
  description: Laioutr's consent management abstraction gives you a single, provider-agnostic API for cookie and consent state. Use it to gate tracking and marketing scripts, and plug in your own consent provider or one of the ready-to-use apps.
sitemap:
  loc: /frontend/features/consent-management
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/frontend-core/src/runtime/shared/analytics/consentPurposes.ts
    - packages/frontend-core/src/runtime/shared/analytics/consentPurposes.test.ts
    - packages/frontend-core/src/runtime/app/plugins/consentClientEnv.ts
    - packages/frontend-core/src/runtime/app/imports/consent.ts
    - packages/frontend-core/src/runtime/server/imports/consentPurposes.ts
    - packages/app-ai-commerce/src/runtime/server/lib/personalVisitorId.ts
    - packages/app-ai-commerce/src/runtime/server/middleware/defineAiCommerce.ts
  entries:
    - frontend-core@0.89.0#a-server-handler-can-read-which-consent-purposes-the-shopper
    - frontend-core@0.90.0#apps-can-list-the-consent-purposes-a-shopper-granted-with-th
---

## What the consent abstraction does

A storefront usually loads scripts from several vendors (analytics, ads, chat, retargeting). Each vendor needs the visitor's consent before it runs, and what consent is given for is a *purpose* — why the data is processed — not a vendor. Laioutr's consent layer separates the two: your code asks "does the visitor consent to **analytics**?" and the active CMP (Cookiebot, CCM19, OneTrust, custom) answers. Switching CMPs later is a config change, not a rewrite.

The abstraction gives you a **consent store** with five fixed purposes and a provider-agnostic `useConsentStore()` composable. A **consent adapter** maps a concrete CMP's own vocabulary onto them. Other Laioutr features (tracking, GTM) read the store too, so a single source of truth gates every consented behaviour in the frontend.

```ts
const consentStore = useConsentStore();

if (consentStore.hasPurposeConsent('analytics')) {
  loadHeatmapScript();
}
```

The store lives in `@laioutr-core/frontend-core`. Your Nuxt app must include the module so `useConsentStore()` and the `#frontend/consent` types are available.

## The five consent purposes

Every adapter translates its CMP's own vocabulary into this fixed shape, so the rest of the app only deals with one model:

| Purpose           | Typical use                                                                       |
| ----------------- | --------------------------------------------------------------------------------- |
| `necessary`       | Essential processing (session, security, CSRF). Always `true`, not user-toggleable. |
| `functional`      | Preferences and functionality (language, cart, recently viewed, embeds).          |
| `analytics`       | Measurement and performance (GA, heatmaps, session replay).                       |
| `advertising`     | Advertising and its measurement (ad pixels, retargeting, conversion tracking).    |
| `personalization` | Tailoring content or ads to the individual.                                       |

The store keeps a single `state` object with these five booleans. Whenever the visitor accepts or revokes something in the CMP, the active adapter pushes the change into the store, and `state` updates reactively.

Frontend Core splits its own [campaign attribution](/frontend/features/tracking#campaign-attribution) across two of these: ad click ids such as `gclid` are stored only under `advertising`, while `utm_*` parameters and the entry record need `analytics`.

A purpose describes processing; a cookie *category* classifies an artifact. The two are not the same question, and only the first one has an answer for every recipient — a server-side subscriber forwarding orders to a warehouse writes nothing to the browser, so it has no category, but it plainly has a purpose. Adapters therefore report purposes, and a CMP that models categories maps them across. Where a CMP's vocabulary is coarser than ours the mapping loses precision: Cookiebot has one marketing bucket, so it grants `advertising` and `personalization` together and a visitor cannot separate them. That is a property of the CMP, not of this API.

## Using the consent store

`useConsentStore()` is scoped to the Nuxt app rather than shared as a process-wide global. On the server that means one store per request: consent is request data, and a process-global would hand one visitor's answers to the next. Auto-imported by `frontend-core`, you can call it from any component, composable, or plugin.

The methods you will use most:

| Method                         | What it does                                                                                                              |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| `state`                       | Readonly reactive `ConsentState`. Watch it to react to consent changes.                                                    |
| `adapterName`                 | `ComputedRef<string \| null>` — the installed adapter's name, or `null` when no adapter is installed.                     |
| `hasPurposeConsent(purpose)`  | Returns `true` if the purpose is granted. With no adapter active, only `necessary` returns `true`.                        |
| `getPurposeConsents()`        | The whole `ConsentState` as a plain object, for a consumer that needs the full allow/deny picture.                        |
| `hasDecision()`               | Whether the visitor has actually answered. Returns `boolean \| undefined` — see below.                                    |
| `openConsentUi(view?)`        | Opens the CMP's banner, or its granular preferences panel with `'preferences'`. Wire this to a "Cookie preferences" link. |
| `onConsentChange(callback)`   | Registers a watcher on the store state. The callback receives the full `ConsentState` whenever it changes.                |

`hasDecision()` can return `undefined` as well as `true` or `false`. `undefined` means no decision signal exists at all — either no CMP adapter is installed, or the installed one has no way to report whether the visitor answered. That is not the same as a visitor who was asked and declined; treat `undefined` as "unknown", not as "no".

::caution
Migrating from an older integration: `showConsentOverlay()` and `renewConsent()` no longer exist. Replace `showConsentOverlay()` with `openConsentUi()` and `renewConsent()` with `openConsentUi('preferences')`.
::

A typical "Cookie preferences" footer link:

```vue
<script setup lang="ts">
const consentStore = useConsentStore();
</script>

<template>
  <button type="button" @click="consentStore.openConsentUi()">
    Cookie preferences
  </button>
</template>
```

Reacting to consent changes outside a template (for example, lazy-loading a chat widget once the visitor accepts advertising):

```ts
const consentStore = useConsentStore();

consentStore.onConsentChange((consent) => {
  if (consent.advertising) {
    loadChatWidget();
  }
});
```

## Listing the granted purposes

::since-version{version="0.90.0" packages="@laioutr-core/frontend-core" changelog="frontend"}
::

`grantedPurposesOf(state)` is auto-imported beside `useConsentStore()`. It turns a `ConsentState` into the list of purposes the visitor granted, sorted, the way Frontend Core lists them itself:

```ts
const purposes = grantedPurposesOf(useConsentStore().state.value);
// ['analytics', 'necessary']
```

A state in which every purpose is `false` gives an empty list. The store counts `necessary` as granted from the start, so a visitor who has decided nothing yet gives `['necessary']`.

## Reading consent in a server handler

::since-version{version="0.89.0" packages="@laioutr-core/frontend-core" changelog="frontend"}
::

Every orchestr request names the purposes the shopper granted, in the browser and during a server render alike. Frontend Core writes them into the request's client env under `custom.consentPurposes`, copied from the consent store, which a consent app may fill on the server from its cookie. Nothing is added while no purpose is granted.

On the server, `consentPurposesOf(clientEnv)` reads them back. It is auto-imported in server code and returns the purposes it knows, each once; a missing or malformed claim gives an empty list.

```ts [server/lib/personalVisitorId.ts]
export const personalVisitorIdOf = (event: H3Event, clientEnv: ClientEnv, audience: OrchestrAudience | undefined) => {
  if (audience !== 'visitor') return undefined;
  if (!consentPurposesOf(clientEnv).includes('personalization')) return undefined;
  return readAnalyticsIdentity(event).visitorToken;
};
```

The AI Commerce app calls this from its orchestr `extendRequest`, which receives `event`, `clientEnv` and `audience`.

::caution
The purposes are the shopper's own claim. Use them only to decide what that one request receives, and give a personal answer only to a request whose answer reaches that one shopper (orchestr's `audience: 'visitor'`). Never give one to a request a shared cache may store.
::

## How other features read consent

The store is consumed across the platform, not just by your code:

- The [analytics layer](/frontend/features/tracking) gates delivery per destination. A destination declares `consent: { purposes: ['analytics'] }`, and the bus only hands it an event once that purpose is granted. A destination may also declare `onDenied` to receive events under refusal in a degraded form rather than going silent. Read the state directly with `hasPurposeConsent('analytics')` or `getPurposeConsents()`.
- The [GTM app](/apps/app-docs/gtm) sets Google Consent Mode v2 defaults to `denied` inline in the head, before `gtm.js` loads, then sends an update once the visitor has actually answered — not when the CMP merely reports its default.

This means once a CMP adapter is active and the user has accepted analytics, GA fires through GTM without any further wiring in your app.

## Ready-to-use consent apps

There already are a few standalone Laioutr apps that register a `ConsentAdapter` for you: the [Cookiebot app](/apps/app-docs/cookiebot) and the [CCM19 app](/apps/app-docs/ccm19). Add the module, set the credentials, and the store and tracking/GTM consent are wired up.

## Building your own consent adapter

If you need a CMP that is not on the list (OneTrust, CookieYes, an in-house solution), you can build a Laioutr app that registers a `ConsentAdapter` with the store. The full contract, plugin boilerplate, and worked examples drawn from the Cookiebot and CCM19 sources live in [Consent Adapters](/apps/app-development/consent-adapters) under app development.

## Summary

- One store, five purposes, one set of methods. Write your code against `useConsentStore()` and stop caring about which CMP is behind it.
- Use `hasPurposeConsent(purpose)` to gate behaviour, `onConsentChange` to react, and `openConsentUi` for "Cookie preferences" UI.
- Drop in [Cookiebot](/apps/app-docs/cookiebot) or [CCM19](/apps/app-docs/ccm19) for ready-to-use providers, or build your own following the [Consent Adapters](/apps/app-development/consent-adapters) guide.
