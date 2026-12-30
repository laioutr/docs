---
title: Platform Dependencies
description: Nuxt modules and their versions that the Laioutr platform installs. Check this list before adding dependencies to your custom app.
seo:
  title: Platform Dependencies
  description: Nuxt modules and their versions that the Laioutr platform installs. Check this list before adding dependencies to your…
sitemap:
  loc: /apps/app-development/platform-dependencies
  lastmod: 2026-12-25
  changefreq: monthly
  priority: 1.0
docsSync:
  verified: 2026-12-25
  commit: ae514bbcbe14
  sources:
    - packages/frontend-core/package.json
    - packages/frontend-core/src/module.ts
    - packages/orchestr/package.json
    - packages/orchestr/src/module.ts
    - pnpm-workspace.yaml
  entries:
    - frontend-core@0.98.0#frontendcore-declares-nuxt-3162-vueusecore-1310
    - frontend-core@0.99.0#breaking-frontendcore-no-longer-installs-vueusenuxt
    - frontend-core@0.99.0#nuxtjsi18n-moves-to-956-nuxtimage-to-1112-and
    - frontend-core@0.101.0#breaking-orchestr-and-frontendcore-no-longer-install-pinia-o
    - orchestr@0.101.0#breaking-orchestr-and-frontendcore-no-longer-install-pinia-o

---

When you build a custom app, the Laioutr platform already installs several Nuxt modules into the project. If your app needs one of these modules, you can use it directly without adding it as a dependency. If your app depends on a specific version range, check the table below to confirm compatibility.

The platform runs on **Nuxt 3.16.2**.

::caution
Nuxt can only load one version of any given module. If your app installs `@nuxt/image` while frontend-core already registered `@nuxt/image@1.x`, Nuxt silently skips the second registration. But if your app's `node_modules` resolves a different major version (e.g. `@nuxt/image@2.x`), the version that loads first wins and every other app in the project gets that version instead of the one it expects. The `@nuxt/image` 2.x API is not backwards-compatible with 1.x, so other Laioutr apps will break at runtime.

Do not install your own version of any module in the tables below. If you need a feature from a newer release, coordinate with the platform team first.
::

## Installed by Frontend Core

These modules are installed by `@laioutr-core/frontend-core`, which is present in every Laioutr project:

| Module | Version |
|---|---|
| `@nuxt/image` | 1.11.2 |
| `@nuxtjs/i18n` | 9.5.6 |

### VueUse functions are not auto-imported

::warning
**Breaking in 0.99.0.** Frontend Core no longer installs `@vueuse/nuxt`. A storefront or app that called a function of `@vueuse/core` or `@vueuse/router` without importing it must now import it.
::

Up to version 0.98.0, `@vueuse/nuxt` made the functions of `@vueuse/core` and `@vueuse/router` available in every component without an import. From 0.99.0 on, import each function where you use it:

```ts
// Before
const now = useNow();

// After
import { useNow } from '@vueuse/core';
const now = useNow();
```

`@vueuse/core` is still installed in every project, see [Other runtime libraries](#other-runtime-libraries). Frontend Core does not install `@vueuse/router` any more. If your app imports from it, add it to your own `package.json`.

### Pinia is no longer installed

::warning
**Breaking in 0.101.0.** Frontend Core and Orchestr no longer install Pinia or Pinia Colada. An app or storefront that uses Pinia itself must now install it.
::

Up to version 0.100.1, every Laioutr project had `@pinia/nuxt` and `@pinia/colada-nuxt`. If your app defines or reads a Pinia store, add `pinia` and `@pinia/nuxt` to the `dependencies` of its own `package.json`, and declare the module as a dependency of your app's module:

```ts [src/module.ts]
import { defineNuxtModule } from '@nuxt/kit';

export default defineNuxtModule({
  moduleDependencies: {
    '@pinia/nuxt': {},
  },
});
```

Declare it for every build, not only when `nuxt.options._prepare` is set. The Nuxt config of a project that Laioutr builds is generated, so your app cannot rely on an entry there.

Laioutr Core 0.x runs Nuxt 3.16.2, which does not know `moduleDependencies`. There, install the module in the `setup` of your app's module, on every build:

```ts [src/module.ts]
import { defineNuxtModule, installModule } from '@nuxt/kit';

export default defineNuxtModule({
  async setup() {
    await installModule('@pinia/nuxt');
  },
});
```

In a playground, or in a storefront whose Nuxt config you maintain yourself, you can list the module instead:

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  // Before: Frontend Core installed @pinia/nuxt
  // modules: ['@laioutr-core/frontend-core', myAppModule],

  // After
  modules: ['@pinia/nuxt', '@laioutr-core/frontend-core', myAppModule],
});
```

The last versions the platform installed were `pinia` 3.0.2 and `@pinia/nuxt` 0.11.0. If your playground lists `@pinia/nuxt` only for its devtools tab, remove the entry instead.

The composables of Orchestr do not need Pinia. See [Actions](/frontend/orchestr/actions#deprecated-composables) for what changed when they moved off Pinia Colada.

## Installed by the UI packages

Projects that use the Laioutr UI kit (most projects) get these additional modules through `@laioutr-core/ui-kit` and `@laioutr-core/ui`:

| Module | Version |
|---|---|
| `@nuxt/fonts` | 0.10.3 |
| `@nuxt/icon` | 1.15.0 |
| `@nuxtjs/color-mode` | 3.5.2 |
| `@unocss/nuxt` | 66.2.3 |
| `nuxt-swiper` | 1.2.2 (pinned to 1.x intentionally) |

## Other runtime libraries

The Nuxt modules above pull in these libraries, so they are available at runtime in every Laioutr project:

| Package | Version |
|---|---|
| `@vueuse/core` | 13.1.0 |
| `zod` | 3.25.61 |

If your app imports one of these directly, you still need to declare it in your own `package.json` so TypeScript can resolve the types. Add it as a `dependency` (like the App Starter does with `zod`) or as a `devDependency` if you only use it in the playground.

## Peer dependencies of Frontend Core

Since version 0.98.0, `@laioutr-core/frontend-core` declares the toolchain it is built with as peer dependencies:

| Package | Version |
|---|---|
| `nuxt` | 3.16.2 |
| `@vueuse/core` | 13.1.0 |
| `typescript` | ^5.7.2 |

When a project installs another version of one of them, pnpm warns, and npm refuses to install unless `legacy-peer-deps` is set. Under pnpm, frontend-core uses the project's own `@vueuse/core`. Versions 0.98.0 to 0.100.1 also declared `pinia`.

## Structuring your `package.json`

The [App Starter](https://github.com/laioutr/app-starter) shows the recommended pattern for declaring dependencies:

**`peerDependencies`** for core platform packages your app runs against. These are resolved from the project that installs your app:

```json
{
  "peerDependencies": {
    "@laioutr-core/canonical-types": ">=0.22.13",
    "@laioutr-core/core-types": ">=0.28.8",
    "@laioutr-core/frontend-core": ">=0.28.8"
  }
}
```

**`dependencies`** for packages your app bundles itself (build tools, schema libraries):

```json
{
  "dependencies": {
    "@nuxt/kit": "3.16.2",
    "zod": "3.25.61"
  }
}
```

**`devDependencies`** for Nuxt modules and libraries that your playground needs but the platform already provides in real projects. Without these, pnpm may not hoist the packages correctly for local development:

```json
{
  "devDependencies": {
    "nuxt": "3.16.2",
    "@vueuse/core": "13.1.0"
  }
}
```

::tip
The devDependencies above mirror the platform versions so your playground behaves the same as a real project. Keep these versions in sync when the platform updates.
::
