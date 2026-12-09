---
title: Roles
description: The four built-in roles and the organization's custom roles on the Roles tab of Members & Roles; create, edit, give, take back and delete a custom role.
seo:
  title: Organization roles | Cockpit
sitemap:
  loc: /cockpit/organisation/roles
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 0.75
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - apps/cockpit/src/plugins/customroles/README.md
    - apps/cockpit/src/plugins/customroles/manifest.json
    - apps/cockpit/src/plugins/customroles/ui/CustomRolesPage.tsx
    - apps/cockpit/src/lib/access/const/roles.ts
    - apps/cockpit/src/lib/organization/const/organizationPages.ts
    - apps/cockpit/messages/en.json
  entries:
    - cockpit@2026-09-30#organization-owners-can-define-custom-roles-and-give-them-on
    - cockpit@2026-10-22#my-account-now-opens-inside-your-organization-and-roles-sit
    - cockpit@2026-12-05#people-with-one-of-the-organizations-own-roles-no-longer-se
---

## Roles (organization)

Every member holds a role. The Cockpit has four **built-in roles**, from the most to the least access: **Owner**, **Developer**, **Project Manager** and **Content Manager**. Each one holds everything the roles below it hold, plus its own. A role can be given on the organization, on one project, or on one environment (Owner only on the organization or a project). The built-in roles cannot be changed.

For the few cases where the built-in roles do not fit, an organization can define **custom roles**.

### Access

Custom roles sit on the **Roles** tab of **Members & Roles** in the organization's menu (`/o/{organization-slug}/customroles`). Only **Owners** of the organization see the tab. The old address `/o/{organization-slug}/roles` leads to **Members & Roles**.

### Role list

The **Custom roles** list shows each role with:

- **Name**.
- **Given on**: **Organization**, **Project** or **Environment**.
- **Allows**: the built-in roles it includes and how many single permissions it adds.
- **Members**: how many members hold it.

**Edit** opens the role in the editor. **Delete** asks you to press it again and says from how many members the role is taken; deleting takes the role back from everyone first.

### Create or edit a role

**New role** opens the editor:

- **Name**: the label for the role.
- **Given on**: the level the role is given at. It cannot change once the role is saved.
- **Built-in roles it includes**: everything these roles may do, this role may do too, including what changes for them later.
- **Single permissions it adds**: grouped by feature. Only permissions that apply at the chosen level are offered, and a permission inside a feature needs the feature itself (**Open it**) too.

A role can never allow more than you hold yourself. **Save** stores it.

### Give a role and take it back

Under **Give a role**, choose the **Role**, the **Member** and **Where** (the project or environment, for a role given there), then press **Give**. A member holds one role per place: a custom role replaces the role they had there. Given on the organization, it also stops following their role on the Members tab.

The list below shows who holds which role where. **Take back** removes it. You can only give, change or take back a role when you hold everything it allows at that place, and an Owner's role is never replaced by a custom role.

Leaving or being removed from the organization ends every custom role a person holds there. Members with a custom role see their roles next to their built-in role on the [Members](/cockpit/organisation/members) tab.
