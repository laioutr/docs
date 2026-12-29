---
title: Apps
description: The apps connected to a project, where each one runs, and how to find, check and add new ones from the Marketplace.
seo:
  title: Apps | Cockpit
sitemap:
  loc: /cockpit/features/apps
  lastmod: 2026-12-29
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-29
  commit: e698d4bec117
  sources:
    - apps/cockpit/src/plugins/appcatalog/business/installCompatibility.ts
    - apps/cockpit/src/plugins/appcatalog/ui/ConnectedApps.tsx
    - apps/cockpit/src/plugins/appcatalog/ui/AppCatalog.tsx
    - apps/cockpit/src/plugins/appcatalog/ui/AppCard.tsx
    - apps/cockpit/src/plugins/appcatalog/ui/InstallDialog.tsx
    - apps/cockpit/src/plugins/appcatalog/ui/MarketplacePage.tsx
    - apps/cockpit/src/features/project/integrations/ui/IntegrationDetailsModal.tsx
    - apps/cockpit/messages/en.json
  entries:
    - cockpit@2026-10-14#a-projects-apps-page-shows-the-apps-connected-to-it-browse
    - cockpit@2026-10-22#find-and-add-apps-in-the-marketplace-for-the-project-and-en
    - cockpit@2026-10-01#installing-an-app-asks-checks-compatibility-then-links-to
    - cockpit@2026-10-01#installing-an-app-asks-first-and-says-whether-it-fits-the-en
    - cockpit@2026-10-01#an-app-that-does-not-fit-the-environment-shows-a-greyed-add
    - cockpit@2026-11-30#when-an-app-would-add-something-another-app-in-the-environme
    - cockpit@2026-12-28#an-app-that-brings-its-own-shop-data-can-now-be-added-to-an
---

## Apps overview

In the project sidebar, **Apps** opens the apps connected to the project (route: `/integrations` in the Cockpit app). An app is connected once it is installed in at least one of the project's environments. New apps are found and added in the organization's **Marketplace**, which this page links to.

### Layout

- The line above the title names the project and the environment you are working in.
- The subtitle explains how licenses and environments relate: the license is bought once per project, and each environment decides which licensed apps run there.

### Connected apps

The table lists every connected app with four columns:

- **App**: the app's name, its package name and its vendor.
- **License · project**: **Licensed** or **No license**.
- **In** followed by the environment's name: whether the app runs in the environment you are working in, **Active** or **Off**, with the actions for it.
- **Active in**: every environment of the project that runs the app.

Actions in the environment column:

- **Configure** opens **Package Management** with the app's settings open. See [Configuration](/cockpit/features/configuration).
- **Deactivate** asks first. The app is removed from the environment with its next deployment; its license stays with the project, and its settings in other environments are kept. An app that is part of the platform, or that another installed package needs, cannot be deactivated, and the dialog says why.
- **Activate** adds an app that runs elsewhere in the project to this environment, at the version it runs there. It opens the same install dialog as the Marketplace (see below).
- **Get license** appears for an app without a license that does not run here. It opens the **Apps** tab of the Marketplace.

Activating and deactivating needs the **Developer** role on the environment. If no app is connected yet, the page says so and points you to the App Store.

Below the table, the **App Store** card counts the apps ready to license for the project, and **Browse** opens the Marketplace's **Apps** tab for this project and environment. **Activation per environment** reminds you to test an app in a staging environment before production activates it.

---

## Finding apps in the Marketplace

The [Marketplace](https://cockpit.laioutr.cloud/o/_/appcatalog/marketplace) is an organization page, described under [Marketplace](/cockpit/features/marketplace). Its **Apps** tab lists the apps one environment of a project can get. Under **Checking for**, choose the project and, when it has several, the environment; every card is checked against that choice.

### Categories and filters

- Apps are grouped into category tabs: **All**, one tab per category, and **Other** for apps in no category.
- **Search apps** searches names, descriptions, package names and vendors.
- Filters such as the shop system narrow the list; each starts at "any".
- **In my license** keeps only the apps the project's license covers.
- Apps made for another shop platform than the environment's are hidden; a switch below the list shows them, with their count.

Only apps that can be installed are listed. Installed apps come first.

### App cards

Each card shows the app's logo, name, vendor, package name and short description, and the shop platforms it **Works with** when it names any. Depending on the app and the environment, the card shows:

- **Installed in** the environment, with **Manage** to open it in Package Management.
- **Needs** followed by the license the app requires, with a way to get it where the Marketplace can sell it.
- **Does not fit** the environment, when the install check finds something certain to break. The add button is greyed out and names the reason when you point at it.
- **Add to** followed by the environment's name, when you may install apps there.
- **Details** opens a modal with the app's screenshots, its links (such as **Documentation** or **Source Code**) under **Additional details**, the **Vendor** with a link to its site, and the long description. **Close** returns to the list.

## Adding an app

**Add to** (or **Activate** on the Apps page) opens a dialog titled **Install** followed by the app and the environment. It explains that the Cockpit checks whether the app fits what the environment already runs: its Laioutr Core, its shop platform and its other apps. **Check compatibility** gives one of three answers:

- **Compatible with this environment.** **Install** is offered.
- **Some things cannot be checked. It may not work here.** Each open point is listed, for example an app made for a shop platform while the environment has none yet, a Laioutr Core version that does not match the environment or another app, another app that already provides the same capability, such as bot protection, or an environment that already has a shop connected when the app brings shop data of its own. Tick **I understand the risk and want to install it anyway** to enable **Install**.
- **This app cannot be installed here.** For example the app is made for another shop platform, or the license refuses it. **Install** stays disabled.

Once installed, the dialog says the next deployment of the environment installs the app. It offers **Deploy** for the environment, **Configure** when the app has settings to fill in, and **Open Package Management**. Nothing reaches the storefront until the environment is deployed.

If the environment already had a shop connected and the new app brings shop data of its own, both can deliver it. Deploy the environment after the install, because its [Data providers](https://cockpit.laioutr.cloud/o/_/p/_/settings/data-providers) page lists an app only once the deployed storefront contains it. There you choose which of the two delivers products, categories and every other kind of data. Save your choice and deploy again to apply it. Where no app is chosen yet, the order of the apps decides, so the new app can already deliver data after the first deployment. Try this in an environment other than production first.
