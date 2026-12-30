---
title: Package Management
description: Decide which Laioutr Core version and which apps one environment builds with. Add apps, change or follow their versions, open their settings and remove them; the next deployment installs what you saved.
seo:
  title: Package Management | Cockpit
sitemap:
  loc: /cockpit/features/package-management
  lastmod: 2026-12-30
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-30
  commit: 01cfd7f35a4c
  sources:
    - apps/cockpit/src/lib/app/business/installer.ts
    - apps/cockpit/messages/en.json
    - apps/cockpit/src/plugins/environments/manifest.json
    - apps/cockpit/src/plugins/environments/ui/PackageManagementPage.tsx
    - apps/cockpit/src/plugins/environments/ui/EnvironmentAppsCard.tsx
    - apps/cockpit/src/plugins/environments/ui/EnvironmentVersionsCard.tsx
    - apps/cockpit/src/plugins/appcatalog/business/AppRemovalCheck.ts
    - apps/cockpit/src/plugins/environments/business/MajorMoveCheck.ts
  entries:
    - cockpit@2026-09-30#projects-open-in-their-live-environment-with-a-new-dashboar
    - cockpit@2026-10-16#package-management-shows-the-name-and-description-an-app-has
    - cockpit@2026-10-19#apps-can-follow-their-latest-version-and-package-management
    - cockpit@2026-10-21#removing-several-apps-at-once-in-package-management-no-longe
    - cockpit@2026-11-05#laioutr-apps-published-on-npm-can-follow-their-latest-versio
    - cockpit@2026-11-25#the-settings-group-in-the-project-menu-now-opens-on-package-
    - cockpit@2026-11-26#an-apps-settings-open-in-one-place-the-configure-panel-in-
    - cockpit@2026-10-02#package-management-shows-when-an-apps-settings-have-not-rea
    - cockpit@2026-12-11#an-app-your-organization-publishes-to-the-laioutr-registry-n
    - cockpit@2026-12-22#an-environment-s-platform-settings-now-show-the-laioutr-core
    - cockpit@2026-12-30#package-management-names-the-major-an-app-follows-and-the-re
    - cockpit@2026-12-30#an-app-can-follow-the-tag-latest-which-installs-its-newest-r
---

## Package Management

**Package Management** is where you decide what one environment builds with: its **Laioutr Core** version and its **Apps & Libraries**. Saving here only changes what the next deployment installs. It never starts a deployment.

Open it in the project sidebar under **Settings → Package Management**, or go to [Package Management](https://cockpit.laioutr.cloud/o/_/p/_/environments/packages). The page works on the environment chosen in the sidebar's environment switcher; switch there to manage another environment. On an environment other than production a bar repeats which environment you are managing.

This page is about one environment at a time. To see which apps every environment of the project runs, and to switch an app on or off per environment, use [Apps](/cockpit/features/apps). To find new apps, use the [Marketplace](/cockpit/features/marketplace).

### Who may do what

| Role on the environment | Can |
| --- | --- |
| Project Manager | Open the page, change the Laioutr Core version, and see every app with its version |
| Developer | Also change app versions, add and remove apps, and save their settings |

Below Project Manager the page says **Managing packages needs the Project Manager role on this environment.** A Project Manager without the right to install apps sees the list read only, with a note that an Owner can grant it.

### Laioutr Core

The **Laioutr Core** card shows the release the environment's next deployment installs. A badge beside it says whether the environment is **pinned** or what it follows, such as **follows 0.x**, and **Last built** shows what its last build installed. Under **How new versions arrive** choose:

- **Pinned**: the version changes only when you change it. **Update to** and a version appears when a newer one is out, with a link to its **Release notes**.
- **Follow new releases**: each deployment takes the newest release of what you choose under **What to follow**.

**What to follow** offers:

| Choice | The next deployment installs |
| --- | --- |
| **The major it runs**, such as 0.x | The newest release of the major the environment runs now. A new major never reaches the environment unless you choose it. An environment with nothing else set follows this. |
| **Newest 0.x**, **Newest 1.x** | The newest release of that major. The list has one entry for every major with a release that is neither a prerelease nor deprecated. |
| A tag, such as `latest` | Whatever the tag points to at that moment, also across majors |

A version that an installed app refuses is marked in the version list. Its card then names those apps, because a deployment would be refused; update the apps first. On production, saving a new version asks you to confirm first, because the live shop gets it with the next deployment.

#### Move to another major

If what you save would make the next deployment install another major than it does today, the Cockpit asks first, on every environment. Only going back to **The major it runs** is saved without this question. The dialog, titled for example **Move stage to Laioutr Core 1.x?**, names the release the next deployment would install and lists what the move costs:

- The installed apps whose version does not install with that release, each with the Laioutr Core version it needs where the app names one. The deployment stops until you update or remove them.
- The apps the Cockpit cannot check, because their version states no platform requirement or could not be read. Test those in an environment other than production first.

Saving deploys nothing. If the check itself fails, the Cockpit saves nothing and asks you to try again.

### Apps & Libraries

The table lists everything installed in the environment, with **Name**, **Version**, **Type** (**App** or **Library**) and **Status**. Filter it by **Type** and **Status** or search it. A status of **Update available** marks a newer version. A row can also carry one of these badges:

| Badge | Meaning |
| --- | --- |
| **Settings missing** | Required settings of the app are still empty |
| **Settings invalid** | The installed version declares settings in its `laioutr.manifest.json` that do not validate, so the Cockpit cannot offer them. The app's publisher fixes the manifest and publishes a new version, and runs `laioutr app release` for it if the app is on npmjs.org |
| **needs another platform version** | A newer version of the app needs another Laioutr Core version |
| **deprecated** | The publisher marked this version as deprecated |

All changes you make in the table wait for one **Save**. **Discard changes** drops them. Saving on production first lists every change and asks you to confirm with **Save for the live shop**.

### Change an app's version

Pick a version in the app's **Version** list. It has three groups:

- **Follow its major**: the app's major as `2.x`, with the version it stands at now. Each deployment installs the newest release of that major, so fixes and new features arrive by themselves while a new major waits for you. A row you add starts here where a release of the app fits the environment.
- **Follow a tag**: the tags the app's publisher set, such as `latest`, each with the version it points at now. Each deployment installs whatever the tag points at that moment. `latest` is the app's newest release of any major, so it can bring a new major too; a release made for another major of Laioutr Core is still refused before the build.
- **Pinned versions**: one version, which stays until you choose another.

A followed major or tag installs releases nobody on your team chose, and saving it on production says so. The environment's versions card and the comparison of two environments show an app that follows its major as **follows its major**. Where an update is out for a pinned app, the row offers **Update to** and the version.

### Add an app

**Add from catalog** adds a row: choose the app with **Choose an app**, then its version. The row shows **Not saved yet** until you save. When you save, the Cockpit checks each new app against the environment, as the [Marketplace](/cockpit/features/marketplace#add-an-app) does. An app that cannot be checked fully asks you to accept the risk first; an app that cannot be installed blocks the save until you remove its row.

### Configure an app

**Configure** in an app's row opens the **Configure** panel with the app's settings for this environment. Saved settings take effect with the environment's next deployment. What the panel shows, how secrets are stored and how connection tests work is described on [Configuration](/cockpit/features/configuration).

### Remove an app

Choose **Remove from this environment** in the app's row menu and save. **Keep it after all** undoes the choice before you save. Removing an app also deletes its settings in this environment; its settings in other environments stay.

The Cockpit refuses a removal when:

- the app is part of the platform, such as the packages every storefront is built on;
- another installed app needs it. Remove both in the same save, or remove the other one first.

The next deployment of the environment takes the app out of the storefront.

### Deploy

Nothing you save here reaches the storefront until the environment is deployed. **Deploy** followed by the environment's name, at the top of the page, leads to its [Deployments](/cockpit/features/deployments) page.

### Related pages

- [Apps](/cockpit/features/apps)
- [Marketplace](/cockpit/features/marketplace)
- [Configuration](/cockpit/features/configuration)
- [Environments](/cockpit/features/environments)
