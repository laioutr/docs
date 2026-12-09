---
title: Session Drivers
description: How to build a Laioutr app that brings the storefront's login by implementing the SessionDriver contract from frontend-core, so every part of the storefront reads the same user session.
seo:
  title: Session Drivers
  description: How to build a Laioutr app that brings the storefront's login by implementing the SessionDriver contract from frontend-core, so every part of the storefront reads the same user session.
sitemap:
  loc: /apps/app-development/session-drivers
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/frontend-core/src/runtime/server/imports/sealedCookie.ts
    - packages/frontend-core/src/runtime/server/imports/sealedCookie.test.ts
    - packages/frontend-core/src/runtime/server/lib/session/sessionCookie.ts
    - packages/frontend-core/src/runtime/server/lib/oidc/types.ts
    - packages/frontend-core/src/runtime/server/imports/oidcSession.ts
    - packages/frontend-core/src/runtime/server/lib/session/driverRegistry.ts
    - packages/core-types/src/rc/RcCoreConfig.ts
  entries:
    - frontend-core@0.91.0#for-connector-apps-isactivesessiondriver-name-tells-a-dri
    - frontend-core@0.91.0#an-oidc-driver-from-configuration-defineoidcsessiondriver
    - frontend-core@0.91.0#rccoreconfig-session-driver-names-the-storefront-session
    - frontend-core@0.90.0#server-getusersession-endsession-and-completelogin-are-se
---

::since-version{version="0.90.0" packages="@laioutr-core/frontend-core" changelog="frontend"}
::

## What you are building

A **session driver** connects the storefront's [user session](/frontend/features/user-session) to a login provider: an identity provider, or the customer accounts of a commerce platform. [Shopify](/apps/app-docs/shopify#customer-session) is the first driver. Build one when your project signs visitors in somewhere else.

frontend-core owns everything around the driver, so the driver stays small:

- the routes `GET /api/frontend/session`, `GET /api/frontend/session/login` and `POST /api/frontend/session/end`;
- `getUserSession(event)` on the server and `useUserSession()` in the browser;
- the rules that keep a visitor's session out of shared caches;
- the presence cookie, the return to the page a login started on, the session hooks and the analytics identity.

The driver owns the provider's side: its tokens, its cookies, its login page and its logout page.

A storefront has one session, so it runs one driver:

1. `config.session.driver` in the project's `laioutrrc.json` names the driver's package, and that driver runs, whatever its `order`. `false` runs none: the storefront behaves as with no driver installed. A merchant sets it on the Cockpit's Data providers page, tab **Customer login**.
2. A named package that brings no driver runs none, and the build log warns.
3. With nothing named, the driver with the highest `order` runs. Of several with the same `order`, the one whose module is set up first runs, and the build log warns.

Give your driver an `order` below 0 when your app sits in shops whose login is another app's, as Customr does with `-1`.

Scaffold the module from the [App Starter](/apps/app-development/app-starter).

## The contract

Import the types from `@laioutr-core/frontend-core/runtime`, as types only. `defineSessionDriver`, `completeLogin`, `endSession`, `isActiveSessionDriver`, `markVisitorResponse`, `markSessionPresent` and `SESSION_REFRESH_LEAD_MS` are server auto-imports.

```ts
import type { ClientEnv } from '@laioutr-core/orchestr/types';
import type { H3Event } from 'h3';

export interface SessionSubject {
  id: string;
  email?: string;
  displayName?: string;
  /** Flat primitives only. */
  claims?: Record<string, string | number | boolean>;
}

export interface ResolvedIdentity {
  /** The only part that reaches the browser. */
  subject: SessionSubject;
  /** Server-only. */
  serverClaims?: Record<string, unknown>;
  /** Server-only. When the provider's credential expires, in epoch milliseconds. */
  expiresAt?: number;
}

export type LoginOutcome = { kind: 'redirect'; url: string } | { kind: 'failed'; error: Error };
export type LogoutOutcome = { kind: 'ended' } | { kind: 'redirect'; url: string };
export type EndReason = 'user' | 'expired' | 'revoked';

export interface StartLoginInput {
  /** A same-origin path, already checked. */
  returnTo: string;
  /** The market, language and storefront domain the login started on. Never a preview. */
  clientEnv: ClientEnv;
  /** `login`: the visitor signs in again, even with a live session at the provider. */
  prompt?: 'login';
}

export interface SessionDriver {
  name: string;
  entry: 'redirect';
  resolve(event: H3Event, options: { refresh: boolean }): Promise<ResolvedIdentity | null>;
  startLogin(event: H3Event, input: StartLoginInput): Promise<LoginOutcome>;
  end(event: H3Event, input: { reason: EndReason; returnTo?: string }): Promise<LogoutOutcome>;
}
```

`entry: 'redirect'` is the only kind of login today: the visitor signs in on the provider's own page.

## A driver

```ts [src/runtime/server/session/driver.ts]
import type { SessionDriver } from '@laioutr-core/frontend-core/runtime';
import { authorizeUrl, clearTokens, logoutUrl, readTokens, refreshTokens, writeLoginState } from '../provider';

export default defineSessionDriver({
  name: '@acme/app-login',
  entry: 'redirect',

  async resolve(event, { refresh }) {
    const tokens = readTokens(event);
    if (!tokens) return null;
    const due = tokens.expiresAt <= Date.now() + SESSION_REFRESH_LEAD_MS;
    if (!(refresh && due)) {
      if (tokens.expiresAt > Date.now()) return { subject: tokens.subject, expiresAt: tokens.expiresAt };
      // Only the session route may refresh: it can still set the cookies a refresh writes.
      throw new Error('the session needs a refresh to be read');
    }
    const fresh = await refreshTokens(event, tokens);
    return fresh ? { subject: fresh.subject, expiresAt: fresh.expiresAt } : null;
  },

  async startLogin(event, { clientEnv }) {
    const state = writeLoginState(event);
    const redirectUri = `https://${clientEnv.domain.host}/api/app-login/callback`;
    return { kind: 'redirect', url: authorizeUrl({ state, locale: clientEnv.language.code, redirectUri }) };
  },

  async end(event, { reason }) {
    const tokens = readTokens(event);
    clearTokens(event);
    if (reason !== 'user' || !tokens?.idToken) return { kind: 'ended' };
    return { kind: 'redirect', url: logoutUrl(tokens.idToken) };
  },
});
```

### `resolve`

- Answer `null` only when you know that nobody is signed in.
- **Throw when you cannot tell**: the provider did not answer, or the session needs a refresh while `refresh` is `false`. The session is then `unknown`, never `anonymous`, so an outage does not sign anyone out.
- `refresh` is `true` only on the session route, where the response can still set the cookies a refresh writes. Every other caller reads without a refresh.
- Return `expiresAt`. The browser asks for the session again `SESSION_REFRESH_LEAD_MS` (one minute) before it. With `refresh: true`, refresh a credential that expires within that minute, so the browser is never handed one about to lapse. `SESSION_REFRESH_LEAD_MS` is a server auto-import.
- Only `subject` reaches the browser. Put what server code needs, and the browser must not see, in `serverClaims`.

### `startLogin`

frontend-core calls it from `GET /api/frontend/session/login`. Before the call it records the page the login started on, so your driver does not handle `returnTo`.

- Build your callback URL from `clientEnv.domain.host`, so the visitor returns to the domain they started on.
- Show the provider's login page in `clientEnv.language`. Where the provider brands its login page per market, pass it `clientEnv.market`.
- Bind the callback to this browser yourself, with a `state` value in a short-lived cookie (login CSRF), and a `nonce` where the provider issues ID tokens (replay).
- Pass `prompt: 'login'` on to the provider: a privacy request asks with it for a fresh sign-in.
- Return `{ kind: 'failed', error }`, or throw, when no login can start. frontend-core then sends the visitor back to their page, and `useUserSession().error` reports `login-failed`.

### `end`

frontend-core calls it only through `endSession`, never directly.

- Delete your own cookies, and only those. Another app that keeps state for the session cleans it up in the `frontend-core:session:end` hook.
- For `reason: 'user'`, return a redirect to the provider's logout page when the provider's session must end too. `useUserSession().logout()` then sends the browser there. `returnTo` is the page of this storefront the visitor returns to afterwards, already checked; send it to the provider where it can bring the visitor back, and ignore it where it cannot.- Return `{ kind: 'ended' }` when you cannot end the provider's session, for example when your driver no longer holds the token its logout needs. The visitor is then signed out on the storefront only, and the page reloads. Do not send the browser to a provider page that answers with an error.

## The callback route

The provider sends the browser back to a route of your app. Put it under `/api/app-<name>/`, as [Coding Standards](/apps/app-development/coding-standards) describes.

```ts [src/runtime/server/routes/callback.ts]
import { exchangeCode } from '../provider';

export default defineEventHandler(async (event) => {
  // This response sets one visitor's cookies, so no shared cache may store it.
  markVisitorResponse(event);
  try {
    const identity = await exchangeCode(event, getQuery(event));
    return completeLogin(event, { identity, method: 'oauth' });
  } catch (error) {
    return completeLogin(event, { failed: error instanceof Error ? error : new Error(String(error)) });
  }
});
```

`completeLogin` establishes the session for this request, fires `frontend-core:session:begin` and sends the browser back to the page the login started on. On the next session answer, the browser fires `frontend-core:session:signed-in` once.

Give the route a rule that turns every shared cache off, so a broad `isr` or `swr` rule of the project cannot store it:

```ts [src/module.ts]
import { defu } from 'defu';

nuxt.options.routeRules = defu({ '/api/app-login/callback': { cache: false, swr: false, isr: false } }, nuxt.options.routeRules);
```

## Ending a dead session

Every path of your app that finds the provider's session dead calls `endSession`: the provider refused a refresh, or rejected a token.

```ts
await endSession(event, { reason: 'expired', subject });
```

`endSession` fires `frontend-core:session:end`, calls your `end`, removes the presence cookie and leaves the request `anonymous`. On a response that a shared cache may store, it only warns, and the next request of that visitor ends the session.

## Registering the driver

```ts [src/module.ts]
import type {} from '@laioutr-core/frontend-core';
import { createResolver, defineNuxtModule } from '@nuxt/kit';

export default defineNuxtModule({
  setup(options, nuxt) {
    const { resolve } = createResolver(import.meta.url);
    nuxt.hook('laioutr:session-driver:register', ({ drivers }) => {
      drivers.push({
        name: '@acme/app-login',
        path: resolve('./runtime/server/session/driver'),
        accountUrl: 'https://login.acme.example/account',
        order: -1,
      });
    });
  },
});
```

- `name` is your package name. The session reports it as the driver.
- `accountUrl` is optional. It becomes `useUserSession().accountHref`, so it must be the same for every visitor. A URL, or a page-type link such as `{ type: 'pageType', pageType: 'acme/account' }` for an account page of the storefront, which `accountHref` resolves in the visitor's language.
- `order` is optional, 0 by default. With no driver named in the project, the highest runs.
- The type import makes the hook known to TypeScript.
- Declare `"provides": { "userSession": {} }` in your `laioutr.manifest.json`, so the Cockpit offers your app on the **Customer login** tab.

## While another driver runs the session

::since-version{version="0.91.0" packages="@laioutr-core/frontend-core" changelog="frontend"}
::

Your app may be installed while another app's driver runs the session, or while the project turned it off. Your own login code then must not end, mark or complete a session that is not yours:

```ts
if (!isActiveSessionDriver('@acme/app-login')) return;
await endSession(event, { reason: 'expired', subject });
```

Guard every call of `endSession`, `markSessionPresent` and `completeLogin` in your app this way, and fail a login your app's own actions would start.

## A driver for an OpenID Connect provider

::since-version{version="0.91.0" packages="@laioutr-core/frontend-core" changelog="frontend"}
::

For a provider that speaks OpenID Connect, `defineOidcSessionDriver` gives the whole driver from configuration: the authorization code flow with PKCE, the issuer check of RFC 9207, a refresh on the server, the sign-out at the provider with the return page, and the visitor's identity sealed to the refresh token, so no request needs the provider to name the visitor.

```ts [src/runtime/server/session/oidc.ts]
export const acmeOidc = defineOidcSessionDriver({
  name: '@acme/app-login',
  // The client for this request's storefront, or null where your app offers no sign-in. Throw while it cannot be learnt
  // now, so an outage keeps the session.
  client: async () => ({
    issuer: 'https://login.acme.example',
    clientId: 'storefront',
    authorizationEndpoint: 'https://login.acme.example/authorize',
    tokenEndpoint: 'https://login.acme.example/token',
    revocationEndpoint: 'https://login.acme.example/revoke',
    endSessionEndpoint: 'https://login.acme.example/logout',
    authentication: clientSecretBasic('storefront', useRuntimeConfig().acmeLogin.clientSecret),
    sealSecret: useRuntimeConfig().acmeLogin.clientSecret,
  }),
  scope: 'openid email',
  cookies: {
    access: '__Host-acme_access',
    refresh: '__Host-acme_refresh',
    idToken: '__Host-acme_id',
    handshake: '__Host-acme_sign_in',
    identity: '__Host-acme_session',
  },
  paths: { callback: '/api/app-acme-login/callback', signedOut: '/api/app-acme-login/signed-out' },
  sessionSeconds: 30 * 86_400,
  identityOf: async ({ idTokenClaims, accessToken }) => {
    // A repair brings no ID token: the provider's userinfo endpoint names the holder of the access token.
    const claims =
      idTokenClaims ??
      (await $fetch<Record<string, unknown>>('https://login.acme.example/userinfo', {
        headers: { authorization: `Bearer ${accessToken}` },
      }));
    if (typeof claims.sub !== 'string' || claims.sub === '') throw new Error('The provider named no subject.');
    return { id: claims.sub, ...(typeof claims.email === 'string' && { email: claims.email }) };
  },
});
```

- Default-export `acmeOidc.driver` from the file you register, and mount `acmeOidc.callbackHandler` and `acmeOidc.signedOutHandler` at the two paths. Register both paths with the provider: the callback as the redirect URI, the signed-out route as the post-logout redirect URI.
- `identityOf` names the visitor: at the callback with the ID token's checked claims, and with `idTokenClaims: null` to repair a session whose sealed identity is missing. A repair has no claims, so read the visitor with `accessToken`, as the example does. Throw when the provider names nobody. Never build an `id` from a missing claim: every visitor without one would become the same subject. A throw leaves the session `unknown`, or fails the login at the callback.
- Your own server code reads the token with `acmeOidc.accessToken(event)`. It refreshes only on a visitor request whose response has not started; elsewhere it answers the token while it is valid and throws `OidcRefreshNotAllowedError` once it has expired. While the provider cannot be reached, it answers a token that is still valid and throws once none is, so your code never takes a signed-in visitor for a guest.
- Call `acmeOidc.notePresence(event)` from your app's orchestr initware (`extendRequest`), so a session from before your driver gets its presence cookie. The initware runs before an orchestr answer streams. A `beforeResponse` hook does not run for a streamed answer, so it misses the requests a page makes.
- The toolkit leaves another driver's session alone by itself: its callback completes no login while it is not the active driver.

## Sealed cookies

Keep the provider's state your driver needs in a cookie the browser can neither read nor change. `writeSealedCookie` and `readSealedCookie` are server auto-imports.

```ts [src/runtime/server/session/identity.ts]
import type { SessionSubject } from '@laioutr-core/frontend-core/runtime';
import type { H3Event } from 'h3';

const seal = { secret: useRuntimeConfig().acmeLogin.clientSecret, info: '@acme/app-login session 1' };

export const writeIdentity = (event: H3Event, subject: SessionSubject) =>
  writeSealedCookie(event, '__Host-acme_session', subject, { ...seal, maxAge: 30 * 86_400 });

export const readIdentity = (event: H3Event) => readSealedCookie<SessionSubject>(event, '__Host-acme_session', seal);
```

- `writeSealedCookie(event, name, value, { secret, info, maxAge, httpOnly })` writes `value` as JSON, encrypted with AES-256-GCM under a key derived from `secret` and `info`. The cookie is `HttpOnly` unless you pass `httpOnly: false`, `SameSite=Lax`, on the path `/`, and lives `maxAge` seconds.
- `secret` is key material your app already holds, such as the client secret, and never reaches the browser. `info` names the purpose, so a seal written for one cookie never opens as another.
- It answers `false` and writes nothing on a response a shared cache may store, for an empty `secret`, and for a sealed value above 3,800 bytes. Call `markVisitorResponse(event)` first on a route of your own.
- `readSealedCookie(event, name, { secret, info })` answers the value, or `undefined` for a cookie that is missing, damaged, or sealed with another `secret` or `info`. It never throws.

## Sessions from before your driver

The browser asks for the session only when the `laioutr_session_hint` cookie is present. A visitor who signed in before your app became a driver has no such cookie. When your app finds such a session on a visitor request, call `markSessionPresent(event)`. From the next page load on, the visitor is signed in.
