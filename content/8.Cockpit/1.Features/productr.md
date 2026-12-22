---
title: Productr
description: Work with Productr, the project's product information, in the Cockpit. Keep prices in price lists of four kinds, including the manufacturer's recommended retail price and your cost price, and see the margin beside each market's price.
seo:
  title: Productr | Cockpit
sitemap:
  loc: /cockpit/features/productr
  lastmod: 2026-12-22
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-22
  commit: 78eea1e4eb7f
  sources:
    - packages/app-productr/laioutr.manifest.json
    - apps/pim-api/admin/src/messages/en.json
    - apps/pim-api/admin/src/features/prices/MarketPriceLists.tsx
    - apps/pim-api/admin/src/features/prices/MarketPriceReasons.tsx
    - apps/pim-api/src/plugins/prices/README.md
    - apps/pim-api/src/plugins/prices/const/vocabulary.ts
    - apps/pim-api/src/plugins/prices/business/margins.ts
    - apps/pim-api/src/plugins/prices/api/priceRoutes.ts
  entries:
    - productr@2026-12-22#price-lists-can-now-hold-the-manufacturer-s-recommended-reta
---

## Productr

**Productr** keeps the project's product information: products and their variants, categories, associations, prices and stock. Open it in the project sidebar under **Productr**. Its pages are **Overview**, **Products**, **Categories**, **Associations**, **Prices**, **Stock**, **Import and export**, **Data model**, **Data quality**, **Channels** and **API access**.

This page covers its price lists.

### Price lists

A **price list** holds one price per variant and quantity, in one currency, each price with its validity. You create price lists on [Prices](https://cockpit.laioutr.cloud/o/_/p/_/appadmin/productr/prices) with **New price list**, and set a variant's price on its product's **Prices** tab. A list's currency must be one a market of the project sells in, and the list says whether its prices include tax.

Every price list has a **kind**, chosen when you create it. **Change kind** changes it later.

| Kind | What it holds | Does a market charge it? |
| --- | --- | --- |
| **Regular** | The price a market charges. A market takes a variant's regular price from the first regular list in its order that holds one. | Yes |
| **Sale** | A reduced price. It is paid when it is below the market's regular price, or when the market has no regular price; the regular price is then shown struck through. | Yes |
| **Recommended retail price** | The manufacturer's recommended retail price. | No |
| **Cost price** | What you pay for a product. | No |

Changing a kind applies at once to every market that holds the list. The kind is not kept in the price history, so the lowest price before a sale reads the list's earlier prices with its current kind too.

### Recommended retail prices and cost prices

No shop ever charges a recommended retail price or a cost price. Only regular and sale lists can be added to a market on **Prices per market**, and Productr refuses to turn a list that a market holds into a recommended or cost list: take it out of its markets first. A storefront, a product feed and the other products of the platform therefore never see these prices.

A recommended retail price stays in the catalogue: you see it on the product, in import and export files, through the API and to agents.

A cost price is seen only by people allowed to see cost prices, through the permission **See cost prices and margins**, which Project Managers and above hold by default. For anyone else a cost list does not exist: it is missing from **Prices**, its prices are missing from the product page and from exports, and they cannot set a price on it. API tokens never see cost lists. Creating a cost list, or giving a list that kind, also needs this permission.

### Margin per market

When you may see cost prices, a product's **Prices** tab shows a **Margin** column in **Price per market**. Beside the price each market charges for one unit now, it shows the margin as an amount and as a percentage of that price, with the cost and the name of the cost list it came from.

The cost comes from the first cost list, by key, that holds a cost of one unit in force for the variant, in the market's currency and with the same tax mode as the market's price. Productr knows no tax rate, so it never sets a gross price against a net cost. Where no such cost exists, or the market's list does not say whether its prices include tax, no margin is shown. The margin says whether it is **gross** or **net**.

### Who may do what with prices

| Permission | Held by default by | What it allows |
| --- | --- | --- |
| See products | Content Manager and above | Open **Prices** and the products' prices |
| Edit products | Content Manager and above | Set and remove a variant's prices |
| Change the data model | Project Manager and above | Create, rename and delete price lists, change their kind, and order the price lists of a market |
| See cost prices and margins | Project Manager and above | See cost lists and margins, and create cost lists |
