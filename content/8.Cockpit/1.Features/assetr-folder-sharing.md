---
title: Assetr folder sharing
description: Restrict a folder of the Assetr library to chosen roles of the project, each at view, edit or manage, while every other folder stays open to everyone who opens the library.
seo:
  title: Folder sharing | Assetr | Cockpit
sitemap:
  loc: /cockpit/features/assetr-folder-sharing
  lastmod: 2026-12-31
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-31
  commit: 05eb6538ca28
  sources:
    - apps/cockpit/src/plugins/assetshare/README.md
    - apps/cockpit/src/plugins/assetshare/manifest.json
    - apps/cockpit/src/plugins/assetshare/business/FolderSharing.ts
    - apps/cockpit/src/plugins/assetshare/business/SharingOffer.ts
    - apps/cockpit/src/plugins/assetr/business/cdn/VisibleLibrary.ts
    - apps/cockpit/src/lib/cockpit-actions/media/listAssets.ts
    - apps/cdn-api/src/lib/hidden-folders.ts
    - apps/cockpit/messages/en.json
  entries:
    - drift@2026-12-31
---

## Assetr folder sharing

Your agency works on next season's campaign while the current one is live. The campaign's images belong in the same library, but only your designers should see them until launch. **Folder sharing** restricts one folder of the [Assetr](/cockpit/features/assetr) library to the roles you choose, the way a folder is shared in Google Drive. Every other folder stays as it is.

By default nothing changes: a folder without its own sharing is open, and whoever opens the library sees it and works in it as their role allows.

### Who can do what

| Who | What they can do |
| --- | --- |
| Content Manager and above | See who sees the open folder, and open its sharing to read it |
| Owner, Project Manager and roles ranked above them | See and manage every folder, restricted or not, and change any folder's sharing |
| A role given **Manage** on a restricted folder | Change that folder's sharing |

Owners and Project Managers always see every folder, so no folder is ever left without someone who can open it again. The dialog lists them under **Always full access**.

### Restrict a folder

Open the folder in the library. Under the folder tree, **Sharing** says who sees it, for example **Everyone who opens the library** or **Restricted to 2 roles**. Press **Share folder**, or choose **Share…** in the folder's ⋮ menu in the tree.

1. Under **General access**, choose **Only the roles chosen**.
2. Add each role that should see the folder with **Add a role…**, and give it a level:

   | Level | What the role can do in the folder |
   | --- | --- |
   | **View** | See the files and download them |
   | **Edit** | Also add, rename, move and delete inside |
   | **Manage** | Also change this folder's sharing |

3. Press **Save**. Restricting an open folder always asks first: the confirmation names each role and what it gains or loses, and says that Studio, the storefront and AI assistants stop seeing the folder for everyone. Other changes that take access away from a role or give a role access ask first too.

The roles offered are the built-in roles and your organization's own roles that open the library. To open a folder to everyone again, choose **Everyone who opens the library** and save.

### What a restriction covers

- **The folder, its files and its subfolders.** A restriction reaches down to the next folder that is restricted itself, which decides again for everything below it.
- **A restricted subfolder can be shared on its own.** A role given a subfolder sees it even when it does not see the folder above. Such a folder is listed under **Shared with me** below the tree, because the tree cannot lead there; folders above it that the person does not see are shown as "…".
- **Moves that change who sees a file ask first.** Moving files or folders into or out of a restricted folder changes who sees them, so the library names the roles that gain or lose access before the move. Taking items out of a restricted folder needs **Manage** on it.

### Outside the Cockpit

The Studio media picker, your storefront's media endpoints and the API keys you issue for the library do not know which person is asking. They never see a restricted folder, its subfolders or its files, for anyone, until it is opened again.

What an AI assistant connected over MCP sees depends on the tool it uses:

- `media_list_assets`, the tool that finds files for Studio, reads the library through your storefront, so a restricted folder is hidden from it, whoever asks. This is what the confirmation means when it says that AI assistants stop seeing the folder.
- The library's own tools act as the person the assistant works for. `assetr_list_files` and `assetr_get_file` show a restricted folder's files only to someone who may see that folder, and `assetr_update_file`, `assetr_move_files` and `assetr_delete_files` change them only for someone who may edit there.
- `assetshare_set_folder` changes a folder's sharing only for someone who may manage that folder.

A restriction does not change a file's delivery address: anyone who already has a file's link can still load it. An image placed on a page before its folder was restricted keeps showing there.

### Projects whose library is read through the storefront

On some projects the Cockpit reads the library through the project's storefront rather than straight from the Laioutr CDN. There, the library cannot tell one person from another, so a restricted folder is hidden from everyone, Owners included, and no folder can be restricted.

If a folder was restricted before, Owners and Project Managers find it under **Restricted folders** below the tree. Pressing its name opens its sharing, where you can change its roles or open it to everyone again. Once opened, it shows in the tree again after the page reloads; a folder inside it that is restricted itself stays hidden and is listed on its own.

### Related

- [Assetr](/cockpit/features/assetr): the library, its folders and the Trash
- [Assetr archive](/cockpit/features/assetr-archive) and [Assetr backups](/cockpit/features/assetr-backups)
