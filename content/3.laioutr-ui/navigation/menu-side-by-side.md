---
title: Menu Side by Side
description: Desktop side-by-side off-canvas category menu with slide-in transitions between hierarchical levels.
playground:
  name: MenuSideBySide
  base: ui-blocks-menusidebyside
  defaultStory: initial
  height: 460px
jiraIssueId: LUI-96
links:
  - label: Figma
    icon: i-simple-icons-figma
    to: https://www.figma.com/design/L5EsT6m0VoOXsqqDHXtCe3/laioutr-SHOP?node-id=24-7307&t=6wm3tnzO3UwBzAin-4
    target: _blank
seo:
  title: Menu Side by Side
  description: Desktop side-by-side off-canvas category menu.
sitemap:
  loc: /laioutr-ui/navigation/menu-side-by-side
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
aliases:
  - /laioutr-ui/navigation/desktopsidebysidemenu
changelogKeys:
  - MenuSideBySide
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui/src/runtime/components/MenuSideBySide/MenuSideBySide.vue
    - packages/ui/src/runtime/components/MenuSideBySide/MenuSideBySideRoot.vue
    - packages/ui/src/runtime/components/MobileMenuShared/MobileMenuListItem.vue
    - packages/ui-app/src/runtime/app/block/BlockMenuSideBySide.vue
    - packages/ui-app/src/runtime/app/shared-mappers/menuEntries.ts
    - packages/frontend-core/src/runtime/app/imports/useMenuItems.ts
  entries:
    - "@laioutr-core/ui@2.15.0#menusidebyside-gains-a-below-separator-slot-on-the-root-"
    - "@laioutr-app/ui@2.33.0#menus-can-come-from-the-laioutr-cms-editors-build-a-menu-as"
    - "@laioutr-app/ui@2.37.1#menutreeatdepth-and-the-startlevel-field-on-the-menu-blo"
---

## Overview

`MenuSideBySide` brings the mobile-app side-by-side category browsing pattern to desktop. The off-canvas panel slides in from the left; tapping a node slides the next level in alongside it. 300ms transitions and a back button keep the hierarchy obvious as users drill in and out. The panel keeps main content visible behind it so shoppers stay oriented while browsing categories.

The compound is `MenuSideBySide` (root) plus `MenuSideBySideRoot`, `MenuSideBySideChild`, and `MenuSideBySideNode` for the individual nodes.

Reuse the same category data on [`MobileMenuShop`](/laioutr-ui/navigation/mobile-menu-shop) so desktop and mobile menus stay in sync.

Each top-level node can override its label color: the `NavigationNode` shape carries an optional `textColor` (`ColorFieldValue`) applied to the node label, falling back to the surface-tone cascade when unset. In Studio, `BlockMenuSideBySide` (and `BlockMenuBasic`) expose a per-item color picker through an `as: 'style'` decorator on author-typed titles; entity-driven CMS items don't expose it.

## Key Business & UX Benefits

- Drill-down with the main page still visible keeps shoppers oriented in deep catalogs, which reduces drop-off compared with full-page or full-overlay category pickers.
- 300ms transitions and a back button make the hierarchy obvious, so even occasional visitors can find a niche category without learning the site first.
- The same category data backs desktop and mobile menus, so a category rename or reorder ships everywhere in one Studio edit instead of two parallel changes.
- Familiar mobile-app browsing pattern on desktop shortens the learning curve for app-first audiences and lifts engagement on deep taxonomies.

:::tip
Pro-Tip from Larry: Pass the same `navigationMenuItems` to `MobileMenuShop` so the desktop drill-down and mobile menu reflect the same catalog.
:::

## Feature List

::features
---
items:
  - "Off-canvas panel slides in from the left and the next level slides in alongside it as users drill into the catalog"
  - "300ms transitions plus a back button keep the hierarchy obvious during drill-in and drill-out"
  - "Main page stays visible behind the panel so shoppers keep their place in the catalog"
  - "Compound splits into `MenuSideBySide`, `MenuSideBySideRoot`, `MenuSideBySideChild`, and `MenuSideBySideNode` for per-level control"
  - "Same `navigationMenuItems` array can be reused by `MobileMenuShop` to keep desktop and mobile catalogs in sync"
  - "Familiar mobile-app browsing pattern on desktop shortens the learning curve for app-first audiences"
---
::

## Root level

The root level lists the top-level category nodes, then a separator, then rows built from the `rootMenuItems` prop. Each row is a `MobileMenuListItem` and takes `href`, `title`, `icon`, `showChevron` and `screenSize`.

### below-separator slot

::since-version{version="2.15.0" packages="@laioutr-core/ui" changelog="ui"}
::

The `below-separator` slot sits between the separator and the `rootMenuItems` rows. Use it for quick links that need markup of their own, such as styled buttons, which the list rows cannot render. Without the slot, the root level renders as it did before.

`MenuSideBySide` hands the slot to `MenuSideBySideRoot`, and `BlockMenuSideBySide` hands it to `MenuSideBySide`, each only when you provide it. The block passes no `rootMenuItems`, so in a storefront built from the block the area under the separator holds only what you put in the slot.

## In Studio

Editors place the menu with the `BlockMenuSideBySide` block, labelled Side-by-Side Menu in Studio.

### Root Menu

::since-version{version="2.33.0" packages="@laioutr-app/ui" changelog="ui"}
::

`Root Menu` fills the menu from a menu, from the shop or from the `Menu` collection of the Laioutr CMS (query `navigation/menu/by-alias`). Its items come first, then the block's `Navigation Items`, then its manually authored items. A top-level item with children opens the next level instead of following a link. A text colour set on an item of a CMS menu colours its label, as the picker does for author-typed titles.

### Start Level

::since-version{version="2.13.0" packages="@laioutr-app/ui" changelog="ui"}
::

`Start Level` sets how many levels the block descends into the `Root Menu` before it renders. The default `0` renders the menu as the shop or the CMS answers it, which is what a top-level navigation wants. A higher value makes every item at that depth a top-level item, which suits a menu that renders one branch, such as the section a visitor is in. A value past the deepest item renders no `Root Menu` items. `Navigation Items` and manually authored items are not affected.

## API Reference

### LMenuSideBySide

::component-meta{:name="MenuSideBySide"}
::

### LMenuSideBySideRoot

::component-meta{:name="MenuSideBySideRoot"}
::

### LMenuSideBySideChild

::component-meta{:name="MenuSideBySideChild"}
::

### LMenuSideBySideNode

::component-meta{:name="MenuSideBySideNode"}
::
