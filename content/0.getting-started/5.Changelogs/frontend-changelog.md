---
title: Frontend Changelog
description: Changelog for the Laioutr frontend product following Keep a Changelog and Semantic Versioning.
seo:
  title: Frontend Changelog
  description: Changelog for the Laioutr frontend product following Keep a Changelog and Semantic Versioning.
sitemap:
  loc: /getting-started/changelogs/frontend-changelog
  lastmod: 2026-06-03
  changefreq: monthly
  priority: 1.0

---

All notable changes to the **Laioutr frontend** (Nuxt based storefront, Frontend Core integration, and built in frontend features) will be documented in this file.

## [0.104.1] - 2026-12-30

### Patch Changes

- The Studio preview of a page with a dynamic route, such as a product detail page, shows the chosen entry again. Since 0.100.0 the preview frame stayed on the address it opened with, so `useRoute()` had no params and the page's queries ran without its slug.

## [0.104.0] - 2026-12-26

### Minor Changes

- `usePageSubject()` gives the entity that the current page is about, such as the product of a product page, to a plugin, a layout, a section or a block. It sends no request. `status` tells why there is no entity: the page has no subject (`'none'`), the answer is still to come (`'pending'`), the query handler called `notFound()` (`'notFound'`), the query answered with nothing (`'empty'`), or it failed (`'error'`).

  ```ts
  export default defineNuxtPlugin(() => {
    const { status, entity, linkedIds } = usePageSubject<{ base: { title: string } }>('Event');
    useHead({ title: () => entity.value?.components.base?.title });
  });
  ```

  `components` has each component that a query of the app loaded for the entity. The subject changes with the page: listeners of `page:finish` read the new one. A page type names its subject with `pageSubject: true` on one of its `requiredQueries`. A page gives `'none'` when its type has no such mark, and when no section, block or SEO field uses the marked query.

## [0.102.0] - 2026-12-25

### Patch Changes

- A switch of the preview token or of the market or language in the Studio preview no longer shows data of the old selection while the new data loads.

## [0.101.0] - 2026-12-24

### Minor Changes

- **Breaking:** orchestr and frontend-core no longer install Pinia or Pinia Colada. A storefront no longer loads them, and its page payload carries no Pinia state.

  **Breaking:** an app that uses Pinia itself, or whose playground lists `'@pinia/nuxt'`, declares `pinia` and `@pinia/nuxt` in its own dependencies. A playground that lists the module only for the devtools tab drops the entry instead.

  ```ts
  // before: frontend-core installed @pinia/nuxt for the app
  modules: ['@laioutr-core/frontend-core', myAppModule],

  // after: the app installs it itself (with `pinia` and `@pinia/nuxt` in package.json)
  modules: ['@pinia/nuxt', '@laioutr-core/frontend-core', myAppModule],
  ```

## [0.100.0] - 2026-12-23

### Minor Changes

- Pages and `useEntityQuery` keep a query fresh when it has a stale time. Such a query fetches again in the background when it is older than its stale time: when the tab becomes visible again, when the page comes back from the back-forward cache, and when a page or a component shows the cached query again, for example after a back navigation. The page keeps the old values until the new ones arrive, with no loading state. When such a fetch finds the subject of a page gone, the page shows what a new visit to it shows: the redirect, the replacement page or the 404 page.

  A query token sets its stale time with `staleTime`, in milliseconds (`0`: at once, `Infinity`: never), and `useEntityQuery` can set its own with its `staleTime` option. A query that has no stale time never fetches again, as before.

- **Breaking:** Actions get a composable to read them and one to call them, and an action token declares how long a read stays fresh and what a successful call makes old.

  **`useActionQuery`.** `useActionQuery(token, input, options)` reads an action as reactive data. Components that read the same token and input share one answer and one request. The server render calls the action, and the browser takes over its answer with no new request. A stale answer fetches again when the visitor comes back to the tab or the browser is online again. While a new input loads, `data` keeps the answer shown last. An error never throws, also not in the server render: it is in `error`.

  **`useActionMutation`.** `useActionMutation(token, options)` calls an action from a component. `mutateAsync` rejects with the error of the action, and `mutate` does not reject. The hooks `orchestr:action:mutation:*` fire as before.

  **What a call makes old.** `defineActionToken(name, { staleTime, invalidates: { entityQueries, actionQueries } })`. After each successful call, through `useActionMutation`, `fetchAction` or the deprecated composables, each query and action read that the token names fetches again where a page or a component shows it, and the call resolves when they have their new answers. The `invalidates` option of `useActionMutation` adds targets, also from the input and the output. `invalidateActionQueries(target)` makes action reads old from any code, and `invalidateOrchestrQueries()` reaches them too.

  **Deprecated.** `useQueryAction` becomes `useActionQuery`, `useMutationAction` becomes `useActionMutation`, and `useFetchAction` becomes `useActionQuery`. The old names run on the new code, keep the fields that callers read, and stay awaitable where they were.

  **Breaking:** the old names no longer use Pinia Colada. They take only the option `app`, and `useQueryAction` also `enabled`, and they return no other Pinia Colada field. A call that passes another option moves to the new name:

  ```ts
  // before
  const { data } = useQueryAction(SearchOrders, input, { staleTime: 60_000 });
  // after
  const { data } = useActionQuery(SearchOrders, input, { staleTime: 60_000 });
  ```

  `useFetchAction` no longer returns `AsyncData`: `data`, `error`, `status` and `pending` are read-only, and `clear()` is gone. `data` and `error` are `null` until they are set. A caller that writes `data.value` or calls `clear()` moves to `useActionQuery`.

### Patch Changes

- The API requests a server render makes (`/api/orchestr/…` and `/api/frontend/page/…`) read the runtime config built at startup instead of a deep copy of it made for each request. A server render makes three such in-process requests besides the page itself, and each one copied the whole config (over a thousand keys on a storefront); that was about 2 % of all memory a busy storefront allocated. Page requests and every other API route still get their own copy: the i18n module writes into a page's config while rendering, and the shared config is frozen.

## [0.99.1] - 2026-12-19

### Patch Changes

- With `config.pageChunks` on, an app can replace another app's section or block with one that builds on the original's `definition`. Such a storefront used to build without an error, and then no JavaScript ran in the browser. A definition that is built from itself now stops the build with a message that names the file.

## [0.99.0] - 2026-12-18

### Minor Changes

- **Breaking:** frontend-core no longer installs `@vueuse/nuxt`, so a storefront no longer auto-imports the functions of `@vueuse/core` and `@vueuse/router`. Import them where you use them. (LAI-DJ1HTC)

  ```ts
  // Before
  const now = useNow();

  // After
  import { useNow } from '@vueuse/core';
  const now = useNow();
  ```

### Patch Changes

- A build no longer fails because of its build manifest. Tasks with problems, or a manifest that cannot be written, now give a warning in the build log, and the build goes on with a manifest that lists no tasks, so on Laioutr Cloud no task of that build runs. Before, `The tasks of this build have problems` stopped the build on every host.

- `@nuxtjs/i18n` moves to 9.5.6, `@nuxt/image` to 1.11.2 and `@nuxt/icon` to 1.15.0, the newest releases that still support Nuxt 3.16. `@nuxt/image` 1.11.2 requires `ipx` 2.1.2, which fixes GHSA-qf89-6xm4-66wm and GHSA-mm3p-j368-7jcr. A storefront serves `ipx` only when its image configuration selects it. (LAI-DJ1HTC)

## [0.98.0] - 2026-12-17

### Minor Changes

- The build manifest, `.output/laioutr/build-manifest.json`, now names the platform and every app the build installed under `packages`, each with the version Nuxt resolved. `BuildManifest` gains the optional field.

- frontend-core declares `nuxt` 3.16.2, `@vueuse/core` 13.1.0, `pinia` 3.0.2 and `typescript` ^5.7.2 as peer dependencies. With other versions, pnpm warns and npm refuses to install unless `legacy-peer-deps` is set. Under pnpm, frontend-core uses the storefront's own `@vueuse/core` and `pinia`. (LAI-DJ1HTC)

## [0.97.1] - 2026-12-14

### Patch Changes

- Studio can load a project and its preview when the Cockpit is open on `https://partners.laioutr.cloud`. Until now a storefront accepted only `https://cockpit.laioutr.cloud`, so the browser blocked every call to `/api/laioutr/*` from the partners host.

  If your storefront sends its own `frame-ancestors` policy, add `https://partners.laioutr.cloud` to it, or the preview stays blocked there.

## [0.97.0] - 2026-12-11

### Minor Changes

- A project can let a shared cache (a CDN, or a reverse proxy in front of the storefront) answer every page whose content only a deployment changes, so those pages are served without the storefront running. Set `sharedCachePages: true` in the project environment's config, which is the only place it is read from. It is off otherwise. A page qualifies when neither it, nor any of its variants, nor any global section declares a query, and a deployment ends the stored copies.

  A section or block that fetches during the render, or that reads anything belonging to one visitor, declares `rendering: { sharedCache: false }` and every page that renders it is left out. The build reads that from the file, so both the flag and the definition's `component` have to be written there as literals. One definition the build cannot follow leaves every page of the project out of the cache, and says which file it was. A content-preview URL, the Studio preview frame, and any response that sets a cookie are kept out already. A route that carries an `isr`, `cache` or `swr` rule of its own keeps that rule's lifetime, unchanged.

## [0.96.1] - 2026-12-10

### Patch Changes

- An app's module build no longer writes empty `.vue.d.ts` files for sections and blocks whose props name a type behind a module alias, such as the filter names of a list query field. The build printed "cannot be named without a reference … This is likely not portable" and still succeeded. Update `@laioutr-core/frontend-core` in the app and rebuild it to get complete type files.

  Generated declarations and editor import suggestions name a type from a module's package by the module's alias, such as `#orchestr/types`, rather than by its package name or a `node_modules` path.

## [0.96.0] - 2026-12-09

### Minor Changes

- Add tasks: functions of an app or a project that run outside a request, with a typed input, retries and a time limit. Define one with `task()` or `durableTask()` on your app's orchestr chain, and start it from server code with `startTask()`.

  **Defining tasks.** An app lists its task folders as `taskDirs` in `registerLaioutrApp`; a project lists its own in `nuxt.config` under `laioutr.tasks.dirs`. Each file exports one definition. A task's `run` gets its input and a task context, never the request: the chain gives a task its `.meta()` only. A durable task runs other tasks as steps, sleeps and waits for events, and replays from its first line after a wait or a restart, with the results of its finished steps.

  **Starting tasks.** `startTask()`, `emitTaskEvent()` and `tasksAvailable()` are server auto-imports, and a definition can also declare a cron or an event that starts it. In a production build on a host that runs no tasks, `startTask()` and `emitTaskEvent()` throw `TasksUnavailableError`; in `nuxi dev` with tasks off they log a warning once and start nothing. `startTask()` throws `TaskInputError` for an input that does not match the schema, and both throw `TaskStartError` when the start is not confirmed. The errors and the definition types come from `@laioutr-core/core-types/tasks`.

  **Testing and local runs.** `runTaskForTest` from `@laioutr-core/frontend-core/testing` runs a task in your test process, without an engine. Tasks are off in `nuxi dev` until you turn them on in `nuxt.config` or with `LAIOUTR_TASKS_DEV=1`; the local engine then lists its runs at `/__laioutr/tasks`.

  **Build.** `nuxt build` checks every task file and fails with one line per problem, each naming its file. The build writes its task list to `.output/laioutr/build-manifest.json`, typed in `@laioutr-core/core-types/build-manifest`.

## [0.94.0] - 2026-12-08

### Minor Changes

- A query prop that holds a list now has each page that a list control loaded. A section or a block that reads `entities` of such a prop can get more entities than the limit of the query, after a visitor used `loadMore()` or `loadPrevious()` of `useOrchestrQueryState`. The `pagination` of the prop then starts at the first loaded page and ends at the last loaded page. Before the first load, the prop is equal to the page that the URL names, as before. A single-entity prop, a prop from a link, a text template and an entity property do not change: they read the page that the URL names.

  The Studio preview keeps its page and its scroll position when only the page number of a query changes in the URL.

  The new auto-import `withoutPageParams(fullPath)` gives a full path with no page number of a query. Use it as a key for content that must stay when a list loads a page.

  ```ts
  withoutPageParams('/shoes?color=red&listing[p]=3'); // '/shoes?color=red'
  ```

  A hash in the URL no longer breaks the read of the query parameters. Before, `/shoes?listing[p]=2#grid` gave page 1.

## [0.93.0] - 2026-12-07

### Minor Changes

- New: `keepOutOfRouteCaches(routes)` keeps the server routes of a module out of every route cache of the project. Call it in the setup of the module, with each route whose one stored answer is not right for every caller: an answer for one visitor, an answer that depends on the body of the request, a webhook.

  ```ts
  import { keepOutOfRouteCaches } from '@laioutr-core/kit';

  export default defineNuxtModule({
    setup() {
      keepOutOfRouteCaches(['/api/my-app/session', '/api/my-app/webhooks/**']);
    },
  });
  ```

  A project can cache its pages with one rule for `'/**'`. That rule also matches the routes of an app. Nitro's route cache then takes each of them, for every method: the handler gets no request body and no cookie, and one answer is stored for each URL. The helper adds a route rule for each given route: `cache`, `swr` and `isr` off, and `cache-control: private, no-store` for each answer whose handler sets no header of its own. A rule of the project for a narrower path still decides for that path.

### Patch Changes

- A broad caching route rule of the project no longer reaches the endpoints of frontend-core that answer one caller: the session endpoints (`/api/frontend/session` and below), `/api/frontend/preview-verify`, `/api/frontend/redirect-resolve`, the analytics ingest path, `/api/laioutr/**` and `/api/public/**`.

  With a `Cache-Control` header for all routes that a shared cache can store, as in `'/**': { headers: { 'Cache-Control': 'public, s-maxage=15' } }`, `GET /api/frontend/session` answered `unknown` for every visitor, so the storefront could not tell who is signed in. With `'/**': { swr: 60 }`, Nitro's route cache also took the `POST` endpoints: a preview check answered an error, and the analytics ingest gave no answer.

  Each of these paths now has its own route rule: `cache`, `swr` and `isr` off, and `cache-control: private, no-store` for each answer whose handler sets no header of its own. A rule for a narrower path still decides for that path.

## [0.92.0] - 2026-12-04

### Minor Changes

- The Studio preview keeps its connection when a section forces a full-page reload, for example with `navigateTo(href, { external: true })` or `window.location.href`, also on a site that caches its pages. The Studio follows the preview to the new page of the project, switches market and language for a page on another market's domain, and shows where any other link leads. Inside the Studio, such a reload to a page of the project carries the query parameters `_laioutr_preview` and `_laioutr_frame_reload`. (CS-21)

  **Studio contract:** `EditorChildMethods.preview.initialize` may return the frame's own location (`EditorFrameLocation`), and `EditorParentMethods.preview` has an optional `onDocumentLeave(url, page?: EditorFramePageTarget, userInitiated?: boolean)`. No change is needed in your code.

### Patch Changes

- In the Studio, choosing a page with a dynamic path or switching the language no longer sends the preview to the 404 page or swaps it between two pages without end. This happened on projects whose route middleware awaits, for example a check that a slug exists. (CS-21)

## [0.91.0] - 2026-12-04

### Minor Changes

- An analytics destination can set `preserveIds: true` when it matches the ids it receives against the ids the storefront's apps answer, such as a catalogue built from them. `createBatchedDestination` takes the same option. The `frontend-core:analytics:deliver` hook passes it on as `destination.preserveIds` (type `AnalyticsDeliverTarget`). A handler that reformats ids, for example by cutting a platform's prefix, leaves such a destination's ids as they are. Redaction still applies. (LAI-MVZBX1)

- The storefront session can run an OpenID Connect login, and a project chooses which installed driver runs it.

  **Choosing the driver.** `config.session.driver` in the rc names the driver's package; `false` runs none, so the storefront behaves as with no driver installed. With nothing named, the driver with the highest `order` runs: a driver registers `order` beside `name` and `path` (default 0). A name that brings no driver runs none, with a build warning, as does a value that is neither a name nor `false`. The build also warns when `orchestr.providers.actions` sends `ecommerce/customer/get-current` to another app than the driver.

  **For connector apps.** `isActiveSessionDriver(name)` tells a driver's own server code whether it runs the session, so it ends or marks nothing while another driver runs. `useUserSession().driver` names the driver in the browser.

  **An OIDC driver from configuration.** `defineOidcSessionDriver(options)` turns an OpenID Connect client into a session driver, with the callback and signed-out handlers the app mounts and an `accessToken(event)` accessor for its own server code. Sign-in, refresh and sign-out run on the server, and no token reaches a browser script. `accessToken` refreshes only on a visitor request whose headers are not sent; elsewhere it throws `OidcRefreshNotAllowedError` once the token has expired. While the issuer cannot be reached it answers a token that is still valid, and throws once none is.

  **Login and logout.** `useUserSession().login({ returnTo, prompt: 'login' })` returns to the given page and can ask for a fresh sign-in; `logout({ returnTo })` returns there after the IdP's sign-out, and a driver's `end` receives `returnTo`. `busy` is `'login'` or `'logout'` while the one this page started is under way, so its button can show that it is working. A driver's `accountUrl` may be a page-type link, which `accountHref` resolves in the current language.

  **Breaking:** `useUserSession()` returns the session as one value, `session`, the same `UserSession` the session hooks receive, in place of `status`, `subject`, `pending` and `isAuthenticated`; `hasDriver` is gone, as `driver` names the driver or is `undefined`. `loginHref` is gone too, so one call starts every login: `login()`, which takes `returnTo` and `prompt` and sets `busy`.

  ```ts
  // before
  const { status, subject, pending, isAuthenticated, hasDriver } = useUserSession();

  // after
  const { session, driver } = useUserSession();
  session.value.status; // 'unknown' | 'anonymous' | 'authenticated'
  session.value.status === 'authenticated' ? session.value.subject : undefined;
  session.value.status === 'unknown' && session.value.pending;
  driver !== undefined;
  ```

  ```vue
  <!-- before -->
  <a :href="loginHref" rel="nofollow">Sign in</a>

  <!-- after -->
  <button type="button" @click="login()">Sign in</button>
  ```

- A session driver's `startLogin` receives the `clientEnv` the login started on, with its market, language and storefront domain, so an identity provider can show the login page of that market. `locale` and `host` in `StartLoginInput` are deprecated: read `clientEnv.language.code` and `clientEnv.domain.host`.

- `RcCoreConfig.session.driver` names the storefront session's driver, or `false` for none. An app's manifest can declare `provides.userSession` when it brings a session driver. `actionProviderLine(actions, token)` answers which `orchestr.providers.actions` line decides a token: its exact key, else the longest `/*` namespace.

## [0.90.0] - 2026-11-30

### Minor Changes

- A storefront now has one visitor session, known on the server and in the browser. An app brings the login as a session driver; the storefront reads the visitor with `getUserSession(event)` on the server and `useUserSession()` in components.

  **Server.** `getUserSession`, `endSession` and `completeLogin` are server imports, beside `defineSessionDriver` for an app that brings a login and `writeSealedCookie` / `readSealedCookie` for an encrypted cookie. On a response a shared cache may store (a page render, a `GET` that a route rule caches, or a route that did not call the new `markVisitorResponse(event)`), the session reads as `unknown` and no session cookie is written. A signed-in read on an orchestr request keeps that request out of orchestr's caches. A custom per-visitor route calls `markVisitorResponse(event)` before it reads the session.

  **Browser.** `useUserSession()` gives the status, the signed-in subject, `login()`, `logout()` and SSR-safe `loginHref` / `accountHref`; session hooks report sign-in and sign-out on both sides. A signed-in browser carries a new functional cookie, `laioutr_session_hint`, so a browser without a session sends no session request.

  **Analytics.** The session context reports `authStatus` and a hashed `customerId`, `web/login` and `web/logout` fire on real transitions, and a destination may declare `identify(subject)` and `reset()`. A storefront without a session driver reports `authStatus: 'anonymous'` where it reported `unknown`.

- Apps can list the consent purposes a shopper granted with the auto-imported `grantedPurposesOf(useConsentStore().state.value)`, sorted, as frontend-core itself lists them.

- Server code can track an analytics event it learned of itself, such as an order a shop reports by webhook. `trackServerAnalytics(token, payload, { consent, requestEvent })` reaches the same server listeners (`subscribeToAnalytics`) as an event from the browser, and each listener still receives it only under the consent purposes it declared. A payload that does not match the token's schema is dropped with a warning.

### Patch Changes

- A market without a domain no longer fails the storefront build with `Cannot read properties of undefined (reading 'language')`. It is left out, with a warning that names it, until a domain is assigned, and is never chosen as the default market.

## [0.89.0] - 2026-11-24

### Minor Changes

- Apps can register a batched, consent-gated browser destination of their own with `createBatchedDestination`, available from `#imports`. It batches events and flushes them at page exit as frontend-core's own transports do, and its `send` reports a refused batch by throwing `TransportRejection`. (DEV-750)

- A server handler can read which consent purposes the shopper granted with `consentPurposesOf(clientEnv)`, auto-imported on the server. Every orchestr query names them, in the browser and during a server render alike: they mirror the consent store, which a consent app may fill on the server from its cookie. The value is the shopper's own claim, so use it only to decide what that request receives, and give a personal answer only to a request whose answer reaches that one shopper (orchestr's `audience: 'visitor'`), never to one a shared cache may store. (DEV-751)

## [0.88.0] - 2026-11-23

### Minor Changes

- An app manifest can declare what the app provides: `provides.botProtection`. `validateAppManifest` reports a broken `provides`, and `provisionOf(manifest, kind)` reads it. `BOT_PROTECTION_WHEN_UNAVAILABLE` lists the values of `config.botProtection.whenUnavailable`.

## [0.87.0] - 2026-11-18

### Minor Changes

- Section and block visibility rules run on `@laioutr/expression` 2.0.

  **Breaking:** a rule decides with the 2.0 truth rule. Any present value other than `false` counts as true, so a rule whose result is `0`, `""` or a text now shows or hides its section instead of staying undecided. A rule that uses `?get` or `get?` no longer runs: read with `get`, and test for a value with `exists`.

  ```js
  // before
  ['in', [['germany']], ['?get', 'market.slug']][
    // after
    ('in', [['germany']], ['get', 'market.slug'])
  ];
  ```

- An app manifest can declare a grouped module option as an `object` field with fieldsets, as a section does, nested to any depth, and `validateAppManifest` now checks every field inside it as it checks a top-level one. It refuses an object without fields, a name used twice inside one object, a field name that holds a dot or starts with `# @laioutr-core/core-types, and `secret: true` on an object: mark the secret fields inside it instead.

- Schema conditions (`if` on a Studio field or fieldset) are typed against the `core` operators of `@laioutr/expression` 2.0. The helpers of `@laioutr-core/core-types/zoned-time` now come from `@laioutr/expression/values`: the years 0001 to 0099 are calendar days and are no longer read as 1901 to 1999.

  **Breaking:** the operator at the root of a condition must be a `core` operator. `?get`, `get?`, `bool`, `num`, `str` and the operators that only a JS target runs (`map`, `cat`, `member` and the like) no longer type-check there. Read with `get`, and test for a value with `exists`. A cleared text field holds `""`, which `exists` counts as a value: use `['!', ['empty', ['get', 'discountText']]]` when a cleared text must count as no value.

  ```ts
  // before
  if: ['get?', 'discountText']

  // after
  if: ['exists', 'discountText']
  ```

## [0.86.1] - 2026-11-17

### Patch Changes

- The trailing-slash and project redirects send a `Location` a header can carry. Since h3 1.15.8 `event.path` arrives decoded: `/kolekcje/łyżwy/` answered 500 instead of 301, `/collections/café/` redirected to a garbled path, and an encoded `#` or `?` ended the path early. The trailing-slash redirect now builds its target from `getRequestURL`, the URL as the request sent it. A project redirect's target goes through the URL parser, so a target such as `/wyprzedaż`, which answered 500 on every h3 version, is sent percent-encoded.

## [0.86.0] - 2026-11-14

### Patch Changes

- A page whose subject is gone renders its replacement page again when one of that page's sections reads a query, such as a 404 page with a product slider. Since 0.85.0 such a request answered 500 with `DevalueError: Cannot stringify a function`.

## [0.85.0] - 2026-11-13

### Minor Changes

- A query handler can return typed metadata with its answer. Define a token with `defineQueryMetaToken` and its `audience`, return `meta: { [Token]: value }` beside the ids, and read it in a component with `entitySet.meta(Token)`. In development, orchestr checks each value against the token's schema and leaves out a value the schema refuses. Production skips the check, and the page gets each value as the handler returned it. A value of an `audience: 'visitor'` token never reaches a shared cache: orchestr's query cache, and a page rendered for a shared cache, get the answer without it. An `audience: 'shared'` value is the same for everyone, and caches keep it.

## [0.83.0] - 2026-11-11

### Minor Changes

- A storefront answers requests for unknown paths from a 404 page it rendered earlier by default; before, a project had to turn this on. A project whose 404 page differs per request, such as a page variant chosen per visitor, turns it off with `cachedNotFoundPage: false` in the project environment's config. `nuxt dev` leaves it off unless the config sets it to `true`.

### Patch Changes

- The Studio preview and the CORS check of `/api/laioutr/*` accept a Cockpit origin only when it matches exactly, so a page on an origin that merely contains one, such as `https://cockpit.laioutr.cloud.example.com`, cannot connect to a storefront's preview and send it content.

## [0.82.0] - 2026-11-09

### Minor Changes

- A project can split its browser JavaScript by page type: set `config.pageChunks: true` in its rc. Sections and blocks that only one page type renders then load with that page type, code that several share loads from a shared chunk, and those no page renders load only if Studio's preview asks for them. Stylesheets stay where they are, and the server build does not change. It is off by default.

  **It sets `config.entryScript`.** The setting uses `{ loading: 'after-paint', hints: 'with-entry' }` in place of any other value, and the build warns when it replaces one.

  **If a chunk fails to load.** During hydration or a navigation the page reloads, so a visitor does not stay on an old page or a page with sections missing. A settled page does not reload.

  **For app authors.** With the setting on, each section and block is registered in the browser from its `definition` alone. A file that cannot be split safely stays in the entry chunk, and the build warns with its path, the line and the reason. `nuxi dev` lists these files when it starts, in every project: as information without the setting, and as a warning with it. If a module a definition imports leads back to its own component, or another module's manual chunk forms a cycle with a page chunk, the build stops with an error naming the chain, since that storefront would otherwise fail at startup.

- Sections, global section placements and blocks can carry a `visibilityRule`, `{ effect: 'show' | 'hide', when }`, where `when` reads `market.slug` and `language.code`. The storefront removes such an element on the server for every market and language whose rule does not show it, so its content never reaches those visitors, and the Studio preview follows the chosen market and language. A rule that cannot decide, such as one that reads any other fact, removes its element, and the server log names it.

- **Breaking:** `RcBlock.rules` and `RenderBlock.rules` are removed. Nothing read them, and a stored value is ignored.

  ```ts
  // before
  const rules = block.rules;

  // after: delete the read; nothing replaces it
  ```

## [0.81.1] - 2026-11-08

### Patch Changes

- `menuTreeAtDepth` and the `startLevel` field on the menu blocks no longer present a connector's synthetic root entry as something a storefront skips. `startLevel: 0` renders the menu as the connector answers it, which is what a top-level navigation wants, and a deeper start renders one branch of it.

## [0.81.0] - 2026-11-06

### Minor Changes

- New `@laioutr-core/core-types/zoned-time` subpath, which turns a wall-clock time and an IANA time zone into an instant and back.

## [0.80.0] - 2026-11-04

### Minor Changes

- Provider selection ("who does what"): projects can configure which installed app serves
  each canonical query, action, link, component, and page index via `config.orchestr.providers`
  in the laioutrrc, with per-instance overrides on query bindings and action dispatch. All
  handler registries now keep every candidate, and existing cache entries are invalidated once
  on upgrade. A query's stored templates follow the app elected to run it: its own are offered,
  and another app's stand in where it registers none. Unconfigured projects behave exactly as
  before.

  **Switching a token off:** `false` in place of an app id says that no app serves that query,
  link, component, action, or page index, and `entities.<Entity>: false` switches off a whole
  entity. An off query or link answers with an error that names the config line, an off
  component is left out of the response, an off action answers `501`, and an off page index
  lists no pages. A per-instance override cannot switch an off token back on.

## [0.79.0] - 2026-11-03

### Minor Changes

- A page whose subject is gone (the product of a product detail page, the category of a listing page, the post of a blog post page) answers 404 at the requested URL and renders the project's `core/404` page in place, with `noindex`. A page type marks its subject with `pageSubject: true` on one `requiredQueries` entry. The product detail, product listing, location detail, blog post and blog collection page types carry it.

  An app changes that outcome through the awaited `frontend-core:page-renderer:subject-not-found` hook (a redirect, another page, the page itself, or another status):

  ```ts
  nuxtApp.hook('frontend-core:page-renderer:subject-not-found', async ({ subject, result }) => {
    const sibling = await findAvailableSibling(subject.input.slug);
    if (sibling) result.value = { type: 'redirect', to: sibling.path, status: 302 };
  });
  ```

### Patch Changes

- `/api/frontend/redirect-resolve` answers 204 No Content when no redirect matches, instead of 404. Client navigation to a path without a redirect no longer shows a failed request in the browser console.

- A section text that references a query with no result (a failed query or a not-found one) shows an empty string for the reference, as SEO texts already do, instead of the raw `{{queries.…}}` template.

## [0.78.0] - 2026-11-01

### Minor Changes

- A storefront can answer requests for paths that no route knows from a 404 page it rendered earlier, instead of rendering the 404 page again for every such request. Turn it on with `cachedNotFoundPage: true` in the project environment's config (`config.cachedNotFoundPage` in the rc); `NUXT_LAIOUTR_CACHED_NOT_FOUND_PAGE` overrides it. It is off by default, and a request that carries cookies or credentials still gets the 404 page rendered for it.

## [0.77.1] - 2026-10-30

### Patch Changes

- The source-entity, media-library and action routes no longer answer a connector or upstream failure with a gateway status, so the error body reaches a caller behind Cloudflare, which replaces the body of a `502` or `504` with its own page.

  **Source entities and media libraries.** A source-entity error with code `failed` and a media-library connector throw answer `500` instead of `502`, with the same `data` as before. A connector's own H3 error with a gateway status answers `500` too: as `failed` for a source entity, with `library` and `message` for a media library. An adapter error that carries an upstream `statusCode`, such as an ofetch `FetchError`, answers `500` instead of forwarding that status. The storefront logs a warning with source, type and message for every `failed` source-entity error.

  **Actions.** A failed action keeps the status of an H3 error or of an error built on `ebec` 2, as the canonical errors are, except a gateway status, which answers `500`. Any other error answers `500` and is logged, also one that carries an upstream `statusCode`, such as an ofetch `FetchError` or an error built on `@ebec/http` 4. Bot protection treats a verifier error that carries a status as unavailable, unless it is an H3 error.

## [0.76.0] - 2026-10-27

### Minor Changes

- **Breaking:** `/webhooks/` is reserved for deliveries another service sends and signs; an app takes `/webhooks/app-<name>/`. A path under it that no route claims, and `/webhooks` itself, answers the plain 404 page without starting the app, a Studio page there is no longer served, and neither the trailing-slash setting nor a project redirect applies, so a delivery reaches its route as it was sent.

## [0.75.3] - 2026-10-27

### Patch Changes

- A storefront built with the node-server preset and tracing on no longer starts several seconds slower when it resolves `@scayle/nuxt-opentelemetry` 1.0.6, and its build no longer warns that the module loader hook stays registered: the hook stays off, as with 1.0.4. A Vercel build with tracing on no longer shows that warning; the hook was never registered there.

## [0.75.1] - 2026-10-26

### Patch Changes

- A route cached with an `swr` or `cache` route rule now renders and stores one page per host, so each market domain is served its own market instead of the default one. In such a page, `useRequestURL()` keeps the `https` scheme behind a proxy that terminates TLS. Headers listed in `cache.varies` are kept.

## [0.75.0] - 2026-10-24

### Patch Changes

- An entity page requested under a slug that is not the entity's own in the current language (a Shopify product opened by its base handle on a domain whose language has a translated handle) now answers a 301 redirect to the own slug, keeping the query string, and its canonical names the own slug. Before, both addresses answered 200, each with a canonical pointing at itself. The page is served as requested, as before, whenever the page index does not answer in time, knows no slug for the language, or does not answer the own slug as the same entity's; previews are never redirected.

## [0.74.0] - 2026-10-19

### Minor Changes

- A source-entity connector can answer a list narrowed to what changed: it declares `capabilities.changedSince`, and `list` then receives `changedSince`, a UTC ISO 8601 date-time. It must answer every entity whose original may have changed at or after that moment, as far as its source records the change, at least once across the pages even while entities change, and may answer more. Deleted entities, and the changes a connector names as unrecorded, are not in it, so a caller keeps a periodic full read. The registration keeps the capability on the type's descriptor, and the storefront's list route refuses `changedSince` with `unsupported` for a type that does not declare it, so a caller sends it only where the descriptor says so.

## [0.73.0] - 2026-10-16

### Minor Changes

- A storefront answers `POST /api/laioutr/pages` with the pages of its build: each page's id, page type, Studio label and path in each language. Cockpit's link pickers read it, so a CMS link field can link the storefront's pages. Like every `/api/laioutr` route, it requires the project secret. The answer's shape is `DeployedPagesResponse` from `@laioutr-core/core-types/studio`.

### Patch Changes

- Pages no longer wait for the hreflang lookup (`page-index/locate`) in the browser. Hydration reuses the alternates the server rendered instead of requesting them again, and client-side navigation renders without waiting for the lookup. The language switcher no longer keeps the previous page's slugs when a lookup fails or arrives late.

## [0.72.0] - 2026-10-16

### Minor Changes

- A query field can request an entity component as optional: `components: [MenuItemBase, { token: MenuItemStyle, optional: true }]`. When no app serves that component for the returned entities, the response leaves it out instead of failing the whole query, and orchestr logs one warning per entity type and component. The typed result marks an optional component as possibly `undefined`, so read it with `?.`. A required component that no app serves still fails the query. A wire query, for example one passed to `useEntityQuery`, takes the same option as `{ name: MenuItemStyle, optional: true }`.

  **Breaking:** an entry of a query field's `components`, and of a link's `components` in a query handler's `requestedLinks`, is now typed as a component name or an object. Code that treats such a list as plain names must read the name from each entry:

  ```ts
  // before
  const names: string[] = field.components ?? [];

  // after
  import { componentSpecToken } from '@laioutr-core/core-types/orchestr';
  const names: string[] = (field.components ?? []).map(componentSpecToken);
  ```

  **Breaking:** `RenderQueryLoadSpec.components`, the load spec that `useRenderQueryToWire` reads, now lists objects instead of names. A seed's `spec` still lists plain names.

  ```ts
  // before
  loadSpec: { components: ['base'], links: {} }

  // after
  loadSpec: { components: [{ name: 'base' }], links: {} }
  ```

## [0.71.0] - 2026-10-15

### Minor Changes

- A source entity can carry `canonical`: the entity as its storefront shows it, as canonical components, with those of the entities it holds (a product's variants) under `children`. `null` says the storefront does not show the entity; absence says it was not read. A connector sends at most `SOURCE_ENTITY_CANONICAL_MAX_BYTES` and passes each entity through `fitCanonical`, which replaces a larger one with `{ components: {}, omitted: 'tooLarge' }`.

### Patch Changes

- Firefox no longer shows a 500 page ("undefined has no properties") when a visitor reloads or leaves a storefront page before it finishes loading, and the browser no longer waits for an extra script request before the app starts.

  The fallback languages from the project configuration now reach vue-i18n in every project. A project that sets its own `i18n.vueI18n` got none of them before, and they now replace a `fallbackLocale` from that project's own config file. A project's `i18n/i18n.config.ts` in the default location now loads; before, frontend-core's own config file took its place. A project that keeps a config file of its own still loads it with an extra request, so Firefox can still show the 500 page there.

## [0.70.0] - 2026-10-15

### Minor Changes

- A project can replace the storefront's built-in interface texts per language through `messages` in its laioutrrc, laid over the UI kit's own texts key by key; a language the UI kit does not ship starts from English.

## [0.69.0] - 2026-10-14

### Minor Changes

- Project redirects can apply to one language. A rule with a `locale` fires only on requests whose market and address resolve to that language, so one old path can lead to `/producten/…` in Dutch and `/produkty/…` in Polish. At the same specificity, a rule for the request's language beats a rule for every language; a more specific rule still wins whatever its language. The redirect resolve endpoint answers the same way, from the request's host.

  **Patterns:** `:name+` as the last segment of a source matches one or more segments, like `**:name`, and can be reused in the target. A rule the storefront cannot apply is skipped with a warning at boot instead of misbehaving — `**` before the last source segment, `:name*` in a target or `:name?` before its last segment, or a target that uses a parameter the source declares only with a modifier. A malformed entry or an unknown language costs only that rule. Other unsupported shapes, such as `/p/:slug?`, keep matching exactly one segment, with a warning.

  **Safety:** a redirect never sends a visitor to a host taken from the request. A path target stays on the request's host whatever its parameters hold, and a target whose host or user part holds a parameter, or that is neither a path nor an `http(s)` URL, is skipped.

- A redirect can apply to one language: `RcRedirect` has an optional `locale`, the `code` of one of the project's languages, matched exactly. Absent or empty means every language. The redirect rules the storefront applies are exported from `@laioutr-core/core-types/rc`, so a tool can check a rule before it saves it — `unsupportedRedirectSegment` for a pattern the storefront cannot express, and `redirectTargetHostFromRequest` for a target whose host a request could choose.

## [0.68.2] - 2026-10-14

### Patch Changes

- A browser tab that opened the Studio preview URL directly no longer shows a blank page on every later visit to the storefront. A top-level page load is never treated as the Studio preview: it renders the live page and removes a stray preview cookie, so a browser that is already affected recovers on its next visit. Browsers older than Chrome 80, Firefox 90 and Safari 16.4 keep the previous behaviour.

## [0.68.1] - 2026-10-13

### Patch Changes

- A protected action called during server-side rendering is refused before a request goes out, so no verifier runs for it. `botProtectionErrorOf` returns `'rejected'` for that error, and the server logs a warning that names the action in every environment.

## [0.67.1] - 2026-10-12

### Patch Changes

- The analytics cookies `laioutr_vid` and `laioutr_sid` stay host-only on a market hostname under `laioutr.app`, as they already did under `laioutr.tech`. Every Laioutr Cloud storefront answers on a subdomain of `laioutr.app`, so a cookie scoped to that domain would have carried one visitor identity across every storefront on the platform.

- A media library can refuse a request it cannot serve, such as an unknown list cursor, with the new `MediaProviderError` code `invalid_request`. The media routes answer it with 422 and `data.code: 'invalid_request'` instead of a generic 502, so a caller can tell a bad request from a library outage.

## [0.67.0] - 2026-10-09

### Minor Changes

- Add source-entity connectors. An app registers one entity type of its external system with
  `defineX.sourceEntity({ type, capabilities, describe, list, read, count?, write? })`. The storefront then serves
  `POST /api/laioutr/source-entities/{describe,count,list,read,write}` behind the project secret, and the reflection
  lists the registered types as `sourceEntities`. In a production build without a project secret, these routes refuse
  every request.

  **Contract.** Types, request schemas and errors come from `@laioutr-core/core-types/source-entity`. A read returns the
  base values in `data` and only explicitly stored values per locale in `translations`. A write is a list of `set` and
  `remove` operations per entity; core checks each one against the connector's zod schema, and failures come back per
  operation.

  **Field hints.** A zod schema can carry `.meta({ field: { … } })` with the same keys as `cms`, and `zodToJSONSchema`
  merges it across wrappers the same way. `CmsFieldMeta` is an alias of the new `FieldMeta`.

  **Request context.** `buildAdminRequestContext` builds the initware context for admin-plane routes.
  `buildMediaRequestContext` remains as a deprecated alias.

## [0.66.1] - 2026-10-07

### Patch Changes

- `config.entryScript.hints` accepts `with-entry` for projects on `loading: "after-paint"`. The preloads for the chunks the entry imports leave the head and are requested together with the deferred entry, so they no longer compete with the first paint, and the page still hydrates as early as with `siblings`. On one storefront's homepage under mobile throttling, the first paint came about 0.6 s earlier than with `siblings`.

  ```json
  {
    "config": {
      "entryScript": {
        "loading": "after-paint",
        "hints": "with-entry"
      }
    }
  }
  ```

  Under `loading: "eager"` the value acts as `siblings`, and the build warns.

## [0.66.0] - 2026-10-06

### Minor Changes

- Adds `useCanonicalUrl()`, the canonical URL of the page being rendered, including changes made through the `frontend-core:page-head:resolve` hook.

- Add a media asset update route: `/api/laioutr/media-update-asset`, and in the public API `/api/public/media/update-asset` (`media:write`). It changes the name, the alt text, or the tags of one asset and answers the stored item. A field the library does not declare in `capabilities.updateAssets` is refused with `400`.

- Add asset metadata updates to the media library contract: `updateAsset` changes the name, the alt text, or the tags of one asset, and the `updateAssets` capability declares which of the three fields a library can write. A list item can carry its `tags`. A name change must never change a delivery URL: a library whose URL carries the name sets `updateAssets.name` to `false`.

- A media library item is one of two kinds. `ProviderStudioMediaItem` gains `kind?: 'media'` and `file`, the stored original (`url`, `mimeType`, `size`, `downloadUrl`). The new `ProviderStudioFileItem` (`kind: 'file'`) describes a distribution file: it has a delivery URL, and no media field can select it. `MediaListResult.items`, the `item` of a successful `UploadOutcome` and the return of `updateAsset` are `ProviderStudioLibraryItem`, the union of both. `MediaQuery.type` accepts `'file'`, and a list without `type` returns file items too. `mediaKindForMime` and `isFileItem` are new.

  **Breaking:** code that reads `item.media` on a list, upload or update item must check `isFileItem(item)` first.

  ```ts
  // Before
  const src = item.media.sources[0];

  // After
  if (!isFileItem(item)) {
    const src = item.media.sources[0];
  }
  ```

  **Breaking:** `ProviderStudioMediaItem.previewUrl` is optional. It is absent when the provider has no preview image, for example for audio. Code that reads it as a string must handle `undefined`.

  ```ts
  // Before
  const thumb: string = item.previewUrl;

  // After
  const thumb = item.previewUrl; // string | undefined
  if (thumb) showPreview(thumb);
  ```

  **Breaking:** a provider's `MediaQuery.type` may contain `'file'`. A provider that maps each type to a backend clause, for example through a `Record<MediaType, …>`, must ignore `'file'` in a mixed query and answer a query for `['file']` alone with no items.

  ```ts
  // Before
  const clauses = query.type?.map((type) => CLAUSE_BY_TYPE[type]);

  // After
  const clauses = query.type?.filter((type) => type !== 'file').map((type) => CLAUSE_BY_TYPE[type]);
  if (query.type?.length && !clauses?.length) return { items: [] };
  ```

### Patch Changes

- The public API's OpenAPI document describes a media library item as a media item or a distribution file item (`LibraryItem`), and `update-asset` answers with one. A legacy media library returns no items for a query of `type: ['file']`.

- `buildMenuTree` and `menuTreeAtDepth` build a menu of several thousand items in well under a millisecond. A category tree of 3,000 items took about 48 ms, and a shop header builds it twice on every page.

## [0.65.0] - 2026-10-02

### Minor Changes

- Add media folder rename, move, and delete routes: `/api/laioutr/media-{rename,move,delete}-folder`, and in the public API `/api/public/media/rename-folder` and `/api/public/media/move-folder` (`media:write`) and `/api/public/media/delete-folder` (`media:delete`). A deliberate refusal from a media library keeps its status (`403`, `404`, `409`, or `422`) and carries `data.code`; any other library failure stays a `502`.

- Add authenticated media control routes for folder create, asset move, and asset delete, and forward the upload `folderId` hint. Expose folder create and asset move through the public API (`/api/public/media/create-folder` and `/api/public/media/move-assets`) under the `media:write` scope, and asset delete (`/api/public/media/delete-assets`) under a new `media:delete` scope.

- Add folder rename, move, and delete to the media library contract (`renameFolder`, `moveFolder`, `deleteFolder`, with the `renameFolders`, `moveFolders`, and `deleteFolders` capabilities), and `MediaProviderError` for deliberate refusals. A rename or move must never change a delivery URL: a provider that cannot keep this does not implement the method, or throws `MediaProviderError` with `url_change`. Folder names are now trimmed and limited to 255 characters.

- Add folder-write + asset-delete to the media-library contract: `createFolders` / `moveAssets` capability flags, `createFolder` / `moveAssets` / `deleteAssets` provider methods, an optional `folderId` upload hint, and their arg schemas.

## [0.64.0] - 2026-10-01

### Minor Changes

- Apps can declare the settings they need in a `laioutr.manifest.json` at the package root. `AppManifest` types the file, and `validateAppManifest(manifest)` returns what is wrong with one — an empty list when it is valid — without throwing. A section may also declare a read-only `test` request, with `{{field}}` placeholders (`TEST_PLACEHOLDER`), which the Cockpit runs to check that section's credentials before they are used; a secret may appear in its headers or body, never in its URL.

### Patch Changes

- `useLinkResolver()` is no longer deprecated. Call it in setup: the resolver it returns keeps working where `linkResolver` throws `[nuxt] instance unavailable` on the server — in a `useHead` getter, a watcher, or code after an `await`. `useResolvedLink()` is built on it, so its value can be read there too.

  Page, page-type and reference links no longer search the whole route table, where each locale counts as a separate route. A lookup took 3 µs with 1,000 routes and 28 µs with 7,000, and now takes about 20 ns.

- A redirect from the project's redirect list now fires the Nitro hook `frontend-core:redirect:send` with `{ event, location, statusCode }` before it is sent, so a Nitro plugin can add response headers to it. On Vercel, these redirects carry `Cache-Control: public, s-maxage=86400`, and Vercel's CDN answers them until the next deployment. On other hosting they carry no cache header, as before.

## [0.63.0] - 2026-09-29

### Minor Changes

- Apps can offer their own entity types to the Laioutr CMS. List them under `cmsOffers` in the app definition — one token module per entity type, resolved by the app, so a hosted project needs no file of its own:

  ```ts
  const { resolve } = createResolver(import.meta.url);
  await registerLaioutrApp({
    name,
    version,
    cmsOffers: [{ entityType: 'Recipe', tokens: resolve('./runtime/cms/recipe.tokens') }],
  });
  ```

  An offer serves nothing by itself: a project serves the type by naming it in the CMS app's `collections`. Offers are read when the storefront is built and never reach the runtime app meta.

  frontend-core offers canonical-types' entity types the same way when `@laioutr-core/canonical-types` resolves from the project, so `collections: ['Product', 'BlogPost']` needs nothing else.

  An offer can also say which components an entry of its type must have (`requiredComponents: ['base', 'media']`); Cockpit then refuses to publish an entry without them.

  An offer can state the queries the CMS serves by default for its types, in the shape of the CMS app's `queries` option (`queries: { 'acme/recipe/by-slug': 'by-slug' }`, typed `CmsQueryOption`). A project's own `queries` entry overrides a default. frontend-core's offer of the canonical types carries a curated list, so `collections: ['Product', 'Category']` serves products by slug and by category without listing a query.

- Add `cmsCollections` to the app runtime metadata, so Cockpit learns which content types a storefront declares, which app offers each (or that a token file defines it), which of a type's offered tokens the CMS does not serve, with the reason, and which components an entry of the type must have before it is published.

  The reflect endpoint alone carries this list; the app meta compiled into the storefront's client bundle holds only each app's name, version and page wrapper.

- A schema says how the Laioutr CMS edits it, in the `cms` key of `.meta()`. The key is typed (`CmsFieldMeta`), so a misspelt key is a type error.

  **Value types.** `Money`, `Media`, `Link` and `HtmlFragment` get their own editor — a money input, a media form, a link form, a rich-text box — instead of a raw JSON field. An amount, a currency, a measurement unit, a duration and a time zone are one value for every locale rather than something to translate. A `Measurement`'s unit offers the known units.

  **Labels and help.** `label` names a field in the form, before the schema's `title` and the property name. `description` is its help text; without it the form shows the schema's description, and an empty string shows none.

  **Known values.** `wellKnownString(values)` builds a string field whose known values the CMS offers in a dropdown, while any other string stays valid. The value is the same in every locale, and TypeScript still completes the known values:

  ```ts
  export const WELL_KNOWN_ORDER_STATUSES = ['open', 'confirmed', 'shipped'] as const;
  export type WellKnownOrderStatus = WellKnownString<typeof WELL_KNOWN_ORDER_STATUSES>;
  export const OrderStatus = wellKnownString(WELL_KNOWN_ORDER_STATUSES);
  ```

  `zodToJSONSchema` merges `cms` key by key across repeated `.meta()` calls and wrappers such as `.optional()`, the outermost value winning, so a use site that sets one key keeps the others.

  **Breaking:** a key `CmsFieldMeta` does not name no longer compiles.

  ```ts
  // before: accepted, and ignored by the CMS
  z.string().meta({ cms: { localised: false } });
  // after
  z.string().meta({ cms: { localized: false } });
  ```

### Patch Changes

- `OpeningHours`, `DateTime` and `CalendarDate` carry their schema id and title again. A JSON Schema generated from them now hoists each type into `definitions` under its own name, instead of inlining it without one, so a tool that reads the schema can recognize and label these types.

## [0.62.0] - 2026-09-28

### Minor Changes

- Section and block definitions can now leave themselves out of a page's Markdown version with `rendering: { markdown: false }`. The renderer then marks the component with `data-markdown-ignore`, the same attribute component authors can put on any part of their markup. Markdown versions are served by `@laioutr/app-essentials-seo`.

- A storefront built with the node-server preset and tracing on starts several seconds faster: the module loader hook `@scayle/nuxt-opentelemetry` registers there is off by default. Spans from `fetch`, the server and orchestr are unaffected. An app whose database or queue client relies on an OpenTelemetry instrumentation that patches the library turns it back on with `laioutr: { otelEsmLoaderHook: true }`.

- Adds `useStructuredData(nodes)`, a server-only composable that adds schema.org nodes to the page's JSON-LD graph. Build nodes with the `define*` helpers from `@unhead/schema-org/vue`; nodes from every caller merge into one shared `application/ld+json` script. A caller adds `@unhead/schema-org@^2.0.10` as its own direct dependency — frontend-core does not re-export the `define*` helpers.

  `@unhead/schema-org` must resolve to the same unhead version as the project's `@unhead/vue`. When it brings a newer unhead, every server-rendered page fails, so a production build now stops with both versions and the fix (`pnpm update @unhead/vue @unhead/schema-org unhead`). An older copy only warns.

  The `frontend-core:page-head:resolve` hook's result now carries a `head` slot, letting a handler contribute `script`, `link`, `meta`, `style`, and `noscript` entries alongside the existing `seo` and `locale` fields. A handler that replaces the whole result (`result.value = { seo, locale }`) should include `head` too — a missing one is treated as empty at runtime, but the object literal is otherwise incomplete against the new type. A `robots` meta entry contributed through `head` or `locale` is dropped, since robots directives are resolved from `seo.robots` alone.

### Patch Changes

- `/api/frontend/health` answers before any middleware or route runs, so a container host's health probe costs the server about a third of what it did. It still answers `{"status":"ok"}` with `cache-control: no-store`, and every other path behaves as before.

- Requests to `/api/frontend/health` are no longer traced, so a container host's health probe no longer fills the traces with spans. A `pathBlocklist` a project sets for the OpenTelemetry module keeps working beside it.

- Storefronts that enable the public API now serve an OpenAPI 3.1 description of it at `GET /api/public/openapi.json`. It is generated from the schemas the routes validate with, needs no key, and follows the project's opt-in and allowed origins like the rest of `/api/public/`.

- The trailing-slash redirect no longer applies to `/.well-known/*` paths. With `trailingSlash: true`, a request for `/.well-known/ucp` was redirected to `/.well-known/ucp/`, and standards such as UCP forbid a redirect on these paths.

- `@laioutr-core/core-types/media-library` exports zod schemas for the media library response types: `MediaListResultSchema`, `MediaFolderSchema`, `UploadTargetSchema`, `UploadOutcomeSchema`, `UploadErrorCodeSchema`, `ProviderStudioMediaItemSchema`, `MediaLibraryCapabilitiesSchema` and `MediaLibraryDescriptorSchema`.

## [0.60.0] - 2026-09-25

### Minor Changes

- A storefront built for any environment other than `main` now serves `noindex, nofollow` on every page, whatever the page's own SEO settings say. A test or staging copy of a storefront answers on its own address with the same content as the live one, so leaving it indexable lets it compete with the real site in search results.

  Nothing changes for a project with one environment: its rc names `main`, or names nothing at all, and both read as production.

- `pageIndex.locate` handlers receive `languages`: every language the project's markets serve, drafts included, each paired with a market that serves it. A connector can now return a complete `locales` map, which feeds hreflang alternates and the language switcher.

- `LinkPageType` accepts an optional `subject`, naming the entity a page-index pick points at independently of its per-language params.

## [0.59.0] - 2026-09-23

### Minor Changes

- `useIsStudioEmbed()` is now auto-imported, so apps can tell when they are rendered inside the Studio editor.

## [0.58.1] - 2026-09-22

### Patch Changes

- **Breaking:** Pages rendered from Studio have a main landmark, so screen readers can jump to the page content and the `landmark-one-main` audit passes. An empty `role="main"` element before the body sections owns them through `aria-owns`. The sections keep their place in the DOM, and that element is the only new one.

  The root element of every section carries `id="lfc-section-<section id>"`. A section that sets its own `id` on its root element loses it.

## [0.58.0] - 2026-09-21

### Minor Changes

- Control how the storefront's own JavaScript reaches the browser on the first page view, with a new
  `config.entryScript` setting in `laioutrrc.json`.

  By default, production builds drop Nuxt's prefetch links and the entry script's own modulepreload
  from the server-rendered head. The entry script stays where Nuxt puts it, and so do the preloads for
  the chunks it imports.

  **Two settings:**

  ```json
  {
    "config": {
      "entryScript": {
        "loading": "eager",
        "hints": "siblings"
      }
    }
  }
  ```

  - `loading`: `eager` (default) leaves the entry script in the head; `after-paint` removes it and
    requests it from a small inline script after the window `load` event.
  - `hints`: `siblings` (default) drops the prefetch links and the entry's own preload, keeping the
    preloads for the chunks the entry imports; `none` drops every prefetch and modulepreload; `all`
    keeps Nuxt's output.

  **A faster first paint is opt-in.** Measured on the reference storefront under real mobile
  throttling, against Nuxt's own head: `loading: "after-paint"` took the homepage largest contentful
  paint from 4,018 to 3,226 ms and the performance score from 56 to 68, with Time to Interactive
  unchanged. `hints: "none"` with the script eager took 900 ms off the largest contentful paint but
  added about 1.2 s to Time to Interactive, because the entry's sibling chunks are then discovered only
  once the entry executes.

  Restore Nuxt's own head with `hints: "all"`, or on a deployment without a code change through
  `NUXT_PUBLIC_LAIOUTR_ENTRY_SCRIPT_LOADING=eager` and `NUXT_PUBLIC_LAIOUTR_ENTRY_SCRIPT_HINTS=all`.
  Production builds only; dev is unchanged.

## [0.57.2] - 2026-09-21

### Patch Changes

- The dev server no longer warns `Unknown host "127.0.0.1" — falling back to default market` twice for every page it renders. Nuxt addresses its own server-side fetches over the loopback interface, which is the dev server talking to itself rather than a domain nobody configured. A request for a host the configuration does not know still warns.

- The startup banner reports when no project is loaded. A configuration without a project slug never came from Cockpit, so the banner names the project as `none` and its Issues list says the app runs on placeholder content, with the command that fetches a real configuration.

## [0.57.1] - 2026-09-20

### Patch Changes

- A market with no domains no longer ends the build. `resolveCookieDomains` called
  `Object.values(market.domains)` unguarded, so one malformed market threw
  `Cannot convert undefined or null to object` — a message naming neither the market nor the
  field — and took the whole storefront build with it. A market is customer-editable
  configuration, so the blast radius of a bad one is now that market: it contributes no cookie
  domain, a warning names it, and every other market builds.

- When `laioutrrc.json` lists apps that are not installed, `nuxi dev` and `nuxi build` stop once and name every missing app with one install command — `pnpm add -D` in an app repo, whose playground registers the app from source, and `pnpm add` in a storefront — instead of stopping at the first one with `Could not load … Is it installed?`. `nuxi prepare` warns and still generates types. The startup banner marks those apps as not installed and collects every problem in one Issues list, including an app that brings its own copy of `@laioutr-core/frontend-core` in another version.

## [0.55.0] - 2026-09-15

### Minor Changes

- Protect selected actions from bots with one installable provider app. A project lists orchestr action tokens under `config.botProtection.actions` in its laioutrrc, and the server rejects a request to a listed action that the provider does not verify. An unlisted action is never checked.

  ```jsonc [laioutrrc.json]
  {
    "config": {
      "botProtection": { "actions": ["newsletter/subscribe"], "whenUnavailable": "open" },
    },
  }
  ```

  **Outages.** `whenUnavailable` decides what happens when the provider cannot answer: `open` (default) runs the action and logs a warning, `closed` answers 503. A missing or failed proof is rejected under either value, and so is every listed action while no provider is installed.

  **Handling errors in the UI.** `botProtectionErrorOf(error)` from `#frontend/bot-protection` returns `'rejected'`, `'unavailable'` or `'cancelled'` for a failed protected action, and `undefined` for any other error.

  **Building a provider.** A provider app installs a client adapter with `useBotProtection().setAdapter(adapter)` and a server verifier with `setBotProtectionVerifier(verifier)`. The `BotProtectionAdapter`, `BotProtectionVerifier` and `BotProtectionVerdict` types come from `#frontend/bot-protection`. A verifier can answer `challenge` to ask for a stronger proof, which the client sends with one retry. An app route protects itself with `await requireBotProtection(event, { action })`.

  **Scripts and devtools.** A request that carries a bypass signed with the project secret key skips the check. Create the value with `signBotProtectionBypass(projectSecretKey, action, nowSeconds)` from `@laioutr-core/frontend-core/bot-protection` and send it in the `BOT_PROTECTION_BYPASS_HEADER` header. A project without a secret key accepts no bypass.

## [0.53.0] - 2026-09-10

### Patch Changes

- An app can now shape an analytics event per destination. `frontend-core:analytics:deliver` is a filter hook fired once per destination, immediately before that destination receives the event, so two recipients of the same event can be given different values:

  ```ts
  nuxtApp.hook('frontend-core:analytics:deliver', ({ destination, result }) => {
    if (destination.id !== 'gtm') return;
    result.value = { ...result.value, payload: redact(result.value.payload) };
  });
  ```

  It never fires for the transport that carries events to the project's own ingest endpoint, so a handler cannot change what a server-side recipient receives. `AnalyticsDestination.stage` widens to `'destination' | 'transport'` to carry that distinction. A destination authored with `defineAnalyticsDestination` is unaffected.

- A project sets orchestr's module options from its own `laioutrrc.json`, under `config.orchestr`. The first of them chooses how the cache writes a batch of entries:

  ```json
  {
    "config": {
      "orchestr": {
        "cacheBatchWrite": "msetex"
      }
    }
  }
  ```

  `msetex` writes one command per TTL group instead of one per entry, so a warm render's component write costs 3 commands rather than 144. It needs Valkey 9.1 or later: a server that refuses the command makes the backend fall back to the pipeline for the rest of the process and warn once. The default is unchanged.

## [0.51.0] - 2026-09-08

### Minor Changes

- Storefronts now serve a `/api/public/*` route class, with the media library as its first domain. A client that has no backend of its own — an intranet page, a desktop tool, a script — can list, upload and finalize a project's media without holding the project secret.

  A caller presents a project-scoped restricted key (`rstk_…`) as `Authorization: Bearer …`. Cockpit issues and revokes the key in project settings, and every request is authorized against Cockpit for the one scope the path requires: `media:read` for `/api/public/media/list` and `/libraries`, `media:write` for `/upload`, `/upload-targets` and `/finalize`. A path with no scope, an organization key, and a key belonging to another project are all refused.

  The class is off until a project opts in. `RcCoreConfig.publicApi.allowedOrigins` enables it and lists the browser origins allowed to call it, matched exactly against the request's `Origin` header. Without that config the whole class answers 404, so nothing is exposed and nothing confirms the routes exist. A caller that sends no `Origin` is not a browser and reaches the credential check on the key alone.

  The gate fails closed. A Cockpit that is unreachable, slow or malformed answers 503 rather than passing the request through. `/api/laioutr/*` and its project-secret gate are untouched: the two classes share no code path.

## [0.50.0] - 2026-09-07

### Minor Changes

- Storefronts now capture ad-campaign attribution from the landing URL and publish it on a new `campaign` analytics context, so an event carries the campaign that brought the visitor. Alongside the parameters it records where the visit began — the landing page without its query, and the entry referrer.

  Two consent purposes gate it separately: click ids such as `gclid` and `msclkid` need `advertising`, and `utm_*` parameters and the entry record need `analytics`. A group the visitor has not granted is absent from the context rather than empty. A refusal deletes the stored values and forgets the capture, so a later grant republishes nothing.

  Every known click id and `utm_*` parameter is captured by default and kept for 90 days. Narrow the lists or change the window through `campaign` in the laioutrrc. A name outside the shipped `ClickId` and `CampaignParam` unions is accepted, so a network's new identifier needs no release.

  Read the captured values directly with `useCampaignAttribution()`.

- Compress the build's JavaScript and CSS ahead of time, by whichever route the deployment host allows.

  **On Vercel**, whose CDN compresses static assets on the fly at a low brotli quality, the module now writes maximum-quality siblings at build time and hands those to browsers that accept brotli — 17–23 % fewer bytes on the wire for first-party script and style. On the reference storefront that removed 175 KiB from the mobile LCP request graph and about 560 ms of throttled LCP.

  **Where Nitro serves the public directory itself** — the `node-server` and `node-cluster` presets, which is how a storefront runs on hosts such as Google Cloud Run — nothing was compressed at all, because Nitro's node server does no compression on the fly. Nitro's own `compressPublicAssets` now defaults to brotli plus gzip there, so every static asset leaves the process compressed. An explicit `nitro.compressPublicAssets` is left alone, including a deliberate `false`. Dynamic responses — the HTML document and API routes — are still uncompressed on those hosts and want compression at the load balancer.

  Both are on by default in production builds. Turn the whole thing off with:

  ```ts
  export default defineNuxtConfig({
    laioutr: { precompressAssets: false },
  });
  ```

## [0.49.0] - 2026-09-03

### Minor Changes

- An analytics event held for a consent decision now reaches its destinations with the identity minted at the grant. A held event was enriched before the visitor answered, so it carried no visitor or session token and a consent context that still said denied — a destination that requires analytics consent received the pre-consent page views and could do nothing with them. Only the consent-scoped contexts are re-read at delivery, so a held page view still reports the page it was raised on.

  Such an event carries the new `DeliveryContext` as `{ deferred: true }`, so a destination can tell a replay from a live emission.

  Register a context with `refreshOnDelivery` to have it re-read the same way, or tap `frontend-core:analytics:redeliver` to transform a held event before it is delivered.

  ```ts
  useAnalyticsContexts().register(MyContext, () => value, { refreshOnDelivery: true });
  ```

- A page's render config is now cacheable, and it arrives before the visitor asks for it.

  **Cached by URL.** The config comes from a `GET` whose URL carries a hash of the project config, so the response is immutable and both the CDN and the browser keep it. A deploy that changes no configuration keeps every cached response valid. Any change to it expires all of them, and each page's config is fetched once more on the next visit.

  **Prefetched on hover.** Resting on or tabbing to a `<NuxtLink>` loads the target page's render config into the Nuxt payload. Opening that page then costs no request at all — on a first visit as much as on a return. A cursor merely passing over links fetches nothing.

  **`frontend-core:link:intent`.** The hover detection is a hook, so an app can warm its own work for the page a visitor is heading to:

  ```ts
  useNuxtApp().hook('frontend-core:link:intent', ({ path, page, market, language }) => {
    // `market` and `language` are resolved for the target, which the link may cross.
  });
  ```

  It fires once per link per intent, and nothing reports the intent ending — a request already sent is never cancelled.

  `<NuxtLink>` prefetches on hover and focus instead of on entering the viewport, because a prefetch now carries a render config and a viewport full of links would fetch one each. A project can set `experimental.defaults.nuxtLink.prefetchOn` to choose a different trigger.

  **Switching it off.** `config.prefetch` in the laioutrrc turns off both halves — the render config and the route, layout and middleware chunks Nuxt loads. Neither plugin is bundled, so the storefront makes no speculative request at all. It defaults to `true`.

  ```jsonc
  { "config": { "prefetch": false } }
  ```

  `runtimeConfig.public.laioutr` gains `contentHash`. It is empty when no laioutrrc is configured, which leaves the responses uncached.

- `GET /api/frontend/health` answers `{"status":"ok"}` with `cache-control: no-store`, for a container host that needs a liveness probe. It resolves no market, page or upstream, so it answers alike for every host and for a project with nothing published — which a probe against a content path does not.

### Patch Changes

- A storefront served over plain HTTP on anything but `localhost` renders again. Minting an analytics identity threw there, during app initialization, so Nuxt replaced the whole page with its error screen — which is what a multi-market dev host or a preview proxy is. Production storefronts are unaffected, because HTTPS was never the failing case.

  An analytics identity that cannot be established now costs the identity and warns, rather than the page. Events raised without one still deliver, carrying no visitor or session token.

## [0.48.0] - 2026-09-01

### Minor Changes

- A hook handler that throws no longer fails the code that ran the hook. Every result-returning hook skips the throwing handler with a warning and runs the rest, so the value keeps threading and the caller falls back to what it seeded. A handler an app installed could previously fail a render.

  `getHookResult` and `useHookResult` are auto-imported, so a package outside frontend-core can implement a result-returning hook without restating the synchronous-caller pattern that makes a handler's `result.value` readable on the next line.

## [0.47.2] - 2026-08-28

### Patch Changes

- The `referrer` on a page event is now an absolute URL on every page view, not only the first. Within an SPA session it reported the previous route as a bare path, which a destination that classifies referrers reads as malformed rather than as a same-site visit.

- A property edit in the studio updates the preview again. Every edit re-rendered the page variant that `PageRenderer` captured when the preview opened, so nothing on the page moved until a reload.

## [0.47.1] - 2026-08-28

### Patch Changes

- A page with a single variant now fetches its page queries and its variant queries in one request, instead of two round trips in series, so it renders sooner. Pages with several variants are unchanged — a `frontend-core:page-renderer:select-page-variant` handler still reads the resolved page queries before it chooses.

## [0.47.0] - 2026-08-27

### Minor Changes

- **Breaking:** An `/api` or `/.well-known` path that nothing claims now answers with a small plain HTML 404, instead of the project's whole 404 page with its sections and queries.

  The response carries `Cache-Control: public, s-maxage=3600`, so a CDN answers a repeat probe without invoking the function.

  A registered server route and a file in `public/` both still win, so neither needs changing. A `/.well-known/…` path served by a Nuxt page does not: move it to `public/` or to a server route.

### Patch Changes

- A request span adopts an inbound trace context only when nothing upstream opened one. Where an HTTP instrumentation already started a server span — a node deployment shipping to an OTLP endpoint — that span stays the parent, instead of the request being reattached to the remote caller.

## [0.46.0] - 2026-08-27

### Minor Changes

- **Breaking:** tracing on Vercel is now opt-in. A storefront deployed there turned it on automatically, which cost every request a failed span export and two error log lines, because Vercel runs no collector for it to reach. Set `LAIOUTR_OTEL_ENABLED=1` on the project to keep tracing. A build configured with `OTEL_EXPORTER_OTLP_ENDPOINT` is unaffected.

  ```diff
    # Vercel project environment
  + LAIOUTR_OTEL_ENABLED=1
  ```

  A traced request now also joins the trace it arrives in, instead of starting a second, unrelated one. A storefront's own spans therefore sit beside the platform's for that request — on Vercel they were missing from it entirely.

## [0.45.0] - 2026-08-26

### Minor Changes

- Tracing turns itself on for a storefront deployed to Vercel. It previously required `OTEL_EXPORTER_OTLP_ENDPOINT` at build time, which the Vercel path never reads — there the module registers through `@vercel/otel`, which reports spans into the platform's own telemetry context. Spans now reach Vercel's observability view with nothing to configure.

  Every request is recorded. Set `OTEL_TRACES_SAMPLER=traceidratio` and `OTEL_TRACES_SAMPLER_ARG` on the project to record a fraction instead. A build anywhere else is unchanged: without an OTLP endpoint, nothing is installed.

## [0.44.0] - 2026-08-24

### Minor Changes

- OpenTelemetry tracing. A storefront that sets `OTEL_EXPORTER_OTLP_ENDPOINT` at build time exports traces of its server-side work through the standard `OTEL_*` configuration; without it nothing is installed. Queries, links and component resolvers each become spans nested under the Nitro request span, and an upstream API call made while a resolver runs nests under that resolver — so a trace attributes upstream time to the work that caused it.

  **What spans carry.** Attributes are counts and names a backend can group by: how many entities a resolver asked for, a token name, the app a handler comes from. Entity-id lists, link payloads and handler metadata stay in the local dev tree that feeds devtools, because a span over a backend's payload ceiling is dropped whole — which would lose the slowest requests first.

  **Cache behaviour.** Every cache read carries `orchestr.cache.verdict`, which answers whether a warmer cache would have helped: `hit`, `miss`, `partial`, `skip` for a read that never consults the cache, and `uncacheable` for one blocked by a component configured never to cache. Reads against a hosted cache are `CLIENT` spans and in-process ones `INTERNAL`, detected from the mounted unstorage driver rather than configured.

  **Which page.** A server-rendered request tags its span with the page type, market slug and locale, since a product page and a listing page share one wildcard route. A query request tags its root span with the market, the locale and the query names it ran, so a client-side navigation is identifiable too.

  **Richer local traces.** The `orchestr` module option `exportDevAttributes` exports the diagnostic values that otherwise stay in the dev tree. Point it at a local collector only.

## [0.43.1] - 2026-08-24

### Patch Changes

- The analytics identity cookies survive on a hosting platform's shared domain. A storefront served from a host such as `acme.vercel.app` or `acme.pages.dev` scoped `laioutr_vid` and `laioutr_sid` to the platform suffix itself, which a browser rejects as an invalid cookie domain — so neither cookie existed on those hosts and no visitor or session token reached an event. The cookie domain now resolves against the private section of the Public Suffix List, the same view a browser applies.

- A query's configured sorting is now applied. The value stored on the query was dropped while the request was built, so a sorting set in the studio, or returned as `defaultSorting` from a `queryTemplateProvider`, never reached the query handler. It is now sent as the query's `sort`. An `s` URL parameter still takes precedence, so the configured value sets the default order rather than a fixed one. Links are unaffected and continue to resolve their own sorting from the URL.

## [0.43.0] - 2026-08-21

### Minor Changes

- `useSectionContext()` and `useRenderPageContext()` are auto-imported.

  Both contexts were already provided at runtime but reachable only through a deep import path. A block never receives its own id, so the section context is the only stable list identity available to one.

### Patch Changes

- The canonical page types and analytics projectors now register in the browser.

  The plugin that pulled them used a dynamic import with `@vite-ignore` and a template-literal specifier, so Vite left the bare specifier alone and the browser could not resolve it. The failure went into an empty `catch`, so nothing registered and every entity in an analytics payload fell back to its id and address. Page types were unaffected, because they resolve on the server where Node handles the specifier.

  The module now checks at build time whether the package is installed and, if it is, emits a plugin that imports it statically. Vite resolves it and picks the browser or server build by its own export conditions. The package stays optional: a storefront without it simply gets no plugin.

- Development-only switches live under `laioutr.dev`, and a production build discards the whole object rather than each flag on its own.

  ```ts
  export default defineNuxtConfig({
    laioutr: {
      laioutrrc,
      dev: { analyticsDebug: true, consentDebug: true },
    },
  });
  ```

  `consentDebug` is new: a debug CMP that grants every purpose without asking. Playgrounds install no consent management app, so nothing ever grants a purpose and the consent-gated paths never run — no visitor identity, no browser-to-server transports, no delivery to a destination. It reports a decision the visitor never made, so it warns on install.

  `analyticsDebug` keeps logging canonical events through the built-in debug destination, and now only takes effect in dev.

- A page no longer runs a query that only an abandoned field still binds. When a section or block drops a field from its schema, the stored value stays in the project configuration, and that value kept its query alive — so every render fetched data no component reads. A header still holding a cart binding this way cost one upstream request on every page of the storefront.

  A query survives as long as any live field, or an SEO placeholder, still references it. A section or block that no registry knows loses its queries as well, so a component that never renders no longer loads data. Each drop warns once and names the component, the field, and the query token.

- Server code reads the visitor's analytics identity off a request with `readAnalyticsIdentity(event)`, returning the visitor and session tokens the browser is already reporting on its events. A server route or a connector can group its own work into the same visit without minting a second identity. The tokens exist only under the `analytics` consent purpose, so an empty result means the visitor has not granted it.

- The Studio preview no longer fails when the handshake secret is absent from the URL. It authorizes off the embed marker the server mints after validating that secret, so a reload or a client-side navigation inside the frame keeps working, and a storefront opened outside Studio renders normally instead of throwing `No secret provided`.

  The marker stays scoped to one project. A request that presents a project secret the storefront rejects clears the marker and renders the storefront, so pointing Studio at a dev server that belongs to another project no longer drives that server's preview.

  The project secret never reaches client JavaScript now, so it no longer appears in the hydration payload of an embedded page.

## [0.42.0] - 2026-08-19

### Minor Changes

- Add the consent-aware analytics system. `useAnalytics()` returns `{ track, register, unregister }`; `track(Token, payload)` emits a typed event whose token carries its own payload schema. `@laioutr-core/core-types/analytics` provides the token factories and the platform's own `web/*` events, `@laioutr-core/canonical-types/analytics` the `ecommerce/*` commerce vocabulary.

  **Breaking:** the specialized tracking composables are removed.

  ```ts
  // Before
  const { trackAddToCart } = useProductInteraction();
  trackAddToCart(payload);

  // After
  const { track } = useAnalytics();
  track(AddToCart, payload);
  ```

  **Destinations and consent.** Register a recipient with `defineAnalyticsDestination`, declaring what it needs as `consent: { purposes: ['analytics'] }`, or `purposeSets` for OR-of-ANDs. Consent is evaluated per recipient at delivery, never at emission, so one emission fans out to exactly the destinations the visitor allowed. Events emitted before the visitor answers are held and replayed in order once they grant. A destination may instead declare `onDenied` to take denied events with the consent state attached, degrading rather than going silent; such an event counts as delivered and is not replayed on a later grant, and revocation leaves that destination running rather than tearing it down.

  **Payloads.** Payloads may carry orchestr entities directly — `track(AddToCart, { products: [{ entity: product, quantity: 2 }] })` — each projected to a flat wire snapshot at emit time, selected by `entityType`. An entity carrying a slug on its `base` component also gets an absolute `url` on the market's production host. `@laioutr-core/core-types/orchestr` gains `getEntityComponent(entity, Token)` and `getLinkedEntities(entity, LinkToken)`. Every payload schema carries an optional `customFields` bag for site- or vendor-specific data; namespace the keys (`'acme:productLine'`).

  **Collection and extension.** The `v-track-click` and `v-track-impression` directives, plus `useTrackImpression`, `useTrackScrollDepth` and `useTrackVideoProgress`. Ambient page, market, session, consent and experiment context attaches to every event; `useAnalyticsContexts()` adds a provider or overrides one of the platform's own. Three synchronous Nuxt hooks — `:emit` as a veto, `:enrich`, and a per-entity `:project` filter — extend the pipeline, with `augmentProjection` typing a `:project` handler.

  **Server side.** The browser posts batches to `POST /api/frontend/signals`, overridable with `analyticsIngestPath` in the module's public runtime config, which moves the server route too. Every event in a batch is judged on its own, so one malformed or oversized event never costs the batch it rode in on. `subscribeToAnalytics` registers a recipient that must not run in the browser; handlers receive `sentAt` and `receivedAt` alongside the event.

  **Identity.** Visitor and session cookies are minted only under the `analytics` purpose and scoped to the market's registrable domain, so an identity survives a hop between subdomains; on platform hostnames they stay host-only. Inside the Studio preview they are written cross-site and partitioned. Withdrawal deletes both, and a later re-grant mints fresh ones without stitching activity retroactively.

- **Breaking:** a `ConsentAdapter` is four members — `name`, `setup`, `openConsentUi` and an optional `hasDecision` — and the store installs one with `setAdapter`. Upgrade the CMP apps alongside `@laioutr-core/frontend-core`: an adapter written against the old contract no longer installs.

  **Adapter authors.** `init`, `getConsentState`, `onConsentChange`, `destroy` and `isActive` collapse into `setup(report)`: report the visitor's verdict at once and again on every change, and return a cleanup if you need one. It runs synchronously inside the installing plugin, so `useHead` and `useCookie` are available, and throwing from it makes the store warn and drop the adapter. `registerAdapter` plus `activateAdapter` become one synchronous `setAdapter`, which returns the handle that drops the adapter; `deactivateAdapter` is gone.

  ```ts
  // Before
  consent.registerAdapter({
    name: 'my-cmp',
    isActive: true,
    init: () => loadCmp(),
    getConsentState: () => read(),
    onConsentChange: (callback) => cmp.on('change', () => callback(read())),
    destroy: () => cmp.off('change'),
    showConsentOverlay: () => cmp.show(),
    renewConsent: () => cmp.renew(),
  });
  await consent.activateAdapter('my-cmp');

  // After
  const stop = consent.setAdapter({
    name: 'my-cmp',
    setup: (report) => {
      loadCmp();
      report(read());
      cmp.on('change', () => report(read()));
      return () => cmp.off('change');
    },
    openConsentUi: (view) => (view === 'preferences' ? cmp.renew() : cmp.show()),
  });
  ```

  **Storefronts.** One `openConsentUi` replaces both overlay calls, and `adapterName` replaces `activeAdapter`.

  ```ts
  // Before
  consentStore.showConsentOverlay();
  consentStore.renewConsent();

  // After
  consentStore.openConsentUi();
  consentStore.openConsentUi('preferences');
  ```

  `hasDecision()` returns `boolean | undefined` rather than `boolean`. `undefined` means no decision signal exists at all — no adapter, or one that cannot tell — which is not the same as a visitor who answered no. Code that read a falsy result as a refusal has to tell the two apart.

- **Breaking:** consent is reported as processing purposes rather than cookie categories. `ConsentManagementState` and `hasCategoryConsent` are gone; a `ConsentAdapter` reports `Partial<ConsentState>` over `necessary`, `functional`, `analytics`, `advertising` and `personalization`, and owns the mapping from its own vendor's vocabulary. A purpose absent from a report counts as denied.

  ```ts
  // Before — Partial<ConsentManagementState>
  { necessary: true, functional: false, statistics: true, marketing: false, unclassified: false }

  // After — Partial<ConsentState>
  { necessary: true, functional: false, analytics: true, advertising: false, personalization: false }
  ```

  An adapter grants a purpose when any of its own that map to it is granted. A visitor who allowed measurement but refused personalisation is now reported to Google Consent Mode as exactly that, rather than as allowing both ad purposes.

- Every way a link can fail to resolve now has a name. `linkResolver.resolve()` still returns an in-page fallback rather than throwing, but that fallback has one shape — `#<code>?<detail>` — drawn from a closed set, and each carries what identifies the offending link (`#unknown-route?pageId=pdp`, `#missing-required-params?params=brand`). Every failure warns in the same format.

  `linkResolver.resolveOrThrow(link, options?)` is the same resolution for a caller that can act on the failure — an analytics projector, a sitemap writer — throwing `LinkResolutionError` carrying `code` and `details` instead of a fallback string the caller would have to sniff for a leading `#`. Pass `{ withOrigin: true }` for an absolute URL rather than an absolute path; the origin comes from the market's own domain, never from `location`, so an address resolved inside the Studio preview or on a dev host still names the site a visitor would land on. A market with no domain warns and yields the resolved path.

  ```ts
  try {
    return linkResolver.resolveOrThrow(link, { withOrigin: true });
  } catch (error) {
    if (error instanceof LinkResolutionError) return undefined;
    throw error;
  }
  ```

  **Breaking:** `fillParams` returns `undefined` when a required param has no value, instead of filling it with a blank. The blank collapsed into the neighbouring separator — `/:brand/p/:slug` became `/p/shoe`, an address that looked resolvable and was not — so a caller synthesizing params from anywhere other than the current route was quietly producing wrong links. Finite-set defaults (`/:page(a|b)`) and optional params (`:lang?`, `:rest*`) are unaffected; `missingRequiredParams(path, params)` names the ones missing.

  ```ts
  // Before
  const path = fillParams(pagePath, params);

  // After
  const path = fillParams(pagePath, params);
  if (path === undefined) return;
  ```

  Downstream: an hreflang or canonical link whose params cannot be filled is omitted rather than emitted truncated, and a language switcher offers the target domain's homepage rather than a broken path.

- Add `menuTreeAtDepth(items, startLevel)`, auto-imported alongside `buildMenuTree`. It builds the menu tree and then descends `startLevel` levels so the nodes at that depth become the top level — for skipping a synthetic upstream root node (e.g. a Magento "Root" category) so the first business-facing level renders as the top level. `startLevel` `0` (the default) keeps the tree as fetched; it descends only, and a value past the deepest node yields an empty list.

### Patch Changes

- Bound the page endpoint's render cache, which grew without limit and could exhaust a storefront's memory.

  The endpoint memoised every rendered page by page, market and language in a map that was never evicted from. Module scope on a serverless host lives for the whole instance, so the map retained the site's entire page config, materialised per locale, for as long as the process ran. It is now capped.

- The consent store is scoped to the Nuxt app rather than the module, so on the server each request gets its own. It was global to the module, which on a server is global to the process: every concurrent render shared one store, the CMP adapter installed by the first request kept serving all later ones with the cookie ref it captured then, and each subsequent request added another consent listener to it.

## [0.41.0] - 2026-08-11

### Minor Changes

- Markets can be set to `draft`, and a project can name its default market.

  A draft market still serves its own host so it can be checked before launch, but it is excluded
  from hreflang alternates, `og:locale:alternate`, `x-default`, and market switchers, and its pages
  are served with `noindex, nofollow`. `switchMarketUrl` returns `'#market-not-active'` for a draft
  target. Status is read through `RenderMarket.isLinkable` and `isIndexable` rather than the `status`
  member, so a future status changes one mapping instead of every consumer.

  `RcProject.defaultMarketId` replaces the implicit "first market in the configuration" rule for
  `x-default`, the primary route path, the unknown-host fallback, and nuxt-i18n's `defaultLocale`.
  Which market that was depended on the order Cockpit happened to return them in, so a project whose
  primary market did not sort first was pointing `x-default` at the wrong one. Leaving the new field
  unset preserves the previous behaviour. The resolved default is reachable both as
  `RenderI18nConfig.defaultMarket` and as `RenderMarket.isDefault`, so a component holding a single
  market can tell whether it is the default one without reading the whole config.

  **Breaking:** `RenderI18nConfig.markets` now contains only markets that may be linked to. The
  complete list, including drafts, moved to `RenderI18nConfig.allMarkets`. Code that renders a market
  switcher needs no change and starts honouring status automatically; code that needs every configured
  market (routing, host resolution, preview) must switch to `allMarkets`.

  ```ts
  // Before: one list, used for both
  const switcherMarkets = i18nConfig.markets;
  const routableMarkets = i18nConfig.markets;

  // After
  const switcherMarkets = i18nConfig.markets; // linkable only, now status-aware
  const routableMarkets = i18nConfig.allMarkets; // every configured market
  ```

### Patch Changes

- **Breaking:** Local dev hostnames for projects hosted on `*.app.laioutr.tech` drop that suffix instead of folding it into the label. A market on `acme-shop.app.laioutr.tech` is now reachable at `acme-shop.local.laioutr.tech` rather than `acme-shop-app-laioutr-tech.local.laioutr.tech`. The same host drives market resolution and the dev cookie domain, so all three stay in step — update any bookmark or `allowedHosts` entry that named the old form.

  The startup banner no longer prints during `nuxi prepare` and `nuxi typecheck`, only when the app actually boots.

- Switching market or language in the Studio reloads the previewed content

  The preview kept rendering whichever market it was opened with. Switching from German to Dutch —
  or from German to English inside a single market — left the previous menus, product data and
  prices on screen, so the preview showed one market's content under another market's settings.

  Orchestr results are scoped to a market and a language, but the client caches them under a key
  that carries neither. Every query after a switch therefore read as a cache hit and no request was
  ever sent. The cached results are now dropped when the selection changes, and the page refetches
  under the market and language now selected.

  Reselecting the market already being previewed still serves the cache. Storefront rendering is
  unaffected; the change is limited to the Studio preview.

## [0.40.3] - 2026-08-07

### Patch Changes

- `linkResolver.resolve()` no longer drops a link's `query`.

  Every Laioutr page route carries `localizedPaths`, so internal links always resolved through the localized-path branch — which ignored `query` and returned before the vue-router fallback that applied it. A header search resolving `{ type: 'pageType', pageType: ProductSearchPage, query: { q: term } }` landed on `/search` without `?q=`. `reference`, `page` and `pageType` links were affected alike.

  `url` and `anchor` links kept their `query` in the type but dropped it on resolve; they now carry it too. The query is merged into whatever the `href` already has — the link's own `query` wins on a key collision — and always lands before the fragment. A link without a `query` still passes its href through untouched.

  Query strings go through vue-router's `stringifyQuery`, so a resolved link matches what `router.resolve()` would have produced.

## [0.40.2] - 2026-08-06

### Patch Changes

- Session cookies now survive the Cockpit Studio preview. Cart and customer-session cookies are issued with `SameSite=None; Secure; Partitioned` when the request comes from the Studio preview frame, so a cart built in the editor persists across reloads instead of resetting on every request. The preview gets its own cookie partition, keeping it separate from your real session on the same shop in the same browser. Top-level storefront traffic is unaffected and keeps its existing `SameSite` attributes.

  App authors get two new server auto-imports, `setManagedCookie` and `deleteManagedCookie`, which apply this policy. Use them instead of h3's `setCookie` / `deleteCookie` so an app's cookies work inside the preview — and note that deletions must go through `deleteManagedCookie`, since a delete that omits `Partitioned` addresses the wrong cookie jar and silently leaves the cookie in place.

  `Secure` is now derived from the request origin rather than set per connector, which fixes Shopify and Adobe Commerce cookies being dropped by the browser during local development over plain http on a non-loopback hostname.

## [0.40.1] - 2026-08-06

### Patch Changes

- Fix `laioutrrc.json` app config being merged into each app module twice. The config was both assigned to `nuxt.options[<appName>]` and passed to `installModule`, so Nuxt merged it with itself and concatenated every array-valued option. A four-entry Shopify `sortings` list arrived as eight and failed the build with a duplicate-key error.

## [0.40.0] - 2026-08-05

### Minor Changes

- `useConsentStore()` exposes `hasDecision()`, reporting whether the visitor has answered the consent prompt at all. A consent state of "denied" is otherwise indistinguishable from "never asked", which matters wherever that state is passed to a third party applying its own regional default.

  `ConsentAdapter` gains an optional `hasDecision?()`. The Cookiebot and CCM19 apps implement it, each reporting a saved refusal as a decision rather than as silence. An adapter that omits it always reports `false`, so a refusal its visitor made is indistinguishable from an unanswered prompt, and consumers forwarding consent to a third party will withhold that refusal rather than pass it on. Granted consent is unaffected — a grant cannot arise from silence.

## [0.39.0] - 2026-08-04

### Minor Changes

- Add a `laioutr://` resource locator for addressing a single field inside a project's configuration tree.

  `@laioutr-core/core-types/locator` exports `formatLocator`/`parseLocator` plus the supporting types (`StudioLocator`, `LaioutrLocator`, `StudioContainerKind`, `LocatorPathStep`, `StudioLocatorView`, `LocatorParseResult`) and the `STUDIO_CONTAINER_KINDS` constant. A locator names a namespace (`studio` is the only one today), a container (`pageVariant`, `section`, `sectionRef`, `globalSection`, or `block`) by id, a path of object-key or array-item-by-id steps into its props, and optional view coordinates (`locale`, `market`, `ref`) — for example `laioutr://studio/block/blk_C3/slides[itm_E5]/heading?locale=de`.

  Both directions also handle a relative form that omits the `laioutr://studio/` base: `formatLocator(loc, { relative: 'studio' })` emits it and `parseLocator(input, { relative: 'studio' })` accepts it. Without that option `parseLocator` takes absolute input only — a body with no scheme names no namespace, so the caller has to say which one it means. `parseLocator` never throws: it returns `{ ok: true, value } | { ok: false, error }` for every input, including an unsupported namespace, malformed percent-encoding, or empty path segments.

## [0.38.3] - 2026-08-03

### Patch Changes

- Stop the reflect endpoint from serving a previous deployment's section and block
  catalog. Its cached reflection is now keyed by build id, so a redeploy is a cache
  miss instead of inheriting whatever the last build left behind, and two frontends
  sharing one Redis no longer overwrite each other's entry. Cached entries expire
  after 12 hours.

  Previously the cache entry outlived the deployment that wrote it: a frontend whose
  cache driver is Redis could hand Studio the old build's component definitions,
  templates, page types and style tokens after a deploy, and a failed SSR trigger
  would keep re-persisting that entry rather than refreshing it.

## [0.38.2] - 2026-07-31

### Patch Changes

- **Breaking:** Stop installing `@nuxtjs/robots`. `robots.txt`, the `X-Robots-Tag` header and the
  route-rule `robots` value now come from the `@laioutr/app-essentials-seo` app —
  install it to keep them, and configure them through its app config instead of
  `nuxt.options.robots`.

  A frontend with neither that app nor its own `@nuxtjs/robots` install serves no
  `/robots.txt` (a 404 tells crawlers to crawl everything, which is what the previous
  default content said), and any `robots` key in `nuxt.config` or in a route rule is
  silently inert.

  Page-level `robots` meta tags are unaffected — they come from the page variant's SEO
  settings, not from the module.

## [0.38.1] - 2026-07-30

### Patch Changes

- Add `aiDisclosure` to `Media`, recording whether an asset was fully AI-generated
  (`'generated'`) or altered by generative AI (`'modified'`). Available on images,
  videos and audio; a video's `poster` and an audio's `cover` carry their own value
  independently of the parent.

  Media-library providers and component resolvers may set it from an authoritative
  backend signal, and should omit it otherwise: absent means no disclosure is known,
  not that the asset is human-made. An unrecognised value fails the canonical `Media`
  parse, so the item is dropped with a server-side warning.

  The `<Media>` component does not render the field.

## [0.38.0] - 2026-07-29

### Minor Changes

- Fill hreflang alternates, `og:locale:alternate`, `x-default` and the locale switcher with each locale's own route params instead of the current locale's.

  On a page whose slug is translated per locale, the alternate URLs and the locale-switch target previously reused the current locale's params — pointing at URLs that do not exist in the target locale. Where the page type's `pageIndex` registration implements `locate` and reports a complete per-locale map, each locale now gets its own slug, and locales the page does not exist in are omitted from the alternates rather than guessed at.

  Omission follows only from that complete map. A `locate` that resolves just the locale it was called in omits the map entirely, and its pages keep filling every alternate from the current locale's params — a partial map cannot distinguish "no page in this locale" from "did not look", so nothing is dropped on its word.

  The lookup runs alongside the page queries and is bounded by a 2s SSR budget. If it breaches, that render falls back to the previous behaviour — every alternate filled from the current locale's params — while the request completes and warms the server cache, so the next render is correct. Page types whose connector provides no `locate` are unchanged, as are single-language projects and pages without dynamic params — neither performs a lookup.

- Add the `pageIndex` orchestr handler kind — one registration per page type that owns that page type's whole page-space.

  `defineOrchestr.pageIndex({ for, label?, batchSize?, list, search?, count?, locate?, cache?, order? })`:

  - `list` walks the whole page-space in stable order, returning one `PageIndexEntry` per concrete page (`{ params, subject?, meta }`) as an array or async iterable; the new `paginate()` helper turns a cursor-paged platform API into one. It is called with `batchSize` — how many entries the platform serves in a single request, declared once on the registration and defaulting to 100 — and never with a bound, so a walk always caches a complete enumeration.
  - `search` answers a search term with a relevance-ordered top-N, receiving the `term` plus a `take` already clamped to `batchSize`. It is optional: without it a page type still answers search terms, because the runner scans the first 1000 enumerated entries and matches them on title and route params. Implementing `search` buys relevance ordering and coverage past that scan rather than the capability itself.
  - `count` supplies a cheap total for chunked sitemaps and picker totals; consumers degrade when it is absent.
  - `locate` is a point lookup returning `PageIndexLocateResult` (`{ subject?, meta?, locales? }`) — a page's route params in every locale it exists in, plus the located page's metadata in the locale the lookup was made in. `locales` carries a deliberate distinction: present, it is the **complete** set, and a locale missing from it means the page has no counterpart there, so consumers drop that alternate rather than guess a URL. Absent, it means the connector resolved only the locale it was called in, and consumers fall back to that locale's params. A registration that can answer for one locale must omit `locales` rather than return a single-key map, which would assert absence for every locale it never looked up.
  - `cache` tunes the enumerate, search and locate tiers independently; walks are cached in cursor-page chunks with stale-while-revalidate and a subject tag index.
  - `order` breaks ties between registrations, higher wins.

  Every handler receives the resolved `clientEnv`, so a connector scopes its platform reads to the active market with `clientEnv.market.id` — the same value the runner keys its caches by.

  Consumer surface is auto-imported server utils: `listPages()` enumerates a page type in stable order and `searchPages()` returns a relevance-ordered top-N, both as a `PageIndexEntryStream` (`for await`, `.toArray()`); `countPages()` returns a page type's cheap total; `locatePage()` performs the point lookup; and `invalidateEntity()` drops cached chunks referencing an entity.

  The `page-index/list` and `page-index/locate` endpoints serve these to editor clients under the secret-protected `/api/laioutr/` namespace. `locate` is also served ungated at `POST /api/orchestr/page-index/locate`, which the frontend itself calls to resolve a page's per-locale slugs — that lookup runs during client-side navigation as well as SSR, so it can never hold the project secret, and it discloses only the route params the rendered hreflang tags publish anyway. Reverse proxies or edge rules that restrict the app's API paths must allow it. The `page-index/list` endpoint validates each enumerated entry on its own and drops the ones that fail with a warning, so a single malformed entry costs one page rather than the whole enumeration. Reflection gains a `pageIndex` map keyed by page-type token: a key means the type is enumerable, `locate` marks the point-lookup capability, and `label`/`appLabel`/`logoUrl` carry the providing app's identity for editor pickers.

  `PageIndexEntry`, `PageIndexLocateResult`, `ReflectedPageIndex` and the endpoint request/response schemas are exported from `@laioutr-core/core-types/orchestr`; `PageSubjectRef` from `@laioutr-core/core-types/common`.

  Page types without a registration behave exactly as before — an empty stream and one warning. Providers are never required to implement this.

- **Breaking:** Type the `clientEnv` field of the `query-templates` and `page-index` request schemas as `WireClientEnv` rather than `unknown`.

  **Breaking:** `WireClientEnv` now lives in `@laioutr-core/core-types/orchestr`, alongside the request schemas that carry it, and is no longer exported from `@laioutr-core/orchestr`. A handler for the `orchestr:client-env:modify` hook takes it from there instead:

  ```ts
  // before
  import type { WireClientEnv } from '#orchestr/types';

  // after
  import type { WireClientEnv } from '@laioutr-core/core-types/orchestr';
  ```

  The resolved `ClientEnv` that handlers receive is unaffected and stays in `@laioutr-core/orchestr`.

  Editor clients build the wire payload by hand. While it was `unknown`, any object satisfied the type — and because every field of `WireClientEnv` is optional, a misspelled key such as `marketid` for `marketId` also passed validation, so the request resolved against the default market with no error anywhere. Such a key is now a compile error at the call site, and a request carrying a malformed `clientEnv` is rejected with `400` naming the offending path instead of failing further in as a `500`.

## [0.37.1] - 2026-07-25

### Patch Changes

- `ClientEnv` now includes a `domain` field — the market domain (host, path, language) the current request resolved to. Read it for the request's canonical host instead of assuming `market.defaultDomain`.

  The i18n config check now warns when two domains in the same market use the same language, which makes the resolved domain ambiguous — give them region-qualified locales (e.g. `de-DE` vs `de-AT`).

- Force `noindex, nofollow` on content-preview page renders. Preview URLs serve unpublished, secret-gated content and carry the preview token in the URL, so they must never be indexed. `PageRenderer` now overrides the page's configured `robots` (and any `page-head:resolve` hook) whenever a request carries a preview token — whether preview is pending, active, or rejected.

- Consent-store consumers registered via `onConsentChange` now receive updates. The store mutated its state ref in place while watching it without `deep`, so the watcher never fired and consumers reacting to consent changes were never notified. Consent updates now reassign the state, triggering the watcher.

## [0.37.0] - 2026-07-23

### Minor Changes

- Add content preview: a CMS editor opening a storefront URL with `?preview_token=<token>` now sees unpublished content, server-rendered, instead of the published page.

  The token is verified server-side against the project's `previewToken` with a timing-safe compare, and the verdict is what reaches connectors as `clientEnv.isPreview`. A wrong token renders published content and never throws. Any response rendered for a presented token — granted or rejected — is sent as `private, no-store`, which keeps it out of a _shared_ cache such as a CDN or reverse proxy.

  New auto-imported composable:

  ```ts
  const { enabled, status, state } = useContentPreview();
  // status: 'off' | 'pending' | 'active' | 'rejected'
  // enabled: true only once the server has verified the token — safe for `v-if`
  // enabled is writable, so `enabled.value = false` still exits preview
  ```

  Two new hooks:

  - `frontend-core:content-preview:resolve-token` — a bail hook over the token source. Set `result.value` to drive preview from a cookie or request header instead of the query parameter. Handlers must be synchronous and registered from a plugin with `enforce: 'pre'`.
  - `frontend-core:content-preview:changed` — fires after a preview transition with the new `enabled` value. frontend-core already refreshes Nuxt data and the orchestr store; use this to invalidate your own caches.

  Adds `POST /api/frontend/preview-verify`, an unauthenticated endpoint that answers `{ granted: boolean }` for a presented token. It is a UI hint only — authorization for real data is the gate that runs on every orchestr request regardless.

  Media-library requests (Cockpit's asset browser) now run with the project's default market and language instead of a placeholder `{ locale: 'en', currency: '' }`. Providers that relied on the empty currency triggering their own fallback will now receive the default market's real currency. Media requests are never preview.

- Add the content-preview token to the two contracts that carry it.

  `RcProject.laioutr.previewToken?: string` is the project's content-preview token, read from `laioutrrc` by every deployed frontend. It is separate from `projectSecretKey` and separately rotatable, because it is pasted into CMS preview-URL templates. It reaches a frontend at deploy time, so rotating it in Cockpit has no effect until the project redeploys.

  `EditorChildProps.previewToken?: string` lets Cockpit push the token to the Studio iframe when an editor turns content preview on. Absent or `undefined` means preview is off.

## [0.36.0] - 2026-07-20

### Minor Changes

- **Breaking:** The `ai` metadata on section and block definitions is now a typed `AiComponentMetadata` object with exactly two optional fields — `description` (agent-facing facts that don't fit the picker-facing `studio.description`) and `examples` (a worked slot/block composition for complex multi-block sections). The previous free-form `{ label, description }` shape, the co-located `ai-descriptions/*.md` files, and the `aiDescription()` helper are removed. An absent `ai` object is the normal state: `studio.description` plus the field/slot schema carry the load for agents, and all built-in section/block descriptions have been enriched with the facts that previously lived in `ai` metadata. Prescriptive guidance fields (`useWhen`, `avoidWhen`, `constraints`, `neverWith`, `pairsWellWith`, `typicallyFollowedBy`, `supports`, …) are gone — evals showed they measurably degrade agent page composition.

  ```ts
  // before
  ai: { label: 'Button', description: aiDescription('BlockButton') }

  // after — most definitions:
  // (no ai key at all; put facts in studio.description)

  // after — only where a fact doesn't fit the picker text or an assembly is non-obvious:
  ai: {
    description: 'Currently a progress display only — it does not yet fetch the next batch.',
    examples: 'gallery slot: BlockProductMediaGallery; content column: BasicInfo, PriceInfo, CartButton in on-page order.',
  }
  ```

- Add the `DateTime` common value type — a timezone-qualified ISO 8601 instant (`z.iso.datetime({ offset: true })`), completing the temporal set next to `CalendarDate`, `Time`, and `Duration`.

- Add optional `studio.package`, `studio.kit`, and top-level `ai` metadata to section and block definitions.

## [0.35.1] - 2026-07-14

### Patch Changes

- Fix legacy media-library providers being omitted from Cockpit by registering their v2 provider and descriptor with the correct registry arguments.

## [0.35.0] - 2026-07-14

### Minor Changes

- **Breaking:** Media libraries are now connected as an Orchestr integration facet. A connector declares static capabilities (search, tags, folders, sorts, upload transfer) and uses opaque-cursor pagination, explicit type/tag filtering, optional folder navigation, and proxied or staged upload with per-file results. Define one on the app's Orchestr builder instead of the standalone factory:

  ```ts
  // Before
  export default defineMediaLibraryProvider({ name, label, iconSrc, list, upload });

  // After
  export default defineShopify.mediaLibrary({
    capabilities: { search: true, folders: false, sorts, upload: { transfer: 'staged' } },
    list,
    createUploadTargets,
    finalizeUploads,
  });
  ```

  `defineMediaLibraryProvider()` still works as a **deprecated shim** — existing connectors keep registering without a rewrite, in a degraded mode (no folders, no staged upload, no declared sorts). `ProjectFrontendContext.mediaLibraries` now carries descriptors `{ id, label, iconSrc, capabilities }`.

  The Shopify connector uploads via staged targets and blocks until each file is `READY` before returning it (one failed file no longer sinks the batch). The Shopware connector gains folder browsing over the real media-folder tree.

  This frontend-core version is the threshold for the Cockpit `mediaLibraryV2` capability gate; the Cockpit media picker is updated separately to speak the new contract.

  Folder browsing is folded into the single `list` method: `MediaListResult.folders` carries the
  queried location's subfolders on the first (cursorless) page; the separate `browseFolders`
  method and `media-folders` route are removed. Every media source now carries an optional
  `origin` (`{ libraryId, externalId? }`), stamped by the `.mediaLibrary()` wrapper, which also
  validates all adapter output at the trust boundary (canonical Zod parse, URL-scheme guard —
  including nested poster/cover images — capability/response agreement) and logs a server-side
  warning for every dropped item. Browse items may carry a transient `status`
  (`processing`/`failed`) surfaced in the picker grid.

  Media-library handlers now receive the per-request context built by the app's `extendRequest`
  initwares as their second argument — `list(query, ctx)` — so adapters use the initware-provided
  clients instead of constructing their own. `MediaQuery` gains `scope: 'folder' | 'all'` to
  distinguish a whole-library search from browsing the root level (on Shopware, root holds only
  unfiled assets), and both bundled adapters now honor `MediaQuery.type` server-side.

- Add the `@laioutr-app/cms` media-library connector and the `RcProject.config.cdn`
  container it reads. The connector implements the shipped media-library interface
  against `apps/cdn-api`: cursor browse with folders, staged upload, and baseURL-free
  Cloudflare providers (image + video poster) on the per-project delivery host.
  `RcCoreConfig` gains an optional `cdn: { key, deliveryHost }` member (client-stripped
  via the existing `config` sanitisation).

- Video sources now support a `focalPoint`, mirroring image sources. The built-in `MediaVideo` renderer applies it as `object-position` (per viewport, with `center center` as the fallback) so the important region stays in frame when the video is cropped by `object-fit: cover`.

## [0.34.0]

### Changed

- **Breaking:** Media libraries are now connected as an Orchestr integration facet. A connector is declared with `defineX.mediaLibrary(...)` on the app's Orchestr builder instead of the standalone `defineMediaLibraryProvider` factory. Identity (`id`, `label`, `iconSrc`) is derived from the builder's `.meta()`; the connector declares static `capabilities` (search, tags, folders, sorts, upload transfer) and its handlers receive the app's per-request `ctx` as a second argument. Browsing moves to opaque-cursor pagination (`MediaQuery` → `MediaListResult`) with folders folded into `list`, an explicit `type` filter, and a browse-time `status`; upload gains a staged (direct browser→backend) path alongside proxied, both returning per-file results. `ProjectFrontendContext.mediaLibraries` now carries `{ id, label, iconSrc, capabilities }` descriptors. See [Media and Media Library](/frontend/features/media).
- Every `Media` source gained an optional `origin` (`{ libraryId, externalId? }`) recording the producing library and its stable asset id. It is stamped automatically when an asset is picked from a media library, is management-plane only (the renderer never reads it), and is additive — media stored before it existed remain valid. See [Media](/frontend/api-reference/common-types/media#source-origin).

### Deprecated

- `defineMediaLibraryProvider(...)` is deprecated in favour of `defineX.mediaLibrary(...)`. It keeps working as a compatibility shim so existing connectors register without a rewrite, in a degraded mode (no folder navigation, no staged upload, no declared sorts, no server-side type filtering), and logs a one-time warning at registration.

## [0.33.1] - 2026-07-06

### Patch Changes

- `content_alignment` field values that fall outside the field's axis-derived set are now healed when resolving render props, instead of passing through. A value already in the set is unchanged. When a field's `axis` was changed after the value was stored, the stored value is projected onto the new axis rather than discarded:

  - **Restrict** (`both` → single axis): the matching component is kept — `top-left` renders as `top` on a vertical field, `left` on a horizontal field.
  - **Widen** (single axis → `both`): the value is paired with a neutral `center` for the missing axis — `top` becomes `top-center`, `left` becomes `center-left`.

  Only a value with no analog on the new axis (an axis swap, e.g. `top` on a horizontal field) or a malformed value (e.g. `diagonal`) clamps to the field's fallback alignment (`center` / `center-center`). Previously any out-of-range value was discarded and replaced with the fallback, silently losing alignment intent the stored value still carried.

## [0.32.1] - 2026-06-30

### Patch Changes

- Resolve SEO title/description/robots placeholders against a setup-time snapshot of the page's queries instead of the live, route-reactive query map. `useSeoMeta`'s getters are evaluated during SSR head serialization — after render and outside Nuxt's async context — so reading the live map there rebuilt every query's wire request for nothing (the wire request is only a result-lookup key). The head now reads a stable snapshot; sections keep the live map so client-side filter/sort/pagination still re-fetch.

## [0.31.0]

### Added

- **Frontend Core**: Pages now render referenced global sections. A referenced global section is dereferenced into the page, its queries are merged into the page's query set, and its configuration is wired through at render time — so a section shared across pages renders consistently wherever it is referenced.
- **Core Types**: `CalendarDate` value type — an ISO `YYYY-MM-DD` calendar date (no time, no timezone), exported from `@laioutr-core/core-types/common`. Use it for whole-day values such as a location's opening/reopening date.

### Changed

- **Core Types**: Aligned `RcGlobalSection` slots and queries to `RcDictionary`, and added an optional `studio.description`.

## [0.30.3]

### Added

- **Frontend Core**: Render pipeline now supports `RcPropValueEntityProperty`. Seeds are gathered, query paths are resolved via the new shared `resolveEntityPath` helper, and resolved values are coerced through `coerceFieldValue` — so e.g. a string URL bound to a media field becomes a `Media` object. The dynamic-string render branch now also routes through `resolveEntityPath`, unifying the two query-bound paths.
- **Frontend Core**: Reflect endpoint now exposes `installedApps: Record<string, AppRuntimeMeta>` — every `registerLaioutrApp` caller (including frontend-core itself) keyed by name, with its `version` and `pageWrapper`. Backed by a new server-only virtual file `#laioutr/installed-apps`, populated lazily from `laioutrAppRegistry.getAllMetas()` so apps registered later in module setup are still captured.
- **Frontend Core**: `frontend-core:link-resolver:resolve` is now a filter hook. It runs after a link is resolved, with `result.value` pre-seeded with the resolved URL or path. Handlers receive the resolved value and may transform it (e.g. append query params) for any link type, and the value is threaded across multiple handlers. Existing handlers that overwrite `result.value` keep working unchanged.
- **Core Types**: `RcPropValueEntityProperty` for query-bound prop values — a new variant on the `RcPropValue` union that lets a single prop read its value from a property of a query-result entity (e.g. `{ type: 'entity-property', queryId: 'q1', path: ['components', 'base', 'image'] }`). The composite `path` uses the same `components.*` / `links.*` form as string-template references.
- **Core Types**: `installedApps: Record<string, AppRuntimeMeta>` on `ProjectFrontendContext` — apps registered in the deployed frontend via `registerLaioutrApp` (including frontend-core itself). Used by the cockpit to gate features that require a specific framework/app version.

### Changed

- **Frontend Core**: `rcPropValueToRender` now treats unknown `RcPropValue.type` values as "no value" (returns `undefined`) and emits a deduplicated `console.warn`, instead of leaking the raw value object to downstream renderers. Lets newer studio configs degrade gracefully on older frontend-core deployments rather than crashing.
- **Core Types**: Lifted `RenderQueryReference.queryPath` from `string` to `string[]` and added an `entity-property` variant to the `RenderQueryReference` and `RenderQueryLoadSpecSeed` unions (internal render-pipeline types, consumed only by `@laioutr-core/frontend-core`).

### Fixed

- **Frontend Core**: `frontend-core:link-resolver:*` and `frontend-core:page-renderer:select-page-variant` hooks now actually take effect — handler-set `result.value` is read synchronously. Previously the result was read before Nuxt's deferred handlers ran, so every registered handler's output was silently dropped.
- **Core Types**: Fixed silent registry eviction in `applyZodFix` that caused id-less reflection output (e.g. `MediaImage`, `MoneyAmount`, `Link`) on Vercel-deployed Nuxt apps. `applyZodFix` previously evicted the existing registry entry when a schema with the same id was registered a second time; in the dual-bundle case (server bundle + `@vercel/nft`-traced copy of `@laioutr-core/core-types`) this left `zodToJSONSchema` unable to find the schema's metadata, so reflection inlined canonical schemas without an `id` or `$ref` and Studio consumers misclassified Media/Money/Link properties as plain `object`. New behavior: merge the new meta into the existing entry and store the merged record against both schema instances. HMR additive edits to `description`/`title`/`examples` still take effect; removing a meta field requires a dev-server restart (rare).

## [0.30.2]

### Added

- **Frontend Core**: URL redirects configured for the project are now honored at runtime. Visiting a redirect source path — exact match or `:param` pattern — sends the user to the configured target, with `isPermanent: true` returning 301 and `isPermanent: false` returning 302. Works for direct hits, hard reloads, and SPA navigations via `<NuxtLink>` or `router.push`, including on storefronts that define a custom `core/404` page. Query strings are preserved; targets can be absolute URLs for external redirects.

## [0.30.1]

### Added

- **Frontend Core**: New `laioutr:beforeModuleRegister` Nuxt hook fires before the ui-kit module registers each upstream module, with `{ name, key, options }`. Consumers can mutate `options` to override defaults applied by `registerModule`.
- **Common Types**: `Media` gained an `audio` variant. `MediaAudio` carries `sources: MediaSourceAudio[]`, an optional `cover` (album art / podcast cover), and optional `tracks`. The new `MediaTextTrack` type backs timed text tracks (subtitles, captions, chapters) for both audio and video, and `MediaVideo` now accepts `tracks` plus a `streaming` delivery format (`progressive | hls | dash`). Studio `media` fields can restrict to audio with `allowedTypes: ['audio']`.

### Changed

- **Common Types** (breaking): `MediaVideo.preview` was renamed to `MediaVideo.poster`, matching the HTML `<video poster>` attribute. Rename the field on every `MediaVideo` you construct or read.
- **Common Types** (breaking): the `Media` union now includes `MediaAudio`, so `media.type` can be `'audio'`. Exhaustive `switch (media.type)` blocks without a `default` branch must add an `'audio'` case.

### Fixed

- **Frontend Core**: Section `slots` prop now retains structural typing of block props at consumer call sites. The previous wrapper used deep `SimplifyDeep`, which past a certain schema depth tripped TypeScript's 50-level instantiation limit and surfaced as `TS2589: Type instantiation is excessively deep and possibly infinite` in sections that mapped over their slot blocks. Bounded `Simplify` is now applied at the slot-map / block / `props` boundaries. Sections that previously needed an `as unknown as ReadonlyArray<{ props: Record<string, any> }>` cast on `props.slots.*` can drop the cast and access `block.props.<field>` with full type inference. No runtime or API change.

## [0.30.0]

### Added

- **Common Types**: Studio field and fieldset definitions accept an optional `if: SchemaCondition` — a JSON expression (typed via `@laioutr/expression`) that hides the control in the Studio sidebar when it evaluates to a falsy value. The stored value is kept and still passed to your component at render time; only the sidebar control disappears. Example: `if: ['==', ['get', 'background'], 'custom']`.

## [0.29.0]

### Added

- **Frontend Core**: 8 missing discriminated event types added to `tracking.types.ts` — `RemoveFromCart`, `AddToWishlist`, `RemoveFromWishlist`, `ViewCart`, `AddShippingInfo`, `AddPaymentInfo`, `Login`, `SignUp`. Trackers in `trackingActions.ts` now construct the correct types instead of falling through to mismatched ones (e.g. `ViewItem` for `ADD_TO_WISHLIST`), which previously broke the `Analytics` discriminated union silently.
- **Frontend Core**: Re-exported the `DefinitionToProps` type from `#frontend/types` so consumers can derive prop types from a section/block definition without reaching into internal paths.

### Changed

- **Core Types** (breaking): Updated `Media`, `Swatch`, and `coerceFieldValue` to align with the surface-tone type changes in the UI family (`BackgroundBrightness` → `SurfaceTone`). Consumers reading these types should treat the colour-mode field as `'light' | 'dark' | 'bright'`.

### Fixed

- **Frontend Core**: Reordered the `undefined` check in `validateI18nConfig` to happen before indexing `market.domains`. `FieldDefinitionToProp` generic constraint widened from `StudioFieldDefinition` to `BaseFieldDefinitionBase` so the type-parameter chain is consistent with `FieldDefinitionToType` and `FindFieldWithName`.

### Removed

- **Frontend Core**: Removed the unused `InvisibleBlock` component. It had no source consumers — only auto-generated `.nuxt/components.d.ts` references that regenerate on the next build. Its placeholder UI was leftover from an earlier editor experiment and was not used anywhere in the runtime tree.

## [0.28.15]

### Changed

- **Core Types**: Use `z.object({ ...base.shape, ... })` instead of `base.extend({ ... })` for schema composition so the JSDoc zod-meta plugin resolves field descriptions correctly.

## [0.28.14]

### Changed

- **Core Types**: Wired `urlAlias` and `isRoot` end-to-end from RC page config through the orchestr store to client-side URL generation. Refactored `QueryParams` so `isRoot` is the single source of truth for root-level URL params — callers no longer need to pass an empty prefix.

### Fixed

- **Frontend Core**: Fixed `RemoteRender` not caching page data across navigations, preventing redundant data fetches when returning to a previously visited page.

## [0.28.13]

### Fixed

- **Frontend Core**: Fixed `PageRenderer` crashing when the Nuxt instance is unavailable by removing the hook registration guard safely.
- **Frontend Core**: Fixed the page-variant selection hook in `PageRenderer` not correctly resolving the selected variant in all cases.
- **Frontend Core**: Fixed incorrect port displayed in the CLI startup banner.

## [0.28.12]

### Added

- **Frontend Core**: New Nuxt hook for page-variant selection, allowing apps to intercept and override the active page variant during rendering.

## [0.28.11]

### Added

- **Orchestr**: Exported `OrchestrBuilder` types so apps can re-export their builders with correct TypeScript types.

## [0.28.10]

### Added

- **Frontend Core**: Cross-locale redirect middleware that redirects users to the correct locale URL on entry.
- **Frontend Core**: Shared hreflang link utility with fixes for missing `x-default` path prefix.
- **Frontend Core**: Longest-prefix domain matching for multi-market domain resolution.
- **Frontend Core**: Warning logs for host-sharing conflicts and unknown market/locale fallbacks.

### Fixed

- **Frontend Core**: Fixed SSR protocol detection in `linkResolver` to correctly generate absolute URLs.
- **Frontend Core**: Language fallback in `buildI18nConfig` now resolves correctly when a locale has no explicit configuration.

## [0.28.9]

### Fixed

- **Frontend Core**: Fixed duplicate section templates in Studio by switching the template registry from an array to a Map, preventing re-registration on repeated SSR renders.
- **Frontend Core**: Wired mock style tokens into the reflect API so the Studio receives color and icon data instead of empty objects.
- **Frontend Core**: Fixed `useRoute()` returning stale route data in Studio preview. The preview now emits `page:finish` after each navigation to keep `useRoute()` current.
- **Kit**: Fixed `useRoute()` returning stale route data in studio preview. In preview mode there is no `<NuxtPage>`, so the `page:finish` hook that syncs Nuxt's internal route ref never fired. The preview now emits `page:finish` after each navigation to keep `useRoute()` current.

## [0.28.8]

### Fixed

- **Frontend Core**: Fixed `useRoute()` in Studio preview mode.

## [0.28.6]

### Fixed

- **Frontend Core**: Fixed reflect API returning 503 on Vercel by using `globalThis` as the data transport between the SSR plugin and API handler. Adds a persistent cache fallback for cold starts, a dedicated lightweight SSR trigger route (`/_laioutr/reflect`), and improved error logging.

## [0.28.5]

### Fixed

- **Frontend Core**: Fixed "chain is not iterable" crash when no markets are configured by adding the missing `localeChain` to the fallback language object.

## [0.28.4]

### Fixed

- **Frontend Core**: Inlined core-types into Nitro bundle for Vercel compatibility.

## [0.28.3]

### Fixed

- **Frontend Core**: Fixed reflect API route for Vercel deployment.

## [0.28.2]

### Fixed

- **Core Types**: Replaced wildcard package exports with static exports to fix Vercel builds.

## [0.28.1]

### Fixed

- **Frontend Core**: Fixed Orchestr import path.

## [0.28.0]

### Added

- **Frontend Core**: **Field-value coercion** — automatic conversion between field types (text→media, text→link, text→number, number→text).
- **Frontend Core**: Shadow `nuxt-i18n` composables for seamless multi-market integration.
- **Frontend Core**: Route aliases for market domains in Studio preview mode.
- **Frontend Core**: Send proper error 404 responses on not-found pages.
- **Core Types**: Enforce field translatability in Studio `setStaticProp`.
- **Core Types**: Enable JSON Schema meta and replace `zodAs` with `z.ZodType`.
- **Core Types**: Split field definitions into studio and system categories.
- **Core Types**: Make `RcPage.path` optionally non-localized for pages that don't need per-locale paths.
- **Core Types**: Multi-market render types: `RenderLanguage`, `RenderMarket`, `RenderI18nConfig`, plus `localizedPaths` and `marketIds` on `MetaPage`.

### Changed

- **Frontend Core**: Removed `ALL_LOCALES` wildcard in favor of explicit locale codes throughout the frontend codebase.
- **Frontend Core**: Improved route resolution during navigation.
- **Core Types** (breaking): Removed the `ALL_LOCALES` (`'*'`) wildcard. The `localeChain` no longer includes `'*'` as a tail element, and `normalizeLocalizedPaths` no longer prefers the `'*'` key as fallback. All localized values must use concrete BCP 47 locale codes.
- Updated Orchestr, Kit and Core Types to `0.28.0`.

### Fixed

- **Frontend Core**: Correct locale-switching behavior in Studio preview.
- **Frontend Core**: Do not assume no-prefix for default-domain in markets.

## [0.27.3]

### Added

- **Frontend Core**: **Multi-market i18n support** using nuxt-i18n:
  - `buildRoutes` with alias generation and collision detection for localized paths.
  - `resolveMarketFromRequest` for host- and path-based market resolution.
  - `buildI18nConfig` transform and `validateI18nConfig` (dangling ref and collision detection).
  - Utilities: `fillParams`, `toDevHost`, `getExonym`.
  - Chain-based `unlocalize` and `resolvePagePath`.
  - Core Types: Render i18n types (RenderLanguage, RenderMarket, RenderI18nConfig, localizedPaths, marketIds).

### Changed

- **Orchestr**: Migrated from async iterable to ChunkStreamer on the server for streaming.

## [0.27.2]

### Added

- Frontend Core: Added a Cockpit link to the CLI banner so developers can jump directly from the dev server to the corresponding project in Cockpit.

### Changed

- Updated Orchestr, Kit and Core Types to `0.27.2`.

## [0.27.1]

### Changed

- Frontend Core: Improved types for tracking integrations and added the missing vue-router connection for tracking.
- Updated Orchestr, Kit and Core Types to `0.27.1`.

## [0.27.0]

### Added

- **Core Types**: `createEntityComponentTokenFactory` helper.

### Changed

- Orchestr: Queries now respect all query aliases on navigation, ensuring correct query reuse when navigating between pages.
- Frontend Core: Updated dependencies to the `0.27.0` release line (Orchestr, Core Types, Kit).

## [0.26.1]

### Changed

- Frontend Core: Consent adapter quality-of-life improvements (easier integration and better ergonomics for consent adapters).
- Updated Orchestr, Kit and Core Types to `0.26.1`.

## [0.26.0]

### Added

- Frontend Core: Respect `queryReference.link` while resolving query fields so linked queries behave correctly.
- **Core Types**: JSON field type.

### Changed

- Orchestr: Removed input from links and allowed passing entities from links, making link handlers more flexible.
- **Core Types**: Implemented the most common types as proper TypeScript types.
- Updated Core Types and related dependencies to `0.26.0`.

## [0.25.0]

### Added

- **Core Types**: Optional `description` field on `pageTypeToken`.
- **Core Types**: `WellKnownComponentTag` value `'Blog'`.

### Changed

- Frontend Core & Orchestr: Dependency updates to align with Core Types `0.25.0` and internal improvements.

## [0.24.0]

### Changed

- Frontend Core & Orchestr: Dependency updates around Core Types `0.24.0` with internal refinements.
- **Core Types**: Separated `core-types` from the `canonical-types` package.

## [0.23.1]

### Added

- Frontend Core: Added a CLI banner to improve the developer experience when starting the frontend.

### Changed

- Updated Orchestr, Canonical Types and Kit to `0.19.1` / `0.23.1`.

## [0.23.0]

### Added

- Frontend Core: Respect default query limit coming from `RcQueryLoadSpec`, so frontends honour query default limits defined in RC.

### Changed

- Orchestr: Added a `path` property to error chunks and improved default query limit handling and `shouldLoad` behaviour in query handlers.
- Updated Canonical Types and Kit to match the new query behaviours.

## [0.22.2]

### Added

- Frontend Core: Allowed the link resolver to handle string links, making it easier to work with plain URLs in link fields.

### Changed

- Orchestr & Canonical Types: Internal updates around `0.20.0` / `0.18.0`.

## [0.22.1]

### Fixed

- Frontend Core: Links with references are now case-insensitive to their `type`, preventing subtle bugs when reference types differ only in casing.

## [0.22.0]

### Added

- Frontend Core: Properly implemented the link resolver and moved core page-type registration to a plugin so page types are registered consistently.

### Changed

- Orchestr & Canonical Types: Updated to support the improved link resolver and page-type handling.

## [0.21.1]

### Changed

- Frontend Core & Orchestr: Dependency updates around error handling and tracing to `0.19.0` / `0.16.0`.

## [0.21.0]

### Added

- Frontend Core: Exported i18n formatters so projects can reuse Laioutr’s measurement and money formatting utilities.

### Changed

- Orchestr: Added missing client-side action hooks and `passthrough.require`, improved tracing and component-cache behaviour.

## [0.20.6] – [0.20.1]

### Changed

- Frontend Core & Orchestr: Series of dependency and cache-related improvements (passthrough caching, component cache, cache-key fixes, and Dev-only LRU cache for orchestr-store).

## [0.20.0]

### Added

- Frontend Core: Added `projectSlug` to the frontend-core config and a provisional link-resolver that later evolved into the current link resolver feature.

### Changed

- Orchestr: Introduced a cache-clear API endpoint, the ability to pass components directly from query handlers, and improved passthrough storage by token-string.

## [0.19.x – 0.18.x]

### Added

- Frontend Core: Implemented dynamic-string references in string props and support for queries in array-items and object fields.
- Orchestr: Introduced the initial caching mechanism, stable hashing for the orchestr Pinia store, remote `QueryTemplates`, and basic request tracing / summary support.

### Changed

- Frontend Core & Orchestr: Multiple dependency updates around Canonical Types, Kit and Logger to support the new query/template/caching features.

## [0.17.x – 0.14.x]

### Added

- Frontend Core: Implemented remote `QueryTemplates`, added a catch-all page, and improved Studio refresh compatibility.
- Orchestr: Added support for remote `QueryTemplates`, `extendRequest`, preview flags in `clientEnv`, and better template provider reflection.

### Changed

- Frontend Core & Orchestr: Several internal refactors, type-guard moves, and dependency upgrades to align with Canonical Types and Kit.

## [0.13.0 and earlier]

### Added

- Initial public versions of **Frontend Core** and **Orchestr**, including:\n  - Base page/section rendering pipeline.\n  - Early section definitions and demo setup.\n  - First integration of media library handling and documentation generation from canonical types.\n  - Migration of base components to the UI Kit.\n  - Shopify demo and early ecommerce flows.\n
- **Kit**: Media Library upload handling, and improved documentation generation from canonical-types.

### Changed

- Iterative improvements to configuration, query handling, and orchestr integration as the frontend product matured towards its current architecture.
