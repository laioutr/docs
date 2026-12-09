---
title: Overview
description: The organization's Overview, where you land after signing in. It shows the organization's projects with their environments, its licenses and AI use for Owners, and its members.
seo:
  title: Organization overview | Cockpit
sitemap:
  loc: /cockpit/organisation/overview
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 0.75
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - apps/cockpit/src/features/organization/overview/OrganizationOverviewPage.tsx
    - apps/cockpit/src/features/organization/overview/ui/OverviewProjectCard.tsx
    - apps/cockpit/src/features/organization/overview/ui/OverviewMembers.tsx
    - apps/cockpit/src/features/account/overview/ProjectsOverviewPage.tsx
    - apps/cockpit/src/plugins/licenses/ui/OverviewLicences.tsx
    - apps/cockpit/src/plugins/ai/ui/OverviewAiUsage.tsx
    - apps/cockpit/src/components/sidebars/OrganizationNavGroup.tsx
    - apps/cockpit/messages/en.json
  entries:
    - cockpit@2026-10-14#organizations-have-their-own-menu-and-an-overview-of-their-p
    - cockpit@2026-10-21#buy-products-from-inside-a-project-start-on-your-organizati
    - cockpit@2026-10-23#invite-on-the-organizations-overview-opens-members--roles
    - cockpit@2026-11-04#rename-a-project-straight-from-its-card-on-the-organization-
---

## Overview (organization)

The **Overview** is the organization's start page. It shows the organization at a glance: its projects and their environments, its team and, for Owners, its licenses and AI use. Work on a storefront itself happens inside its project.

### Where you land

After you sign in, the Cockpit opens the Overview of your first organization. If you belong to several organizations, switch to another one in the breadcrumb's organization dropdown. An account that belongs to no organization yet stays on the account start page until an Owner invites it.

You reach the Overview any time through **Overview**, the first entry under **Organization** in the organization's menu (`/o/{organization-slug}`). Every member of the organization can open it.

### Header

The header greets you by your first name and names the organization. Beside it:

- **Invite** (for Owners) opens [Members & Roles](/cockpit/organisation/members), where you invite people.
- **Marketplace** opens the organization's Marketplace.

### Projects

The **Projects** card counts the organization's projects and shows one card per project:

- The project's name, and for Owners the product line and plan the project runs on.
- Each environment, production first, with the address it answers on. A production environment that is live is marked **Live**, any other live environment **Preview**. An environment without a live build shows **Not deployed yet**.
- How many environments the project has and when it was last deployed.
- **Open project** takes you into the project.

The **More options** menu on a project card offers **Rename** and **Delete** to members whose role allows it. Deleting asks you to confirm first; see [Projects](/cockpit/organisation/projects).

**New project** (for members who may create projects) starts a new project.

### Licenses and AI (Owners)

Below the projects, Owners see two more cards:

- **Licenses**: how many platform licenses are assigned to projects, how many app licenses the projects hold, and which products and add-ons the organization has. When a license is billed but not on any project, the card says so and links to **Assign it**. **Licenses** opens the [Licenses](/cockpit/organisation/licenses) page.
- **AI this month**: the **Credit balance**, the **Credits used this month** and how much of the **Larry Copilot allowance** is used. **AI Usage** opens the full usage page. What credits are: [AI credits](/larry-ai/ai-credits).

### Members

The members strip shows the avatars of the organization's members and how many there are. **Members & Roles** opens the [Members](/cockpit/organisation/members) page.

### Related pages

- [Licenses](/cockpit/organisation/licenses)
- [Members](/cockpit/organisation/members)
- [Billing](/cockpit/organisation/billing)
