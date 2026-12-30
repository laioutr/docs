---
title: Environments
description: Run a stage or dev copy of a project beside the live site in Cockpit—its own address, content, apps and platform version, copying work between them, and undo.
seo:
  title: Environments | Cockpit
sitemap:
  loc: /cockpit/features/environments
  lastmod: 2026-12-30
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-30
  commit: 01cfd7f35a4c
  sources:
    - apps/cockpit/src/lib/app/business/installer.ts
    - apps/cockpit/messages/en.json
    - apps/cockpit/src/plugins/environments/ui/EnvironmentCard.tsx
    - apps/cockpit/src/plugins/environments/ui/EnvironmentDetailPage.tsx
    - apps/cockpit/src/plugins/environments/ui/EnvironmentVersionsCard.tsx
    - apps/cockpit/src/plugins/environments/ui/EnvironmentAppsCard.tsx
    - apps/cockpit/src/plugins/environments/ui/PromoteDialog.tsx
    - apps/cockpit/src/plugins/environments/business/PromotedVersions.ts
  entries:
    - laioutr@2026-10-30#the-environments-page-shows-each-environments-campaign-as-a
    - laioutr@2026-10-16#an-app-in-package-management-can-follow-latest-and-update-on
    - cockpit@2026-11-26#an-apps-settings-open-in-one-place-the-configure-panel-in
    - laioutr@2026-09-23#copying-app-versions-between-environments-now-carries-what-t
    - laioutr@2026-09-24#copying-into-an-environment-says-when-app-versions-cannot-mo
    - drift@2026-12-14
    - laioutr@2026-12-14#snapshots-of-an-environment-are-now-taken-and-restored-on-th
    - cockpit@2026-12-22#an-environment-s-platform-settings-now-show-the-laioutr-core
    - drift@2026-12-28
    - cockpit@2026-12-30#package-management-names-the-major-an-app-follows-and-the-re
    - cockpit@2026-12-30#an-app-can-follow-the-tag-latest-which-installs-its-newest-r
---

## Environments

**Environments** let you run copies of a project beside the live site—for example a **stage** to rehearse a release, or a **dev** to try something out. Every project starts with one, **main**, which is the live site.

Open **Environments** from the project sidebar. The overview lists every environment as a card, and shows how many of your plan's allowance are in use.

### What you see

Each card shows the environment's **Address**, which opens the storefront it serves (until its first build has succeeded the card says **Not deployed yet**), how **Updates** of the platform reach it, how its versions compare with production under **Against main**, and its **Last deployment**. A **Campaign** line names the [campaign](/cockpit/features/campaign-manager) the environment shows, with **Change campaign** and, where possible, **Roll back** for the roles that may deploy. When its apps are still configured exactly as production's, **Connections** says **Same as production**.

**Edit** opens the environment's page. **Work in** followed by its name switches the Cockpit to that environment.

The environment's page has **Appearance**, **Copy into this environment**, **History**, which opens its deployments, and **Deploy**, which asks you to confirm and names the environment first.

When the allowance still has room, an **Add an environment** card offers to create one.

### Creating one

**Create environment** asks for a **name** and which environment to **copy from**. The new environment gets the source's content, markets, languages, redirects, apps and app settings, then runs on its own.

The name becomes part of the address. You can rename the environment later, but its address stays as it was created.

If you may deploy, you can choose to deploy the environment once it is created. Its address answers when that build finishes.

::callout{type="warning"}
A new environment copies production's **app settings, including the connection to your shop**. Anything it writes—orders, customers, carts—reaches the live shop. There is no way to point an environment at a different shop yet.

The environment's page warns you under **Worth knowing** for as long as its apps stay configured that way.
::

Search engines are told not to index any environment that is not production, so a rehearsal storefront cannot turn up in search results.

## What each environment owns

Its own **address**, **pages and sections**, **markets, languages and redirects**, **apps** at their own versions, **platform version**, and **deployments** with their own history and build logs. Changing any of these in one environment does not touch another.

Some things belong to the **project** rather than to an environment, so every environment sees the same ones: **CMS entries and media**, the **project secret key**, and the **content-preview token**.

## Versions

Versions and apps are managed in **Package Management**: open it under **Settings** in the project sidebar, or with **Open Package Management** on the environment's page. Saving there decides what the next deployment installs; it never starts one. On production, saving asks you to confirm first.

### Platform version

The **Laioutr Core** card sets how new platform versions reach the environment, under **How new versions arrive**:

- **Pinned**: it stays on the version you chose until you change it.
- **Follow new releases**: each deployment installs the newest release of what you choose under **What to follow**. That is the major the environment runs, unless you choose one major, such as **Newest 0.x**, or a tag.

The card shows the release the next deployment installs and what the last build installed (**Last built**). When a pinned environment is behind the newest version, it shows **Update available** and **Update to** that version. A change that would move the environment to another major asks you to confirm first and names the installed apps that cannot follow. See [Laioutr Core](/cockpit/features/package-management#laioutr-core).

### App versions

Each app carries its own version per environment, so **stage** can run a newer app than production while you check it. An app is pinned to a version, follows its major, so that each deploy installs the newest release of that major, or follows a tag such as `latest`, so that each deploy installs what the tag points at. Versions the environment's platform cannot install are listed and greyed out with the reason; the next step for those is the platform version, not the app.

### Adding and removing apps

**Apps & Libraries** lists what the environment carries. **Add from catalog** searches the catalogue; **Remove from this environment** marks one for removal; the version dropdowns move one to another release. Nothing is written until you press **Save**, so several changes are applied as one; **Discard changes** drops them. Saving changes what the **next deployment** installs; it does not change the running site. To find new apps and check whether they fit, see [Apps](/cockpit/features/apps).

### App settings

The settings an installed app asks for, such as its shop domain or API token, are entered per environment in the app's **Configure** panel in Package Management. See [Configuration](/cockpit/features/configuration).

## Copying between environments

**Copy into this environment** takes everything from another environment of the same project. The dialog names the direction: **Promote** moves work forward, for example stage into main; **Reset** replaces an environment with another, for example main back into dev after you have broken it.

You choose what travels—pages and sections, app versions and the platform version, app settings, markets and languages, redirects. The address is never carried; each environment keeps its own.

Promoting into production asks you to type the project's name first. If you may deploy, you can choose to deploy the target once the copy is done.

App versions travel as **what the source last built with**, not what it is set to, so a source that follows a tag hands over the versions its last build installed. If the source has no build that recorded its app versions yet, the dialog says app versions cannot be copied until you deploy the source once; everything else can be copied now.

### Undo

When a copy includes pages and sections, the dialog offers to keep a backup of the target's pages and sections first. The box is ticked when the dialog opens.

With the backup kept, the target environment's page shows a **Backup** card. It says which environment the copy came from, when and by whom, and until which date the backup is kept; after that date it is deleted. **Roll back** on the card, or **Undo** on the copy in **History**, puts the pages and sections back after you confirm. Both are shown to those who may copy into the environment. Edits made on the environment since the copy are lost.

An environment has one backup: the one from its last copy of pages and sections that kept one. A copy of pages and sections made without a backup cannot be rolled back, and it deletes the backup the environment has from an earlier copy. A copy that leaves pages and sections out does not touch the backup.

::callout{type="warning"}
**Undo restores the pages and sections only.** Markets, languages, redirects, app versions and the platform version stay exactly as the copy left them. If you need those back, set them again by hand.
::

## History

**History** lists everything done to an environment—created, deployed, copied, migrated—with who did it and when, newest first. A copy appears in the history of both environments, read from the side you are on: **replaced by stage** on the target, **copied onto dev** on the source.

## Snapshots

The **Snapshots** card on an environment's page keeps saved states of that environment's Studio content. Take one before a large change, and restore it if the change goes wrong. The card is shown to everyone who may use Studio in the project.

- **Snapshot now** takes a snapshot of the content as it is. A label is optional, for example `before launch`.
- The list shows the newest 50 snapshots with their label, when they were taken and by whom. A snapshot the system took carries an **Automatic** badge and is named after what it was taken before: **Before a restore**, **Before a cleanup** or **Before a migration**. Any other one is named **Taken by the system**.
- **Restore** asks you to confirm. The content of now is saved as a snapshot first and then replaced by the one you chose, so a restore can be undone the same way. People editing in Studio are disconnected while the restore runs.
- **Delete** is offered for snapshots a person took. A deleted snapshot cannot be restored.

## Appearance and renaming

**Appearance** sets the environment's **name** and a **colour** that tints the Cockpit for it, so a rehearsal copy never reads as the live site at a glance. The colour shows in the sidebar, on the environment's card, and across its pages. **Studio** shows which environment you are editing in its top bar, with the live one marked distinctly.

Renaming does not move the address: an environment renamed from **dev** to **sandbox** keeps the hostname it was created with, and the dialog shows you which one that is. Links you saved to the old name stop working.

Production cannot be renamed. Its name is how a deployment knows it is building the live site.

## Deleting an environment

**Delete environment** sits at the bottom of the environment's page and asks you to type its name first. It removes the environment's pages and sections, markets, languages and redirects, apps and platform version, deployment history, **snapshots**, and its address, which stops answering.

::callout{type="warning"}
This cannot be undone. The snapshots that could have restored the environment go with it, and the copies it took part in disappear from the other environment's history.
::

Production cannot be deleted on its own. Deleting the **project** removes it, along with everything else.

## How many you can have

Your plan decides how many environments a project may have, counting production. The overview shows how many are in use and offers no way past the allowance. If you need more, talk to us about your plan.

## Access and effect on the live site

Who can create, copy and delete environments depends on your **organization roles**. Nothing you change in an environment reaches its storefront until that environment is **deployed**, and deploying one environment never affects another.
