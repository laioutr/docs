---
title: Deployments
description: Deployments of an environment, filters, the deploy confirmation, deployment details with build logs and installed versions, and making an earlier Laioutr Cloud deployment live again.
seo:
  title: Deployments | Cockpit
sitemap:
  loc: /cockpit/features/deployments
  lastmod: 2026-12-18
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-18
  commit: 38371a10ebc4
  sources:
    - apps/cockpit/src/features/project/hosting/deployments/DeploymentsPage.tsx
    - apps/cockpit/src/features/project/hosting/deployments/LiveCard.tsx
    - apps/cockpit/src/features/project/hosting/deployments/DeploymentList.tsx
    - apps/cockpit/src/features/project/hosting/deployments/OpenDeploymentPane.tsx
    - apps/cockpit/src/features/project/hosting/deployments/SummaryTab.tsx
    - apps/cockpit/src/features/project/hosting/deployments/failureCause.ts
    - apps/cockpit/src/features/project/hosting/deployments/GoBackDialog.tsx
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
    - laioutr@2026-12-17#the-deployments-page-says-in-plain-words-what-is-live-who-d
    - laioutr@2026-12-17#you-can-cancel-a-build-on-laioutr-cloud-before-it-finishes
---

## Deployments overview

In the project sidebar, open **Hosting** and then **Deployments**. The page shows the deployments of the **environment you are working in**: what is live at the top, and all deployments below it, newest first, grouped by day. Switch the environment in the sidebar to see another environment's deployments; opening a deployment and going back keeps the environment you chose.

The **Hosting** group also holds **Provider**, where the hosting is configured, for the roles that may configure it. On Laioutr Cloud the sidebar also has a **Developer** group for the environment. It holds **Overview**, **Logs**, **Traces** and **Metrics**, for the **Developer** role and up, and **Tasks**. See [Logs](/hosting/laioutr-cloud/logs) and [Tasks](/hosting/laioutr-cloud/tasks).

### What is live

The card at the top says in plain words whether the environment is online: **Your site is live** for production, the environment's name with **is live** for another environment, or **Your site is not online yet**. Beside it are the address, who deployed the live version and when, and a line on what that deployment changed, such as an app updated or added, or the Laioutr platform updated.

For the roles that may deploy, the card holds **Deploy now** and, on Laioutr Cloud when an earlier version is ready, **Go back to an earlier version** (see [below](#making-an-earlier-deployment-live-again)).

The right half of the card shows the **last 30 days**: one bar per day, the number of deployments, how many failed (a link to the **Failed** filter) and the median duration. **All figures** opens the environment's page with the full delivery figures.

### What you see in the list

Each row names the deployment by what it changed (for example an app updated), by its preview's name (**Preview:** and the name), or as **First deployment that worked**. Below the title is who started it, and on the right the time. A label marks what stands out: **Deploying**, **Live now**, **Staged** (while a second hosting is staged beside the current one, the deployment it serves), **Failed**, **Canceled**, **Result unknown** or **Preview**. A running deployment shows a progress bar and, where the environment's earlier builds tell it, about how many minutes are usually left.

Three or more deployments in a row by the same person, each within an hour of the one before, that have nothing of their own to tell (canceled, without a recorded result, or without changed apps) fold into one row, for example "4 deployments"; click it to unfold. **Show older deployments** loads more.

### Filters and real-time updates

- **Which deployments**: **All**, **Failed** or **Previews**.
- **Search an app or a person**: finds deployments by who started them, by an app they changed, by a preview's name or by the start of a deployment id. It searches every deployment of the environment, not only the ones loaded.
- When nothing matches, **Clear filters** shows all deployments again.
- The list **updates in real time** as deployments change, so you do not need to refresh the page to see status changes.

### Deploy

**Deploy now** builds the environment you are working in. It is on the live card, above the list while a deployment is open, and in the empty state. It asks first: **Deploy now?** for production, or the same question naming the environment for another environment. For production the dialog says that your latest pages, settings and app versions go live and, where earlier builds tell it, how many minutes until customers see the result; for another environment it says they go online at its own address and your live site stays as it is. When an installed app still has required settings left empty, the dialog lists them with **Configure**; you can deploy anyway.

Deploying needs the **Project Manager** role. While a deployment is starting, the button shows a loading state.

### Empty state

If there are no deployments yet, the page says **No deployments yet** and that the first deployment puts your site online, with **Deploy now** for the roles that may deploy.

---

## Deployment details

Click a deployment in the list (or open a deployment by ID from the URL) to open it beside the list; on a small screen it opens over the list. The header shows the deployment's title and label, who started it, when, and how long it took. **More actions** holds **Copy link** and, where it applies, going back to this version and the site's logs from while this version was live. If the deployment cannot be found, Cockpit shows **Deployment not found**.

The open deployment has these tabs:

- **Summary**: what became of the deployment and what you can do, in plain words (see below).
- **Build log**: the build's log in steps, each with its errors and warnings and the lines it spans. You can find text in the log, jump to its errors and warnings, and download it. Click a line number to put a link to that line in the page address. While the build runs, new lines appear by themselves. It is shown to the roles that may deploy. If the hosting offers no build logs, the tab says so.
- **Installed**: the package versions this build actually installed, read back from its own log. Where the version asked for differs from the one installed, for example a tag, it is shown beside it.
- **Details**: the deployment id (with a copy button), status, the recorded error if there is one, environment, type, preview name, provider, who started it, start, end, duration and its addresses.

### Summary

- **A deployment that worked** says **The deployment worked.** and whether visitors see it now, or whether a newer or older version is live. **See this version** opens it where its address still shows it. **What changed** lists each app and the platform version that changed since the deployment before, as **New**, **Updated**, **Older version** or **Removed**, with the versions.
- **A running deployment** says what it is doing (being prepared, waiting for its turn, or being built) with the progress bar.
- **A canceled deployment** says it changed nothing on your site and who canceled the build.

### Cancelling a running build

On Laioutr Cloud, a build that is waiting or running shows **Cancel the build** in the header of the open deployment. It needs the role that may deploy the environment. The dialog says the build is canceled and your site stays as it is; to publish the changes you start a new deployment. Choose **Cancel the build** to confirm or **Let it run** to keep it. If the build ends before the request reaches it, the page tells you and shows how it ended.

### A deployment that failed

The summary answers three questions:

- **Is my site affected?** For example, that visitors still see the version from before, that a newer deployment is live, or that it was a preview.
- **What happened?** How long the deployment ran and what it was doing when it stopped (starting, installing the apps, building, checking that the new version starts, or putting it online). On Laioutr Cloud it also names the cause where the build log shows one, such as a package published too recently to be installed, a version or package that was not found, apps the site uses that are not installed, a build that ran out of memory, an app that needs another version of the Laioutr platform, an error in the code, or a site that was built but did not start.
- **What can I do?** Advice that fits the cause, for example deploying again in about ten minutes, contacting Laioutr support, or sending the link to this page to a developer. Where a new deployment builds what failed, **Try again** starts one. **Open the build log** opens the log, at the line that names the cause where there is one; where the deployment only recorded an error, **Open the recorded error** opens the **Details** tab. On Laioutr Cloud, **Ask Larry** opens Larry with a question about the failed deployment, for the roles that may deploy.

A cause read from the build log is shown only to the roles that may deploy.

---

## Making an earlier deployment live again

On Laioutr Cloud, a production deployment that worked and was replaced stays ready for up to 24 hours; the two most recently replaced ones are kept. Choose **Go back to an earlier version** on the live card, **Go back to this version** in the summary or the **More actions** menu of a ready version. When every ready version is newer than the live one, the actions read **Switch to another version** and **Switch to this version**.

The dialog lists the versions that are ready, with what each changed, who deployed it and when. It explains what happens:

- The version goes live within seconds, without a build, with the apps and settings it had then, and usually the pages too. The version that is live now stays ready for up to 24 hours, so you can switch back.
- A deployment that is still running replaces it when it is ready.

Pick a version and press **Go back to this version** (or **Switch to this version**). This needs the role that may deploy.

Rotating the content preview token ends rollbacks to deployments built before the rotation.
