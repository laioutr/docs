---
title: Swiper Chrome
description: Composition that pairs a text group with Swiper-chrome controls (navigation, scrollbar, action buttons).
playground:
  name: SwiperChrome
  base: ui-kit-molecules-swiperchrome
  defaultStory: default
  height: 460px
seo:
  title: Swiper Chrome
  description: Text and Swiper-chrome composition.
sitemap:
  loc: /laioutr-ui/cms/slider/swiper-chrome
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui-kit/src/runtime/app/components/SwiperChrome/SwiperChrome.vue
    - packages/ui-kit/src/runtime/app/components/CommonSwiper/CommonSwiper.ts
    - packages/ui-kit/src/runtime/app/components/CommonSwiper/CommonSwiperEager.ts
  entries:
    - "@laioutr-core/ui-kit@2.22.0#commonswiper-now-hydrates-once-it-comes-near-the-viewport-"
    - "@laioutr-core/ui-kit@2.23.1#swiperchrome-renders-a-root-element-around-its-swiper-so-"
---

## Overview

`SwiperChrome` is the composition that pairs a text group (caption, heading, subline, plus text size and alignment) with Swiper-chrome controls: navigation position, scrollbar and navigation toggles, and action buttons. It renders its own `CommonSwiper` internally, so slides go directly into the default slot and the Swiper config is passed via the `swiper-config` prop.

## Key Business & UX Benefits

- Gives every slider an editorial header, lifting the perceived quality of content rows from "carousel" to "curated".
- Configurable navigation position and toggles let designers tune the chrome per section without writing per-slider code.
- Caption, heading, and subline pair with action buttons to drive readers from a rotation into a deeper landing page.
- One chrome composition wraps any `CommonSwiper`, removing the drift that creeps in when each slider styles its own header.

## Feature List

::features
---
items:
  - "Pairs a text group (caption, heading, subline, plus size and alignment) with Swiper-chrome controls in one composition"
  - "Configurable navigation position plus scrollbar and navigation toggles tune the chrome per section"
  - "Action buttons inside the chrome drive readers from a rotation into a deeper landing page"
  - "Renders its own CommonSwiper internally; slides go in the default slot and Swiper config flows through swiper-config"
  - "Removes the drift that creeps in when each slider styles its own header"
---
::

## Hydration

The `CommonSwiper` inside `SwiperChrome` hydrates once it comes within 400px of the viewport, not during the first hydration pass of the page. A slider further down the page does not start Swiper on load. The server-rendered markup is the same, so the slider looks the same before it hydrates, but it does not answer arrows, bullets or autoplay until then.

That markup only looks right when the slider sets its slide width in CSS. Swiper writes the width it computes as an inline style when it starts, and `swiper/css` falls back to `width: 100%`. A slider that shows more than one slide at a time and leaves the width to Swiper shows one full-width slide until it hydrates.

A component that renders `CommonSwiper` itself and needs it to hydrate with the rest of the page imports `CommonSwiperEager` from `#ui-kit/components/CommonSwiper/CommonSwiperEager` instead.

## Root element

`SwiperChrome` renders a `div` with the class `swiper-chrome-root` around its swiper. That element is the component's `$el` from the first render, so code that measures or observes the slider gets a real element even before the swiper's chunk has loaded.

The class `swiper-chrome` stays on the swiper itself, and every class, id, style and listener you pass to `SwiperChrome` reaches the swiper, not the root.

## API Reference

::component-meta{:name="SwiperChrome"}
::
