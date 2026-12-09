---
title: Theming
description: The laioutr UI Kit uses a sophisticated variable architecture to handle themes. By leveraging Figma Variables, you can change the entire visual identity of your project from colors to typography, with just a few clicks.
seo:
  title: Theming
  description: The laioutr UI Kit uses a sophisticated variable architecture to handle themes. By leveraging Figma Variables, you can…
sitemap:
  loc: /laioutr-ui/getting-started/theming
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui-app/src/module.ts
    - packages/ui-app/laioutr.manifest.json
    - packages/ui-app/src/runtime/app/components/UiAppWrapper.vue
    - packages/ui-kit/src/module.ts
    - packages/ui-kit/src/modules/fonts.ts
    - packages/ui-kit/src/modules/fonts.test.ts
    - apps/cockpit/src/plugins/appsettings/README.md
  entries:
    - "@laioutr-app/ui@2.35.0#the-theme-the-theme-switcher-fonts-image-delivery-and-the"
    - "@laioutr-app/ui@2.21.0#web-fonts-are-configurable-set-fonts-on-the-laioutr"
    - "@laioutr-core/ui-kit@2.21.1#fontsdefaultssubsets-now-takes-effect-setting-it-previo"

---

## How Themes Work

Themes are managed within the Local Variables of the Core UI Kit. To ensure maximum flexibility and reduced maintenance, our theme variables use aliasing (linking variables to other variables).

## Smart Color & Text Linking

Certain variables, such as color / text, are dynamically linked to other theme variables.

- Example: If you set a specific brand color as your "Accent" in the theme settings, the corresponding text color variable automatically updates to ensure contrast and readability.
- Benefit: You only ever need to use one variable (e.g., color / text / accent) in your designs; the system handles the logic of which specific shade is displayed based on your active theme.

## Color System & Logic

Our color system is built on a scale of 12 steps, ensuring consistency across different hues. All colors are available in four variants: Solid, Alpha, Dark Solid, and Dark Alpha.

## The 12-Step Scale

To maintain a harmonious UI, we follow a standardized numbering logic for all color scales:

::card
Subtle tints for section backgrounds or card fills.

#title
**1 – 3 Pale Backgrounds**
::

::card
Backgrounds for buttons, toggles, and hover states.

#title
3 - 5 Interactive Elements
::

::card
Lines, strokes, and UI dividers.

#title
6 - 8 Borders & Separators
::

::card
The core brand/functional color.

#title
9 - 10 Solid Colors
::

::card
High-contrast shades for readability.

#title
11 - 12 Accessible Text
::

**Note:** Standard White is strictly defined as #FFFFFF across the entire system.

## Color Groups

::card-group
  :::card
  Neutral scales where step 12 represents main black. Designed for **white text** overlays at **step 9**.

  #title
  Greys
  :::

  :::card
  Standard theme colors designed for **white text** overlays at **step 9**. Ideal for primary accents, Success, or Error states.

  #title
  Normal Colors
  :::

  :::card
  High-vibrancy/Neon colors designed for black text overlays at step 9

  #title
  Bright Colors
  :::

  :::card
  Specific White and Black Alpha (transparency) scales for modals and overlays.

  #title
  Overlays
  :::
::

**Dark Mode:** Every color group includes a built-in dark mode equivalent that triggers automatically when the mode is switched.

## Customizing Themes

You have total control over the "Look & Feel" of your project. There are two ways to customize your theme in the Figma UI Kit:

1. Quick Swap (Base Theme) - If you want to change the primary brand color quickly, you can simply swap the color values in the Base Theme Variables. This is the fastest way to align the kit with a brand's primary color palette.
2. Full Specification (Detailed Variables) - For more complex brand identities, you can go "full spec." By editing the Detailed Theme Variables, you can fine-tune specific font families, font weights, individual background shades, and specific border radii. This allows for deep customization while keeping the underlying component logic intact.

## Choosing the theme of a storefront

A storefront picks its theme through the `@laioutr-app/ui` module:

- `theme` is the ID of the theme the storefront uses. `laioutr`, `classic`, `tech` and `sunny` are built in, and an app may add a theme of its own under another ID. Without a value, the storefront uses `laioutr`.
- `withThemeSwitcher` shows visitors a switcher between every available theme and loads the styles of all of them. Off (the default), only the chosen theme's styles load.

### Per environment in the Cockpit

::since-version{version="2.35.0" packages="@laioutr-app/ui" changelog="ui"}
::

You can set the theme, the theme switcher and the fonts for each environment in the Cockpit instead of in `nuxt.config.ts`. Open the environment's **Package Management** and choose **Configure** on the Laioutr UI row: the **Theme** section holds all three settings. Saved values reach the storefront with the environment's next deployment. See [Configuration](/cockpit/features/configuration) for how app settings work.

### Fonts

::since-version{version="2.21.0" packages="@laioutr-app/ui" changelog="ui"}
::

Set `fonts` on the `@laioutr-app/ui` module to reach the whole [`@nuxt/fonts`](https://fonts.nuxt.com/) configuration: `families`, `defaults`, `providers` and `preload`.

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  '@laioutr-app/ui': {
    fonts: { families: [{ name: 'Open Sans', preload: true }] },
  },
});
```

- A value you set replaces the default, arrays included. Without your own `defaults.weights`, the UI Kit loads weights 400, 500, 600 and 700.
- `false` skips `@nuxt/fonts`, for a storefront that ships its own `@font-face` rules.
- Fonts are served as woff2 only. A provider's legacy `woff` files carry no `unicode-range` and would otherwise win the cascade, so a modern browser would download them in place of the smaller woff2 files.

To keep only the character subsets your storefront needs, list them in `defaults.subsets`. Every other subset a provider returns stays out of the stylesheet, so a stray character, such as an invisible direction mark from a consent banner, no longer pulls in a whole subset.

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  '@laioutr-app/ui': {
    fonts: { defaults: { subsets: ['latin'] } },
  },
});
```

The UI Kit recognizes `latin`, `latin-ext`, `cyrillic`, `cyrillic-ext`, `greek`, `greek-ext`, `vietnamese`, `hebrew`, `arabic`, `devanagari`, `thai`, `symbols` and `math`. An unknown name is ignored, and a list with no known name keeps every subset. A font face that declares no `unicode-range` always stays, because it covers every character.
