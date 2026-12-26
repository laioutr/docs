---
title: Assetr
description: Upload, organize and find the images, videos and files of a project in the Assetr library, see where a file is used, and restore what was deleted from the Trash.
seo:
  title: Assetr | Cockpit
sitemap:
  loc: /cockpit/features/assetr
  lastmod: 2026-12-26
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-26
  commit: 386a0f9eaea6
  sources:
    - apps/cockpit/src/plugins/assetr/README.md
    - apps/cockpit/src/plugins/assetr/manifest.json
    - apps/cockpit/src/plugins/assettrash/README.md
    - apps/cdn-api/src/routes/upload-steps.ts
    - apps/cockpit/src/plugins/assettrash/manifest.json
    - apps/cockpit/src/plugins/imagecdn/manifest.json
    - apps/cockpit/src/plugins/assetr/const/sortColumns.ts
    - apps/cockpit/messages/en.json
  entries:
    - assetr@2026-12-15#a-licence-can-limit-how-many-assets-a-project-stores-and-an
    - assetr@2026-12-10#larry-copilot-and-other-ai-agents-can-now-create-whole-folde
    - assetr@2026-12-04#files-and-folders-dragged-from-your-computer-onto-the-librar
    - assetr@2026-12-02#an-open-file-has-its-own-link-so-a-shared-cockpit-link-open
    - assetr@2026-12-02#the-grid-view-shows-the-open-folders-subfolders-as-tiles-a
    - assetr@2026-12-02#the-library-uses-the-whole-width-of-the-window-its-folder-c
    - assetr@2026-11-09#assetr-metadata-can-be-exported-as-a-csv-chosen-by-fields-a
    - assetr@2026-10-23#select-a-range-of-assets-in-assetr-with-shiftclick
    - assetr@2026-10-20#cloud-image-cdn-licenses-set-how-many-images-a-project-can-s
    - assetr@2026-10-02#the-delete-dialog-now-names-content-entries-by-their-title
    - assetr@2026-12-21#the-archive-is-sorted-as-the-media-library-is-by-name-by-the
    - assetr@2026-12-21#another-click-on-a-sorted-column-header-in-the-library-or-th
    - drift@2026-12-22
    - assetr@2026-12-23#a-copied-link-to-the-library-or-the-archive-now-keeps-your-s
    - assetr@2026-12-23#a-files-details-now-show-the-path-to-its-folder-and-each-fol
    - assetr@2026-12-23#a-pdf-in-the-laioutr-library-now-shows-in-its-file-details-w
    - assetr@2026-12-23#download-in-the-bar-of-a-selection-in-the-library-and-the-ar
---

## Assetr

Every image on your storefront, every video in a section and every PDF linked from a content entry lives in **Assetr**, the project's media library. You upload files there, sort them into folders, give images their alt text and tags, and see where each file is used before you change or delete it. What Assetr offers as a product is described on the [Assetr product page](/offering/products/assetr).

Open Assetr from the project sidebar under **Assetr**, or go to the [library](https://cockpit.laioutr.cloud/o/_/p/_/assetr). The group holds these pages:

| Page | What it is for |
| --- | --- |
| **Library** | The files and folders of the project, described on this page |
| **Jobs** | Long-running work on the files, see [Assetr jobs](/cockpit/features/assetr-jobs) |
| **History** | Who changed which file or folder, and when |
| **Import** | Moving the files behind old URLs into the library, see [URL mapping](/cockpit/features/url-mapping) |
| **Export** | The files' metadata as a CSV |
| **Trash** | Deleted files and folders, until they are restored or deleted for good |
| **Backups** | The nightly backup, see [Assetr backups](/cockpit/features/assetr-backups) |
| **Video Streaming** | With a video license: the video minutes delivered and stored, see [Assetr video streaming](/cockpit/features/assetr-video-streaming) |

The archive opens inside the library, see [Assetr archive](/cockpit/features/assetr-archive).

### Who may use it

| Who | What they can do |
| --- | --- |
| Content Manager and above | Open, search and download files, and upload, edit, move and delete them |
| A custom role that names the media library but not changing it | Open, search and download only. Every change shows disabled with "Your role lets you view the media library, not change it." |

A project can have more than one library: the Laioutr CDN library and libraries that apps of your storefront bring. Pick one in the selector beside the page title. What you can do depends on the library: folders, search, tags and uploads appear only where the library offers them. The Trash and a file's **History** tab are for the Laioutr CDN library.

## Find files

The folder column on the left shows the library's folder tree. Select a folder to open it; drag the column's edge to make it wider or narrower. On a narrow screen the tree folds behind a toggle above the results.

- **Search.** Type into **Search files…**. With **Search in all folders** on (the default), the search covers the whole library, not only the open folder.
- **Filters.** Narrow the list by **Type** (**Images**, **Videos**, **Audio**, **Files**) and by **Tags**. **Reset filters** clears the search, the type and the tags.
- **Sort.** **Newest first**, **Oldest first**, **Name A–Z**, **Name Z–A** or **Largest first**. Names are ordered as people read them: upper and lower case together, accents and leading dashes or underscores ignored, and numbers by their value, so `Bild 2` comes before `Bild 10`.
- **View.** **Grid** shows each file as a card with its picture, and the open folder's subfolders as tiles. **List** shows a table with **Name**, **Alt text**, **Type** and **Size**. An image without alt text is marked **Missing**. A click on the **Name** or **Size** header sorts the list by that column. A second click on **Name** turns the order, and the click after a column's last order goes back to the order the list opens in.

A search, a filter and the open file belong to their folder: opening another folder starts without them. The search is part of the page's address, so a link you copy opens the same results for a colleague, and the same open file. The type and tag filters are not part of the address.

## Upload files

Press **Upload** to choose files from your computer, or drag files and whole folders from your computer onto the page. A drop on a folder row or a folder tile uploads into that folder; elsewhere the files go into the open folder. Dropped folders keep their structure where the library has folders.

The arrow beside **Upload** offers more ways in:

- **Upload to library**: the file picker, delivered through the CDN with image sizes made on the fly.
- **From URL…**: copies one public file into the open folder. Enter its https address and, optionally, a name. Without a name, the file keeps the name from its URL.
- **Upload to archive**, where the project has the archive.

**Possible duplicates.** In the Laioutr CDN library, each file is checked against the files already stored before it uploads. A file whose content is already there waits as **Possible duplicate**, naming the existing file. Choose **Upload anyway** or **Skip** for each, or **Skip all duplicates**.

The project's license sets how many images the library may store. Past that number a new upload is refused with the reason, and everything stored keeps loading.

A license can also set how many assets of every type the project stores. Past that number an upload and an import from a URL are refused. Everything stored stays.

## Open a file

Select a card or a row's name to open the file's details. The address of the page then names the file, so a copied link opens the same file for a colleague.

A PDF in the Laioutr CDN library shows in the details with its pages, which you scroll and zoom. In a browser that shows no PDF inside a page, such as Chrome on Android, and for a PDF in another library, you see the file's icon instead. Each time the preview opens it loads the file, which counts toward the project's CDN traffic as a download does.

The details have four tabs:

| Tab | What it shows |
| --- | --- |
| **Details** | **Folder**, **MIME type**, **Dimensions**, **Size**, **File ID** and **Delivery URL**, then the editable **Name**, **Alt text** and **Tags**. Press **Save** to keep a change. **Folder** is the path to the file's folder: click a folder in it to open that folder. In the Laioutr CDN library, it also shows for a file you found with a search through all folders. |
| **Usage** | Where the file is used: Studio sections and blocks, content entries and menus, each with draft or published. A use with a page of its own opens it. **Links outside Laioutr are not checked.** |
| **Metadata** | The image's embedded metadata, such as camera, creator, copyright, keywords and color profile. A location stored in the file is never stored by Laioutr. |
| **History** | The file's changes, newest first, with **Export as CSV** |

The header offers **Download**, **Copy URL** and **Delete…**.

## Organize files

**Select several files.** Tick their boxes, or Shift+click to select every file from the one you ticked last. The selection bar offers **Download**, **Edit tags…**, **Move to…** and **Delete…**. **Edit tags** adds and removes tags on every selected file and leaves their other tags as they are.

**Download** saves the selected files one after another. Select at most 50 at a time; with more, nothing is downloaded. Your browser may ask once to allow several downloads; allow it so that every file arrives. A file with nothing to download yet is left out, and a message says how many were.

**Move files.** Choose **Move to…** and pick a folder, then **Move here**. You can also drag files onto a folder in the tree or onto a folder tile; while you drag, a label says what moves and where.

**Folders.** **New folder** at the foot of the folder column creates one in the open folder. A folder's menu offers **Create subfolder**, **Rename**, **Move to…**, **Share…** and **Delete**; **Share…** restricts the folder to chosen roles ([folder sharing](/cockpit/features/assetr-folder-sharing)). You can also drag a folder in the tree onto another folder, or onto the top row to move it to the top level.

**With an AI assistant.** Larry Copilot and an assistant connected over [Laioutr MCP](/agent-api/laioutr-mcp/supported-tools) can sort the Laioutr CDN library in batches, with the same right to change the library that the page asks for:

- `assetr_create_folder_paths` creates every missing folder along up to 100 paths in one call. A path names up to 8 folders, top first, and one call creates at most 200 new folders. A folder that is already there is used as it is; names are compared trimmed and without regard to case.
- `assetr_move_files` moves up to 500 files into up to 50 folders in one call. Every file and folder is checked before anything moves, and the files keep their delivery URLs.

A move into or out of a folder [shared with chosen roles](/cockpit/features/assetr-folder-sharing) changes who sees the files. The assistant's call is refused until you agree to the change.

## Delete and restore

**Delete…** first checks again where the file is used and lists it, so you see what would lose its image. Then:

- **In the Laioutr CDN library, a delete goes to the Trash.** The file stays where it is, keeps loading at its URL on pages and in feeds, and counts toward the project's storage, but Assetr hides it. Restoring shows it again with its name, alt text, tags and URL.
- **In another library, a delete is for good** and cannot be undone.

A folder can be deleted once nothing in it is shown any more.

Open the [Trash](https://cockpit.laioutr.cloud/o/_/p/_/assettrash) from the sidebar under **Assetr → Trash**. It lists what was deleted in the library and the archive, newest first: each file or folder with where it was, its size, and when and by whom it was deleted. Search by name, or narrow the list under **Where it was**. Everyone who may open Assetr sees the Trash; restoring needs the right to change the library or the archive the entry came from. Deleting for good and emptying the trash also need a right of their own, which Owners hold and which an Owner can give to one of the organization's own roles.

| Action | What happens |
| --- | --- |
| **Restore** | Shows the entry again where it was. A file brings back the deleted folders it sits in. Select several entries to restore them at once. |
| **Delete** | Deletes one entry for good, after you confirm. It is removed from storage within a minute and cannot be restored. |
| **Empty trash** | Deletes every entry you may change for good, after you confirm |

A file deleted for good is still in the [backup](/cockpit/features/assetr-backups) for 30 days where the project has one. A storefront's key and the [public media API](/data-api/management-api/assets#deleting-on-the-laioutr-cdn) cannot delete from the Laioutr CDN library: such a request is refused.

## See the history

**Assetr → History** lists every change to the files and folders of the Laioutr CDN library: what changed, who changed it and when. Filter by **Change**, **Actor type**, **Person**, **Folder ID** and **Date**, and download the filtered changes with **Export CSV**. The page says how many days back the history reaches.

## Export metadata

**Assetr → Export** downloads the files' metadata as a CSV, for example to bring alt texts and tags into a PIM. Choose the **Fields** (each one column), which **Assets** by time range and type, and the **Separator**, then press **Export CSV**. The files themselves are not exported.

## Usage and limits

- The license card on the project's dashboard shows how many images the project stores and its image traffic this month, against what the license includes.
- Under the folder column, Project Managers and Owners see how many files the Laioutr CDN library holds in all.
- The archive and the backup show their own use in the same column.
- With a video license, **Video Streaming** shows the minutes of video delivered and stored, see [Assetr video streaming](/cockpit/features/assetr-video-streaming).

## Related pages

- [Assetr jobs](/cockpit/features/assetr-jobs)
- [Assetr archive](/cockpit/features/assetr-archive)
- [Assetr backups](/cockpit/features/assetr-backups)
- [Assetr video streaming](/cockpit/features/assetr-video-streaming)
- [URL mapping](/cockpit/features/url-mapping)
- [Assetr changelog](/getting-started/changelogs/assetr-changelog)
