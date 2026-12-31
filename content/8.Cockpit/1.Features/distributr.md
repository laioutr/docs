---
title: Distributr
description: Generate product data feeds for Google, Meta, AWIN, idealo and eBay from your storefront, and publish each one at a stable address the channel fetches on its own.
seo:
  title: Distributr | Cockpit
sitemap:
  loc: /cockpit/features/distributr
  lastmod: 2026-12-31
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-31
  commit: 05eb6538ca28
  sources:
    - apps/cockpit/src/plugins/catalogreader/business/listedCategories.ts
    - apps/cockpit/src/plugins/distributr/business/StorefrontMenus.ts
    - apps/cockpit/src/plugins/distributr/business/FeedRunService.ts
    - apps/cockpit/src/plugins/distributr/manifest.json
    - apps/cockpit/src/plugins/distributr/ui/FeedDetailPage.tsx
    - apps/cockpit/src/plugins/distributr/ui/ChannelsPage.tsx
    - apps/cockpit/src/plugins/distributr/business/FeedGenerator.ts
    - apps/cockpit/messages/en.json
  entries:
    - distributr@2026-11-23#a-new-partner-channel-exports-the-product-and-variant-data-y
    - distributr@2026-10-06#distributr-has-its-own-channels-and-feed-health-pages-beside
    - distributr@2026-10-19#feed-list-columns-fit-their-content-each-row-shows-its-envi
    - distributr@2026-10-01#a-paused-feeds-run-now-is-greyed-in-the-feed-list-open-the
    - distributr@2026-10-15#distributr-comes-in-sizes-s-m-and-l-enterprise-can-be-boug
    - laioutr@2026-10-07#ask-larry-sets-up-and-checks-product-feeds-for-you-showing
    - laioutr@2026-10-08#ask-larry-checks-that-a-product-feed-is-ready-and-says-what
    - laioutr@2026-09-16#a-feed-can-now-exclude-categories-brands-and-skus-by-list
    - drift@2026-12-22
    - distributr@2026-12-29#feeds-from-a-shop-that-does-not-report-a-products-categories
    - drift@2026-12-31

---

## Distributr

**Distributr** turns your catalogue into the file a marketing channel expects and publishes it at a web address that never changes. You set up one **feed** per channel and market; Cockpit reads your storefront on a schedule, writes the file, and the channel downloads it whenever it likes. Open **Distributr** from the project sidebar.

| Page | What it shows |
| --- | --- |
| **Channels** | Where the product data of the environment goes: each channel in use with its feeds and how they run, and the channels you can connect. **Connect channel** leads to **Feeds**, where you create the feed |
| **Feeds** | Every feed of the project in one list, with the **Environment** whose shop it reads, its last run and an actions menu per row |
| **Feed health** | How the feeds of the environment ran in the last 30 days: the last run of each, its rows, and how many runs succeeded or failed |

A feed reads the **same storefront your visitors see**, not the shop system behind it. So a product that is hidden, out of stock, or priced differently for one market appears that way in the feed too.

### How it fits together

```mermaid
flowchart LR
  SF[("Storefront catalogue")]
  MAP["Column mapping"]
  BIND["Field bindings"]
  MV["Market values"]
  RUN{{"Run"}}
  FILE["Feed file"]
  ADDR(["Feed address"])
  CH["Google · Meta · AWIN<br/>idealo · eBay"]

  SF --> RUN
  MAP --> RUN
  BIND --> RUN
  MV --> RUN
  RUN --> FILE
  FILE --> ADDR
  ADDR --> CH
```

Three things shape what the file contains. The **column mapping** says which column carries what. The **field bindings** say where your particular shop keeps each value. The **market values** supply the things that are your decision rather than a fact about a product — what delivery costs, for instance.

When the project's catalogue is in [Productr](/cockpit/features/productr), Productr's **Channels** page lists every active feed of the production environment with the fields it requires, as Distributr reads them, and counts which products still lack one. **Open in Distributr** leads back to the feed. The required fields are set here, in Distributr, and never a second time in Productr.

### Channels

Each channel comes with a ready **template**: the columns that channel asks for, named the way it reads them, in the order it expects.

| Channel | File type | One row per |
| --- | --- | --- |
| Google Shopping | Tab-separated | Variant |
| Meta Commerce | CSV | Product |
| AWIN | CSV | Variant |
| idealo | CSV | Variant |
| eBay File Exchange | Tab-separated | Variant |
| Partner channel | CSV | Variant |

Templates follow each channel's own published specification — including the column names that look misspelled but are not. idealo really does read `decription`, and correcting it breaks the import.

::callout{type="info"}
Some channels also offer an older **legacy** template, kept for accounts already set up against it. Choose the specification template for a new feed: that is the one kept in step with the channel's current documentation.
::

The **Partner channel** follows no marketplace's specification. It exports the product and variant data your shop provides, for a partner who maps the file to their own system. Its columns are the same whatever shop system runs behind the storefront; a field your shop does not answer stays empty.

### Creating a feed

**Create feed** asks for the basics. The feed arrives with its channel's mapping already filled in.

- **Name**: what the feed is called in the list.
- **Channel**: decides the columns, the file type, and whether each row is a product or a variant.
- **Market**: decides which catalogue, prices and currency the feed reads.
- **File name**: the extension follows the format, so the name and the file cannot disagree.
- **Encoding**: UTF-8 or ISO-8859-1. UTF-8, unless the channel account expects otherwise.
- **Format**: leave it at the channel's own. Only change it if your channel account expects something else.
- **Refresh**: **Manual only** (the default), or every 3, 6, 12 or 24 hours.

On the feed's own page you then set where it reads from:

- **Storefront endpoint**: the address your storefront answers on, for example `https://shop.example.com`. A feed without one cannot run.
- **Product URL**: see [Product links](#product-links).
- **Locale**: one of the project's languages, the language the feed is written in. Left empty, it is derived from the storefront endpoint.
- **Currency**: leave empty to use the market's own.

### The feed address

Every feed has a public **Feed address**, shown on its page with a copy button. You can hand it to a channel **before the feed has ever run** — which matters, because setting up a channel account starts with pasting a URL.

The address contains a long random token, so nobody can guess it from your project or market name. Each run replaces the file behind that address; the address itself never changes.

### Column mapping

A feed's page lists its columns in a table you can edit, reorder and extend. Each column has:

- **Channel column** — the heading the channel reads. Rename it only if your account expects something different.
- **Source field** — which value from your catalogue fills it.
- **Transform** — how that value is turned into what the channel accepts: a price with its currency, an availability word from that channel's own list, a category path with the right separator.
- **Constant** — a fixed value written into every row, whatever the product says.
- **Fallback** — used only when everything above comes out empty.
- **Prefix / suffix** — text wrapped around the result, such as a unit.

::callout{type="info"}
**A fallback is not the same as a constant.** A constant overwrites the product's own value. A fallback only fills in a blank, so a product that does have its own value keeps it. Use a fallback for something true of your whole catalogue that your shop has no field for — a marketplace condition code, or a delivery time that is the same for everything.
::

### Where a field lives

A template asks for a field by name — `gender`, `gtin`, `taxonomy` — without saying where your shop keeps it, because every shop keeps it somewhere different. You answer that once per project, as a **channel input** binding, and every feed that needs the field uses it.

Cockpit suggests the fields your storefront actually returned for a real product, so you are picking from things that exist and are filled in.

Leaving a field unbound is not fatal. The feed still generates, that column is empty, and the run tells you which one.

### Where the category comes from

Columns such as `categoryPath` for idealo or `product_type` for Google Shopping carry a product's category. What fills them depends on the connector of your shop.

When the connector reports the categories of each product, the column joins their names. The **Transform** decides how: `categoryPath` puts the market's **Category separator** between them, and `categoryPathTight`, which some legacy templates use, always writes `>` without spaces. The connector reports which categories a product is in, not how they are nested, so the result is not always a path.

When it does not, as with Shopify, Distributr takes the categories from your storefront's navigation menus. It reads up to five menus that the global sections and pages of the environment show, and keeps the path each menu nests a category by, such as `Shoes > Running > Trail shoes`. A product takes the deepest category that lists it. If no menu links to a category, Distributr uses the storefront's list of categories instead, where the connector offers one, and the column holds the category's name alone. Shopify's connector offers no such list, so a Shopify storefront needs a menu that links to its categories.

A product that no category lists has an empty category column. If your storefront links to categories neither from a menu nor from a list, the column stays empty for every product, and a feed with a category exclusion or a condition on the category stops with an error. To fill a column from another value, change its **Source field** in the column mapping.

### The ID of each row

A channel tells its rows apart by one column, such as `id` for Google Shopping, and every value in it has to be unique across the file. On Google Shopping, AWIN, idealo and eBay, whose rows are variants, the template fills that column with the variant's SKU, and with the product's ID where the variant has no SKU.

A product with several variants would then repeat the product's ID on every row without a SKU, and the channel would keep only one of those rows. So on a product with several variants, each variant row takes the variant's SKU, else its GTIN, else the product's ID followed by a hyphen and the variant's ID (the last part of it, where the shop's ID is a path such as `gid://shopify/ProductVariant/123`). Where that last one would be longer than 50 characters, the variant's ID alone is used. The column's transform, prefix and suffix still apply to the value. A product with one variant keeps what the column gives it: its SKU, else the product's ID.

The same holds for a feed saved without the template's SKU source on its ID column: each variant row of a product with several variants still takes its own SKU first.

When a feed already ran with such products, the IDs of their variant rows change on the next run, so the channel treats those rows as new items.

### Market values

Some values are a decision rather than a fact about a product. You set them on each feed, for the market it serves.

- **Ships to** — the country a delivery offer applies to. Without it the offer is left out entirely, because a delivery price with no country applies nowhere.
- **Service name** — what to call the delivery service, for example `Standard`.
- **Shipping rate** and **Free above** — what delivery costs, and the order value above which it is free.
- **Decimal separator** and **Category separator** — what your channel account expects in a price and in a category path.
- **New for** and **Top seller from** — how long a product counts as new, and the sales figure above which it is a top seller.
- **Reference** — small dictionaries that translate your shop's own words into a channel's. Your shop says `Damen`; Google wants `female`, and nothing can work that out on its own.

### Which products go in

A feed can require products to be **in stock** or to **have an image**, set a **minimum price**, and add conditions on any other field. Separately, **Exclusion lists** remove products by category, brand or SKU, one entry per line, after the filter has run. Excluding a category excludes everything under it. Use them for the items no rule would ever describe.

Whatever a rule removes is counted, rule by rule. So if a feed suddenly has half the products, you can see which rule did it.

### Running a feed

A feed regenerates on its **Refresh** interval. You can also run one by hand: with **Run now** in the row's actions menu on **Feeds**, or with **Generate** on the feed itself. A feed set to **Manual only** shows as **paused** and runs on no schedule; the list does not run it, so open it with **Edit** and choose **Generate**. A manual run asks you to confirm: a large catalogue takes minutes, cannot be stopped once it starts, and reads your live storefront while it is serving shoppers.

If a run is interrupted it continues from where it stopped instead of starting over, and a feed that is already running will not start a second time. The list shows progress in the row, so you can tell a long run from a stuck one without opening it.

When several feeds of the same environment come due together and have the same storefront endpoint, market, language and currency, they can share a single read of the catalogue. Five such channels then cost one pass over your products, not five. Two kinds of feed can run on their own: a **Partner channel** feed always reads alone, and a feed that needs categories joins only a read that was started for a feed that needs them too.

### What a run tells you

The run log names exactly what it is talking about:

- a column the channel **requires** that came out empty;
- a column only your **channel account** can fill — a marketplace's own category number lives in that account, and no catalogue has it. This is what gets a file rejected on the first upload, and nothing else warns you about it;
- two rows with the **same ID**, which a channel reads as one product replacing the other;
- a **link** that would have been a slug instead of a full address;
- where the **categories** came from when the shop's connector does not report them, and how many products are in none of them;
- which parts of your catalogue the run asked for — the first thing to check when a column is unexpectedly empty.

If a run had to leave something out, it says so. If it could not start at all, it says why.

### Product links

Most channels need a web address for every product. Cockpit builds it from your own product page setup, so it matches where a visitor would actually land.

If your product pages are set up in an unusual way, you can write the address pattern yourself in **Product URL** — `https://shop.example.com/p/{slug}` — and that is used as-is. Leave it empty and Cockpit works the address out for you.

### What your license includes

Distributr comes with its own license, in sizes. Each feed counts as one channel of its environment. **Feeds** shows how many channels the license includes and how many are in use; once all are in use, **Create feed** is greyed and a larger Distributr license allows more. The feeds you have keep running.

The largest feed's products are shown against the SKUs the license includes. That number is fair use: a feed is never stopped for going over it.

### Larry Copilot

Larry Copilot can list your feeds, read a feed and its runs, report feed health, and check whether a feed is ready to run and what is missing, such as a storefront endpoint or a required column without a source. He creates and changes feeds once you confirm the change he shows you. Starting a run stays with you: press **Run now** or **Generate**. He does not see a feed's address, because it works like a password to the file.
