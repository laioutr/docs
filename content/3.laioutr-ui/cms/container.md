---
title: Container
description: Layout primitive that wraps a backdrop with grid, alignment, and media-sizes configuration.
playground:
  name: Container
  base: ui-sections-container
  defaultStory: default
  height: 460px
seo:
  title: Container
  description: Backdrop + grid + alignment + media-sizes composition.
sitemap:
  loc: /laioutr-ui/cms/container
  lastmod: 2026-12-30
  changefreq: monthly
  priority: 1.0
changelogKeys: [Container]
aliases:
  - /laioutr-ui/cms/banner/contentwithtextcolumns
docsSync:
  verified: 2026-12-30
  commit: bf444d67e71b
  sources:
    - packages/ui/src/runtime/components/Container/Container.vue
    - packages/ui/src/runtime/components/Container/containerMediaSizes.ts
    - packages/ui/src/runtime/utils/columnShare.ts
    - packages/ui-kit/src/runtime/app/components/Media/MediaSizesProvider.ts
  entries:
    - ui@2.45.0#images-in-a-container-section-now-load-as-wide-as-their-colu
---

## Overview

`Container` is the layout primitive that wraps a `Backdrop` with grid, alignment, and media-sizes configuration. It exposes column counts for mobile and desktop independently, configurable sizing and alignment, and three slots (`top`, `default`, `bottom`) so editors can compose arbitrary content inside any backdrop.

Reach for `Container` whenever you need to host slot-based content with a backdrop. Sections that don't need slots can compose `Backdrop` directly.

## Key Business & UX Benefits

- One layout primitive backs every CMS section, keeping spacing, columns, and backdrops consistent across the storefront.
- Independent mobile and desktop column counts protect mobile readability without forcing designers into media-query gymnastics.
- Three slot regions (top, default, bottom) let editors arrange any content inside any backdrop, removing the need for bespoke section components.
- Configurable sizing and alignment match the parent layout, so campaign pages stay on-grid as content evolves.

:::tip
Pro-Tip from Larry: Use `Container` whenever you need to host slot-based content with a backdrop; sections that don't need slots can compose `Backdrop` directly.
:::

## Feature List

::features
---
items:
  - "Independent column counts for mobile and desktop protect mobile readability without media-query gymnastics"
  - "Three slot regions ('top', 'default', 'bottom') let editors arrange any content inside any backdrop"
  - "Wraps a Backdrop with grid, alignment, and media-sizes configuration in one primitive"
  - "Configurable sizing and alignment keep campaign pages on-grid as content evolves"
  - "Hosts slot-based content with a backdrop, removing the need to fork section components per layout"
  - "Sections without slot composition can compose Backdrop directly, keeping the primitive layered"
---
::

## Image widths

::since-version{version="2.45.0" packages="@laioutr-core/ui" changelog="ui"}
::

`Container` tells the images inside it how wide they are shown, so an image without a `sizes` prop of its own loads at the width of its column. The width follows `columnsMobile`, `columnsTablet` and `columnsDesktop`:

- With the same number of columns on every screen, an image gets the share of one column.
- With a different number per screen, it gets one share for each. One column on mobile, two on tablet and four on desktop in a `full-width` container give `100vw sm:50vw lg:25vw`.
- With `sizing` set to `greedy-first` or `greedy-last`, an image gets the full width, because the items of a row that is not full can grow.
- Images in the `top` and `bottom` slots get the full width, because these slots span all columns.

A `full-width` container measures in `vw`. A `boxed` container measures in `cmw`, a share of the content width.

An image that sets `sizes` itself keeps its value. Before version 2.45.0, `Container` replaced it with the full window width. If such an image is stretched wider than its `sizes` say, it can look less sharp: raise the value, or remove it to use the width of the column. See [Sizes from the layout](/laioutr-ui/ui-kit/general/media#sizes-from-the-layout) for how `Media` picks its width.

## API Reference

::component-meta{:name="Container"}
::
