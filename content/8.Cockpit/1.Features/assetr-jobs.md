---
title: Assetr jobs
description: One list of the long-running work on a project's Assetr files, such as URL mapping imports, copies into the archive and backup runs, with progress, failures, and Stop or Resume.
seo:
  title: Jobs | Assetr | Cockpit
sitemap:
  loc: /cockpit/features/assetr-jobs
  lastmod: 2026-12-11
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-11
  commit: e17ae1ce0932
  sources:
    - apps/cockpit/src/plugins/assetr/README.md
    - apps/cockpit/src/plugins/assetr/manifest.json
    - apps/cockpit/src/plugins/assetr/ui/jobs/JobsPage.tsx
    - apps/cockpit/src/plugins/assetr/ui/jobs/JobsTable.tsx
    - apps/cockpit/src/plugins/urlmapping/business/UrlMappingJobSource.ts
    - apps/cockpit/src/plugins/assetbackup/business/BackupJobSource.ts
    - apps/cockpit/src/plugins/assetbackup/business/roundTotal.ts
    - apps/cockpit/messages/en.json
  entries:
    - assetr@2026-11-19#the-dam-has-a-jobs-page-one-list-of-the-long-running-work-o
    - assetr@2026-12-09#the-backups-runs-are-listed-on-the-dams-jobs-page-each-wi
    - assetr@2026-12-10#the-jobs-page-shows-how-far-a-backup-round-is
---

## Assetr jobs

A URL mapping import of 40,000 old URLs, a copy of your whole AEM DAM into the archive, a nightly backup: work like this runs for hours in the background. **Jobs** gathers it in one list for the project, so you can see what is running, how far it got, what failed, and stop or resume it without opening each tool.

Open it from the project sidebar under **Assetr → Jobs**, or go to [Jobs](https://cockpit.laioutr.cloud/o/_/p/_/assetr/jobs). While jobs are queued or running, the menu entry shows how many, and the page refreshes by itself.

### What appears here

| Job | Where it comes from | Stop or Resume here |
| --- | --- | --- |
| URL mapping · import from a CSV | An import of old URLs that moves files into the library ([URL mapping](/cockpit/features/url-mapping)) | Yes |
| URL mapping · import from AEM | An import that reads the assets from AEM | Yes |
| Copy to archive | A copy of a DAM into the project's [archive](/cockpit/features/assetr-archive), with the gigabytes copied so far | Yes |
| Backup round | The [backup's](/cockpit/features/assetr-backups) last five runs, with how far each is and the files and gigabytes it copied | No: the backup runs by itself |
| Duplicate check, Image metadata | One-time passes over files stored before Assetr checked uploads for duplicates or read the embedded metadata of images | Yes |

The two one-time passes appear only where Laioutr offers them for the project's library. Above the list, a card for each says how many files it would read; starting one shows what it reads and about how long it takes, and asks you to confirm. A pass stores only each file's fingerprint or metadata: no file, name, address or folder changes.

An import you have not started yet (uploaded, mapped or checked) stays on the URL mapping page until you press **Start migration**.

### Read a job's row

Each row shows the job's title, a line with its figures (done, failed, when it started and who started it), its type, a progress bar with its percentage, and its status: **Queued**, **Running**, **Stopped**, **Finished** or **Failed**. The title opens the job on its own page: an import or a copy on the URL mapping page, a backup run in **Backup runs**. A backup run the deletion guard held shows as **Stopped** until it is confirmed on **Backup runs**.

A backup run counts, once at its start, the files it has to cover: the files the backup already holds, which it checks, and each file still to copy twice, because it is copied and then checked. Its progress is the files it copied, failed and checked against that count. A run that ends with files left for the next night stays below 100 %. A run that could not count its files at its start, and every run from before this count existed, shows no figure.

### Stop, resume and report

A row offers one press:

- **Stop** takes up no further work. What is under way is finished, and everything done so far stays.
- **Resume** continues with what is still waiting, and tries again the failed items a later try can fix. A long job takes hours.
- **Report**, on a job with failed items that offers neither, lists them with the reason for each.

Stop and Resume ask you to confirm first. Retrying single failed items stays on the job's own page, the one place that knows which of them a later try could change; the report links there.

### Who sees what

Jobs is open to everyone who can open Assetr. Each job shows only to people who may open the tool it comes from: URL mapping's imports and copies to those who may open URL mapping, backup runs to those who may open Backups. A role that may only view the library sees the duplicate check and the metadata pass, and is told that it may not stop or resume them.

If one tool's jobs cannot be read for a moment, the page names that tool above the list and shows the rest.
