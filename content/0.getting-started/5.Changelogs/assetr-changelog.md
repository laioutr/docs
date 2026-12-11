---
title: Assetr Changelog
description: Changelog for Assetr, following Keep a Changelog.
seo:
  title: Assetr Changelog
  description: Changelog for Assetr, following Keep a Changelog.
sitemap:
  loc: /getting-started/changelogs/assetr-changelog
  lastmod: 2026-12-11
  changefreq: weekly
  priority: 1.0

---

All notable changes to **Assetr** are documented here, following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2026-12-11]

### Added

- **Folder sharing**: Restrict a folder of the library to chosen roles of the project, each at view, edit or manage, from **Share folder** under the tree or **Share…** in the folder's ⋮ menu. Owners and Project Managers always see every folder. See [Assetr folder sharing](/cockpit/features/assetr-folder-sharing).

### Changed

- **Folder sharing**: The Studio media picker, the storefront's media endpoints, AI assistants connected over MCP and the library's API keys no longer see a restricted folder, its subfolders or its files.

## [2026-12-10]

### Added

- **Archiv und Backup**: Choose what to restore from the backup's own lists: a tree of its folders in the library and the archive, including folders the library no longer has, and its files with a search and **Only files no longer in the library**. A folder's ⋮ menu in the library or the archive opens **Restore from backup…** with that folder chosen.
- **Archiv und Backup**: Restore into a new folder of the library, a new folder of the archive (with the Archive license), or the files' original places, each file back into its own store.

### Changed

- **Archiv und Backup**: You start a restore yourself on Backups → Restores, after a last check of exactly what runs: the folders or files, where they go, and the counted files and size. It runs at once, one at a time per project, and you can stop it; files already brought back stay. Larry Copilot and AI assistants connected over MCP start one after you confirm it on their card.
- **Archiv und Backup**: The Jobs page shows how far a backup round is.

## [2026-12-09]

### Added

- **Archiv und Backup**: A project's first full backup runs day and night until it is complete; after that, each night copies only the new files.
- **Archiv und Backup**: Set your own backup schedule on Backups → Settings: when the nightly window opens and in which time zone, how many hours it lasts, how many copies run at once and the most gigabytes copied per hour, within Laioutr's settings.
- **Archiv und Backup**: The library's side column shows the backup beside the archive: what it holds against the package and when it last ran.
- **Archiv und Backup**: The backup's runs are listed on the DAM's Jobs page, each with the files and gigabytes it copied and the files that failed.

## [2026-12-08]

### Added

- **Archiv und Backup**: A project with Archiv und Backup gets a nightly backup of its DAM library and then its archive, encrypted at a second provider in the EU. DAM → Backups shows what the backup holds, where it is stored, and every run with what it copied and removed.
- **Archiv und Backup**: Request a restore of the whole project, of folders or of a list of files, into a new folder or their original places, on Backups → Restore requests. Laioutr confirms and runs it.
- **Archiv und Backup**: A file deleted from the library stays in the backup for 30 days. A run that would remove more files at once than the deletion guard allows waits until a Project Manager or Owner confirms.
- **Archiv und Backup**: A held run, a run that did not finish and a finished restore are told through your organization's notifications.
- **Archiv und Backup**: Larry Copilot and AI assistants connected over MCP can see where the backup stands and send a restore request.

## [2026-12-04]

### Added

- Files and folders dragged from your computer onto the library or the archive upload into the folder you drop them on, and dropped folders keep their structure.

## [2026-12-02]

### Added

- **URL-Mapping**: A file's details list the old URLs that still lead to it, each ready to copy.
- An open file has its own link, so a shared Cockpit link opens the same file again.
- The archive can be searched by file name, in the open folder or the whole archive, and narrowed to images, videos, audio or other files.
- The grid view shows the open folder's subfolders as tiles, and files dropped on a tile move into that folder.
- While files or a folder are dragged, a label says what moves and where it goes.

### Changed

- **Archiv und Backup**: The archive lists its files like the library's list view, with a menu on each row.
- The library uses the whole width of the window, its folder column can be resized, and a search covers the whole library by default.
- Opening a folder in the library or the archive keeps the page in place instead of loading it again, and older links to folders still work.

### Fixed

- Folders already open in the folder column no longer disappear while another folder loads.
- A folder in the tree shows its arrow only when it has subfolders, before it is opened.

## [2026-11-30]

### Added

- Projects with a video licence get a Video Streaming group under Assetr, with the minutes delivered per month and day, the stored minutes against the licence, and how the videos are delivered.

## [2026-11-19]

### Added

- The DAM has a Jobs page: one list of the long-running work on the project's files, such as URL mapping imports and copies into the archive, with progress, failed items, and Stop or Resume.

## [2026-11-17]

### Added

- **URL-Mapping**: URL mapping imports that move files can be stopped and resumed, each behind a confirmation; a stopped import shows its progress and offers Retry.

### Changed

- **URL-Mapping**: A replacing URL mapping import says on its Check step and in its Start confirmation that each original takes the old file's folder and name, and that the old file stays in the library next to it.

## [2026-11-16]

### Added

- **URL-Mapping**: URL mapping's Configuration offers "Assets not published on Dynamic Media": skip them (the default) or bring their originals. The Check says how many were skipped and links to the setting.
- **URL-Mapping**: URL mapping's AEM card offers "Only replace the originals of the files already migrated", ticked once the project has migrated files.
- **URL-Mapping**: Where the platform allows it, URL mapping's Overview lists originals the library does not take with what they risk, copies them into the project's archive on request, and lets each copy be downloaded or deleted.

## [2026-11-13]

### Added

- **URL-Mapping**: URL mapping's Problems offers "Take originals from AEM", which looks up each failed old URL's file in AEM and opens an import of the originals found.
- **URL-Mapping**: URL mapping's Log shows each AEM reading's start, failures, missing originals, end and stop.
- **URL-Mapping**: With more than one import, URL mapping's Overview shows all of the project's old URLs and a table of every import with what its own run moved and failed.

### Changed

- **URL-Mapping**: URL mapping asks for confirmation before Read assets from AEM, Start migration, Retry, Mark as gone and requests to the Laioutr team.

### Fixed

- **URL-Mapping**: An AEM import that is still reading shows on URL mapping's Overview and Import.
- **URL-Mapping**: A finished AEM import no longer shows "Checking" with nothing read.

## [2026-11-12]

### Added

- **URL-Mapping**: URL mapping can import from AEM through the AEM connector app on the project's storefront, with no CSV.
- **URL-Mapping**: A URL mapping host can fit images asked without a preset to a default size, give files that are no resizable image (PDFs, SVGs) their own pattern for old paths, and clean file names as Adobe Scene7 named assets.

## [2026-11-11]

### Added

- **URL-Mapping**: URL mapping's Configuration has "Old paths for new files", with a live preview per host, and a Reindex card.
- **URL-Mapping**: A URL mapping host can add a query to every old URL a move fetches, and can pad presets to their box in white.

### Changed

- **URL-Mapping**: URL mapping answers old URLs by redirect; rewrite is offered only as a request to the Laioutr team.

## [2026-11-09]

### Added

- Assetr metadata can be exported as a CSV, chosen by fields and date range.

## [2026-11-06]

### Added

- Move old asset URLs into the media library from a CSV; old addresses keep working.

## [2026-10-23]

### Added

- Select a range of assets in Assetr with Shift+click.

## [2026-10-21]

### Added

- A project's dashboard shows how many images it stores and its image traffic this month.

## [2026-10-20]

### Added

- Cloud Image CDN licenses set how many images a project can store.

## [2026-10-02]

### Fixed

- The delete dialog now names content entries by their title.
