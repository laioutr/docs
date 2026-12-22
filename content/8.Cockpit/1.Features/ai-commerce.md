---
title: AI Commerce
description: Follow how your production catalog reaches AI Commerce. Start an export, confirm held deletions, choose where categories come from, check the state of each recommendation model, and see the shopper events and the searches and recommendations served.
seo:
  title: AI Commerce | Cockpit
sitemap:
  loc: /cockpit/features/ai-commerce
  lastmod: 2026-12-22
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-22
  commit: eb0a3c824b2d
  sources:
    - apps/cockpit/src/plugins/aicommerce/README.md
    - apps/cockpit/src/plugins/aicommerce/manifest.json
    - apps/cockpit/src/plugins/aicommerce/const/exportStates.ts
    - apps/cockpit/src/plugins/aicommerce/const/exportProblems.ts
    - apps/cockpit/src/plugins/aicommerce/business/catalogItem.ts
    - apps/cockpit/src/plugins/aicommerce/business/DeltaListing.ts
    - apps/cockpit/src/plugins/aicommerce/ui/ExportPage.tsx
    - apps/cockpit/src/plugins/aicommerce/ui/ExportRunTable.tsx
    - apps/cockpit/src/plugins/aicommerce/ui/ModelStates.tsx
    - apps/cockpit/src/plugins/aicommerce/ui/modelBadge.ts
    - apps/cockpit/src/plugins/aicommerce/ui/DeltaStatus.tsx
    - apps/cockpit/src/plugins/aicommerce/ui/EventUsageCard.tsx
    - apps/cockpit/messages/en.json
    - packages/app-ai-commerce/README.md
  entries:
    - cockpit@2026-12-11#the-ai-commerce-page-shows-when-your-shop-s-latest-product-c
    - cockpit@2026-11-30#ai-commerce-now-opens-from-the-project-section-of-the-projec
    - cockpit@2026-11-30#the-ai-commerce-page-now-has-the-page-background-and-header-
    - cockpit@2026-11-26#ai-commerce-explains-what-a-paused-recommendation-model-mean
    - cockpit@2026-11-26#ai-commerce-shows-every-recommendation-model-s-state-and-che
    - cockpit@2026-11-26#ai-commerce-shows-how-many-shopper-events-it-received-in-the
    - cockpit@2026-11-26#see-your-catalog-exports-to-ai-commerce-start-one-and-confir
    - cockpit@2026-11-26#the-ai-commerce-card-shows-how-many-recommendations-your-sto
    - cockpit@2026-11-26#the-ai-commerce-usage-card-shows-how-many-searches-were-serv
    - cockpit@2026-11-25#ai-commerce-now-opens-from-settings-in-the-project-menu
    - laioutr@2026-12-11#products-you-put-online-change-or-take-offline-in-your-shop-
    - laioutr@2026-12-09#ai-commerce-s-search-now-also-receives-each-product-s-title-
    - laioutr@2026-12-09#ai-commerce-no-longer-sends-a-product-s-custom-fields-so-its
    - laioutr@2026-11-30#ai-commerce-now-includes-each-product-s-page-address-in-the-
    - laioutr@2026-11-26#ai-commerce-now-finishes-its-nightly-catalogue-updates-by-it
---

## AI Commerce

**AI Commerce** gives your storefront product recommendations, product search and search suggestions that learn from what your shoppers look at. It works from a copy of your production catalog. The **AI Commerce** page in the Cockpit shows how that catalog gets there: every export, the changes sent between exports, the state of each recommendation model, and what shoppers sent and were served.

Open **AI Commerce** from the **Project** section of the project sidebar, after **Environments**, **Domains** and **Channels**, or go to [AI Commerce](https://cockpit.laioutr.cloud/o/_/p/_/aicommerce). The page refreshes by itself every 30 seconds.

### Who may use it

- **Project Manager** and the roles above it (**Developer**, **Owner**) open the page, start exports, set the category field and confirm deletions. A **Content Manager** does not see the entry.
- The project's license must include AI Commerce. Without it, the entry is not in the menu. Licenses are on the organization's [Licenses](/cockpit/organisation/licenses) page.
- A [custom role](/cockpit/organisation/roles) can be given the page on its own, or together with the single permissions **Start exports** (start an export and set the category field) and **Confirm deletions**.

## Setting it up

AI Commerce is set up when the AI Commerce app (`@laioutr-app/ai-commerce`) is installed in the **production** environment of a licensed project. Install it like any other app, on the [Apps](/cockpit/features/apps) page.

1. Installing the app in production starts the setup. Until it is finished, the page says **AI Commerce is still being set up for this project. Exports start once it is ready.** **Start export** stays greyed out meanwhile.
2. Once AI Commerce is ready, the Cockpit writes its keys into the app's settings. Production gets a server key and a public key; every other environment that has the app gets a server key only. There is nothing to enter by hand, and a key changed by hand is replaced at the next check.
3. The first export starts at once. It shows in the list as **First export**.

::warning
Promoting app settings from another environment into production replaces production's keys. The running production build still holds the old keys, which stop working within 5 minutes: shopper events are refused and nothing reaches AI Commerce until production is deployed again. When you promote into production, choose to deploy afterwards (see [Environments](/cockpit/features/environments)).
::

If the app is removed from production, AI Commerce is kept for 7 days. Installing the app again within that time picks up where it left off. After 7 days, the project's AI Commerce data is deleted and its keys stop working.

## Catalog exports

An export reads your production catalog through the production storefront and sends it to AI Commerce. Exports start in three ways:

| Shown as | When |
| --- | --- |
| **First export** | As soon as AI Commerce is ready for the project |
| **Nightly** | Every night, from 01:00 UTC |
| **Started by hand** | When you press **Start export** in the page header |

**Start export** says **Export queued. It starts within ten minutes.** It is greyed out while AI Commerce is not ready, and while another export of the project is still reading or importing. Only one export per project runs at a time.

### What an export reads

An export reads production as its default market shows it: that market's domain (or the hosting address, where the market has no domain), its language and its currency.

- Each product goes with its title, description, brand, price and original price, availability, images and category, and the address of its product page on the storefront.
- Titles and descriptions are also read in the other languages your active markets serve, up to 10 languages.
- Only these standard fields are sent. A shop's custom fields are not, so search offers no filters made from them.
- A sold-out product is sent as out of stock.

### The export list

The list shows the 30 newest exports, newest first. Before the first export it says **No export yet.**

| Column | What it shows |
| --- | --- |
| **Started** | When the export started, and how (**Nightly**, **Started by hand** or **First export**) |
| **State** | Where the export stands. A held export says why, and a failed one says what went wrong |
| **Read** | Products read from the storefront |
| **Sent** | Products sent to AI Commerce |
| **Rejected** | Products that could not be sent or that AI Commerce did not accept. Hover the number to see up to 20 of them with the reason |
| **Deleted** | Products removed from AI Commerce because the export no longer found them. Shown for **Done** exports only |
| **Uncategorized** | Products sent without a category (see [The category field](#the-category-field)) |

| State | Meaning |
| --- | --- |
| **Queued** | Waiting to start. Nothing has been read yet |
| **Reading** | Reading the storefront and preparing the catalog |
| **Importing** | AI Commerce is taking in the catalog |
| **Done** | Finished. Products the export did not find were removed |
| **Waiting for you** | Imported, but nothing was deleted. See [Held exports](#held-exports-and-confirm-deletions) |
| **Failed** | Stopped. The line under the state says why |

### Held exports and Confirm deletions

An export removes the products it did not find only when it can trust what it read. Otherwise it imports what it read, deletes nothing, and ends as **Waiting for you** with one of these reasons:

- **The read did not reach the whole catalog, so nothing was deleted.** The storefront did not return every product, for example because it was slow or because its search could not list them all.
- **The catalog shrank by N % since the last export, so nothing was deleted.** The export found more than 20 % fewer products than AI Commerce may still hold.

This protects your recommendations and search from a storefront outage: a short read never empties the catalog. A held export does not stop the next night's export.

When the products really are gone, the newest held export shows **Confirm deletions**. The dialog asks **Delete the products this export did not find?** and says how many products it deletes. Confirming removes them from AI Commerce.

- Only the newest export can be confirmed. An older held export offers no button, because confirming it would bring back an older catalog.
- When the number of products to delete is not known, the export says so and cannot be confirmed. The next export counts them again.

### When an export stops

Most problems clear up by themselves: the line under the state says so, for example **The storefront asked for a pause. The export goes on by itself.** or **... The next export tries again.** A few need a change on your side:

| Message (shortened) | What to do |
| --- | --- |
| The production environment has no active market | Set a market of production to active in [Markets](/cockpit/features/markets) |
| The production environment has several markets and none is the default | Mark one market as the default |
| The default market of the production environment has no single language | Give the default market one language |
| The default market ... has no domain, and the production environment has no hosting address | Give the default market a domain, see [Domains](/cockpit/features/domains) |
| The storefront returned no product that could be sent | Check that production's storefront shows products |
| The confirmed import did not start | Press **Confirm deletions** again |

## The category field

Every product goes to AI Commerce with a category. The **Category field** says where your storefront returns a product's category path, for example `specs.categoryPath`.

- Write the path to the value with dots between the names. `|` between two paths reads the second one where the first is empty.
- The value can be a list of category names from the top down, or one text with `>` between the levels, such as `Women > Shoes > Sneakers`.
- Left empty, every product goes to AI Commerce as "Uncategorized". The **Uncategorized** column counts the products that went without a category.

**Save** stores the field; the next export reads categories from there. The field shows once the setup has started. Only people who may start exports can change it.

## Changes between exports

Products you put online, change or take offline in your shop reach AI Commerce within minutes, without waiting for the night. Every 5 minutes, AI Commerce asks the production storefront which products changed and sends them as an export would.

- This needs a shop whose storefront app can list what changed, such as Shopify or Productr. With any other shop, changes reach AI Commerce with the nightly export.
- It starts after the first export has finished.
- A product is removed only when the storefront both no longer finds it and no longer publishes it.
- Between two exports, at most 50 products are removed this way, or 2 % of the catalog when that is more. Any further removals wait for the nightly export.

Under the export list, a line says when changes last reached AI Commerce, for example: **Changes reach AI Commerce every 5 minutes. Last: 3 minutes ago, 12 added or changed, 1 removed.** When removals wait, it adds how many products wait for the nightly export to be removed.

## Recommendation models

The top of the page lists the three recommendation models. They match the three product slider templates the AI Commerce app offers in Studio.

| Model | Created |
| --- | --- |
| **Similar products** | By the first export that finishes |
| **Others you may like** | By an export, once shoppers have sent enough events |
| **Recommended for you** | By an export, once shoppers have sent enough events |

Until **Others you may like** and **Recommended for you** exist, their sliders show similar products instead.

| State | Meaning |
| --- | --- |
| **Not checked yet** | The state has not been read yet |
| **Not created yet** | The model does not exist yet |
| **Training** | The model is learning |
| **Needs more data** | The model needs more data before it can serve |
| **Serving** | Recommendations come from this model |
| **Paused** | Training is paused, so the model does not learn from new data. Laioutr support can start it again |
| **Failed** | The model could not be created |
| **Unknown** | The state could not be read |

Each export updates the states. **Checked** says when they were last read. **Check now** reads them again; it shows once AI Commerce is ready, and works at most once every 5 minutes. It only reads: nothing is created or started.

## Shopper events

Once AI Commerce is ready, the **Shopper events** card shows the last 30 days. It counts what shoppers who allowed personalization looked at, as AI Commerce received it. Recommendations and search suggestions learn from these events.

| Figure | What it counts |
| --- | --- |
| **Accepted** | Events AI Commerce took in, including paid orders |
| **Rejected** | Events AI Commerce could not read |
| **Recommendations served** | Recommendations AI Commerce answered for your storefront's sliders |
| **Searches served** | Searches and search suggestions AI Commerce answered |

A chart below shows accepted and rejected events day by day. The counts are updated every hour, by UTC day, and at high volume they are estimates.

Events come only from production, and only from its own market domains and hosting addresses. Other environments send none. A shopper's browser sends events only after the shopper has granted the personalization and analytics purposes; see [Consent management](/frontend/features/consent-management).
