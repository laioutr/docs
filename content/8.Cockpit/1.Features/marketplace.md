---
title: Marketplace
description: One catalog for your organization of everything a project can get. Products, add-ons, agents, apps, growth kits and services, each checked against the project you choose, and added or requested from its offer.
seo:
  title: Marketplace | Cockpit
sitemap:
  loc: /cockpit/features/marketplace
  lastmod: 2026-12-29
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-29
  commit: e698d4bec117
  sources:
    - apps/cockpit/src/plugins/appcatalog/business/installCompatibility.ts
    - apps/cockpit/src/plugins/appcatalog/README.md
    - apps/cockpit/src/plugins/appcatalog/ui/MarketplacePage.tsx
    - apps/cockpit/src/plugins/appcatalog/ui/PlannedRequestButton.tsx
    - apps/cockpit/src/plugins/appcatalog/ui/AppCatalog.tsx
    - apps/cockpit/src/plugins/appcatalog/ui/InstallDialog.tsx
    - apps/cockpit/src/plugins/licenses/ui/ProductOfferDialog.tsx
    - apps/cockpit/messages/en.json
  entries:
    - cockpit@2026-10-20#every-organization-has-a-marketplace-that-shows-what-each-pr
    - cockpit@2026-10-22#find-and-add-apps-in-the-marketplace-for-the-project-and-en
    - cockpit@2026-10-22#products-not-yet-available-can-be-requested-from-the-marketp
    - cockpit@2026-10-23#every-product-and-agent-in-the-marketplace-is-added-or-reque
    - cockpit@2026-10-23#a-products-offer-shows-its-description-and-leads-back-to-th
    - cockpit@2026-11-11#the-marketplaces-note-on-adopting-agents-shows-only-while-o
    - cockpit@2026-11-30#when-an-app-would-add-something-another-app-in-the-environme
    - cockpit@2026-10-01#installing-an-app-asks-first-and-says-whether-it-fits-the-en
    - cockpit@2026-10-01#an-app-that-does-not-fit-the-environment-shows-a-greyed-add-
    - cockpit@2026-12-15#adding-a-product-from-the-marketplace-puts-its-licence-on-th
    - cockpit@2026-12-28#an-app-that-brings-its-own-shop-data-can-now-be-added-to-an
---

## Marketplace

The **Marketplace** is your organization's catalog of everything a project can get: Laioutr's products and their add-ons, agents for the Operations Center, apps for the storefront, growth kits and services. You see each item as it stands for one project of your organization, and you add it to that project, or ask the Laioutr team for it, from the item's card.

Open it from the organization's sidebar under **Marketplace**, or go to [Marketplace](https://cockpit.laioutr.cloud/o/_/appcatalog/marketplace). You also reach it from **Add more products** in a project's menu and from the **Marketplace** button on the organization's **Licenses** page.

### Who may do what

Every member of the organization can open the Marketplace and see where each item stands. What a card lets you do depends on your role:

| Action | Who |
| --- | --- |
| Add a product, add-on or growth kit to a project, request a service | Owner (whoever manages billing). Everyone else reads **Someone who manages billing adds it**, for a service **Someone who manages billing requests it** |
| Adopt an agent | Owner, and members with access to agents where the organization's agent settings let them set agents up. Everyone else reads **An Owner adopts agents for the organization.** |
| Add an app to an environment | Developer on that environment. Everyone else reads **Someone who may install apps in this environment adds it** |

### Choose the project

Next to **Checking for** at the top, choose the project the Marketplace checks against. The line under the title names it, with its plan where it has one. Without a project, a card offers **New project** instead. On the **Apps** tab, and for a product that comes with a storefront app, a second list picks the environment, **Production** unless you choose another one.

### Tabs

| Tab | What it lists |
| --- | --- |
| **Products** | Laioutr's products, such as [Distributr](/cockpit/features/distributr) or Translatr |
| **Add-ons** | Extensions of a product, each naming the product it extends |
| **Agents** | Agents of the agents library, with what one run costs in credits |
| **Apps** | Storefront apps, added to one environment of the project |
| **Growth Kits** | The growth kits Laioutr offers |
| **Services** | Services the Laioutr team delivers, on request or as service plans |

### What a card says

Each card shows the item's kind, its name, a short description and where it stands for the chosen project:

| Status | Meaning | What the card offers |
| --- | --- | --- |
| **Active** | The project has it | **Open** leads to its page in the project |
| **Included** | It comes with every project | **Open** |
| **Available** | The project can get it | **Add to** followed by the project's name |
| The line's name and **only** | It is sold for another product line than the project's license | **Why not?** explains it and leads to **Open licenses** |
| **With a plan** | A plan includes it | **See plans** |
| **On request** | A service the team delivers when you ask | **Request** |
| **Requested** | Your request for this service is open | Nothing until the team answers |
| **Not on sale** | It cannot be bought at the moment | Nothing |
| **Could not be checked** | The Cockpit could not find out where the project stands | Try again later |

### Add a product or add-on

**Add to** opens the offer, titled **Offer for** and the project's name. It shows the item's description, its sizes under **Package** with their prices, and what it is billed to.

- **Add to this project** buys the size you chose. Once it is paid, the license is given to the project it was bought for, for good: it cannot be moved to another project. The offer says so before you confirm. A size that is free of charge is added without asking for a card.
- Where the project already holds a size, the button reads **Change to** and the size. The license stays on the project, and the larger size replaces the current one.
- **See in Marketplace** takes you back to the item's tab.

A product that comes with a storefront app goes on to that app. Where the purchase goes through the checkout page (a size that is free of charge always does), that page brings you back to the Marketplace as you left it. Once the license is on the project, the install dialog described under [Add an app](#add-an-app) opens by itself for the environment chosen next to **Checking for**. This happens only where the app is not in that environment yet and you may install apps there. For a product without a storefront app, the checkout page brings you back to the organization's **Licenses** page instead.

### Products that are not built yet

A product Laioutr plans but does not deliver yet looks like any other product: **Available**, with **Add to** and the project's name. Its offer says what happens instead of a purchase: your request goes to the Laioutr team, who come back to the organization with the next steps and how it is billed. **Request** (or **Request** and the size, where sizes are on sale) sends it. Nothing is charged. You find the request under **Reports**. Asking again for the same item from the same project within a day returns the earlier request.

### Adopt an agent

The **Agents** tab lists the agents of the agents library with an estimate per run, such as "~12 credits per run". **Adopt** opens a dialog that says what is copied: the agent's instructions, trigger, tools and credit limits, as a draft in your organization's library that works in the chosen project. Your set-up gets no automatic updates; what the agent can do comes from Laioutr. **Adopt and set up** creates it and opens its set-up page. Once the project has the agent, its card says so and offers **Open set-up**. Agents cost nothing; only their runs use credits. See [Agent set-up](/larry-ai/operations-center/agent-set-up).

### Add an app

The **Apps** tab shows the apps you can install in the chosen environment, grouped into category tabs. Search with **Search apps**, narrow the list with the filters, and tick **In my license** to keep only the apps your licenses allow. Apps made for another shop platform than the environment's are hidden behind **Apps for other platforms than** and the platform's name.

A card shows **Installed in** and the environment, with **Manage**, once the app is there. Otherwise **Add to** followed by the environment's name opens the install dialog:

1. The dialog asks **Install {app} into environment {environment}?** and **Check compatibility** checks whether the app fits what the environment already runs: its Laioutr Core version, its shop platform and its other apps.
2. The answer is one of three. **Compatible with this environment.** offers **Install**. **Some things cannot be checked. It may not work here.** names each finding and needs **I understand the risk and want to install it anyway** ticked first; your acceptance is recorded in the audit log. **This app cannot be installed here.** offers no install, for example when the app is made for another shop platform.
3. Once installed, the dialog offers **Configure** for the app's settings, **Open Package Management** and **Deploy** with the environment's name. The next deployment of the environment installs the app.

An app that connects a shop or brings its own shop data can go into an environment that already has a shop connected. The check then answers **Some things cannot be checked. It may not work here.** and names the shop platform and the connector the environment uses. The dialog links to the environment's **Data providers** page and to its Package Management. Where the dialog opened for a product and the project has more environments, **Pick another environment** moves the install to one of them.

Deploy the environment after the install, because its [Data providers](https://cockpit.laioutr.cloud/o/_/p/_/settings/data-providers) page lists an app only once the deployed storefront contains it. There you choose which of the two delivers products, categories and every other kind of data. Save your choice and deploy again to apply it. Where no app is chosen yet, the order of the apps decides, so the new app can already deliver data after the first deployment. Try this in an environment other than production first.

An app that does not fit shows **Does not fit** and the environment's name on its card. An app that needs a license shows **Needs** and the license, with **Get license** where you may buy it.

### Related pages

- [Package Management](/cockpit/features/package-management): versions, updates and removal of an environment's apps
- [Apps](/cockpit/features/apps): the apps a project's environments run
- [Configuration](/cockpit/features/configuration): an app's settings
- [Operations Center](/larry-ai/operations-center)
