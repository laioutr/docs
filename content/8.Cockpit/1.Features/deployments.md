---
title: Deployments
description: Deployments of an environment, filters, the deploy confirmation, deployment details with build logs and installed versions, and making an earlier Laioutr Cloud deployment live again.
seo:
  title: Deployments | Cockpit
sitemap:
  loc: /cockpit/features/deployments
  lastmod: 2026-12-17
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-17
  commit: 76800ae7fbaf
  sources:
    - apps/cockpit/src/features/project/hosting/ProjectDeploymentsListPage.tsx
    - apps/cockpit/src/features/project/hosting/ProjectDeploymentDetailPage.tsx
    - apps/cockpit/src/features/project/hosting/ui/rollbackCandidates.ts
    - apps/cockpit/src/components/molecules/DeployConfirmDialog.tsx
    - apps/cockpit/src/components/sidebars/SideBarProject.tsx
    - apps/cockpit/src/plugins/cloudmetrics/ui/MetricsNav.tsx
    - apps/cockpit/src/plugins/developer/ui/DeveloperNav.tsx
    - apps/cockpit/messages/en.json
  entries:
    - cockpit@2026-11-26#the-menu-group-deployments-hosting-is-now-called-hosting
    - cockpit@2026-11-26#slow-requests-is-now-called-traces
    - cockpit@2026-11-26#deploying-warns-you-when-an-apps-required-settings-are-stil
    - laioutr@2026-10-20#deploying-from-the-deployments-page-asks-for-confirmation-an
    - laioutr@2026-10-21#opening-a-deployment-or-going-back-to-deployments-keeps-th
    - laioutr@2026-10-10#make-an-earlier-laioutr-cloud-deployment-live-again-without
    - laioutr@2026-10-11#see-an-environments-slowest-and-failed-requests-and-open-t
    - laioutr@2026-10-11#logs-follow-new-lines-live-with-colours-expandable-json-an
    - laioutr@2026-12-14#environments-on-laioutr-cloud-have-a-developer-menu-whose-ov
    - drift@2026-12-17
---

## Deployments overview

In the project sidebar, open **Hosting** and then **Deployments**. The overview lists the deployments of the **environment you are working in**, newest first, in a sortable, filterable table. Switch the environment in the sidebar to see another environment's deployments; opening a deployment and going back keeps the environment you chose.

The **Hosting** group also holds **Provider**, where the hosting is configured, for the roles that may configure it. On Laioutr Cloud the sidebar also has a **Developer** group for the environment. It holds **Overview**, **Logs**, **Traces** and **Metrics**, for the **Developer** role and up, and **Tasks**. See [Logs](/hosting/laioutr-cloud/logs) and [Tasks](/hosting/laioutr-cloud/tasks).

Above the table, a **Delivery** card sums up how the environment has been shipping: deployments, how many succeeded, the median duration and the last deployment, over a window you choose.

### What you see in the list

- **Type**: **Production** or **Preview**. Production is the live environment; every other environment builds as a preview. The type links to the **deployment detail** for that row.
- **Current**: the deployment serving the environment's storefront is marked with this badge. While a second hosting is staged beside the current one, the deployment it serves is marked **Staged**.
- **Created**: timestamp, and **who triggered** the deployment when that is known.
- **Status**: **Preparing**, **Waiting**, **Running**, **Success**, **Error** or **Canceled**, with the duration. In-progress states pulse.
- **Domains**: the deployment's own URL and, for the current deployment, the address the environment is served on.

### Filters and real-time updates

- Filter by **Status** and **Type** using the filter bar. Canceled deployments are hidden by default (you can adjust filters to include them).
- The table can **update in real time** as deployment records change, so you do not need to refresh the page to see status changes.

### Deploy

**Deploy** builds the environment you are working in. It asks first: the dialog names the environment, says that it builds from its current configuration and publishes to its own address, and warns when the environment is production. When an installed app still has required settings left empty, the dialog lists them with **Configure**; you can deploy anyway.

Deploying needs the **Project Manager** role. While a deployment is starting, the button shows a loading state.

### Empty state

If there are no deployments yet, the overview explains that you can **deploy the project** to get started.

---

## Deployment details

Click the type in the overview (or open a deployment by ID from the URL) to open the **detail** view for a single deployment.

### Summary

The detail page shows:

- **Status**: same status model as the overview.
- **Type**: production or preview.
- **Provider**: which hosting produced this deployment.
- **Duration**: from start to finish when the run has completed.
- **Triggered by**: profile of the user who started the deployment, when available.
- **URL**: deployment URL and, for the **current** deployment, the configured hosting URL when present.

The page subscribes to updates for that deployment record, so **status and metadata refresh** while a build is in progress.

### Installed

**Installed** lists the package versions this build actually installed, read back from its own log. Where the version asked for differs from the one installed, for example a tag, it is shown beside it.

### Build log

An expandable **Build Log** section loads log lines from the hosting when supported. It is shown to the roles that may deploy.

- While the deployment is still in progress, logs may **poll** so new lines appear.
- If the hosting does not support logs in Cockpit, you will see a message that build logs are **not available** for that provider.
- If loading fails, use **Retry** to fetch again.

If the deployment cannot be found, Cockpit shows a **not found** message with a short explanation.

---

## Making an earlier deployment live again

On Laioutr Cloud, a production deployment that was replaced stays ready for up to 24 hours; the two most recently replaced ones are kept. Its detail page then offers **Make this the live deployment**.

The dialog explains what happens:

- The deployment goes live on production within seconds, without a build. The one live now stays ready for up to 24 hours, so you can switch back.
- It runs with everything it was built with: content, markets, languages, redirects, settings, the platform version, app versions and app settings. Changes made since then leave the live site until the next deploy.
- A production deploy that is still running replaces it when it finishes.
- Rotating the content preview token ends rollbacks to deployments built before the rotation.

Type the project's name and press **Make it live**. This needs the role that may deploy.
