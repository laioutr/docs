---
title: Text Group
description: Caption, heading, and subline composition with configurable semantic tags, size tiers, alignment, and optional icon.
playground:
  name: TextGroup
  base: ui-kit-molecules-textgroup
  defaultStory: default
  height: 460px
seo:
  title: Text Group
  description: Caption, heading, and subline composition.
sitemap:
  loc: /laioutr-ui/ui-kit/typography/text-group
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
    - packages/ui-kit/src/runtime/app/components/TextGroup/TextGroup.vue
  entries:
    - "@laioutr-core/ui-kit@2.33.0#text-in-card-textgroup-and-richcontent-no-longer-wide"
---

## Overview

`TextGroup` pairs a caption, heading, and subline into the typographic shape used inside hero banners, page heroes, section headers, and content cards. The heading and subline tags are configurable via `headingAs` and `sublineAs`, so the same visual composition can render as `<h1>`-led on a page hero and `<h3>`-led inside a card without rewriting markup. The caption always renders as an eyebrow above the heading and has no tag prop.

For one-off campaign treatments, the `captionColor`, `headingColor`, `sublineColor`, and `iconColor` props accept any CSS color string and inline it onto the matching element, so a single hero can repaint a heading or caption without touching tokens.

Long words do not widen the block past the viewport: the text group carries the global class `text-break`. Words of ten letters or more are hyphenated in the page language, and a run with no break point, such as words joined by non-breaking spaces, breaks inside the word. You can add `text-break` to your own text containers; use it on editorial text only, since a price inside it can break mid-number. To keep long words whole, set `hyphens: manual` on `.text-break`.

## Key Business & UX Benefits

- One composition covers hero, page header, section header, and card text, so editorial hierarchy stays consistent without bespoke layout per surface.
- Configurable semantic tags keep the SEO outline correct: hero stays `<h1>`-led, cards stay `<h3>`-led, without rewriting visual markup.
- Per-line color override props give marketing a precise repaint hook for seasonal banners without touching theme tokens.

## Feature List

::features
---
items:
  - "Configurable heading and subline tags (`headingAs`, `sublineAs`) keep the SEO outline correct as the same composition moves between hero and card"
  - "Global `size` tier maps to canonical per-element Text sizes; per-line overrides (`captionSize`, `headingSize`, `sublineSize`) fine-tune density"
  - "`align` controls horizontal alignment of all three lines together, so left-rail and centered hero patterns share one prop"
  - "Optional `icon` plus `iconSize` and `iconColor` overrides render an icon above the caption for status-led intros"
  - "Freeform `captionColor`, `headingColor`, and `sublineColor` props accept any CSS color string and inline it per line for one-off campaign treatments"
  - "`gap` prop ('xs', 's', 'sm', 'm', 'l') tunes vertical rhythm between the caption, heading, and subline"
---
::

## API Reference

::component-meta{:name="TextGroup"}
::
