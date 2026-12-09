---
title: Content Grid
description: Generic responsive grid for cards, tiles, and other slotted content.
playground:
  name: ContentGrid
  base: ui-sections-contentgrid
  defaultStory: default
  height: 460px
seo:
  title: Content Grid
  description: Generic responsive grid for cards, tiles, and other slotted content.
sitemap:
  loc: /laioutr-ui/cms/content-grid
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui-app/src/runtime/app/section/SectionContentGrid.vue
    - packages/ui-app/src/runtime/app/shared-fields/blogPostsByTopicsFields.ts
    - packages/canonical-types/src/lib/blog/post/by-topics.query.ts
  entries:
    - "@laioutr-app/ui@2.25.0#posts-by-topics-content-slider-and-content-grid-gain-a"
---

## Overview

`ContentGrid` is a generic responsive grid that lays out any slotted children uniformly. Pass cards, tiles, or arbitrary content through the default slot. The grid handles breakpoints, columns, and gaps; the data source is the caller's responsibility.

## Key Business & UX Benefits

- A single responsive grid covers card collections, feature rows, and blog excerpt strips, so teams stop forking grid components per use case.
- Responsive defaults keep cards aligned on every viewport, removing the broken-grid look that erodes trust on small screens.
- A grid that takes any slot content means the same primitive backs hand-curated rows and query-driven rows without per-use-case logic baked into the grid itself.

## Feature List

::features
---
items:
  - "Generic responsive grid hosts any slotted children: cards, tiles, or arbitrary content, without per-use-case forks"
  - "Responsive defaults keep cards aligned on every viewport, avoiding the broken-grid look on small screens"
  - "Same grid covers card collections, feature rows, and blog excerpt strips from one configuration"
---
::

## Posts by topics

::since-version{version="2.25.0" packages="@laioutr-app/ui" changelog="ui"}
::

The Content Grid section in Studio has three data sources under **Data Source**: **Blocks** (cards you place by hand), **Blog Collection** (posts from a blog collection bound to the page) and **Posts by topics**. With **Posts by topics** you list topic slugs on the section itself, so the page needs no blog query. This also lets an agent that can only set static props place a list of posts.

The section shows these fields for it:

- **Topics**: one or more topic slugs. A post is shown when it carries at least one of them, newest first.
- **Number of posts**: how many posts to show, 6 by default.
- **Hide the post being read**: leaves out the post whose slug matches the current page's slug, so a grid on an article page does not repeat that article. Off by default.

When the topics match no posts, or no topic is filled in, the section renders nothing, not a heading above an empty grid. The posts come from the canonical query `blog/post/by-topics` (`BlogPostsByTopics` from `@laioutr-core/canonical-types/blog`), so the project needs a blog app that answers it.

## API Reference

::component-meta{:name="ContentGrid"}
::
