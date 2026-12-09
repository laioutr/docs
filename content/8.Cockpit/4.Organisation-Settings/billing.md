---
title: Billing
description: Billing & Usage shows what the organization is billed for, its billing details, services, its plan and AI credits.
seo:
  title: Organization billing | Cockpit
sitemap:
  loc: /cockpit/organisation/billing
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 0.75
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - apps/cockpit/src/plugins/billing/ui/BillingPanel.tsx
    - apps/cockpit/src/plugins/billing/ui/BillingDetailsCard.tsx
    - apps/cockpit/src/plugins/licenses/ui/BillingItemsCard.tsx
    - apps/cockpit/src/plugins/licenses/ui/BillingSideCards.tsx
    - apps/cockpit/src/plugins/licenses/ui/OrganizationCreditsCard.tsx
    - apps/cockpit/src/plugins/credits/ui/CreditsBillingCard.tsx
    - apps/cockpit/src/components/sidebars/OrganizationNavGroup.tsx
    - apps/cockpit/messages/en.json
  entries:
    - cockpit@2026-10-14#enter-your-billing-details-and-request-services-from-billing
    - cockpit@2026-10-13#buy-licenses-for-the-organization-and-assign-them-to-project
    - cockpit@2026-11-03#ai-credits-can-be-bought-on-billing-usage

---

## Billing (organization)

**Billing & Usage** in the organization's menu (`/o/{organization-slug}/billing`, [open in the Cockpit](https://cockpit.laioutr.cloud/o/_/billing)) gathers the organization's billing in one place: what it is billed for, the services it asked for, its plan and the details its invoices are made out to. One invoice covers the whole organization.

Only Owners see the **Billing & Usage** entry. Anyone else who opens the address sees a notice that their role does not reach the page.

### When a partner bills the organization

If a partner takes care of billing for the organization, the page shows only a **Billing** card: plans, prices and invoices come from the partner, not from the Cockpit. Where the partner left an address, **Contact** with the partner's name writes to them.

If a partner provides only the licenses of your projects, the page has a **Licenses** card saying so, and no license price is shown. Add-ons, Cloud and usage you book are invoiced to you directly, on the rest of the page.

### Licenses and add-ons

The **Licenses and add-ons** card lists everything the organization is billed for:

- **Item**: the license or add-on.
- **Project**: the project it is assigned to.
- **Billing**: how often it is billed (**Monthly**, **Yearly**). A license that is billed but on no project is marked **Billed, unused**, since it still costs.

With nothing billed yet, the card says so. You assign licenses to projects on the [Licenses](/cockpit/organisation/licenses) page of the organization's menu.

When Laioutr granted your projects extra amounts on top of their licenses, a **Credits** card follows: the project, the license, the limit, the amount and the period it counts for. A credit on a monthly limit counts for that calendar month only and does not carry over.

### Billing details

The **Billing details** card holds what the organization's invoices are made out to:

- **Legal name** and **Billing email**.
- The address: **Address line 1**, **Address line 2**, **Postcode**, **City**, **Country**, and **State or province** where the country needs one. Once you fill in part of the address, the rest of it is required.
- **VAT ID**: an EU VAT ID, such as DE123456789. It makes an invoice across a border reverse charge. Leaving it empty removes the one held.

An invoice paid by bank transfer needs the address and the billing email. Save with **Save billing details**.

**Manage billing** opens the billing portal, with the invoices sent and the card on file.

### Services

When Laioutr offers services, the **Services** card lists the services the Laioutr team does on request, each with the status of your request (**Requested**, **Accepted**, **Done** or **Declined**) and its date. **Request** opens a dialog where you say what you need, then **Send request**. A service with a one-time price is paid against an invoice: **Continue to the invoice** shows it first, and the team starts once it is paid. An open request cannot be sent twice.

### Plan

The **Plan** card says that more environments, markets or roles come with a higher plan. **Change plan** opens **Choose a plan** with the plans on sale; **Continue to payment** leads to paying for the license, which the organization holds, and you assign it to a project on the **Licenses** page. Where a partner provides your licenses, there is no plan to change here.

### AI credits

The **AI credits** card shows the organization's credit balance for all its projects: how much of it is plan credits, used first, and when they end, credits held by running work, what was used this month, and the latest packs, plan credits and Starter credits.

**Buy credits** offers the packs on sale. The invoice is shown before it is sent, and the credits arrive once Stripe reports it paid. On Enterprise the card offers nothing to buy: Larry Copilot and the agents run on the organization's own provider keys. If you reach the organization through a partner's access, its own Owners buy credits.

**Usage by agent** opens the organization's **AI Usage** page.

What a credit is, the plan credits each license brings, and what costs credits: [AI credits](/larry-ai/ai-credits).
