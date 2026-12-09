---
title: Delete a project
description: Permanently delete a project from the Cockpit settings danger zone with name confirmation.
seo:
  title: Delete a project | Cockpit
sitemap:
  loc: /cockpit/settings/delete-project
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 0.7
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - apps/cockpit/src/features/project/settings/SettingsPage.tsx
    - apps/cockpit/src/features/organization/settings/ui/DeleteDialog.tsx
    - apps/cockpit/src/features/organization/overview/ui/OverviewProjectCard.tsx
    - apps/cockpit/src/lib/project/manifest.json
    - apps/cockpit/src/lib/project/trpc/router.ts
    - apps/cockpit/src/lib/project/business/ProjectDeleter.ts
    - apps/cockpit/src/plugins/repositories/README.md
    - apps/cockpit/messages/en.json

---

## Delete a project

You can **permanently remove a project** from the project's **Settings** → **General** page, in the **DANGER ZONE** card at the bottom, or from the project's card on your organization's Overview.

### Before you continue

Deleting a project **cannot be undone**. According to the in-product copy, **all project data, configurations, and deployments** will be **permanently removed**. Export or back up anything you must keep before proceeding.

If the project has a repository, the repository is archived, not deleted.

### Steps

1. Open the **project** and go to **Settings** → **General** in the sidebar.
2. Scroll to **DANGER ZONE**.
3. Read the **banner**: "Deleting this project cannot be undone".
4. Click **Delete Project**.
5. The **Delete Project** dialog opens. Type the project name exactly as the field label shows it. The **Delete Project** button in the dialog stays disabled until the name matches.
6. After confirmation, the Cockpit deletes the project, shows "Project has been deleted." and takes you back to your organization.

From the organization's Overview, open the project card's **More options** menu and choose **Delete**. The same dialog asks for the project name.

If deletion fails, an **error** notification is shown. Deletion is refused while the project is being moved or restored; try again once that has finished, or contact support if the problem persists.

### Permissions

Only the organization's **Owners** can delete a project. Other roles do not see the **DANGER ZONE** card or the **Delete** menu entry. Ask an Owner to complete the deletion.
