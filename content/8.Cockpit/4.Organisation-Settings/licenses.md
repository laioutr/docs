---
title: Licenses
description: The organization's Licenses page. See every license the organization holds, assign one to a project for good, read its details, cancel it where its package allows, and what the Cockpit offers when a license includes no more.
seo:
  title: Organization licenses | Cockpit
sitemap:
  loc: /cockpit/organisation/licenses
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 0.75
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - apps/cockpit/src/plugins/licenses/ui/PoolPage.tsx
    - apps/cockpit/src/plugins/licenses/ui/AssignDialog.tsx
    - apps/cockpit/src/plugins/licenses/ui/LicenceDetailsDialog.tsx
    - apps/cockpit/src/plugins/licenses/ui/LicensesNavEntry.tsx
    - apps/cockpit/src/plugins/licenses/ui/LimitWayOutOffer.tsx
    - apps/cockpit/src/plugins/licenses/routes/PoolRoute.tsx
    - apps/cockpit/src/plugins/appcatalog/ui/AppLicencesCard.tsx
    - apps/cockpit/messages/en.json
  entries:
    - cockpit@2026-10-13#buy-licenses-for-the-organization-and-assign-them-to-project
    - cockpit@2026-10-14#license-details-show-billing-and-renewal-a-license-can-be-c
    - cockpit@2026-10-15#when-a-licence-includes-no-more-the-cockpit-offers-the-next
    - cockpit@2026-10-16#buying-a-larger-size-from-a-licence-notice-closes-the-notice
    - cockpit@2026-10-20#the-licences-page-shows-which-apps-each-projects-licenses-i
    - cockpit@2026-10-20#plans-can-include-add-ons-shown-on-the-licences-page-as-inc
    - cockpit@2026-10-21#assigning-a-license-to-a-project-now-asks-you-to-confirm-it
    - cockpit@2026-10-22#the-licenses-menu-entry-shows-how-many-of-your-licenses-are-
    - cockpit@2026-10-24#licence-details-name-who-bought-a-licence-the-licenses-page
    - cockpit@2026-11-17#translatr-statistics-and-image-cdn-traffic-offer-add-volume-
---

## Licenses (organization)

The organization buys licenses; projects receive them. On the **Licenses** page you see every license the organization holds, where each one sits, and you assign a license that is on no project yet. What the plans and products include is described on the [product pages](/offering/products/cockpit).

### Access

Open **Licenses** in the organization's menu, right after **Overview** (`/o/{organization-slug}/licenses`). Only **Owners** of the organization see the entry and the page. While licenses are billed but on no project, the menu entry shows how many, for example **2 unused**.

### The license list

The card **Platform, product and add-on licenses** lists each license with:

- **License**: its name, its size, and its kind: **Platform license**, **Product**, **Add-on**, **Enterprise** or **Service plan**.
- **Assigned to**: the project, **Every project** for a license that covers the whole organization, or **Not assigned**.
- **Status**: **Active**, **Available**, **Billed, unused**, **Unpaid, until** a date, **Not paid for**, or **Covers every project**.
- **Price**: what the license costs. A license that a plan includes shows **Included in** and the plan's name instead, and a license a partner provides names the partner.

When licenses are billed but on no project, a notice above the list counts them: assign them to projects, or let them end with the billing period. Unassigned licenses are still billed.

Below the list, **App licenses per project** shows each app that a project's license includes, the environments that run it, and the license it comes with.

In the header, **Marketplace** opens the organization's Marketplace and **Change plan** opens **Choose a plan**, where you buy a platform license for the organization and assign it afterwards.

### Assign a license to a project

1. Press **Assign** on a license that is on no project.
2. Under **Project**, choose a project. A platform license is offered only projects that hold none yet. Members who may create projects can also pick **New project…**, enter a **Project name**, and the Cockpit creates the project with a production environment `main` before it assigns the license.
3. Read the warning and tick the box that confirms the project is the right one (it reads "*project name* is the right project").
4. Press **Assign license**.

An assignment is final. Once given, the license stays with that project: you cannot move it to another project or take it back, even if the project is deleted. Only Laioutr can change it, on request.

### License details

**Details** opens a license: where it is assigned, its status and price, how it is billed (**Billing**) and its **Term**, when and by whom it was bought (**Bought on**), and how many **Environments** each project may have. A license on no project offers **Assign** here too.

### Cancel a license

Where the license's package allows it, the details offer **Cancel license**. **Cancel at the end of the period** confirms it: the license stays active until the end of the paid period and then ends, and nothing is billed after that. Until that day, **Keep license** makes it renew again.

Some licenses cannot be cancelled here. The details then say that the license runs for its whole term, or that it is billed together with other licenses or set up outside the Cockpit. Write to Laioutr to change those.

### When a license includes no more

When an action in a project needs more than its license includes, the Cockpit shows **Your license includes no more of these** where it happened, with what is used up. Owners see the way out:

- The next size, what it includes and its price, with **Buy** or **Change to** and the size's name. Buying it closes the notice.
- Where the product sells its sizes for one month, **Add volume for this month**: buy one of the sizes once, at its price. It is added for this month only and does not renew.
- Past the largest size, **Ask Laioutr for more**. The request reaches the Laioutr team, and nothing is charged.

Every other member reads that an Owner of the organization can buy a license that includes more.

### Related pages

- [Overview](/cockpit/organisation/overview)
- [Billing](/cockpit/organisation/billing)
- [Projects](/cockpit/organisation/projects)
