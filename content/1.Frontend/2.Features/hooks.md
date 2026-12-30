---
title: Hooks
description: Extend frontend-core and orchestr behavior using Nuxt runtime hooks
links: []
seo:
  title: Hooks
  description: Extend frontend-core and orchestr behavior using Nuxt runtime hooks
---

Frontend-core and orchestr expose [Nuxt runtime hooks](https://nuxt.com/docs/guide/going-further/hooks#app-hooks-runtime) that let you extend or modify the complete behaviour of your Laioutr Frontend. Register hooks inside a [Nuxt plugin](https://nuxt.com/docs/guide/directory-structure/plugins) for client-side hooks, or a [Nitro plugin](https://nitro.build/guide/plugins#nitro-hooks) for server-side hooks.

## Hook mechanics

Every hook uses one of four **mechanics**, which decide when your handler runs and how it shapes the result:

- **Filter** — runs *after* the default logic with `result.value` pre-seeded. Transform it, replace it, or leave it untouched. Chained across plugins: each handler receives the previous one's output.
- **Override** — runs *before* the default with `result.value` empty. Set it to take over; leave it unset to fall back to the default.
- **Modify** — mutates the payload object in place. There is no `result` slot.
- **Lifecycle** — a `before` / `success` / `error` / `finally` sequence around an operation.

Each hook also has a **dispatch**, shown on its card. *Synchronous* handlers run inline and are not awaited — set values immediately, since a returned promise is ignored. *Asynchronous* handlers may `await`. Dispatch is a property of the individual hook, not of its mechanic.

### A throwing handler does not fail the caller

Every result-returning hook guards each handler on its own. One that throws is skipped with a warning, the remaining handlers still run, and the value keeps threading, so the caller falls back at worst to what it seeded. This matters most inside a render, where SSR has no error boundary: before, a handler an app installed could fail the page. A handler that mutates `result.value` in place and then throws keeps that mutation.

### Implementing a result-returning hook of your own

`getHookResult` and `useHookResult` are auto-imported, so a package outside Frontend Core can offer this same pattern without restating the synchronous-caller trick that makes a handler's `result.value` readable on the next line:

```ts [app/composables/useBadgeLabel.ts]
export const useBadgeLabel = (product: Product) =>
  useHookResult('acme:badge:label', { product }, defaultLabel(product));
```

Pass a seed and the hook behaves as a **filter**, each handler receiving the previous one's output. Omit it and it behaves as an **override**, with `result.value` starting `undefined` until a handler sets it. `useHookResult` reads the Nuxt app for you; `getHookResult` takes one explicitly, for code that already holds it.

## Frontend Core Hooks

These hooks run on the client. Register them in a Nuxt plugin with [`nuxtApp.hook()`](https://nuxt.com/docs/3.x/api/composables/use-nuxt-app#hookname-cb).

### Link Resolver

Three hooks let you customize how `linkResolver` resolves links, switches locale paths, and switches market URLs.

::hook-meta
---
name: frontend-core:link-resolver:resolve
title: Resolve a link
surface: client
register: nuxt-plugin
dispatch: sync
kind: filter
payload:
  - { field: link, type: Link, description: The link being resolved. }
  - { field: result, type: '{ value: string }', description: 'Mutate result.value to transform the output. It arrives pre-seeded with the resolved URL or path — transform it, replace it, or leave it untouched. Threads across plugins, so each handler receives the previous output.' }
whenItFires: After every call to linkResolver.resolve(), once the default resolution has produced a value.
---

Transform, replace, or pass through a resolved link before it's used — for example, point product references at an external catalog.

#example
```ts [app/plugins/custom-link-resolver.ts]
export default defineNuxtPlugin((nuxtApp) => {
  // Replace: resolve product references to an external catalog URL
  nuxtApp.hook('frontend-core:link-resolver:resolve', ({ link, result }) => {
    if (link.type === 'reference' && link.reference.type === 'Product') {
      result.value = `https://catalog.example.com/p/${link.reference.slug}`;
    }
  });
});
```
::

::hook-meta
---
name: frontend-core:link-resolver:switch-locale-path
title: Switch locale path
surface: client
register: nuxt-plugin
dispatch: sync
kind: override
payload:
  - { field: targetLanguageId, type: string, description: The language being switched to. }
  - { field: result, type: '{ value?: string }', description: 'Set result.value to take over locale switching, including cases the default cannot resolve. It starts empty; leave it unset to fall back to the default. The first handler to set a value wins.' }
whenItFires: Before the default logic, when switching the current page to another language.
---

Take over how the current page's URL is rebuilt when switching to another language, including cases the default can't resolve.

#example
```ts [app/plugins/custom-locale-switch.ts]
export default defineNuxtPlugin((nuxtApp) => {
  nuxtApp.hook('frontend-core:link-resolver:switch-locale-path', ({ targetLanguageId, result }) => {
    if (targetLanguageId === 'fr-CH') {
      result.value = `/fr-ch${useRoute().path}`;
    }
  });
});
```
::

::hook-meta
---
name: frontend-core:link-resolver:switch-market-url
title: Switch market URL
surface: client
register: nuxt-plugin
dispatch: sync
kind: override
payload:
  - { field: targetMarketId, type: string, description: The market being switched to. }
  - { field: targetLanguageId, type: string, description: The target language, if any., optional: true }
  - { field: result, type: '{ value?: string }', description: 'Set result.value to take over market switching, which may include a host change. It starts empty; leave it unset to fall back to the default.' }
whenItFires: Before the default logic, when switching to a different market.
---

Take over the URL used when switching to a different market, which may include a change of host.
::

### Link Intent

::hook-meta
---
name: frontend-core:link:intent
title: Link intent
surface: client
register: nuxt-plugin
dispatch: sync
kind: lifecycle
payload:
  - { field: path, type: string, description: The resolved in-app path the visitor is heading to. Never an external URL. }
  - { field: route, type: RouteLocationResolved, description: 'The resolved route of the link, with its params, its URL query and its hash. Since 0.105.0.' }
  - { field: page, type: MetaPage, description: The page matched for that path. }
  - { field: market, type: RenderMarket, description: The market resolved for the target path, not the one the visitor is currently on. }
  - { field: language, type: RenderLanguage, description: The language resolved for the target path. }
  - { field: trigger, type: "'interaction' | 'visibility'", description: 'interaction for a pointer or the focus on the link. visibility for a link that scrolled into view, in a project that turned that trigger on. Since 0.105.0.' }
whenItFires: When a visitor rests on or tabs to an in-app link, after a short delay a passing cursor does not survive. Once per link per intent.
---

Warm what the next page will need. Frontend Core already fetches that page's render config and the query of its [page subject](/frontend/features/ssr-and-caching#the-query-of-the-page-subject) on this signal. Use the hook to load your own work alongside it.

`market` and `language` are resolved for the **target**, which a link may cross, so a link into another market reports where it lands rather than where the visitor is.

Nothing reports the intent ending and a request already sent is never cancelled, so keep the handler cheap. In a project that prefetches in the viewport, a listing page reports one intent for each product in view. Check for `trigger === 'interaction'` before work that is only worth it for one link.

#example
```ts [app/plugins/warm-next-page.ts]
export default defineNuxtPlugin((nuxtApp) => {
  nuxtApp.hook('frontend-core:link:intent', ({ path, market, language }) => {
    if (!path.startsWith('/products/')) return;

    useMyCatalogStore().prime({ path, market, language });
  });
});
```
::

### Page Ready

::hook-meta
---
name: frontend-core:page:ready
title: Page ready
surface: client
register: nuxt-plugin
dispatch: sync
kind: lifecycle
whenItFires: In the browser, one time for each page that opens, the first one included. The page has its data, and its own title is in the document.
---

Read `document.title` or the whole page here, for example to send a page view. A page can open before its answer is there, with the [data that the browser already has](/apps/app-development/loading-states). The Nuxt hook `page:finish` runs at that moment, and `document.title` can still be the title of the page before.

The hook does not fire for a page that the visitor leaves before its data is there, for a page that redirects, or when only the query of the URL changes. A plugin that needs the entity of the page follows [`usePageSubject()`](/frontend/features/pagetypes#read-the-page-subject-in-an-app).

Available since Frontend Core 0.105.0.

#example
```ts [app/plugins/page-view.client.ts]
export default defineNuxtPlugin((nuxtApp) => {
  nuxtApp.hook('frontend-core:page:ready', () => {
    window.dataLayer?.push({ event: 'page_view', page_title: document.title, page_path: window.location.pathname });
  });
});
```
::

### Page Renderer

::hook-meta
---
name: frontend-core:page-renderer:select-page-variant
title: Select page variant
surface: client
register: nuxt-plugin
dispatch: sync
kind: override
payload:
  - { field: page, type: RenderPage, description: 'Contains id, type, path, and a variants array.' }
  - { field: result, type: '{ value?: RenderPageVariant }', description: 'Set result.value to a variant to render it instead of the default. It starts empty; leave it unset to keep the default.' }
whenItFires: When the PageRenderer component selects a variant.
---

Choose which variant of a page is rendered — for A/B testing, personalization, or conditional layouts.

#example
```ts [app/plugins/ab-testing.ts]
export default defineNuxtPlugin((nuxtApp) => {
  nuxtApp.hook('frontend-core:page-renderer:select-page-variant', ({ page, result }) => {
    const variantId = useCookie('ab-variant').value;
    const match = page.variants.find((v) => v.id === variantId);
    if (match) {
      result.value = match;
    }
  });
});
```
::

#### Subject not found

::hook-meta
---
name: frontend-core:page-renderer:subject-not-found
title: Subject not found
surface: client
register: nuxt-plugin
dispatch: async
kind: override
payload:
  - { field: page, type: RenderPage, description: 'The page whose subject is gone.' }
  - { field: subject, type: '{ alias, token, input, entityId?, source }', description: 'The subject query: its requiredQueries alias, its token, the resolved input (for example { slug }), and whether the query answered notFound() (source query) or a resolver reported its entity (source component, with entityId).' }
  - { field: result, type: '{ value?: SubjectNotFoundOutcome }', description: 'Set result.value to change what the page answers. It starts empty; leave it unset for the 404 page with status 404.' }
whenItFires: When the page subject of the rendered page does not exist, once for the original page, on the server and on client navigation.
---

Decide what a page answers when its [subject](/frontend/features/pagetypes#the-page-subject) is gone. Four outcomes:

| Outcome | Value |
| --- | --- |
| Redirect | `{ type: 'redirect', to, status: 301 \| 302 }` — `to` is a path or an `http(s)` URL; the query string is not forwarded. |
| The 404 page | `{ type: 'render', page: 'not-found', status: 200 \| 404 \| 410 }` |
| Another page | `{ type: 'render', page: { id }, status }` — an unknown id or a failed load renders the 404 page and warns. |
| The page itself | `{ type: 'render', page: 'self', status }` — its sections receive no data for the subject. |

frontend-core decides in this order: in the Studio editor the page renders itself with status 200 and the hook does not run; on client navigation a Studio redirect for the path wins; then the hook; then the 404 page. A value that is not one of the four outcomes is ignored with a warning.

The handlers are awaited in series, for **2 s** in total. When the limit expires, the value set until then applies. After its first `await`, a handler calls composables through `nuxtApp.runWithContext`.

A status of 400 or higher also sets `noindex, nofollow`. On the server a redirect on a route without a cache route rule gets `Cache-Control: no-cache`; a route rule that caches the route keeps the redirect for its whole TTL, so a redirect that depends on stock belongs on an uncached route.

#example
```ts [app/plugins/sold-out-sibling.ts]
export default defineNuxtPlugin((nuxtApp) => {
  nuxtApp.hook('frontend-core:page-renderer:subject-not-found', async ({ subject, result }) => {
    if (result.value || subject.token !== 'ecommerce/product/by-slug') return;
    const sibling = await $fetch<{ path?: string }>('/api/app-acme/available-sibling', { query: { slug: subject.input.slug } });
    if (sibling.path) result.value = { type: 'redirect', to: sibling.path, status: 302 };
  });
});
```
::

### Page Head

::hook-meta
---
name: frontend-core:page-head:resolve
title: Resolve page head
surface: client
register: nuxt-plugin
dispatch: sync
kind: filter
payload:
  - { field: page, type: RenderPage, description: The page being rendered. }
  - { field: pageVariant, type: RenderPageVariant, description: The selected variant. }
  - { field: metaPage, type: MetaPage, description: The page's SEO meta. }
  - { field: currentDomain, type: string, description: The resolved market domain — undefined in Studio preview., optional: true }
  - { field: result, type: '{ value: { seo, locale } }', description: 'Mutate result.value to change the head; it is pre-seeded with the computed head. seo is a flat useSeoMeta object (title, description, robots, og:/twitter:); locale is { htmlAttrs, meta, link } — html lang, og:locale, canonical, and hreflang alternates.' }
whenItFires: When the PageRenderer applies the page head via useHead, on every page.
---

Read and rewrite the SEO and locale tags Frontend Core writes to the document head on every page.

#example
```ts [app/plugins/custom-head.ts]
export default defineNuxtPlugin((nuxtApp) => {
  nuxtApp.hook('frontend-core:page-head:resolve', ({ result }) => {
    // Append a site name to the resolved title and add a default OG image
    result.value.seo.title = `${result.value.seo.title} — Acme`;
    result.value.seo.ogImage ??= 'https://example.com/og.png';

    // Remove the x-default alternate
    result.value.locale.link = result.value.locale.link.filter((l) => l.hreflang !== 'x-default');
  });
});
```
::

### Content Preview

Two hooks around [content preview](/frontend/features/content-preview): one decides where the preview token comes from, the other tells you when preview turned on or off.

::hook-meta
---
name: frontend-core:content-preview:resolve-token
title: Resolve preview token
surface: client
register: nuxt-plugin
dispatch: sync
kind: override
payload:
  - { field: route, type: RouteLocation, description: The current route. }
  - { field: result, type: '{ value?: string }', description: 'Set result.value to a token to drive content preview from your own source. It starts empty; leave it unset to fall back to the ?preview_token= query parameter. The first handler to set a value wins.' }
whenItFires: Before frontend-core reads the preview_token query parameter, on every evaluation of the preview token source.
related:
  - { label: Content Preview, to: /frontend/features/content-preview }
---

Take over where the content-preview token comes from — a CMS cookie, a header injected by a gateway — instead of the query parameter.

Your plugin **must** use `enforce: 'pre'`: frontend-core evaluates the token source during its own plugin setup, so a handler registered later is never consulted. Handlers must also be synchronous — you may read cookies or `useRequestHeaders()`, but you must not `await`.

#example
```ts [app/plugins/preview-from-cookie.ts]
export default defineNuxtPlugin({
  enforce: 'pre',
  setup(nuxtApp) {
    nuxtApp.hook('frontend-core:content-preview:resolve-token', ({ result }) => {
      result.value = useCookie('cms_preview_token').value ?? undefined;
    });
  },
});
```
::

::hook-meta
---
name: frontend-core:content-preview:changed
title: Content preview changed
surface: client
register: nuxt-plugin
dispatch: sync
kind: lifecycle
payload:
  - { field: enabled, type: boolean, description: The new state — true once the server has verified the token, false otherwise. Already applied by the time the hook fires. }
whenItFires: After a content-preview transition — entering preview, leaving preview, or swapping to a different token.
related:
  - { label: Content Preview, to: /frontend/features/content-preview }
---

Invalidate your own caches when content preview turns on or off. Fire-and-forget: there is no result slot, and a returned promise is ignored.

Frontend Core already calls `refreshNuxtData()` and drops every stored Orchestr answer for you, and fetches again what the page shows. Use this hook for anything else you hold, such as a store you hydrated yourself or a memoized CMS client.

#example
```ts [app/plugins/preview-invalidation.ts]
export default defineNuxtPlugin((nuxtApp) => {
  nuxtApp.hook('frontend-core:content-preview:changed', ({ enabled }) => {
    useMyCmsStore().reset();
    console.debug(`[preview] now ${enabled ? 'on' : 'off'}`);
  });
});
```
::

### Analytics

Four hooks along the emission pipeline. Every event passes through the first three in order: `:emit` can veto it, `:enrich` shapes the whole event, and `:project` shapes each orchestr entity found in the payload. An event that waited for a consent decision passes through `:redeliver` as well, once, on its way out.

::hook-meta
---
name: frontend-core:analytics:emit
title: Emit analytics event
surface: client
register: nuxt-plugin
dispatch: sync
kind: filter
payload:
  - { field: result, type: '{ value: AnalyticsEvent | null }', description: 'Pre-seeded with the event as tracked. Transform it, or set it to null to drop the event before anything else sees it.' }
whenItFires: At the start of every track() call, before enrichment, buffering and delivery.
---

Veto or pre-transform an event. Setting `result.value` to `null` drops it entirely — no enrichment, no buffering, no destination. Frontend Core registers no handlers here, so it is yours alone.

#example
```ts [app/plugins/analytics-veto.ts]
export default defineNuxtPlugin((nuxtApp) => {
  const { enabled } = useContentPreview();

  nuxtApp.hook('frontend-core:analytics:emit', ({ result }) => {
    // Editors browsing a preview should not appear in any destination
    if (enabled.value) {
      result.value = null;
    }
  });
});
```
::

::hook-meta
---
name: frontend-core:analytics:enrich
title: Enrich analytics event
surface: client
register: nuxt-plugin
dispatch: sync
kind: filter
payload:
  - { field: result, type: '{ value: AnalyticsEvent }', description: 'Pre-seeded with the vetted event. Core handlers project payload entities and attach registered contexts before yours run; reassign result.value to change what is buffered and delivered.' }
whenItFires: After the :emit veto and before the event enters the replay buffer, on every event that survives.
---

Add to or rewrite the whole event — extra payload fields, a context of your own, a redacted value.

Frontend Core registers two handlers here, in this order: it projects the orchestr entities in the payload (firing `:project` once per entity), then attaches the registered ambient contexts. **Handlers run in registration order**, so a handler that needs to see — or redact — a projected entity or an attached context must run *after* core's. That means `enforce: 'post'` or a `dependsOn` on the frontend-core plugin, not `enforce: 'pre'`.

Redaction here is durable: `:enrich` runs *before* the event enters the replay buffer, so the redacted form is what gets buffered. The unredacted event is never retained and never replayed.

#example
```ts [app/plugins/analytics-redact.ts]
export default defineNuxtPlugin({
  enforce: 'post',
  setup(nuxtApp) {
    nuxtApp.hook('frontend-core:analytics:enrich', ({ result }) => {
      const session = result.value.contexts.session as { customerId?: string } | undefined;
      if (!session?.customerId) return;

      // Core attaches the customer id; this storefront sends it to no destination
      result.value = {
        ...result.value,
        contexts: { ...result.value.contexts, session: { ...session, customerId: undefined } },
      };
    });
  },
});
```
::

::hook-meta
---
name: frontend-core:analytics:project
title: Project analytics entity
surface: client
register: nuxt-plugin
dispatch: sync
kind: filter
payload:
  - { field: entity, type: ClientEntity, description: The orchestr entity found in the payload, with its entityType. }
  - { field: overrides, type: 'Record<string, unknown>', description: 'The literal fields written alongside the entity at the track() call site, e.g. quantity.' }
  - { field: result, type: '{ value: unknown }', description: 'Pre-seeded with the base projection for the entity type, or { id } when no projector is registered for it. Reassign to add, remove or replace fields.' }
whenItFires: Once per orchestr entity in the event payload, during :enrich.
---

Shape the wire snapshot a single entity turns into. Use `augmentProjection` for a typed handler bound to one entity type.

#example
```ts [app/plugins/analytics-project.ts]
import { AnalyticsProduct } from '@laioutr-core/canonical-types/analytics';

export default defineNuxtPlugin({
  enforce: 'post',
  setup(nuxtApp) {
    nuxtApp.hook('frontend-core:analytics:project', ({ entity, result }) => {
      if (entity.entityType !== 'Product') return;

      augmentProjection(result, AnalyticsProduct, (base) => ({
        ...base,
        // Fill in an affiliation the base projector has no component for
        affiliation: 'acme-marketplace',
        // Drop a field you would rather not send
        url: undefined,
      }));
    });
  },
});
```
::

::hook-meta
---
name: frontend-core:analytics:redeliver
title: Redeliver held analytics event
surface: client
register: nuxt-plugin
dispatch: sync
kind: filter
payload:
  - { field: result, type: '{ value: AnalyticsEvent }', description: 'Pre-seeded with the event as it was enriched, before the visitor answered. Core re-reads the consent-scoped contexts before your handlers run; reassign result.value to change what the destination receives.' }
whenItFires: Once per held event, when a destination becomes eligible for it and before that event is delivered. Never on a live emission.
---

Transform an event that waited for a consent decision. Frontend Core registers one handler here: it re-reads the contexts marked `refreshOnDelivery`, which are `session` and `consent`, so the event carries the identity minted at the grant rather than the empty one it was enriched with. Every other context keeps its emit-time value, so a held page view still reports the page it was raised on.

The bus stamps the `delivery` context with `{ deferred: true }` **after** your handlers run, so you cannot set or override it from here. Read it in the destination's `track()` instead.

#example
```ts [app/plugins/analytics-redeliver.ts]
export default defineNuxtPlugin({
  enforce: 'post',
  setup(nuxtApp) {
    nuxtApp.hook('frontend-core:analytics:redeliver', ({ result }) => {
      // Core has just re-read session and consent; record how long the event waited on the banner
      result.value = {
        ...result.value,
        contexts: {
          ...result.value.contexts,
          replay: { heldForMs: Date.now() - Date.parse(result.value.time) },
        },
      };
    });
  },
});
```
::

::hook-meta
---
name: frontend-core:analytics:deliver
title: Shape an analytics event for one destination
surface: client
register: nuxt-plugin
dispatch: sync
kind: filter
payload:
  - { field: destination, type: '{ id: string; preserveIds: boolean }', description: 'The destination that is about to receive this event. preserveIds is true when the destination matches ids against the ids that the storefront apps answer.' }
  - { field: consent, type: "'granted' | 'denied'", description: 'Whether the visitor consented to this destination. denied reaches only a destination that declares onDenied.' }
  - { field: result, type: '{ value: AnalyticsEvent }', description: 'Pre-seeded with the event that destination is about to receive. Reassign result.value to change it for this destination alone.' }
whenItFires: Once per destination, per delivery, immediately before the destination is called. Never for the transport that carries events to the project's own ingest endpoint.
---

Give one destination a different event from every other. This is the only seam between enrichment and an individual destination.

Copy rather than mutate. Every destination holds the same object and the transport batches it for a later request, so an in-place edit reaches recipients you did not mean to change.

#example
```ts [app/plugins/analytics-deliver.ts]
export default defineNuxtPlugin({
  enforce: 'post',
  setup(nuxtApp) {
    nuxtApp.hook('frontend-core:analytics:deliver', ({ destination, result }) => {
      if (destination.id !== 'gtm') return;

      // Keep the visitor identity out of this one destination
      const { session, ...contexts } = result.value.contexts;
      result.value = { ...result.value, contexts };
    });
  },
});
```
::

#### Redaction: global or per destination

`:emit`, `:enrich` and `:project` all run once per event, before the fan-out. Whatever they change, every destination sees. Use them for a change that belongs to the event itself.

To give one destination different data, use `frontend-core:analytics:deliver`. It fires per destination, immediately before that destination is called, and `result.value` starts as the event that destination would otherwise have received.

One destination is exempt: the transport that carries events to the project's own ingest endpoint. The recipient fan-out for server-side subscribers happens there, and those subscribers declare their own consent requirements, so a handler must not be able to reshape what they receive. A destination declares this role with `stage: 'transport'`, which only Frontend Core's own transport sets.

A destination author can also shape their own output inside `track()`, since that code owns what it sends.

A handler that reformats ids, for example by cutting a platform's prefix, checks `destination.preserveIds` first and leaves that destination's ids as they are. Such a destination matches the ids it receives against the ids the storefront's apps answer, such as a search catalogue built from them. Redaction still applies to it.

### User Session

The session hooks report what happens to the visitor's [user session](/frontend/features/user-session). All five are notifications: there is no result slot.

::hook-meta
---
name: frontend-core:session:resolved
title: Session resolved
surface: client
register: nuxt-plugin
dispatch: async
kind: lifecycle
payload:
  - { field: previous, type: UserSession, description: The session before this answer. On a page load, `unknown`. }
  - { field: current, type: UserSession, description: The session the browser now holds. }
whenItFires: Every time the browser applies a session answer — when the page load settles the session, and at every refresh.
related:
  - { label: User Session, to: /frontend/features/user-session }
---

React to the session state itself. The first call on a page goes from `unknown` to the settled state, so a handler sees the session of a signed-in visitor on every page load. For "a visitor just signed in", use `frontend-core:session:signed-in`.
::

::hook-meta
---
name: frontend-core:session:signed-in
title: Visitor signed in
surface: client
register: nuxt-plugin
dispatch: async
kind: lifecycle
payload:
  - { field: subject, type: SessionSubject, description: 'Who signed in: `id`, and `email` and `displayName` where the driver knows them.' }
  - { field: method, type: string | undefined, description: 'How, as the driver names it — `oauth` for the Shopify login.' }
whenItFires: Once per real sign-in — after a completed login, or when a session appears within the page. Never for the page load of a visitor who was already signed in.
related:
  - { label: User Session, to: /frontend/features/user-session }
---

Frontend Core emits `web/login` from this hook. A handler that sends its own sign-in event goes here.

#example
```ts [app/plugins/welcome-back.client.ts]
export default defineNuxtPlugin((nuxtApp) => {
  nuxtApp.hook('frontend-core:session:signed-in', ({ subject }) => {
    console.debug(`[session] welcome, ${subject.displayName ?? 'shopper'}`);
  });
});
```
::

::hook-meta
---
name: frontend-core:session:signed-out
title: Visitor signed out
surface: client
register: nuxt-plugin
dispatch: async
kind: lifecycle
payload:
  - { field: previousSubject, type: SessionSubject, description: Who was signed in. }
whenItFires: When `useUserSession().logout()` starts, before the request leaves the page, and when a refresh finds that the session ended.
related:
  - { label: User Session, to: /frontend/features/user-session }
---

Forget what you hold for the signed-in visitor. Frontend Core emits `web/logout` and resets the analytics identity from this hook. It fires before the browser leaves for the login provider's logout page, so the visitor may never come back to this page.
::

::hook-meta
---
name: frontend-core:session:begin
title: Session began
surface: server
register: nitro-plugin
dispatch: async
kind: lifecycle
payload:
  - { field: event, type: H3Event, description: The callback request that completed the login. }
  - { field: subject, type: SessionSubject, description: Who signed in. }
whenItFires: On the login driver's callback route, after a login completed and before the browser is sent back.
related:
  - { label: User Session, to: /frontend/features/user-session }
---

Attach state that follows the visitor into the session, such as a cart. A handler that throws is logged and does not stop the login.
::

::hook-meta
---
name: frontend-core:session:end
title: Session ended
surface: server
register: nitro-plugin
dispatch: async
kind: lifecycle
payload:
  - { field: event, type: H3Event, description: The request that ended the session. }
  - { field: subject, type: SessionSubject | undefined, description: Who was signed in, when the ending path knew it. }
  - { field: reason, type: "'user' | 'expired' | 'revoked'", description: 'The visitor signed out, the login provider refused a refresh, or it rejected a token.' }
whenItFires: Before the driver removes its session, on every path that ends one.
related:
  - { label: User Session, to: /frontend/features/user-session }
---

Remove the state you keep for the session. Do not delete another app's cookies: each app cleans up its own. A handler that throws is logged and does not stop the logout.

#example
```ts [server/plugins/session-cleanup.ts]
export default defineNitroPlugin((nitroApp) => {
  nitroApp.hooks.hook('frontend-core:session:end', ({ event, reason }) => {
    if (reason === 'user') deleteManagedCookie(event, 'my-app-wishlist', { path: '/' });
  });
});
```
::

### Redirects

::hook-meta
---
name: frontend-core:redirect:send
title: Send a project redirect
surface: server
register: nitro-plugin
dispatch: async
kind: modify
payload:
  - { field: event, type: H3Event, description: 'The request being redirected. Set response headers on it.' }
  - { field: location, type: string, description: 'The target, with the request query string already appended.' }
  - { field: statusCode, type: '301 | 302', description: 'Whether the redirect is permanent or temporary.' }
whenItFires: When a request matches a redirect from the project's redirect list, before the redirect is sent.
related:
  - { label: Redirects, to: /frontend/features/redirects }
---

Add response headers to a redirect from the project's redirect list. Frontend Core sets no cache header on these redirects by default. On Laioutr Cloud and on Vercel, the hosting integration uses this hook to let the CDN keep them — see [Caching at the edge](/frontend/features/redirects#caching-at-the-edge).

A project redirect depends only on the request URL, and it changes only with a deploy. So a shared cache may keep it, as long as the next deploy clears that cache. The hook does not fire for other redirects: a locale redirect or a redirect after login can depend on the visitor.

#example
```ts [server/plugins/redirect-cache.ts]
export default defineNitroPlugin((nitroApp) => {
  nitroApp.hooks.hook('frontend-core:redirect:send', ({ event }) => {
    // Your CDN purges on every deploy, so a day is safe.
    setResponseHeader(event, 'cache-control', 'public, s-maxage=86400');
  });
});
```
::

## Orchestr Client Hooks

These hooks fire during client-side action execution. All receive a `token` string that identifies the action (e.g. `ecommerce/cart/add-items`).

### Fetch Action Hooks

::hook-lifecycle
---
family: Fetch action lifecycle
description: Four hooks fire around every fetchAction request. finally always runs, whether the action resolved or errored.
surface: client
register: nuxt-plugin
firedBy: [fetchAction, useActionQuery, useActionMutation]
diagram: fetch
phases:
  - { phase: before, name: 'orchestr:action:fetch:before', when: Before the request is sent., payload: '{ token, input }' }
  - { phase: success, name: 'orchestr:action:fetch:success', when: After the action resolves., payload: '{ token, output }' }
  - { phase: error, name: 'orchestr:action:fetch:error', when: After the action rejects., payload: '{ token, error }' }
  - { phase: finally, name: 'orchestr:action:fetch:finally', when: Always, after success or error., payload: '{ token, output?, error?, input }' }
---
::

### Mutation Action Hooks

::hook-lifecycle
---
family: Mutation action lifecycle
description: useActionMutation fires these around each request.
surface: client
register: nuxt-plugin
firedBy: [useActionMutation]
diagram: mutation
phases:
  - { phase: before, name: 'orchestr:action:mutation:before', when: Before the mutation runs., payload: '{ token, input }' }
  - { phase: success, name: 'orchestr:action:mutation:success', when: After the mutation resolves., payload: '{ token, output, input }' }
  - { phase: error, name: 'orchestr:action:mutation:error', when: After the mutation rejects., payload: '{ token, error }' }
  - { phase: finally, name: 'orchestr:action:mutation:finally', when: Always, after success or error., payload: '{ token, output?, error?, input }' }
---
::

Since Orchestr 0.100.0 the `context` field of the payload is always `undefined`. The deprecated `useMutationAction` fires the same hooks.

```ts [app/plugins/action-error-tracking.ts]
export default defineNuxtPlugin((nuxtApp) => {
  // Track all failed actions (both fetch and mutation)
  nuxtApp.hook('orchestr:action:fetch:error', ({ token, error }) => {
    errorTracker.capture(error, { action: token, type: 'fetch' });
  });

  nuxtApp.hook('orchestr:action:mutation:error', ({ token, error }) => {
    errorTracker.capture(error, { action: token, type: 'mutation' });
  });
});
```

### Action Request Hooks

Two hooks around each HTTP request that `fetchAction` sends. `:prepare` adds request headers, and `:retry` decides whether a failed request goes out once more. [Bot protection](/frontend/features/bot-protection) uses both: `:prepare` attaches the provider's proof, and `:retry` sends a step-up proof after the server asks for one.

Unlike the `fetch:*` hooks, which fire once per `fetchAction` call, `:prepare` fires once per request. A call that is retried fires it twice.

::hook-meta
---
name: orchestr:action:request:prepare
title: Prepare an action request
surface: client
register: nuxt-plugin
dispatch: async
kind: modify
payload:
  - { field: token, type: ActionToken, description: The action being called. }
  - { field: input, type: unknown, description: The action input. }
  - { field: headers, type: 'Record<string, string>', description: 'Starts empty for each request. Add entries in place; they are sent with the request.' }
  - { field: previousError, type: unknown, description: 'The error of the first request. Set only on the retry that orchestr:action:request:retry asked for.', optional: true }
whenItFires: Before every action request fetchAction sends, including the retry, and during server-side rendering as well as in the browser.
firedBy: [fetchAction, useActionQuery, useActionMutation]
related:
  - { label: Bot Protection, to: /frontend/features/bot-protection }
---

Attach headers an action request needs, such as a CSRF token or a proof from a bot-protection vendor. Handlers are awaited, so you can load a script or fetch a token first.

A handler that throws **cancels the call**: no request is sent, and `fetchAction` rejects with that error. This is different from the result-returning hooks, where a throwing handler is skipped.

#example
```ts [app/plugins/csrf-header.ts]
export default defineNuxtPlugin((nuxtApp) => {
  let csrfToken: string | undefined;

  nuxtApp.hook('orchestr:action:request:prepare', async ({ token, headers, previousError }) => {
    if (!token.startsWith('ecommerce/customer/')) return;

    // Fetch a fresh token on first use, and on the retry after the server rejected an expired one
    if (!csrfToken || previousError !== undefined) {
      csrfToken = (await $fetch<{ token: string }>('/api/app-acme/csrf')).token;
    }
    headers['x-acme-csrf'] = csrfToken;
  });
});
```
::

::hook-meta
---
name: orchestr:action:request:retry
title: Retry a failed action request
surface: client
register: nuxt-plugin
dispatch: sync
kind: override
payload:
  - { field: token, type: ActionToken, description: The action being called. }
  - { field: input, type: unknown, description: The action input. }
  - { field: error, type: unknown, description: 'The error of the failed request, or the error a :prepare handler threw.' }
  - { field: result, type: '{ value: boolean | undefined }', description: 'Starts empty. Set result.value = true to send the request once more; leave it unset to let the error reach the caller.' }
whenItFires: Once per fetchAction call, after its first request fails. Never after the retry fails.
firedBy: [fetchAction, useActionQuery, useActionMutation]
related:
  - { label: Bot Protection, to: /frontend/features/bot-protection }
---

Send a failed action request once more, with fresh headers from `:prepare`. A call is retried **at most once**: when the retry fails too, its error reaches the caller and this hook is not asked again.

Decide from the error alone, synchronously. Ask for a retry only for an error the server raised **before the action's side effects**, such as a rejection from an [`orchestr:action:handler:guard`](#orchestr-server-hooks) handler. Retrying a request that failed halfway through a handler can run its side effects twice, for example adding an item to the cart twice.

#example
```ts [app/plugins/csrf-retry.ts]
export default defineNuxtPlugin((nuxtApp) => {
  nuxtApp.hook('orchestr:action:request:retry', ({ error, result }) => {
    // The server's guard rejected an expired CSRF token before the handler ran
    const code = (error as { cause?: { data?: { code?: string } } }).cause?.data?.code;
    if (code === 'acme-csrf-expired') {
      result.value = true;
    }
  });
});
```
::

### URL Query Parameters

Two hooks control how Orchestr reads and writes URL query parameters (pagination, sorting, filters). See [URL Query Parameters](/frontend/orchestr/url-query-params#hooks) for the full reference with examples.

::hook-meta
---
name: orchestr:query-params:parsed
title: Parse query params
surface: client
register: nuxt-plugin
dispatch: sync
kind: modify
payload:
  - { field: params, type: QueryParams, description: The parsed query params — mutate directly. }
  - { field: queryPrefixes, type: QueryPrefixes, description: The active query prefixes. }
  - { field: route, type: RouteLocation, description: The route whose URL is read. It is the target of a link when its query loads before the click. }
whenItFires: After parsing the URL, before reading pagination, sort, and filter.
related:
  - { label: URL Query Parameters, to: /frontend/orchestr/url-query-params#hooks }
---

Adjust the parsed URL query params before Orchestr reads pagination, sort, and filter from them.
::

::hook-meta
---
name: orchestr:navigate-query:build
title: Build navigation query
surface: client
register: nuxt-plugin
dispatch: sync
kind: modify
payload:
  - { field: params, type: QueryParams, description: The params being written. }
  - { field: query, type: QueryObject, description: The assembled query object — mutate directly. }
  - { field: path, type: string, description: The target path. }
  - { field: queryString, type: string, description: The serialized query string. }
whenItFires: At the end of entityQueryUrl(), before returning the URL.
related:
  - { label: URL Query Parameters, to: /frontend/orchestr/url-query-params#hooks }
---

Rewrite the assembled query object before Orchestr serializes it into a navigation URL.
::

### Client Environment

::hook-meta
---
name: orchestr:client-env:modify
title: Client environment
surface: client
register: nuxt-plugin
dispatch: sync
kind: modify
payload:
  - { field: clientEnv, type: WireClientEnv, description: '{ isPreview, previewToken?, marketId?, languageId?, custom? }, imported from @laioutr-core/core-types/orchestr — mutate directly, do not replace.' }
whenItFires: Synchronously, every time orchestr builds the wire clientEnv before sending a query or action request.
related:
  - { label: Client Environment, to: /frontend/orchestr/client-env }
---

Shape the **wire** client environment before every request is sent. This is the browser's payload, not what handlers receive: the server validates every field against the project's own configuration and resolves it into a [`ClientEnv`](/frontend/orchestr/client-env). Nothing you set here is trusted.

Frontend Core already sets `marketId`, `languageId`, and the content-preview fields. Put your own data under `custom`, and validate it server-side — a shopper can set it to anything.

#example
```ts [app/plugins/client-env.ts]
export default defineNuxtPlugin((nuxtApp) => {
  nuxtApp.hook('orchestr:client-env:modify', ({ clientEnv }) => {
    clientEnv.custom = { ...clientEnv.custom, abVariant: useCookie('ab-variant').value };
  });
});
```
::

## Orchestr Server Hooks

These hooks fire during **server-side** action handler execution. They are [Nitro runtime hooks](https://nitro.build/guide/plugins#nitro-hooks) and must be registered in a Nitro plugin, not a Nuxt plugin.

::hook-meta
---
name: orchestr:action:handler:guard
title: Guard an action request
surface: server
register: nitro-plugin
dispatch: async
kind: lifecycle
payload:
  - { field: token, type: ActionToken, description: The action being requested. }
  - { field: event, type: H3Event, description: The incoming request. }
  - { field: readInput, type: '() => Promise<unknown>', description: 'Reads the request body and validates it against the action input schema. The body is read once, however often this is called, and the route reuses that read.' }
whenItFires: After orchestr has found the action handler, and before the body is read, initwares run or orchestr:action:handler:before fires.
related:
  - { label: Bot Protection, to: /frontend/features/bot-protection }
---

Refuse an action request before it costs anything. Throw an h3 error to end the request: the client receives `Action failed` with the error's status code, and the error as `data`. Frontend Core registers one handler here, which runs the [bot-protection](/frontend/features/bot-protection) check for the listed actions.

Handlers run one after another, and the first one that throws ends the request. A rejection fires `orchestr:action:handler:error` and `:finally`, but not `:before`.

Call `readInput()` only when the decision depends on the input. A guard that never calls it rejects a request without parsing its body. When the body fails validation, `readInput()` throws the same 400 the route would.

#example
```ts [server/plugins/newsletter-domain-guard.ts]
const BLOCKED_DOMAINS = new Set(['mailinator.com', 'guerrillamail.com']);

export default defineNitroPlugin((nitroApp) => {
  nitroApp.hooks.hook('orchestr:action:handler:guard', async ({ token, readInput }) => {
    if (token !== 'newsletter/subscribe') return;

    const { email } = (await readInput()) as { email: string };
    const domain = email.split('@')[1]?.toLowerCase();

    if (domain && BLOCKED_DOMAINS.has(domain)) {
      throw createError({ statusCode: 422, statusMessage: 'Unprocessable Entity', data: { code: 'acme-disposable-email' } });
    }
  });
});
```
::

::hook-lifecycle
---
family: Server handler lifecycle
description: Four hooks fire around the server-side action handler. Register them in a Nitro plugin with nitroApp.hooks.hook().
surface: server
register: nitro-plugin
diagram: handler
phases:
  - { phase: before, name: 'orchestr:action:handler:before', when: Before the handler runs., payload: '{ token, input, clientEnv }' }
  - { phase: success, name: 'orchestr:action:handler:success', when: After the handler resolves., payload: '{ token, output }' }
  - { phase: error, name: 'orchestr:action:handler:error', when: After the handler throws., payload: '{ token, error }' }
  - { phase: finally, name: 'orchestr:action:handler:finally', when: Always, after success or error., payload: '{ token, output?, error?, input }' }
---
::

A request whose body fails validation fires `:error` and `:finally` too, with `input` undefined, and reaches the client as `Action failed` with status 400 and the validation error as `data`.

```ts [server/plugins/action-logging.ts]
export default defineNitroPlugin((nitroApp) => {
  const pending = new Map<string, number>();

  nitroApp.hooks.hook('orchestr:action:handler:before', ({ token }) => {
    pending.set(token, Date.now());
  });

  nitroApp.hooks.hook('orchestr:action:handler:error', ({ token, error }) => {
    const startedAt = pending.get(token);
    const duration = startedAt ? Date.now() - startedAt : undefined;
    console.error(`[orchestr] ${token} failed after ${duration}ms`, error);
    pending.delete(token);
  });
});
```
