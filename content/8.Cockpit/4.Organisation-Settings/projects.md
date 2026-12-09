---
title: Projects
description: The organization's projects on its Overview, with each project's environments, renaming, deleting and creating a project.
seo:
  title: Organization projects | Cockpit
sitemap:
  loc: /cockpit/organisation/projects
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 0.75
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - apps/cockpit/src/features/organization/overview/OrganizationOverviewPage.tsx
    - apps/cockpit/src/features/organization/overview/ui/OverviewProjectCard.tsx
    - apps/cockpit/src/features/organization/overview/ui/RenameProjectDialog.tsx
    - apps/cockpit/src/features/organization/settings/ui/DeleteDialog.tsx
    - apps/cockpit/src/lib/organization/const/organizationPages.ts
    - apps/cockpit/src/lib/project/manifest.json
    - apps/cockpit/src/plugins/environments/ui/OverviewProjectFacts.tsx
    - apps/cockpit/messages/en.json
  entries:
    - cockpit@2026-10-14#organizations-have-their-own-menu-and-an-overview-of-their-p
    - cockpit@2026-10-23#invite-on-the-organizations-overview-opens-members-roles
    - cockpit@2026-11-04#rename-a-project-straight-from-its-card-on-the-organization

---

## Projects (organization)

The organization's projects are listed on its **Overview**, the first entry of the organization's menu (`/o/{organization-slug}`, [open in the Cockpit](https://cockpit.laioutr.cloud/o/_)). This is where you land when you open the organization. Older links to `/o/{organization-slug}/projects` open the Overview.

The Overview greets you by name and shows the organization at a glance: its projects, then further cards such as **Licenses** and **AI this month** for Owners, and its members. Work on a storefront happens inside its project. The other cards are described on [Overview](/cockpit/organisation/overview).

### Header actions

- **Invite** (for Owners) opens **Members & Roles**, where you invite people. See [Members](/cockpit/organisation/members).
- **Marketplace** opens the organization's Marketplace.

### Projects card

The **Projects** card says how many projects the organization has; each one has its own environments. Owners see **New project**, which opens the flow to create a project (`/o/{organization-slug}/create-project`).

With no projects yet, the card shows **No projects** with **New project** for Owners.

### Project cards

Each project has a card with:

- The **project name**. Owners also see the product the project runs on and its plan, where it has one.
- One line per **environment**, production first: the environment's name and the address it answers on. The dot before it is green for production once it is live and amber for another live environment; a **Live** or **Preview** badge says which. An environment without a build that went live shows **Not deployed yet**.
- The number of environments and when the project was last deployed.
- **Open project**, which opens the project in the Cockpit (`/o/{organization-slug}/p/{project-slug}`).

### Rename and delete

The card's **More options** menu shows what your role allows:

- **Rename** (Project Managers, Developers and Owners) opens **Rename project** with the project name. The new name shows throughout the Cockpit; the project slug, its links and its deployments stay as they are.
- **Delete** (Owners) opens **Delete Project**. It warns that this cannot be undone and deletes the project and all its data. Type the **project name** to confirm, then choose **Delete Project**. If the deletion fails, a message says that the project could not be deleted.

You can also rename or delete a project in the project's own settings; see [Delete project](/cockpit/settings/delete-project).
