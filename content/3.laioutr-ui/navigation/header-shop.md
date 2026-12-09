---
title: Header Shop
aliases:
  - /laioutr-ui/navigation/shopheader
description: E-commerce header with mega-menu, side-by-side, or dropdown navigation plus cart, account, wishlist, and search.
playground:
  name: HeaderShop
  base: ui-sections-headershop
  defaultStory: default
  height: 460px
seo:
  title: Header Shop
  description: E-commerce header with mega menu / side-by-side / dropdown navigation, cart, account, wishlist, and search.
sitemap:
  loc: /laioutr-ui/navigation/header-shop
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1
  videos: []
  images: []
jiraIssueId: LUI-211
links:
  - label: Figma
    icon: i-simple-icons-figma
    to: https://www.figma.com/design/92moLelAY8lh8mI0rhCGzy/laioutr-UI?node-id=13254-120608&t=gY1zYbY2NWGSIZKZ-4
    target: _blank
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui/src/runtime/components/HeaderShop/HeaderShop.vue
    - packages/ui-app/src/runtime/app/section/SectionHeaderShop.vue
    - packages/ui-app/src/runtime/app/composables/useSearchSuggestions.ts
    - packages/canonical-types/src/analytics/ecommerce/select-search-suggestion.event.ts
    - packages/canonical-types/src/entity/SuggestedSearchEntry/SuggestedSearchEntryBase.ts
    - packages/ui-app/src/runtime/app/composables/useAccountButton.ts
    - packages/ui-app/src/runtime/app/composables/useOauthLogin.ts
    - packages/frontend-core/src/runtime/app/imports/useUserSession.ts
  entries:
    - "@laioutr-core/ui@2.41.0#searchautosuggest-emits-selectsuggestion-index-for-a"
    - "@laioutr-app/ui@2.41.0#the-header-asks-for-search-suggestions-from-3-characters-and"
    - "@laioutr-app/ui@2.19.1#the-account-button-and-the-review-sections-login-prompt-red"
    - "@laioutr-app/ui@2.43.0#the-shop-headers-account-button-follows-the-storefront-sess"
---

## Overview

`HeaderShop` is the full-featured e-commerce header for stores with sizeable catalogs. The utility row carries the logo, an inline desktop search bar (`SearchAutoSuggest`), and icon buttons for customer account, wishlist, cart, and the mobile menu trigger. Cart and wishlist icons render a numeric badge driven by the `cartCount` and `wishlistCount` props.

Composition is slot-based. The `desktop` and `mobile` named slots accept any menu component; typical fills are [`MenuSideBySide`](/laioutr-ui/navigation/menu-side-by-side) or [`MegaMenu`](/laioutr-ui/navigation/mega-menu) for desktop and [`MobileMenuShop`](/laioutr-ui/navigation/mobile-menu-shop) for the mobile drawer. The header itself emits `search`, `select`, `loginClick`, `cartClick`, and `menuClick`, and exposes a `v-model:searchTerm` for the search input.

When `sticky` is enabled (default), the header uses `useScroll` to track vertical position: after the user scrolls past \~150px it switches into a fixed off-screen state, and on scroll-up it slides back into view via a translate transition. A sentinel reserves the original space so the layout does not jump.

The mobile search input has two variants controlled by `searchBarMobile`:

- `'search-icon'` (default): only a search icon shows in the icon row; tapping it opens the search modal.
- `'visible-search'`: a full-width `InputSearch` renders below the icon row until the header becomes fixed, at which point it collapses back to the icon.

Pick the menu component by catalog shape: `MenuSideBySide` for deep hierarchies, `MegaMenu` for wide breadth.

## Key Business & UX Benefits

- Cart, account, wishlist, and search sit in one utility row, putting the core conversion actions within thumb reach on every page of the store.
- Swappable desktop menu blocks (mega menu, side-by-side) mean the same header fits a fashion retailer with 500 SKUs and a marketplace with 50,000 without rewriting the navigation.
- Sticky reveal-on-scroll-up keeps the header out of the way while customers browse but brings it back the moment they look for it, so the cart and search are always one gesture away.
- Cart and wishlist badge counts bind directly to props, so live cart updates show up in the chrome without bespoke wiring per project.

::tip
Pro-Tip from Larry: Choose the menu block based on category depth. Side-by-side suits deep hierarchies; mega menu suits breadth across categories.
::

## Usage

::component-code{:name="LHeaderShop" story-id="ui-sections-headershop--default"}
::

## Feature List

::features
---
items:
  - Utility row carries logo, inline desktop `SearchAutoSuggest`, plus icon
    buttons for account, wishlist, cart, and mobile menu
  - "`cartCount` and `wishlistCount` props drive numeric badges on the cart and
    wishlist icons"
  - "`desktop` and `mobile` named slots accept any menu component; typical fills are `MenuSideBySide`, `MegaMenu`, or `MobileMenuShop`"
  - Sticky reveal uses `useScroll` to slide the header off after ~150px and back
    into view on scroll-up, with a sentinel reserving space
  - "`searchBarMobile` of `'search-icon'` or `'visible-search'` switches between
    an icon trigger and an inline `InputSearch` on phones"
  - "`v-model:searchTerm` plus `search`, `select`, `loginClick`, `cartClick`, and
    `menuClick` emits give the section full control of the chrome"
---
::

## Search suggestions

::since-version{version="2.41.0" packages="@laioutr-core/ui" changelog="ui"}
::

`HeaderShop` passes `searchSuggestions` and `searchSuggestionsLoading` to its [`SearchAutoSuggest`](/laioutr-ui/navigation/search-auto-suggest) and forwards the dropdown's `select(suggestion, index)` event. The suggestion's own link opens the page, so `select` is only the moment to report the pick.

### In the Shop Header section

::since-version{version="2.41.0" packages="@laioutr-app/ui" changelog="ui"}
::

The Shop Header section (`SectionHeaderShop`) fills the suggestions from the connector's [suggested search query](/frontend/api-reference/suggested-search/queries). It asks once the trimmed term has at least 3 characters and the visitor has paused typing for 120 ms, so a typed word asks once, not once per key. During that pause the dropdown already shows its loading state.

A suggestion picked by click or by Enter is reported as `ecommerce/select_search_suggestion` with:

- `query`: what the visitor typed, trimmed.
- `suggestion`: its `text`, its `type` and its `position` among the suggestions of the same type, counted from 0.
- `resultId`: the provider's id for the answer that showed the suggestions, when the answer carries one.

A suggestion without a `type` is not reported. A submitted search, without a pick, is reported as `ecommerce/search` and opens the product search page.

```ts [section/SectionHeaderShop.vue]
const handleSelect = (value: SearchSuggestion, index: number) => {
  if (!value.type) return;
  track(SelectSearchSuggestion, {
    query: searchTerm.value.trim(),
    suggestion: { text: value.text, type: value.type, position: suggestionPositionOf(searchSuggestions.value ?? [], index) },
    ...(resultId.value && { resultId: resultId.value }),
  });
};
```

## Account button

`HeaderShop` shows the account icon while `showCustomerAccount` is `true` (the default) and emits `loginClick` when it is pressed. The Shop Header section's "Show Customer Account" checkbox sets it. What the button does in the Shop Header section depends on whether an installed app brings a [session driver](/apps/app-development/session-drivers):

- With a driver, the button follows the [storefront session](/frontend/features/user-session): a signed-in shopper opens their account page (`accountHref`), anyone else starts the login with `login()`, which brings them back to the current page. This needs `@laioutr-core/frontend-core` 0.90.0 or later.
- Without a driver, the button calls the connector's [`ecommerce/auth/login-oauth`](/frontend/api-reference/ecommerce/actions) action with the current path, query and hash as `returnTo`, and the browser leaves for the address the connector answers with: its authorization URL, or a link to the account when the customer is already signed in. The customer comes back to the page only when the connector reads `returnTo`.

## API Reference

::component-meta{:name="HeaderShop"}
::
