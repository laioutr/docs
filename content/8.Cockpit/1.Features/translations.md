---
title: Translations
description: Manage storefront languages, fallback chains, and where each language is used on domains, and export or import all translatable content as a JSON file—in the Cockpit.
seo:
  title: Translations | Cockpit
sitemap:
  loc: /cockpit/features/translations
  lastmod: 2026-12-17
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-17
  commit: 76800ae7fbaf
  sources:
    - apps/cockpit/src/features/project/translations/TranslationsOverviewPage.tsx
    - apps/cockpit/src/features/project/translations/ui/LanguageRow.tsx
    - apps/cockpit/src/features/project/hosting/ui/NextDeployNotice.tsx
    - apps/cockpit/src/plugins/translatr/ui/TranslateButton.tsx
    - apps/cockpit/src/plugins/translatr/manifest.json
    - apps/cockpit/src/lib/translation/business/TranslationImportService.ts
    - apps/cockpit/src/lib/snapshots/ui/snapshotSource.ts
    - apps/cockpit/messages/en.json
  entries:
    - translatr@2026-10-09#translate-a-language-from-its-row-in-settings-in-an-editor
    - drift@2026-12-17
---

## Translations

**Translations** is where you define which **languages** exist for the environment you have open and how they **fall back** when content is missing. Those languages are then available when you assign **domains** in **Markets**. Open **Translations** from the project sidebar (project settings).

Changes to languages reach the storefront with the environment's next deployment. Until then the page says **Your changes take effect with the next deploy** of the environment, and whoever may deploy it can start that deployment from the notice.

To have your content machine-translated into these languages, see [Translatr](/cockpit/features/translatr).

### Overview

The page header summarizes the purpose of the section. In the toolbar you will find:

Only people who may manage the environment's markets see **Add language**, **Export** and **Import**.

- **Add language** — opens the dialog to register a new locale.
- **Export** / **Import** — download all translatable content for the project as a JSON file, or upload an edited file to apply translations in bulk. Both are disabled until the project has at least one language. See [Exporting and importing translations](#exporting-and-importing-translations).

Below, a table lists every language that is already configured, with the columns **Language**, **Domains** and **Fallbacks**.

### Adding a language

**Add language** opens a dialog where you:

1. **Search or pick a locale** — choose from a large list of common language/region combinations, or type a **BCP 47** style tag; the dialog can suggest a matching label when your input looks like a valid locale code.
2. **Avoid duplicates** — locales that already exist are marked and cannot be added again.
3. **Fallback chain** — optionally define **which other languages** this one should fall back to, in order, when translated content is not available. You can reorder fallback entries with **up** / **down** controls.

Confirming the dialog creates the language and refreshes the list. Success or error feedback is shown if something goes wrong.

### Language rows

Each language row shows:

- **Flag** and **display name**.
- **Language code** (badge)—the technical identifier used across the product.
- **Domains**: badges for hosts/paths where this language is currently wired (through **Markets**). If none appear, the row points you to **Markets**: the language exists but is not yet used on a domain.
- **Fallbacks** — listed in order when configured.

Use the **row menu** to **Edit** a language, which opens **Edit language** to change its fallback chain, or to **Delete** it.

Where the project has Translatr, a language other than the one your content is written in also shows a **Translate** button that opens Translatr's editor for that language.

### Deleting a language

A language a market still needs cannot be deleted: if deleting it would leave a market without a primary domain, or without any domain, Cockpit refuses and names those markets. Give them a primary domain in another language first.

Otherwise, removing a language asks for **confirmation**. The dialog may warn you if:

- The language is used by **one or more market domains** (deleting it removes those domains from their markets).
- Other languages use this one in their **fallback** chain (it is removed from those chains).

After deletion, the list updates automatically.

### Exporting and importing translations

The toolbar **Export** and **Import** actions let you take all translatable content of the environment you have open out as a single **JSON file**, edit it offline (or hand it to a translation team), and bring it back in. Both actions are disabled until the project has at least one language, and access follows the same permission as **Markets** management.

#### What counts as translatable content

Export and import operate on the **localized fields of your storefront configuration**—the content you would otherwise edit per language in **Studio**:

- **Section, block, and global-section props** whose field type can hold text: **text**, **textarea**, **rich text**, **link**, and **media**. Other field types (numbers, selects, colors, icons, and so on) are not translated and are left out.
- **Page SEO** — each page variant's **title** and **description**.

The export is driven by your **field schema**, not just the stored values, so only fields that are genuinely marked translatable are included. Values are scoped to the **languages you have configured** on this page; any locale outside that set is dropped.

This is **not** about UI message strings or product/catalog data from a connected app—only the content configured on your project's pages.

::callout{icon="i-lucide-triangle-alert" color="warning"}
Export and import read your field schema from the project's **deployed frontend**. If the frontend has never been published or deployed—or the deployment is unreachable—both actions fail with a message asking you to publish or deploy first.
::

#### Exporting

Select **Export** to download a file named `translations-<project-slug>.json`. It contains every configured language (with its fallback chain), a description of each component and field, and one entry per translatable value holding the text for each language.

If some fields could not be read—usually because the saved content no longer matches the current schema (**schema drift**)—the export still completes and a notice tells you **how many fields were skipped**.

#### Importing

**Import** lets you upload a file in the same format—typically an export you have since edited. Because importing **rewrites the project's configuration** with the contents of the file, Cockpit asks you to confirm first:

> Importing overwrites this project's configuration with the uploaded file and will disconnect anyone editing in Studio. Only proceed when Studio is closed. This cannot be undone.

Close Studio before you import. The action is **destructive and not reversible** from the dialog, so treat it deliberately. As a safety net, Cockpit captures a **snapshot** of the current configuration before applying any changes; if you need to roll back, restore that snapshot from the **Snapshots** card on the environment's page, where it is listed with the **Automatic** badge as **Taken by the system**. See [Snapshots](/cockpit/features/environments#snapshots).

Import applies values **entry by entry**, matching each one to its field by a stable identifier:

- A value is written only if its **field still exists** and is **still translatable**, and only for **languages configured** on the project.
- An entry that no longer matches anything in the project—or whose value is not valid for its field—is **skipped** rather than aborting the whole import. One bad entry never stops the rest.
- Page SEO values are **merged** with what is already there, so importing one language does not wipe the others.

A file exported by a different version of Studio is not imported; Cockpit asks you to export your translations again.

When it finishes, Cockpit reports how many translations were **applied** and how many were **skipped** (for example, *"Imported 124 translations, 3 skipped"*). Imported content becomes part of your project configuration and reaches the live storefront through your normal **publish or deploy** process.

### Footer hints

If domains are missing, the footer can point you to **Markets** to attach languages to URLs. A **documentation** link opens external help.

### Working together with Markets

Always add **languages** here first, then go to **Markets** and assign each **domain** to the right language. **Studio** and the live storefront rely on this setup for **localized content** and the **market/language** selector when multiple options exist.
