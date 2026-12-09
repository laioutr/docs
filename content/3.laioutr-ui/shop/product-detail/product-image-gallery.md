---
title: Product Image Gallery
description: Product detail image gallery with main stage, thumbnail strip, and fullscreen lightbox.
playground:
  name: ProductImageGallery
  base: ui-sections-productimagegallery
  defaultStory: default
  height: 460px
seo:
  title: Product Image Gallery
  description: Product detail image gallery with main stage, thumbnails, and fullscreen lightbox.
sitemap:
  loc: /laioutr-ui/shop/product-detail/product-image-gallery
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
links:
  - label: Figma
    icon: i-simple-icons-figma
    to: https://www.figma.com/design/L5EsT6m0VoOXsqqDHXtCe3/laioutr-SHOP?node-id=134-218700&t=wABQtnJ0GubOC0US-4
    target: _blank
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui/src/runtime/components/MediaGallery/MediaGallery.vue
    - packages/ui/src/runtime/components/ProductImageGallery/ProductImageGallery.vue
    - packages/ui-app/src/runtime/app/block/BlockProductMediaGallery.vue
  entries:
    - "@laioutr-core/ui@2.39.2#product-images-without-their-own-alt-text-use-the-product-na"
---

## Overview

`ProductImageGallery` is the PDP gallery. It pairs a main image stage with a `ThumbnailsSlider` for quick navigation between media, and opens the cross-image `Lightbox` for fullscreen viewing.

Auto-import tag: `<LProductImageGallery>`.

## Key Business & UX Benefits

- Rich media exploration with thumbnail strip and fullscreen lightbox raises shopper engagement on the PDP, the single strongest predictor of add-to-cart.
- Cross-image lightbox lets shoppers compare details (texture, fit, color shifts) without leaving the page, which lowers returns from wrong-look purchases.
- The `images` prop accepts any commerce backend's `Media[]` shape, so onboarding new catalogs needs no UI rework.

## Feature List

::features
---
items:
  - "Main image stage paired with a ThumbnailsSlider so shoppers jump between media without scrolling"
  - "Cross-image Lightbox opens to fullscreen for close-up inspection of texture, fit, or color"
  - "Accepts an images Media[] prop so any commerce backend's media shape plugs straight in"
  - "Drops into the ProductDetail gallery slot or any custom PDP layout from the same component"
  - "Handles mixed media (images and videos) in one collection without per-type wiring"
---
::

## Alt text for images without their own

::since-version{version="2.39.2" packages="@laioutr-core/ui" changelog="ui"}
::

Pass `fallbackAlt` to give images that carry no alt text an accessible name, such as the product name. The gallery uses an image's own `alt` where it has one and `fallbackAlt` otherwise, and passes `fallbackAlt` on to its lightbox (`MediaGallery`). The Product Image Gallery block (`BlockProductMediaGallery`) fills it with the product name.

## API Reference

::component-meta{:name="ProductImageGallery"}
::
