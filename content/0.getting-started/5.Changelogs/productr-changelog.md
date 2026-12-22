---
title: Productr Changelog
description: Changelog for Productr, following Keep a Changelog.
seo:
  title: Productr Changelog
  description: Changelog for Productr, following Keep a Changelog.
sitemap:
  loc: /getting-started/changelogs/productr-changelog
  lastmod: 2026-12-21
  changefreq: weekly
  priority: 1.0

---

All notable changes to **Productr** are documented here, following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2026-12-21]

### Added

- Choose how the shop takes your products: automatically once they are ready, only after you release each one, or always, and release or withdraw a product from its page.

### Changed

- Style, product type and country of origin are now lists with names in every language, and what a connected system or an import sends for a list, by its name or by its names per language, is taken as the matching option, with a new one added where none matches.

### Fixed

- Products, categories and attributes show their name in a Cockpit language the project does not have, and a new product is named in one of the project's own languages.
- Saving an attribute also saves the option you were typing, and Enter in an option's field saves that option.
- Ticking a product in the list selects it instead of opening it.

## [2026-12-18]

### Fixed

- Productr names a value's source in words, says why a connected system's key is refused, and reads stock as in stock at a source.
- The product list names its column for connected systems as such, so a product filled from a file no longer looks as if it had no source.

## [2026-12-17]

### Changed

- Productr's pages open faster in the Cockpit, and after an update only the changed pages are downloaded again.
