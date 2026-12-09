---
title: General settings
description: The organization's Settings page, with its name, read-only slug and ID, and deleting the organization.
seo:
  title: Organization general settings | Cockpit
sitemap:
  loc: /cockpit/organisation/general-settings
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 0.75
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - apps/cockpit/src/features/organization/settings/OrganizationSettingsPage.tsx
    - apps/cockpit/src/features/organization/settings/ui/OrganizationGeneralCard.tsx
    - apps/cockpit/src/lib/organization/const/organizationPages.ts
    - apps/cockpit/src/lib/organization/manifest.json
    - apps/cockpit/src/lib/organization/business/organization-repository.ts
    - apps/cockpit/src/components/sidebars/OrganizationNavGroup.tsx
    - apps/cockpit/src/plugins/ai/ui/OrganizationAiSettings.tsx
    - apps/cockpit/messages/en.json
  entries:
    - cockpit@2026-10-14#organizations-have-their-own-menu-and-an-overview-of-their-p
    - cockpit@2026-10-21#the-organization-pages-match-the-new-design-the-partner-por

---

## General settings (organization)

Open your organization in the Cockpit, then choose **Settings** in the organization's menu (`/o/{organization-slug}/settings`, [open in the Cockpit](https://cockpit.laioutr.cloud/o/_/settings)). The page holds the organization's name, its [API keys](/cockpit/organisation/api-keys) and its connection to Studio. Older links to `/o/{organization-slug}/general` and `/o/{organization-slug}/api-keys` open this page.

What you see depends on your role. Every member sees **Organization details** and **Delete organization**. Owners also see **API Keys** and the **Studio MCP server** card. A **Larry Copilot** card holds what happens once Larry Copilot's free allowance is used; only Owners can change it.

### Organization details

The card is described as basic details about your organization. You get a form with:

- **Name**: the organization's name. Owners can edit it and save it with **Save**; success and error feedback is shown when the update completes. For other members the field is disabled.
- **Slug**: **read-only** (cannot be changed here).
- **ID**: the organization's ID (UUID), **read-only**, for support and integrations.

Slug and ID are there so you can **copy** them when needed.

### Delete organization

A separate card warns that **deleting this organization will also remove its projects**. You should **back up** anything you need before deleting.

- **Delete** opens a **confirmation dialog** that asks whether you are sure you want to delete the organization.
- The **Delete** button is **only enabled** when **all** of the following are true:
  - You are an **Owner** of the organization.
  - None of the organization's projects is **active**.
  - **Nothing is subscribed** (no paid products on the organization).

While the button stays disabled, the card says why: only an Owner deletes an organization, once none of its projects is active and nothing is subscribed. The deletion itself is refused while the organization still holds any project, so delete its projects first.

After a successful deletion, the Cockpit opens the Overview of another organization you belong to, or the start page if there is none.
