---
title: Breadcrumbs
aliases:
  - /laioutr-ui/navigation/breadcrumb
description: Hierarchical breadcrumb navigation with clickable levels and per-item dropdowns.
playground:
  name: Breadcrumbs
  base: ui-sections-breadcrumbs
  defaultStory: default
  height: 460px
seo:
  title: Breadcrumbs
  description: Hierarchical breadcrumb navigation with clickable levels.
sitemap:
  loc: /laioutr-ui/navigation/breadcrumbs
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1
  videos: []
  images: []
jiraIssueId: LUI-69
links:
  - label: Figma
    icon: i-simple-icons-figma
    to: https://www.figma.com/design/92moLelAY8lh8mI0rhCGzy/laioutr-UI?node-id=14145-361398&t=aARHqzA1E7J0jGbx-4
    target: _blank
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui-app/src/runtime/app/section/SectionBreadcrumbs.vue
    - packages/ui-app/src/runtime/app/utils/breadcrumbListItems.ts
    - packages/ui-app/src/runtime/app/utils/breadcrumbListItems.test.ts
    - packages/frontend-core/src/runtime/app/imports/useStructuredData.ts
    - packages/frontend-core/src/runtime/app/lib/page/fields/definitionToPropsOptions.ts
  entries:
    - "@laioutr-app/ui@2.25.0#posts-by-topics-content-slider-and-content-grid-gain-a"
    - "@laioutr-app/ui@2.27.0#blockaccordion-gains-a-structured-data-field-none-faq"
    - "@laioutr-app/ui@2.28.0#sectionbreadcrumbs-no-longer-emits-a-breadcrumblist-elem"
---

## Overview

`Breadcrumbs` renders a hierarchical path from a list of `items` you pass through the `items` prop. Each level renders as a clickable `BreadcrumbsItem` except the last, which is marked as the current page (`aria-disabled="true"`, no link). If no item carries `isCurrentPage: true`, the last item is flagged automatically.

A home button sits at the start of the trail. Point it at any URL with the `homeHref` prop (defaults to `/`).

On viewports below the `md` breakpoint, the trail collapses to the home button plus the last two items, with the middle hidden behind an expand/collapse toggle. Long labels in the collapsed view truncate to 18-24 characters with an ellipsis, so titles don't break the layout on narrow screens.

Each `BreadcrumbsItem` can carry a `subitems` array. When present, hovering the item surfaces a `NavigationMenu` content slot with the subitems rendered as links. Use it to offer one-click lateral navigation to related categories or pages from the trail.

Pair `LBreadcrumbs` with `LBreadcrumbsItem` for the per-row primitive. Items can be passed directly through the `items` prop or composed manually inside a `<LBreadcrumbs>` wrapper.

## Key Business & UX Benefits

- Shoppers move back up the category tree in one click, reducing support tickets about "how do I get back to X" and keeping sessions on-site.
- Per-item subitem dropdowns turn the trail into a lateral discovery tool, lifting cross-category browsing without an extra navigation surface.
- Mobile collapse keeps long product names from breaking the header on narrow screens while leaving the home button and current page reachable.
- Configurable `homeHref` and freely-shaped `items` data make the same component fit catalog pages, search result pages, and content/editorial pages without forks.

::tip
Pro-Tip from Larry: Use breadcrumbs on product detail pages so shoppers can back out to the category or home in a single click. Add `subitems` to the parent category to offer sideways navigation without a full mega-menu open.
::

## Usage

::component-code
---
:name: LBreadcrumbs
story-id: ui-sections-breadcrumbs--with-dropdown
---
::

## Feature List

::features
---
items:
  - Home button at the start of the trail with a configurable `homeHref`
    (defaults to `/`)
  - 'Last item auto-flagged as the current page with `aria-disabled="true"` when
    no item carries `isCurrentPage: true`'
  - Mobile collapse below the `md` breakpoint hides the middle of long trails
    behind an expand toggle
  - Long labels in the collapsed view truncate to 18-24 characters so titles do
    not break narrow layouts
  - Per-item `subitems` array surfaces a `NavigationMenu` content panel on hover
    for lateral category links
  - Pairs `LBreadcrumbs` with `LBreadcrumbsItem`, accepting items through the
    `items` prop or composed manually
---
::

## Structured data in the Breadcrumbs section

::since-version{version="2.25.0" packages="@laioutr-app/ui" changelog="ui"}
::

The Breadcrumbs section (`SectionBreadcrumbs`) adds a schema.org `BreadcrumbList` to the page's structured data, next to the visible trail. The list starts with the home page, named "Home", and follows with the section's entries in order, each with an absolute URL. The section takes its entries from its manual "Items" when there are any, otherwise from its bound breadcrumb query.

- Only the last entry may go without a URL. An earlier entry with no link, a placeholder link such as `#`, or a link that cannot be parsed is left out of the structured data, while the visible trail still shows it.
- An entry without a label is left out of the structured data.
- A trail without entries emits nothing.
- The list joins the page's one schema.org graph, so a page with breadcrumbs and other structured data, such as an FAQ accordion, carries a single JSON-LD script.

The section's "Emit BreadcrumbList structured data" checkbox switches it. It is on for a section added in Studio. A section saved before the checkbox existed has no value for it and emits nothing until you tick the box. [Schema.org](/frontend/seo/schema-org) lists everything a page emits.

## API Reference

### LBreadcrumbs

::component-meta{:name="Breadcrumbs"}
::

### LBreadcrumbsItem

::component-meta{:name="BreadcrumbsItem"}
::
