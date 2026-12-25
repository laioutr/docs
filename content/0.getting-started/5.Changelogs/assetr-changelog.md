---
title: Assetr Changelog
description: Changelog for Assetr, following Keep a Changelog.
seo:
  title: Assetr Changelog
  description: Changelog for Assetr, following Keep a Changelog.
sitemap:
  loc: /getting-started/changelogs/assetr-changelog
  lastmod: 2026-12-23
  changefreq: weekly
  priority: 1.0

---

All notable changes to **Assetr** are documented here, following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2026-12-23]

### Added

- A copied link to the library or the archive now keeps your search and shows the same results, and in the library the same open file.
- A file's details now show the path to its folder, and each folder in it opens with a click, also for a file found by a search.
- A PDF in the Laioutr library now shows in its file details, with its pages to scroll and zoom.
- The archive can be shown as a grid of cards, like the library, and a picture's preview loads only when you ask for it on its card.
- Download in the bar of a selection, in the library and the archive alike: the selected files download one after another, up to 50 at a time. A file with nothing to download yet, such as an archive file still being copied, is left out, and the bar says how many.

### Changed

- A picture in the archive keeps its preview once someone has asked for it: the grid, the list and the file's panel show it at once, for everyone, without asking again.

## [2026-12-22]

### Fixed

- When the answer to an upload is lost on the way, the upload window asks the library again, so a file it saved shows as uploaded rather than failed. Retry asks the same before sending the file again, and no longer stores a second copy of a file the library already holds.

## [2026-12-21]

### Added

- The archive is sorted as the media library is, by name, by the day archived or largest first, from the list or a click on a column, and the order stays while you move between folders. In the media library and the archive alike, names are now ordered as people read them: upper and lower case together, leading dashes and underscores ignored, and numbers by their value, so "Bild 2" comes before "Bild 10". The media library's list view sorts by name or size with a click on the column too.
- The archive's list is sorted by type too, A to Z or Z to A, from the list of orders or a click on the Type column. Files of one type stand by name, and folders stay before the files.

### Changed

- Another click on a sorted column header in the library or the archive goes back to the order the list opens in. The Size header, which has one order, is switched off by a second click.

### Fixed

- An order or a file chosen in the archive right after it opens is kept. Until now the page could draw itself a second time, go back to the order by name and close the file.

## [2026-12-20]

### Added

- **Archiv und Backup**: Folders of the archive can be deleted: a folder goes to the trash with everything in it and can be restored from there.

### Fixed

- A file deleted in the media picker of Studio or of a content entry now goes to the trash, where it can be restored, and files in the trash no longer show in the picker.

### Security

- **Breaking:** An API key with the media delete permission no longer deletes files or folders of the Laioutr media library; they are deleted in the Cockpit, where they go to the trash.

## [2026-12-18]

### Fixed

- **URL-Mapping**: Google's shopping crawler can now load images that an old image URL answers on a white background.

## [2026-12-15]

### Added

- A licence can limit how many assets a project stores, and an upload or import past that limit is refused while everything stored stays.

## [2026-12-14]

### Changed

- The DAM is called Assetr again in the Cockpit's menu, pages, archive, trash, backup and URL mapping.

## [2026-12-10]

### Added

- Larry Copilot and other AI agents can now create whole folder trees and move files into many folders in one step, and the library can be sorted by name from Z to A.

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
