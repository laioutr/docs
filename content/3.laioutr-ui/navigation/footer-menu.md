---
title: Footer Menu
description: Single column of footer links with a heading and an ordered link list.
playground:
  name: FooterMenu
  base: ui-blocks-footermenu
  defaultStory: default
  height: 460px
seo:
  title: Footer Menu
  description: Single column of footer links.
sitemap:
  loc: /laioutr-ui/navigation/footer-menu
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui-app/src/runtime/app/block/BlockFooterMenu.vue
    - packages/ui-app/src/runtime/app/shared-fields/rootMenu.ts
    - packages/ui-app/src/runtime/app/shared-fields/visibleMarkets.ts
    - packages/ui-app/src/runtime/app/shared-mappers/menuEntries.ts
    - packages/app-cms/src/runtime/server/content/menu/menuItems.ts
  entries:
    - "@laioutr-app/ui@2.33.0#menus-can-come-from-the-laioutr-cms-editors-build-a-menu-as"
    - "@laioutr-app/ui@2.18.0#a-footer-menu-link-can-be-restricted-to-specific-markets-ea"
---

## Overview

`FooterMenu` is one column inside the site footer. On desktop it renders a `NavSectionHeading` followed by a list of `NavLinkItem` rows. On mobile it collapses into an `Accordion` so each column expands on tap, keeping the footer compact on small screens. Compose several `FooterMenu` columns inside a `Footer` to build out the full footer navigation.

Props are `title: string`, optional `titleHref?: string`, and `items: NavLinkItems[]`.

## Key Business & UX Benefits

- A single column primitive backs every footer group, so help, legal, and company sections stay visually aligned without bespoke CSS per market.
- Editors add and rearrange links in Studio without touching code, which means policy changes and seasonal links ship the same day they are decided.
- Consistent heading and row spacing across every column protects the brand on a page that search engines crawl heavily for site structure.

## Feature List

::features
---
items:
  - "Single column primitive composed of a `NavSectionHeading` plus an ordered list of `NavLinkItem` rows on desktop"
  - "Mobile breakpoints swap the column for an `Accordion` so each section expands on tap, keeping the footer compact on small screens"
  - "Drops into the `Footer` default slot so several `FooterMenu` columns line up across help, legal, and company sections"
  - "Editors add, rename, and reorder links in Studio without touching code"
  - "Shared heading and row spacing keep every footer column visually aligned without bespoke CSS per market"
  - "Items prop accepts a flat link list, so the same column backs policy links, support links, and discovery sections alike"
---
::

## In Studio

Editors place a footer column with the `BlockFooterMenu` block, labelled Footer Menu in Studio. It has a `Title`, a `Title Link`, a `Root Menu` and a list of `Items`, each with a name, a link and an icon.

### Root Menu

::since-version{version="2.33.0" packages="@laioutr-app/ui" changelog="ui"}
::

`Root Menu` fills the column from a menu, from the shop or from the `Menu` collection of the Laioutr CMS (query `navigation/menu/by-alias`). A footer column is a list of links, so the block shows only the menu's top-level links: an item without a link, such as a heading, is left out, and so are the items below a top-level item. An item's icon shows with its link. The menu's links come before the block's own `Items`.

The CMS only answers the items for the visitor's market, so a CMS menu needs no market setting on the block.

### Visible in markets

::since-version{version="2.18.0" packages="@laioutr-app/ui" changelog="ui"}
::

Each entry in `Items` has a `Visible in markets` list. Add a market's slug to show the link only in that market, for example a legal link that applies to one country. Leave the list empty to show the link in every market. Links saved before the field existed have an empty list, so they keep showing everywhere. A slug that matches none of the project's markets hides the link.

## API Reference

::component-meta{:name="FooterMenu"}
::
