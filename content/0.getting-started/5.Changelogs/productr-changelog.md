---
title: Productr Changelog
description: Changelog for Productr, following Keep a Changelog.
seo:
  title: Productr Changelog
  description: Changelog for Productr, following Keep a Changelog.
sitemap:
  loc: /getting-started/changelogs/productr-changelog
  lastmod: 2026-12-31
  changefreq: weekly
  priority: 1.0

---

All notable changes to **Productr** are documented here, following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2026-12-31]

### Fixed

- Links that lead to another page, such as a linked product's name, are drawn in the link colour, and keys appear beside names only while you search.
- The variant list of the API and MCP now names each variant's connector record ids, including variants past a product's first 20.

## [2026-12-29]

### Fixed

- The Associations page and a product's Associations tab say how to show linked products in your shop, and a linked product's name reads as a link.

## [2026-12-24]

### Added

- The products list shows each product's price and salable stock, a product's menu takes it off the shop or shows it again, and one price can be set on several variants at once.
- The products list shows how ready each product is for every channel and filters by a channel's ready or blocked products, a product's page says per language whether it is the base, translated or outdated, the history names who made each change, and prices count their days in the shop's own time zone.

### Changed

- A product created on its page, through the API or by an AI agent needs a name; imports and connected systems may still add one later.
- A product no longer needs images to count as ready for the storefront, unless the project chooses how many it needs in the Channels settings.

### Fixed

- Productr's pages let you correct and delete what you create, ask before a price of zero, stock below zero or a switch to manual release, and show the true state of every channel.
- A product without a picture now shows in the shop with a placeholder image, and its page opens.
- Set price takes the variants you tick, Copy family copies its variants, and a channel's missing items open the field to fill.
- The Productr admin explains refusals with the column, the value and the taken SKU, marks products the shop does not show, orders images visibly, and asks before closing a dialog with unsaved input.
- Every Productr dialog asks before closing with what you typed or ticked, and replacing a product's cover image asks first.

## [2026-12-23]

### Added

- Productr imports Excel workbooks (XLSX) as it imports CSV files, and exports the catalogue as either.
- A product's history shows the prices and stock people and connected systems set, who set them, and the variants deleted, with what was done to them before.
- A variant's SKU, GTIN and option values can be corrected on the product page, and a variant can be deleted together with its prices and stock.
- An import can now replace values someone set in Productr with the file's values when you choose it before starting, and the preview shows which values it replaces.
- Every type of attribute, descriptions, weights and dimensions included, can be edited on the product page.
- The Products list shows each product's picture as a small thumbnail, the one the shop shows first, or its first variant's when it has none.

### Changed

- A product, or one of its variants, that an open order still holds is kept until the order is shipped or cancelled, and a bulk delete skips it and says so.
- **Breaking:** Deleting a product or a variant through the API needs a token with the new scope Delete products; a token with Write products alone can no longer delete.
- Products show how many required fields are filled rather than a completeness that could read as ready, and a channel's missing fields say when the product's family lacks them, with a link to add them.

### Fixed

- The latest imports and exports show a finished export as done without a reload, and saved views offer Save changes only when the list has changed and mark the views you share.
- Colour, size and other list options are chosen from the attribute's options when a product or variant is added, and a missing option can be added right there.
- Editing a value asks to confirm replacing a connected system's value only when such a value exists.
- New product chooses the family's variant structure by itself when the family has only one.
- The Products page says why export is not available while storefront filters are set.

## [2026-12-22]

### Added

- Price lists can now hold the manufacturer's recommended retail price or your cost price; no shop ever charges either, cost prices are seen only by those allowed to see them, and they see the margin beside each market's price.
- Save the products list's filters and columns as named views, keep them for yourself or share them with your project, and open them again in one click.

## [2026-12-21]

### Added

- Choose how the shop takes your products: automatically once they are ready, only after you release each one, or always, and release or withdraw products from a product's page or many at once from the product list.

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
