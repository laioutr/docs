---
title: Card
description: Flexible content card with mixed media and text for marketing tiles, editorial highlights, and feature callouts.
playground:
  name: Card
  base: ui-kit-molecules-card
  defaultStory: default
  height: 460px
jiraIssueId: LUI-253
seo:
  title: Card
  description: Flexible content card with mixed media and text for marketing tiles, editorial highlights, and feature callouts.
sitemap:
  loc: /laioutr-ui/ui-kit/content/card
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui-kit/src/runtime/app/assets/css/text-break.css
    - packages/ui-kit/src/runtime/app/assets/css/main.css
    - packages/ui-kit/src/module.ts
    - packages/ui-kit/src/runtime/app/components/Card/Card.vue
  entries:
    - "@laioutr-core/ui-kit@2.33.0#text-in-card-textgroup-and-richcontent-no-longer-wide"
---

## Overview

Card is a content container that pairs an image (or any media slot) with text: caption, heading, subline, description, icon, and an optional call-to-action. When you set `href`, the whole tile becomes a single click target.

Pick a variant by the role the card plays in the layout:

| `variant`   | When to use                                                                                          |
| ----------- | ---------------------------------------------------------------------------------------------------- |
| `'plain'`   | Borderless layout for editorial grids and mixed-media collections.                                   |
| `'outline'` | Soft border that gains a gradient ring on hover or focus. The standard interactive card.             |
| `'haptic'`  | Elevated card with a shadow that deepens on hover. Best for hero placements that should feel tappable. |

Pass `aspectRatio` (`'16/9'`, `'4:3'`, or a numeric ratio) so card grids stay aligned across cards with different image dimensions.

Long words do not widen the card past the viewport: the card's text area carries the global class `text-break`. Words of ten letters or more are hyphenated in the page language, and a run with no break point, such as words joined by non-breaking spaces, breaks inside the word. You can add `text-break` to your own text containers; use it on editorial text only, since a price inside it can break mid-number. To keep long words whole, set `hyphens: manual` on `.text-break`.

Related content tiles:

- [`LinkTile`](/laioutr-ui/ui-kit/content/link-tile) — category-promoting tile with basic, compact, and big layouts.
- [`ProductTileBasic`](/laioutr-ui/shop/product-tile-basic) — the product-listing tile with pricing, swatches, and add-to-cart.

## Key Business & UX Benefits

- One component covers marketing tiles, feature callouts, and editorial highlights without per-block CSS or bespoke layouts.
- Three visual variants and a single `aspectRatio` prop keep card grids aligned and on-brand across breakpoints, even when imagery comes from different sources.
- Full-card click target with built-in hover and focus states improves usability on touch, mouse, and keyboard alike.
- Editors compose card blocks in Studio without dev help, so marketing teams ship campaigns faster.

:::tip
Pro-Tip from Larry: Set `aspectRatio` on every card in a grid so columns line up even when the images come from different sources.
:::

## Usage

::component-code{name="LCard" story-id="ui-kit-molecules-card--default" story-height="500px"}
::

## Feature List

::features
---
items:
  - "Three variants ('plain', 'outline', 'haptic') for editorial grids, standard tiles, and tappable hero placements"
  - "Single aspectRatio prop keeps every card in a grid aligned across mixed-media sources"
  - "Full-card click target with built-in hover and focus states when href is set"
  - "Inline CardCta with its own variant, size, and icon props for tailored call-to-action treatment"
  - "Configurable in Studio (variants, copy, CTA, media) so marketing teams swap content without dev help"
  - "Themed via design tokens and a BEM root class for per-card overrides"
---
::

## API Reference

::component-meta{:name="Card"}
::
