---
title: Content Slider
description: Slot-driven slider for promotional banners and content slides, with touch and keyboard navigation.
playground:
  name: ContentSlider
  base: ui-sections-contentslider
  defaultStory: default
  height: 460px
seo:
  title: Content Slider
  description: Slot-driven slider for promotional banners and content slides.
sitemap:
  loc: /laioutr-ui/cms/slider/content-slider
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui-app/src/runtime/app/section/SectionContentSlider.vue
    - packages/ui-app/src/runtime/app/shared-fields/blogPostsByTopicsFields.ts
    - packages/canonical-types/src/lib/blog/post/by-topics.query.ts
  entries:
    - "@laioutr-app/ui@2.25.0#posts-by-topics-content-slider-and-content-grid-gain-a"
aliases:
  - /laioutr-ui/cms/banner/bannerslider
---

## Overview

`ContentSlider` is the slot-driven slider for hero areas and editorial content rotation: multiple banners, featured posts, campaign slides. All content flows through the default slot, so the slider stays flexible for any content shape. Touch and keyboard navigation work on mobile and desktop.

## Key Business & UX Benefits

- One slider drives hero areas, editorial rotations, and campaign carousels, so brand teams stay on a single motion pattern across the site.
- Hybrid `slot` and `query` data sources let marketing curate the homepage by hand while keeping blog excerpts auto-fresh.
- Touch and keyboard navigation work consistently on mobile, desktop, and assistive tech, protecting accessibility and conversion alike.
- Editors compose slides in Studio, shipping new hero rotations the same hour the creative lands.

:::tip
Pro-Tip from Larry: Use `dataSource: 'query'` for blog excerpt sliders and let the slot mode handle hand-curated campaign content.
:::

## Usage

:component-code{name="LContentSlider" story-id="ui-sections-contentslider--landscape-media"}

## Feature List

::features
---
items:
  - "Slot-driven slider hosts banners, featured posts, and campaign slides through the default slot for flexible content shapes"
  - "Touch and keyboard navigation work consistently on mobile, desktop, and assistive tech"
  - "One slider drives hero areas, editorial rotations, and campaign carousels, keeping one motion pattern across the site"
---
::

## Posts by topics

::since-version{version="2.25.0" packages="@laioutr-app/ui" changelog="ui"}
::

The Content Slider section in Studio has three data sources under **Data Source**: **Blocks** (cards you place by hand), **Blog Collection** (posts from a blog collection bound to the page) and **Posts by topics**. With **Posts by topics** you list topic slugs on the section itself, so the page needs no blog query. This also lets an agent that can only set static props place a list of posts.

The section shows these fields for it:

- **Topics**: one or more topic slugs. A post is shown when it carries at least one of them, newest first.
- **Number of posts**: how many posts to show, 6 by default.
- **Hide the post being read**: leaves out the post whose slug matches the current page's slug, so a slider on an article page does not repeat that article. Off by default.

When the topics match no posts, or no topic is filled in, the section renders nothing, not a heading above an empty slider. The posts come from the canonical query `blog/post/by-topics` (`BlogPostsByTopics` from `@laioutr-core/canonical-types/blog`), so the project needs a blog app that answers it.

## API Reference

::component-meta{:name="ContentSlider"}
::
