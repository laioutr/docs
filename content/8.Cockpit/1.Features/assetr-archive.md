---
title: Assetr archive
description: Keep files your storefront does not publish, such as print files, raw originals and older material, in low-cost storage beside the Assetr library, and move them in and out, upload, find and download them.
seo:
  title: Archive | Assetr | Cockpit
sitemap:
  loc: /cockpit/features/assetr-archive
  lastmod: 2026-12-28
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-28
  commit: 0332cbccde4e
  sources:
    - apps/cockpit/src/plugins/assetarchive/README.md
    - apps/cockpit/src/plugins/assetarchive/manifest.json
    - apps/cockpit/src/plugins/assetarchive/const/limits.ts
    - apps/cockpit/src/plugins/urlmapping/README.md
    - apps/cockpit/src/plugins/assetarchive/const/sorts.ts
    - apps/cockpit/src/plugins/assettrash/README.md
    - apps/cdn-legacy-redirect/src/archive/thumbnails.ts
    - apps/cockpit/src/plugins/assetarchive/ui/ArchiveArea.tsx
  entries:
    - assetr@2026-12-04#files-and-folders-dragged-from-your-computer-onto-the-librar
    - assetr@2026-12-02#the-archive-can-be-searched-by-file-name-in-the-open-folder
    - assetr@2026-12-02#the-archive-lists-its-files-like-the-librarys-list-view-wi
    - assetr@2026-11-16#where-the-platform-allows-it-url-mappings-overview-lists-o
    - assetr@2026-12-21#the-archive-is-sorted-as-the-media-library-is-by-name-by-the
    - assetr@2026-12-21#the-archives-list-is-sorted-by-type-too-a-to-z-or-z-to-a-fro
    - assetr@2026-12-21#another-click-on-a-sorted-column-header-in-the-library-or-th
    - assetr@2026-12-20#folders-of-the-archive-can-be-deleted-a-folder-goes-to-the-t
    - drift@2026-12-22
    - assetr@2026-12-23#the-archive-can-be-shown-as-a-grid-of-cards-like-the-library
    - assetr@2026-12-23#a-picture-in-the-archive-keeps-its-preview-once-someone-has-
    - assetr@2026-12-23#a-copied-link-to-the-library-or-the-archive-now-keeps-your-s
    - assetr@2026-12-23#download-in-the-bar-of-a-selection-in-the-library-and-the-ar
---

## Assetr archive

Your team keeps the print files of last year's catalogue, the raw shots behind every product image, and the complete export of the DAM you are leaving. None of it belongs on the storefront, and all of it must stay findable. The **archive** is Assetr's low-cost storage for such files, beside the library: archived files are not delivered through the CDN and have no public URL. You find them, download them and bring them back into the library when you need them.

The archive opens inside Assetr's library page. Under the library's folder tree, select **Archive**, or go to the [archive](https://cockpit.laioutr.cloud/o/_/p/_/assetr?area=archive). The side column shows how much the archive holds against the project's size, with **Change package** for a larger one.

| Who | What they can do |
| --- | --- |
| Content Manager and above | Open the archive, upload into it, download, and delete from it |
| Those who may also change the library | Move files from the library into the archive and back |

Whoever may not open the archive sees "You may not open the Archive" in its place; an Owner of the organization can give access.

### Add the archive

The archive is part of the **Archiv und Backup** add-on (Archive and Backup), bought in the Marketplace and assigned to a project. Each size includes as much [backup](/cockpit/features/assetr-backups) as archive:

| Size | Archive storage |
| --- | --- |
| S | 2,048 GB |
| M | 10,240 GB |
| L | 51,200 GB |

An Enterprise license sets its own size. Without the add-on, the archive is shown locked, with **Add the Archive**.

Owners are told when the archive reaches 80 % and 100 % of its size, with the next size offered. **At the limit, new copies into the archive are refused** until a larger size is chosen; what it holds stays and can be downloaded.

### Put files into the archive

Files reach the archive in four ways:

- **From the library.** Select files and choose **Archive** in the selection bar or a file's details, or drag them onto **Archive** or one of its folders in the folder tree. Up to 20 files at a time.
- **From your computer.** **Upload → Upload to archive**, or drag files and whole folders from your computer onto the open archive or one of its folders. Dropped folders keep their structure. Uploaded files go straight into the archive and never get a CDN URL.
- **From your old DAM.** URL mapping copies every asset of an AEM DAM into the archive, in the folders it has in AEM. See [Copy a DAM into the archive](#copy-a-dam-into-the-archive).
- **Originals the library does not take.** During an AEM import, URL mapping can copy originals such as TIFF or InDesign files into the archive. See [URL mapping](/cockpit/features/url-mapping).

**Moving a file from the library into the archive takes it off the storefront.** It is copied into the archive and then leaves the library: it is no longer delivered and its address stops answering. A file used on a page or in content, or reached by an old URL of a migration, stays in the library, and the answer after the move says where each such file is used. An address used elsewhere, such as in your shop, in emails or on other sites, is not checked, so make sure nothing outside Laioutr still links to the file. The move asks you to confirm first.

Every file copied into the archive counts against its size.

### Find and open files

The archive has its own folders and shows them as the library does, as a **Grid** of cards or as a **List** with type, name, size and the day each file was archived. It opens in the view you last chose, here or in the library. Each file and folder has its menu in both. A file still on its way in shows **Queued for copying**, and a folder whose copy is still running says so with a link to the copy. **New folder** makes a folder in the open one.

- **Search** by file name, in the open folder or in the whole archive (**Search in all folders**, on at first), and narrow to images, videos, audio or other files. The page's address keeps the open folder and the search by name, so a link you copy opens the same search for a colleague. The file you have open is not part of the link.
- **Sort** the list by name, by type, by the day archived or largest first, from the sort list or with a click on the **Name**, **Type**, **Size** or **Archived on** header. The list opens by name from A to Z, and the order you choose stays while you move between folders. A second click on a header turns the order where the column has two, and the click after the column's last order goes back to the order by name. Names are ordered as in the [library](/cockpit/features/assetr#find-files), files of one type stand by name, and folders stay before the files. A search of the whole archive offers the two orders by name only.
- **A file's details** show its state, type, size, folder, where it came from, when it was archived and who put it there.
- **Show preview** loads a file's picture only when you ask for it. In a file's details it is offered for JPEG, PNG, GIF, WebP, SVG and PDF files, on a card for the same types except PDF. Other types show their icon. See [Previews that stay](#previews-that-stay).
- **Download** a file from its menu or its details. To download several, select them and press **Download** in the selection bar: they download one after another, at most 50 at a time. A file whose copy failed or was stopped has nothing to download: it is left out, and a message says how many were. A file still waiting to be copied cannot be selected.

#### Previews that stay

The first time someone asks for the preview of a JPEG, PNG, GIF or WebP picture, the archive keeps a small copy of it. From then on the grid, the list and the file's details show that copy to everyone who opens the archive, without asking again.

No copy is kept of an SVG or a PDF, nor of a picture larger than 20 MB. You see such a file itself after **Show preview**, and the next person asks again.

### Bring files back into the library

**Back to library**, on a row, in a file's details or for up to 20 selected files, asks for a library folder, then for a confirmation. The file goes back into the library, is delivered through the CDN again and leaves the archive.

The confirmation says what it costs: reading a file back from the archive's storage costs a small retrieval fee, and a file archived less than 30 days ago is billed for the rest of those days. Back to library is not offered for a type the library does not take; such a file stays in the archive and can be downloaded.

### Delete from the archive

**Delete** removes files from the archive after a confirmation. As in the library, a deleted file goes to Assetr's **Trash** first, where it can be restored until it is deleted for good; until then it still counts against the archive's size. A file still being copied, or on its way back to the library, stays and says why.

**Delete** in a folder's menu deletes the folder. The confirmation says how many files the folder and its subfolders hold. Where the project's license includes the Trash, which is the default, the folder goes to the **Trash** with everything in it and can be restored until it is deleted for good. Without the Trash, only a folder that holds no files can be deleted, and it is gone for good.

### Copy a DAM into the archive

When you leave AEM, URL mapping can copy every asset of the AEM DAM, published or not, into the project's archive, in the folders it has in AEM. No old URL is claimed or answered, and the library stays as it is. It needs the [Adobe Experience Manager](/apps/app-docs/aem) app on an environment of the project, and the Archive license.

1. In URL mapping, open **New import** and choose **Archive** under To.
2. Press **Read AEM for the archive** and confirm. Laioutr reads every asset of AEM through that environment's storefront, page by page, and the check opens once all are read. Once AEM has been read completely, **Copy from that read** starts a copy from that list without reading AEM again.
3. The **check** shows the files and gigabytes in total and per top folder, how many are in the library or in the archive already, and the earlier versions AEM set aside (copied too, each into its asset's folder). Choose what to copy: **Everything**, or **Only what is not in the library yet**. The check shows the share of the Archive license your choice takes.
4. **Start** asks you to confirm, with the files and gigabytes still to copy. The copy runs in the background; you can close the page.

The run shows the files copied, waiting, failed and stopped, with **Stop**, **Resume**, and **Retry** for the failed files a later try can change. Files already in the archive are counted as copied and never against the license twice. One copy of a project runs at a time, and it appears on the DAM's [Jobs](/cockpit/features/assetr-jobs) page as **Copy to archive**. When it finishes, everyone on the project is told how many files were copied and how many failed.

URL mapping's **Configuration → Archive** sets two things for these copies:

- **Parallel copies into the archive**: how many files a copy into the archive copies at once, 4 to 18. More is faster but asks AEM for that many files at once.
- **Copy again**: by hand (the default), daily or weekly. Once a first copy was made, AEM is read again on that schedule and only what is not in the archive yet is copied, with or without the library's files as your last copy chose. Nothing starts while a copy runs or is stopped.

### The archive and the backup

With **Archiv und Backup**, the nightly [backup](/cockpit/features/assetr-backups) copies the archive too, after the library. A restore of the whole project puts archive files back in their place in the archive.
