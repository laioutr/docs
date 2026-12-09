---
title: Mobile Menu (Shop)
description: Mobile off-canvas drawer paired with `HeaderShop`, hosting a root grid plus a drill-in child menu, login, and locale.
playground:
  name: MobileMenuShop
  base: ui-features-mobilemenushop
  defaultStory: default
  height: 460px
seo:
  title: Mobile Menu (Shop)
  description: Mobile off-canvas drawer for the shop header.
sitemap:
  loc: /laioutr-ui/navigation/mobile-menu-shop
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui-app/src/runtime/app/block/BlockMobileMenuShop.vue
    - packages/ui-app/src/runtime/app/shared-fields/rootMenu.ts
    - packages/ui-app/src/runtime/app/shared-mappers/menuEntries.ts
    - packages/frontend-core/src/runtime/app/imports/useMenuItems.ts
    - packages/ui/src/runtime/components/MobileMenuShop/RootMenu.vue
  entries:
    - "@laioutr-app/ui@2.33.0#menus-can-come-from-the-laioutr-cms-editors-build-a-menu-as"
    - "@laioutr-app/ui@2.37.1#menutreeatdepth-and-the-startlevel-field-on-the-menu-blo"
---

## Overview

`MobileMenuShop` is the catalog-aware off-canvas drawer that pairs with [`HeaderShop`](/laioutr-ui/navigation/header-shop). It renders a root menu (grid + nav links + locale/dark-mode) plus a drill-in child menu animated via a slide transition; child menus rely on the `mobileMenuNavigationKey` provide/inject context exposed by the root. The drawer also surfaces login state and a locale-change emit without crowding the main header.

Pass items, social links, locale select, and the mode switcher as props on `MobileMenuShop`. Reuse the same `navigationMenuItems` on [`MenuSideBySide`](/laioutr-ui/navigation/menu-side-by-side) so the catalog stays in lockstep between desktop and mobile.

## Key Business & UX Benefits

- Tappable category grid on entry gives mobile shoppers a fast lane to top-selling sections, lifting conversion on the surface where most ecommerce traffic now lands.
- Drill-in child menus with slide transitions handle deep catalogs without a wall of nested lists, so even large stores keep the mobile menu fast to scan and quick to use.
- Login, locale, and dark mode live inside the drawer, which keeps the visible header lean and protects ad-driven first impressions on mobile.
- Shared category data with `BlockMenuSideBySide` keeps desktop and mobile in sync, so a single catalog edit does not require parallel mobile work.

:::tip
Pro-Tip from Larry: Share `navigationMenuItems` across `MenuSideBySide` (desktop) and `MobileMenuShop` (mobile) so a category change ships to both breakpoints at once.
:::

## Feature List

::features
---
items:
  - "Root view combines a tappable category grid with nav links and locale/dark-mode controls for fast top-level access"
  - "Drill-in child menus animate via a slide transition for deep catalogs without nested-list overload"
  - "Child menus rely on the `mobileMenuNavigationKey` provide/inject context exposed by the root"
  - "Login state and a `localeChange` emit sit inside the drawer, keeping the visible header lean on phones"
  - "Pairs with `HeaderShop` — mount it inside the header's `mobile` slot"
  - "Shares `navigationMenuItems` with `MenuSideBySide` so a single catalog edit ships to both breakpoints"
---
::

## Root Menu

::since-version{version="2.33.0" packages="@laioutr-app/ui" changelog="ui"}
::

In Studio, the `BlockMobileMenuShop` block (Mobile Menu (Shop)) builds its category grid from the `Root Menu` field alone. The field takes a menu from the shop or from the `Menu` collection of the Laioutr CMS (query `navigation/menu/by-alias`). Each top-level item becomes a tile in the root grid and its children become the drill-in levels. An item's icon shows on its tile.

### Start Level

::since-version{version="2.13.0" packages="@laioutr-app/ui" changelog="ui"}
::

`Start Level` sets how many levels the block descends into the menu before it renders. The default `0` renders the menu as the shop or the CMS answers it, which is what a top-level navigation wants. A higher value makes every item at that depth a top-level item, which suits a menu that renders one branch, such as the section a visitor is in. A value past the deepest item leaves the grid empty.

## API Reference

::component-meta{:name="MobileMenuShop"}
::

::component-meta{:name="MobileMenuShopContentItem"}
::
