---
title: Productr
description: Work with Productr, the project's product information, in the Cockpit. Model families and attributes, edit products and their variants, sort them into categories, link related products, keep prices and stock, check data quality, and decide which products the storefront shows.
seo:
  title: Productr | Cockpit
sitemap:
  loc: /cockpit/features/productr
  lastmod: 2026-12-29
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-29
  commit: e698d4bec117
  sources:
    - apps/cockpit/src/plugins/appcatalog/business/installCompatibility.ts
    - packages/app-productr/laioutr.manifest.json
    - apps/pim-api/admin/src/messages/en.json
    - apps/pim-api/src/plugins/model/README.md
    - apps/pim-api/src/plugins/prices/README.md
    - apps/pim-api/src/plugins/products/README.md
    - apps/pim-api/src/plugins/channels/README.md
    - apps/pim-api/src/plugins/quality/README.md
  entries:
    - productr@2026-12-22#price-lists-can-now-hold-the-manufacturer-s-recommended-reta
    - productr@2026-12-23#a-products-history-shows-the-prices-and-stock-people-and-con
    - productr@2026-12-23#a-variants-sku-gtin-and-option-values-can-be-corrected-on-th
    - productr@2026-12-23#the-products-list-shows-each-products-picture-as-a-small-thu
    - productr@2026-12-23#a-product-or-one-of-its-variants-that-an-open-order-still-ho
    - productr@2026-12-23#products-show-how-many-required-fields-are-filled-rather-tha
    - productr@2026-12-23#colour-size-and-other-list-options-are-chosen-from-the-attri
    - productr@2026-12-24#the-products-list-shows-each-products-price-and-salable-stoc
    - productr@2026-12-24#the-products-list-shows-how-ready-each-product-is-for-every-
    - productr@2026-12-24#a-product-created-on-its-page-through-the-api-or-by-an-ai-ag
    - productr@2026-12-24#a-product-no-longer-needs-images-to-count-as-ready-for-the-s
    - drift@2026-12-27
    - cockpit@2026-12-28#an-app-that-brings-its-own-shop-data-can-now-be-added-to-an
---

## Productr

**Productr** keeps the project's product information: products and their variants, categories, associations, prices and stock. The storefront reads its products from Productr, and [Translatr](/cockpit/features/translatr) and [Distributr](/cockpit/features/distributr) work with the same data.

Open it in the project sidebar under **Productr**. Its pages are:

| Page | What it is for |
| --- | --- |
| **Overview** | The catalogue at a glance: products, variants, families, required fields per language, data quality and readiness per channel |
| **Products** | The product list, with search, filters, saved views and changes in bulk, and each product's page |
| **Categories** | The category trees and their categories |
| **Associations** | The kinds of links between products, such as related products or accessories |
| **Prices** | Price lists, the price lists of each market and the shop's time zone |
| **Stock** | Stock sources, the sources each market sells from, and which source of orders reserves stock |
| **Import and export** | Products, prices and stock as CSV files or Excel workbooks, see [Productr import and export](/cockpit/features/productr-import-export) |
| **Data model** | Families, attributes, attribute groups and family variants |
| **Data quality** | What the checks find in the catalogue, and how severe each finding is |
| **Channels** | What each channel needs, how many products are ready for it, and how the storefront takes products |
| **API access** | Tokens for your own systems, see the [Productr API](/data-api/management-api/productr) |

The catalogue belongs to the project, so it is the same in every environment.

### Set up Productr

Productr needs two things: a license that includes Productr, and the Productr app installed in an environment from the [Marketplace](/cockpit/features/marketplace). As soon as both hold, the project is connected and Productr's pages appear in the sidebar. A new project starts with its languages and markets and a starter data model.

In an environment without another shop, Productr is the shop backend: the storefront takes its products, variants, categories, search and filters from Productr. You can also install it in an environment that already has a shop connected. Deploy the environment after the install, because its [Data providers](https://cockpit.laioutr.cloud/o/_/p/_/settings/data-providers) page lists an app only once the deployed storefront contains it. There you choose which of the two delivers products, categories and every other kind of data. Save your choice and deploy again to apply it. Where no app is chosen yet, the order of the apps decides, so the new app can already deliver data after the first deployment. Try this in an environment other than production first.

Each environment's storefront reads the catalogue with a key of its own, which the Cockpit issues and writes into the deployment; you set nothing by hand.

If the license ends or the app is removed from every environment, the storefronts stop reading the catalogue. The catalogue is kept and is read again once both hold again.

## Overview

The **Overview** counts the products, the variants, the families and the products without a family. **Completeness by language** shows, per language, the share of products whose required fields are filled: every value their family requires, on every variant. A channel can need more than that, see [Channels and release](#channels-and-release). A link shows the products that are not complete in a language.

The page also shows the **Data quality** findings and **Readiness by channel**, each with a link to its page.

## Data model

The data model decides which fields a product has. Open **Data model** to work on it.

- An **attribute** is a field, such as color, material or a care instruction. Each has a key that never changes once it is created, a name per language and a type.
- An **attribute group** gathers attributes on the product page, such as "Marketing" or "Technical data".
- A **family** groups products that share their attributes, such as shirts or shoes. It names the attributes its products have, which of them are **Required**, and which attribute names a product and which pictures it.
- A **family variant** says how a family's products vary: by one or two levels of axes, such as color, then size. Leave the second level empty for a family variant with one level. A product without a family variant is sold as one variant.

| Type | Holds |
| --- | --- |
| **Text**, **Rich text** | Words, plain or formatted |
| **Select** | One or more options from a list, each with a name per language |
| **Decimal number**, **Whole number**, **Number with unit** | Numbers, with or without a unit such as kg or cm |
| **Yes or no** | A yes or a no |
| **Date**, **Date and time**, **Time** | A point in time |
| **Link**, **Reference** | An address, or another record |
| **Asset** | An image or a file from the project's [Assetr](/cockpit/features/assetr) library |
| **Identifier** | A number that identifies the product, such as a manufacturer part number, an ASIN or a customs tariff number |
| **JSON**, **Group of fields**, **List**, **One of several shapes** | Structured values |

An attribute that is **Kept per language** holds one value per language. Option names and the names of attributes, groups and families are translated too; identifiers, numbers and codes are not.

**Override by a person** decides who wins when a connected system delivers a value. **Allowed** lets a person override the system's value. **Protected** keeps the system's value: a value a person sets is only kept aside. See [Values and their source](#values-and-their-source).

### What the storefront does with an attribute

The **Storefront** tab of an attribute sets how the storefront uses it:

- **Filter in the storefront**: **List**, **Swatches**, **Range**, **Intervals** or **Yes or no**, and its **Position among filters**. An attribute kept per language cannot be a filter.
- **Searchable**, with a **Search weight** from 1 to 10 that says how much a match in it counts.
- **Products can be sorted by it**, **Shown in product listings**, **Shown on the product page** and **Shown in comparisons**.
- For an axis of a family variant: how the product page offers it, as a **Dropdown**, **Swatches** or **Buttons**.

## Products

**Products** lists one row per product model, with its family, the number of its variants, the connected system it comes from, when it last changed and its **Required fields**, the share that is filled. A small picture shows the image the shop shows first, or the first variant's image when the product has none. Variants and languages are edited inside the product.

For one market, the list also shows each product's price and its salable stock over all variants. It is the market chosen above the list, or the project's first. One more column per channel shows the share of the channel's rules the product passes. An inactive product is marked **Inactive, not in the shop**, and an active one the shop does not show now is marked **Not in the shop**.

- **Search** finds a name, a model code, a SKU or a GTIN.
- **Add filter** narrows the list by a field: the family, whether the product is **Active**, when it last changed, its completeness in a language, or any attribute. Each filter has a condition, such as **contains**, **is any of**, **is between** or **is empty**.
- **Channel** lists only the products that are ready for a channel, or only those it blocks.
- **Columns** hides or shows the optional columns.
- The storefront's own filters, including the price in a market, narrow the list the way a shopper's filters do.

### Saved views

**Views** keeps a list as you set it up: its conditions, its family, its filters and its columns. The search and the market are not kept. **Save as new view...** names the view and, if you choose, shares it with everyone who sees products in the project. Your own views and the shared views are listed apart. **Save changes to** updates a view, and **Delete** removes it; deleting a shared view removes it for everyone. Each person keeps at most 50 views per project.

### Change products in bulk

Tick products in the list, or **Select all** matching products, then **Edit in bulk**. One change reaches at most 10,000 products; narrow the list first if more match. You can:

- **Set a value** of an attribute
- **Change the family**
- **Activate** or **Deactivate**
- **Add to categories** or **Remove from categories**
- **Link a product** or **Unlink a product** of an association type
- **Release to** a channel, or **Withdraw the release**, see [Channels and release](#channels-and-release)
- **Delete**

**Preview** says how many products the change reaches and names a few. After you confirm, the change runs in the background and reports how many products it changed, how many were already as asked and which could not be changed. **Delete** leaves out a product that an open order still holds, and reports it. Each product records the change in its history.

### A product's page

**New product** creates a product model of a family with its first variant. It needs a name, because the shop knows a product by its name; only an import or a connected system may add the name later. A color, a size or another axis kept as a list is chosen from the attribute's options. With the permission **Change the data model**, you can add a missing option right there. A product's page has these tabs:

| Tab | What it shows |
| --- | --- |
| **Attributes** | Name, model code, identifiers and the attributes of its family, by attribute group and per language |
| **Variants** | Each variant with its SKU, GTIN, price, stock per source and the quantity each market may sell. **Add variant** adds one with a value for each axis; each variant's row lets you edit or delete it. |
| **Prices** | Each variant's prices per price list, quantity and validity, the lowest price of the last 30 days, and **Price per market**. **Set price** sets one price on every variant you tick. |
| **Media** | The product's images, by the attribute of type **Asset** that holds them, picked from the media library. The numbers show the order in the shop, and the first image is the cover. |
| **Associations** | The products it links to, per association type |
| **History** | The changes people and connected systems made to values, variants, prices and stock, each with who made it. A change an AI assistant makes for a person is listed under that person. A deleted variant stays listed with what was done to it before. Stock that leaves with an order is not listed, nor are prices removed with their whole price list. |

The **Identifiers** of a product are its **Product ID**, which Productr sets and which never changes, its **Model code**, set once when the product is created, and one **External ID** per connected system, which that system uses to find the product again. SKU and GTIN sit on each variant. Every other number is an attribute of type **Identifier**.

Where the project has more than one language, a line above the tabs says how the product stands in each: whether it is the base language, translated, holds texts older than their original, or lacks required values.

Removing an image on **Media** only removes the product's reference. The file stays in Assetr.

**Delete product** removes the product model, its variants and their prices. A connected system that still delivers the product creates it again. To take a product off sale and keep its data, choose **Deactivate** in the product's menu instead: it disappears at once from the shop, every feed and every channel, and **Activate** brings it back.

### Correct or delete a variant

On the **Variants** tab, **Edit** on a variant's row corrects its SKU, its GTIN or the value of an axis, such as a size chosen wrongly. **Delete** removes the variant with its prices and its stock at every source. This cannot be undone.

A variant that an open order still holds cannot be deleted or given another SKU until the order is shipped or cancelled, and its product cannot be deleted either. A product keeps at least one variant: to remove the last one, delete the product.

### Values and their source

Each field keeps the value its source delivers and can carry an **override**. The storefront and the feeds read the effective value: the override if there is one, otherwise the source's value. Nothing is written back to the source. A badge beside each field says where its value comes from:

| Badge | Meaning |
| --- | --- |
| **Source** | The value a connected system or a file import delivered |
| **Override** | A value set by a person, or proposed by an agent and approved by a person. It wins over the source. |
| **Own value** | A value set in Productr on a field no system delivers |
| **Machine translation** | A translation [Translatr](#translations) wrote. A person's value and a connected system's value stay in front of it. |
| **Protected** | The attribute keeps its system's value; a value set here is only kept aside |

When the source's value changes under an override, the field shows **Source value changed**. **Keep override** keeps your value and marks the change as seen; **Take source value** clears the override. **Reset to source** clears an override at any time.

## Categories

**Categories** holds the category trees of the catalogue. A tree is a root of its own, such as the storefront's navigation or a marketplace's categories. Each category has a key, a name, a description, a slug, an SEO title and an SEO description per language. A language without a slug of its own uses the shared slug; left empty, the shared slug is made from the key.

When a slug changes, its old address keeps leading to the category until another category takes it. The same holds for a product's slug. A category's SEO title and description are what search engines show for its page; left empty, the page takes the category's name and the start of its description.

A product sits in any number of categories, in any tree, and one of them is its **primary** category: its path is the product's breadcrumb. Choose them on the product, or for many products with **Edit in bulk**. Only an empty tree can be deleted.

The menus of the storefront's header and footer stay in [Contentr](/cockpit/features/content-collections#menus).

## Associations

**Associations** sets up the kinds of links between products, such as related products, up-sells, cross-sells, accessories, spare parts or your own kinds. A type is one of:

| Shown | Use it for |
| --- | --- |
| **One-way** | Links shown on the product that names them, as up-sells and accessories are |
| **Two-way** | Links shown on both products, as related products are |
| **One-way, with quantity** | Links that each carry a quantity, as the parts of a bundle or a set do |

A type's key and how it is shown are fixed once the type exists. Set a product's links on its **Associations** tab, in the order you choose, or for many products with **Edit in bulk**. A list holds up to 100 products per type, and a product up to 500 links. Deleting a type removes its links from every product; the products stay.

To show linked products in your shop, open the product page in Studio, add a product slider and choose the type's template under **Associated products**. Studio offers a template for each of the types every project starts with: related products, up-sell, cross-sell and accessories. The slider lists the linked products in the order set here, and only those on sale in the visitor's market. The **Associations** page and a product's **Associations** tab say this too, and on the tab each linked product's name is a link that opens that product.

## Prices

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

A price that changes keeps the one it replaces, so the lowest earlier price stays known. A product's **Prices** tab shows the **Lowest price, 30 days** of each variant, and **Price per market** says which price list each market takes for a variant and why the others were passed over.

### The shop's time zone

The days a price is valid start and end at midnight in the **Shop time zone**, which you set on **Prices**. It is UTC until you choose another. Changing it needs the permission **Change the data model**. Prices already set keep the moments they were saved with, so their first or last day may then read one day earlier or later.

### Recommended retail prices and cost prices

No shop ever charges a recommended retail price or a cost price. Only regular and sale lists can be added to a market on **Prices per market**, and Productr refuses to turn a list that a market holds into a recommended or cost list: take it out of its markets first. A storefront, a product feed and the other products of the platform therefore never see these prices.

A recommended retail price stays in the catalogue: you see it on the product, in import and export files, through the API and to agents.

A cost price is seen only by people allowed to see cost prices, through the permission **See cost prices and margins**, which Project Managers and above hold by default. For anyone else a cost list does not exist: it is missing from **Prices**, its prices are missing from the product page and from exports, and they cannot set a price on it. API tokens never see cost lists. Creating a cost list, or giving a list that kind, also needs this permission.

### Margin per market

When you may see cost prices, a product's **Prices** tab shows a **Margin** column in **Price per market**. Beside the price each market charges for one unit now, it shows the margin as an amount and as a percentage of that price, with the cost and the name of the cost list it came from.

The cost comes from the first cost list, by key, that holds a cost of one unit in force for the variant, in the market's currency and with the same tax mode as the market's price. Productr knows no tax rate, so it never sets a gross price against a net cost. Where no such cost exists, or the market's list does not say whether its prices include tax, no margin is shown. The margin says whether it is **gross** or **net**.

## Stock

A **source** is a place stock is kept, such as a warehouse or a store, with a key, a name and an address. Imports name a source by its key, which cannot be changed later. Every project has a **Default** source, which is always enabled.

- **Set stock** on a variant sets the quantity a source holds of it.
- **Stock per market** sets, for each market, the sources it sells from, in order. A market with no source sells from the default source. Each market sells what its sources hold, less what open orders hold of them.
- **Disable** stops every market from selling from a source until you enable it again; its quantities and its place in each market's order are kept. A source that still holds stock, or whose markets still hold reservations of open orders, cannot be deleted.

### Orders reserve stock

An open order holds back what it ordered until it ships or is cancelled. **Orders reserve stock** lists the connected sources of orders, such as a checkout, with their open orders and the units they reserve. One source of orders reserves stock; the orders of the others reserve nothing.

The first source connected reserves stock by itself. When a second one connects, the first keeps reserving until you choose otherwise with **Reserve from this source**. The dialog shows what each source's orders hold now. Keep the previous source connected until its open orders have shipped or been cancelled, so that what they hold comes back.

## Data quality

**Data quality** lists what the checks find in the catalogue. The checks run on every write, only on the data Productr holds, and each finding leads to the field to fix.

| Check | Suggested action |
| --- | --- |
| A GTIN with a wrong check digit | Correct it at the source or override it |
| A GTIN used by more than one variant | Decide which variant it belongs to |
| A number in another unit than its attribute's | Convert it to the unit of the attribute |
| A translation older than its original | Translate it again |
| A source value that changed under an override | Keep the override or take the source value |
| A color without an image of that color | Add an image of the color |
| A struck-through price above the lowest price of the 30 days before the reduction | Lower the struck-through price, or remove it |

Each check has a severity: **Notice**, **Warning**, **Error** or **Off**. Changing a severity applies for everyone in the project. Switching a check off deletes its findings; switching it on checks every product again in the background.

## Channels and release

**Channels** shows every output of the catalogue and how many of its products are ready for it:

- **Own channels**: the storefront (**Frontend**).
- **Agents**: agents that search and compare products over MCP.
- **Channels through Distributr**: every active feed of the production environment. A feed's required fields come from [Distributr](/cockpit/features/distributr) and are not defined again in Productr.
- **Inside the platform**: other products that read product data, such as the checkout.

Channels marked **Planned** show what they will need and count nothing yet. A channel's **Readiness policy** lists its rules and the share of products that pass each one; a product is ready when it passes them all. The storefront asks for a price on every variant in the first market, a name and a description in every language of the project, a slug, every required attribute of the family and a valid GTIN where one is set. **Blocked products** lists the products a channel blocks and what each one lacks.

The storefront asks for no image unless you want it to. Under **Images** on the **Frontend** channel, choose how many a product needs, from **None needed** to at least 10. Every product is then counted again. With the release mode **Automatic when ready**, products with fewer images leave the shop. A product without an image is shown in the shop with a placeholder.

What a product lacks for a channel is listed on its page too, and leads to the field to fill. A field that the product's family does not have says so, and **Add it to the family** opens the family in the data model.

### How the storefront takes products

The storefront's **Release** mode decides which active products the shop shows. In every mode, a product needs a variant on sale in the market:

| Mode | The shop shows |
| --- | --- |
| **Always** | Every active product with a price, ready or not |
| **Automatic when ready** | An active product only while the storefront's readiness policy blocks nothing of it |
| **Manual release** | Only products a person released, on the product's page or with **Edit in bulk** |

A release is refused for a product that is inactive or that the channel still blocks. Once given, a release stays until it is withdrawn. Changing the mode takes effect at once. When you switch to **Manual release** and products in the shop now can be released, the dialog offers to release them first, so that the shop keeps showing them.

## Translations

With a Translatr license, [Translatr](/cockpit/features/translatr) translates Productr's products as one of the shop's kinds of content: their names, descriptions and other texts kept per language, on the product and on its variants. A translation Translatr writes back is stored as the value's **Machine translation**. A value a person set, or a connected system delivered, in that language stays in front of it. A product's **History** lists the machine translations written.

## With an AI assistant

Larry Copilot and AI tools connected over [Laioutr MCP](/agent-api/laioutr-mcp/supported-tools) use Productr's tools, named `app_productr_*`. They search products and read their values, variants, prices, stock, categories and associations, and do what the pages let you do: create products and variants, set values, prices and stock, change the data model, categories and association types, run bulk changes, imports and exports, release products and change the release mode. Each tool asks for the same permission as the page, and the assistant asks you before it changes anything.

## Who may do what

| Permission | Held by default by | What it allows |
| --- | --- | --- |
| See products | Content Manager and above | Open every Productr page except API access, and save your own views |
| Edit products | Content Manager and above | Create, change and delete products and variants, set prices and stock, change products in bulk, import and export files, release products |
| Change the data model | Project Manager and above | Change families, attributes, groups and options, categories, association types, price lists and their kinds, stock sources and the sources of each market, the source of orders that reserves stock, data quality checks, the shop's time zone, the release mode and how many images the storefront asks for |
| See cost prices and margins | Project Manager and above | See cost lists and margins, and create cost lists |
| Manage API access | Owner and Developer | Issue [API tokens](/data-api/management-api/productr) that read, and revoke any token |
| Issue API tokens that write | Owner | Issue tokens with a scope that writes or deletes |

## Related pages

- [Productr import and export](/cockpit/features/productr-import-export)
- [Productr API](/data-api/management-api/productr)
- [Translatr](/cockpit/features/translatr)
- [Distributr](/cockpit/features/distributr)
- [Assetr](/cockpit/features/assetr)
