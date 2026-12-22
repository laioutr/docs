---
title: Assetr backups
description: A nightly, encrypted copy of your Assetr library and archive at a second provider in the EU, with every run on record, a schedule you can set and restores you start yourself.
seo:
  title: Backups | Assetr | Cockpit
sitemap:
  loc: /cockpit/features/assetr-backups
  lastmod: 2026-12-10
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-09
  commit: f9f2ea4f08cd
  sources:
    - apps/cockpit/src/plugins/assetbackup/README.md
    - apps/cockpit/src/plugins/assetbackup/manifest.json
    - apps/cockpit/src/plugins/assetbackup/const/licence.ts
    - apps/cockpit/src/plugins/assetbackup/const/restores.ts
    - apps/cockpit/src/plugins/assetbackup/const/storage.ts
    - apps/cockpit/src/plugins/assetbackup/ui/OverviewPage.tsx
    - apps/cockpit/src/plugins/assetbackup/ui/RunsPage.tsx
    - apps/cockpit/src/plugins/assetbackup/ui/RestoresPage.tsx
    - apps/cockpit/src/plugins/assetbackup/ui/SettingsPage.tsx
    - apps/cockpit/src/plugins/assetbackup/business/BackupJobSource.ts
    - apps/cockpit/src/plugins/assetarchive/manifest.json
    - apps/cockpit/messages/en.json
  entries:
    - assetr@2026-12-08#a-project-with-archiv-und-backup-gets-a-nightly-backup-of-it
    - assetr@2026-12-08#request-a-restore-of-the-whole-project-of-folders-or-of-a-l
    - assetr@2026-12-08#a-file-deleted-from-the-library-stays-in-the-backup-for-30-d
    - assetr@2026-12-08#a-held-run-a-run-that-did-not-finish-and-a-finished-restore
    - assetr@2026-12-08#larry-copilot-and-ai-assistants-connected-over-mcp-can-see-w
    - assetr@2026-12-09#a-projects-first-full-backup-runs-day-and-night-until-it-is
    - assetr@2026-12-09#set-your-own-backup-schedule-on-backups-settings-when-the
    - assetr@2026-12-09#the-librarys-side-column-shows-the-backup-beside-the-archiv
    - assetr@2026-12-09#the-backups-runs-are-listed-on-the-dams-jobs-page-each-wi
---

## Assetr backups

An import empties the wrong folder, or a sync deletes hundreds of product images overnight, and nobody notices for a week. The [trash](/cockpit/features/assetr) brings back a file someone deleted a moment ago; the **backup** is for everything else. Every night it copies your project's Assetr library, and then its archive, to separate storage at a second provider in the EU, so the files can be restored after a loss of data.

Open it from the project sidebar under **Assetr → Backups**, or go to [Backups](https://cockpit.laioutr.cloud/o/_/p/_/assetbackup). It has four pages: **Overview**, **Backup runs**, **Restores** and **Settings**.

| Who | What they can do |
| --- | --- |
| Content Manager and above | See the backup, its runs, its schedule and its restores |
| Project Manager and Owner | Also change the schedule, start or stop a restore and confirm a removal the deletion guard held |

### Get the backup

The backup comes with the **Archiv und Backup** add-on (Archive and Backup). Each size includes as much backup as archive:

| Size | Archive | Backup |
| --- | --- | --- |
| S | 2,048 GB | 2,048 GB |
| M | 10,240 GB | 10,240 GB |
| L | 51,200 GB | 51,200 GB |

An Enterprise license sets its own size. Without the add-on, **Backups** says the project has no backup, shows the sizes on sale with their prices, and offers **Book the add-on**. Once a license with the add-on is assigned to the project, the backup starts within the hour.

### What the backup holds

| Part | In the backup |
| --- | --- |
| Library files | Every file of the project's Laioutr CDN library |
| Names and folders | Kept, so a restore puts files back in their folders |
| Archive files | Every file of the project's [archive](/cockpit/features/assetr-archive) |
| Earlier versions | Latest only: one backup, brought up to date by each run |

Each file is copied and then checked against the library's own checksum. **A file deleted from the library stays in the backup for 30 days**, then leaves it. The backup holds your files as the last run left them: a change made since then is not in it yet.

**Where it is stored.** The backup is kept at Hetzner Object Storage in the EU, apart from the storage your library is served from. Each file is encrypted (AES-256) with a key of the project's own, which only Laioutr holds. The **Overview** names the location, the provider and its certification under **Where the backup is stored**.

### When it runs

**The first full copy runs around the clock**, at the pace Laioutr set, until it is complete. After that, each night's run copies only the files that are new, within the project's nightly window. A run still going when the window closes ends there, and the next night goes on from where it stopped. A file that failed to copy is copied again by the next run.

The **Overview** shows the last backup with what it copied, removed and transferred, when the next run starts, the files and gigabytes in the backup against the package, the runs of the last 30 nights and the last restore. Its **Package** card shows the backup's and the archive's use against the size, with **Change package** for a larger one. Next to the library, the DAM's side column shows a **Backup** block with what the backup holds against the package and when it last ran. Each run also appears on the DAM's [Jobs](/cockpit/features/assetr-jobs) page.

If Laioutr pauses the backup, its pages say **Paused by Laioutr**. What the backup holds stays.

### Set the schedule

**Backups → Settings → Schedule** decides when the nightly run copies and how fast. Leave a field empty to take Laioutr's setting. The page shows Laioutr's settings next to the form, and the schedule now in force.

| Field | What it sets |
| --- | --- |
| Backup starts at | The hour the nightly window opens, 00:00 to 23:00 |
| Time zone | The time zone the window is set in. Europe/Berlin unless you choose another. |
| Hours the backup may run | How long the window stays open, 1 to 12 hours |
| Copies running at once | How many copies a run makes at the same time, 1 to 6. Fewer is gentler on the library's storage. |
| Most copied per hour (GB) | The pace a run never passes, large files included |

You may set fewer copies at once and a slower pace than Laioutr's, never more: a value above Laioutr's maximum runs at Laioutr's maximum. A saved change applies from the next step of a run, also one already under way.

### Follow the runs

**Backup runs** lists every run of the last 30 days: how many completed, any held by the deletion guard, the average duration, and a chart of the gigabytes transferred per night. The table shows each run's night, status (**Running**, **Completed**, **Held by guard** or **Failed**), start, duration, files copied and removed, data transferred and the files in the backup afterwards. Select a run for its details, including the files that failed and where the next run retries from. **Export CSV** downloads the list.

### The deletion guard

A run removes files from the backup only once they have been gone from the library for 30 days. **If more than 5 % of the files a run checks would leave the backup at once, and at least 100 files, the run is held.** Nothing is removed, and new files are still copied.

A held run shows on **Backup runs** with how many files would leave. Then:

- **The deletion was intended:** press **Removal is intended** and confirm. A run starts at once and removes those files from the backup; they cannot be restored afterwards.
- **The deletion was a mistake:** do not confirm. The files are still in the backup, so [restore them](#restore-files).

### Restore files

**Files deleted a moment ago** come back from Assetr's **Trash** straight away. For anything else, open **Backups → Restores**, or choose **Restore from backup…** in the ⋮ menu of a folder in the library or the archive, which opens the page with that folder chosen.

1. **What to restore.**
   - **The whole project** brings back every file of the library and the archive in the backup.
   - **Folders** shows the backup's folders of the library and of the archive, including folders the library no longer has, each with how many files it holds and how many of them are gone. Tick the folders to bring back with everything below them, up to 200.
   - **A list of files** lists the backup's library files, with a search, a folder filter and **Only files no longer in the library**, which is on at first. Tick the files to bring back, up to 200. A single archive file comes back with its folder or the whole project.
2. **Where to put it.**
   - **Into a new folder in the library** (recommended) puts the files side by side with what is there now, in their own folders below a new one, named `Restored <date>` unless you name it.
   - **Into a new folder in the archive** does the same in the archive, out of the library and the storefront. It is offered when the project's Archive licence includes it and has room for what comes back.
   - **Into the original place** brings back the files that are gone, each into its own store: the library's into the library, the archive's into the archive. Files still there are left as they are.
3. **What happened.** An optional note, kept with the restore.

Below the form, a summary counts what your selection brings back from the backup: how many files, how large, and where they go. It also says when files change store: an archive file brought into the library becomes a library file, served on the CDN and counted against the Image CDN package, and a video brought into the library is copied into Bunny Stream like an uploaded video, paid per minute stored and delivered.

**Start restore…** opens a last check of exactly what will run: the folders by path or the files by name, where they go and the counted files and size. **Start the restore** stays off while the count runs. Cancel changes nothing. Once you start it, the restore runs at once in the background: the files are read from the backup, checked by their checksum and put back.

The **Restores** table shows each restore with who started it, its scope, target and status (**Running**, **Completed**, **Failed** or **Cancelled**), and how many files came back, were already there or failed. A project runs one restore at a time. **Stop** ends a running restore after the files it is bringing back at that moment; files already restored stay where they are.

### Notifications

The backup tells you through your organization's notifications: the bell, and email or Slack as its Owners set them.

| Notification | Who receives it | When |
| --- | --- | --- |
| Backup run held | Owners and Project Managers | A run would remove more files at once than the deletion guard allows |
| A backup run did not finish | Owners and Project Managers | A run stopped before it finished; the next night's run tries again |
| Restore finished | Everyone on the project | A restore has brought its files back, with how many came back, were already there or failed |

### Ask Larry

[Larry Copilot](/larry-ai/larry-copilot) and AI assistants connected over [Laioutr MCP](/agent-api/laioutr-mcp) can tell you where the backup stands (what it holds, its recent runs, the next run and its recent restores) and start a restore for you. They show you the restore on a card first, and nothing runs until you confirm it there; then it runs as if you had started it yourself.
