---
title: Translatr
description: Bring your shop's, Studio's and CMS content into Translatr, set per kind of content how it is checked, translated and written back, confirm what a translation costs, and fix what needs a person in the editor.
seo:
  title: Translatr | Cockpit
sitemap:
  loc: /cockpit/features/translatr
  lastmod: 2026-12-22
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - apps/cockpit/src/plugins/translatr/manifest.json
    - apps/cockpit/src/plugins/translatr/ui/SettingsPage.tsx
    - apps/cockpit/src/plugins/translatr/ui/ContentAreasCard.tsx
    - apps/cockpit/src/plugins/translatr/ui/TranslateDialog.tsx
    - apps/cockpit/src/plugins/translatr/ui/AreaPressDialog.tsx
    - apps/cockpit/src/plugins/translatr/ui/StatsPanel.tsx
    - apps/cockpit/src/plugins/translatr/ui/DataPage.tsx
    - apps/cockpit/messages/en.json
  entries:
    - translatr@2026-10-24#translatrs-check-interval-can-be-set-per-content-area-from
    - translatr@2026-10-24#the-translatr-editor-can-accept-a-translation-that-needs-att
    - translatr@2026-10-28#translatr-can-be-turned-off-for-a-whole-project-with-one-swi
    - translatr@2026-10-19#choose-which-kinds-of-content-translatr-brings-in-and-transl
    - translatr@2026-10-17#choose-standard-or-adaptive-translation-your-plans-monthly
    - translatr@2026-10-14#translatr-shows-what-translating-will-cover-and-cost-and-st
    - translatr@2026-10-13#translatr-shows-translations-of-products-gone-from-your-shop
    - translatr@2026-10-13#translatr-lists-what-it-could-not-bring-in-from-your-shop-t
    - translatr@2026-11-02#a-nevertranslate-term-can-be-translated-a-chosen-way-per-la
    - translatr@2026-10-14#translatr-keeps-one-translation-per-project-made-in-the-env
    - translatr@2026-11-02#translatr-writes-a-translation-that-lost-only-a-number-and-a
    - translatr@2026-10-12#the-editor-asks-before-your-edit-overwrites-a-change-made-in
---

## Translatr

**Translatr** translates your project's content into every language the project serves: the shop's data, Studio's pages and global sections, and CMS content. This page explains its pages in the Cockpit. What Translatr is for is described on the [Translatr product page](/offering/products/translatr); the languages themselves are set under [Translations](/cockpit/features/translations).

Open **Translatr** from the project sidebar, or go to [Translatr](https://cockpit.laioutr.cloud/o/_/p/_/translatr). It has six pages:

| Page | What it is for |
| --- | --- |
| **Statistics** | Characters used this month, what is stored, how far each language is, and what needs attention |
| **Content data** | Bringing your content into Translatr, what it covers, and what it could not bring in or no longer finds |
| **Translate** | Translating into every language or one, and writing translations to the shop and Studio |
| **Editor** | The original and the translation side by side, text by text |
| **Log** | Everything Translatr did and could not do |
| **Configuration** | Languages, translation mode, settings per kind of content, terms kept as written, replacements, environments |

Translatr is open to Project Managers and above. Translating needs a Translatr license on the project, which sets the characters it may translate each month. Before the first translation, the organization agrees once that texts are translated by AI services that may be located outside the European Union.

### First steps

The **Statistics** page walks a new project through three steps:

1. Under **Configuration → Languages**, choose the language your content is written in and those to translate into, and save them. A new language is added under [Translations](/cockpit/features/translations).
2. On **Content data**, **Bring everything in now** copies your shop's and Studio's content into Translatr. Nothing is translated, nothing is written to the shop, and no characters are counted. Under **What Translatr covers** you tick the kinds of content to bring in; image alt texts start off.
3. On **Translate**, press **Translate…**, check what it costs, and confirm.

From then on the schedule keeps every language up to date by itself, as each kind of content is set.

### Settings per kind of content

On **Configuration**, **Settings per kind of content** lists Studio, every type your shop offers and the CMS content. For each kind you set:

- **Translate**: **Automatically**, **Manually** (only when you press Translate) or **Off**, so it is neither brought in nor translated.
- **Check for changes**: how often it is checked, from **Every 5 minutes** through **Hourly** and **Daily** to **Monthly**.
- **Read whole**: how often the whole content is read, which also finds edits the shop does not mark as changed and what is gone.
- **Sync**: **Automatically**, so a translation is written as soon as it is stored, or **Manually**, so it waits for a write.
- **Keep in the original**: fields that are never machine-translated.
- **Options**, such as **Keep my shop edits** or **Translate again when the rules change**.

A setting applies in every environment. Content you leave alone follows its default: Studio and the shop's types are checked hourly, the shop's types are read whole daily and written back automatically, and Studio's translations wait until you write them. CMS translations go into each entry's draft; you publish them in the CMS after review.

Each row also shows when the content was last checked and when it is checked next, with buttons to check it, bring in its changes, translate it or write its stored translations now.

When the environment's shop is [Productr](/cockpit/features/productr), its products are one of these types. Translatr reads each product's texts kept per language, with those of its variants, and a translation it writes back is kept in Productr as the value's **Machine translation**. A value a person set in Productr, or one a connected system delivered, in that language stays in front of it.

### Translating with confirmation

Nothing is translated until you have seen what it covers and confirmed it.

- **Translate…** on the **Translate** page opens **Translate**: what waits per kind of content, how many characters it needs against those left this month, and what each kind does afterwards. If the whole translation does not fit, it offers **Update only what changed** or **Translate only** one language.
- The translate button in a kind of content's row opens a dialog with the entries waiting per language (**New**, **Original changed**, **Held back**), the first of them by name, the characters, and whether the translations are then written at once or wait for a sync.
- **Write to shop and Studio** writes the stored translations. A text changed in the shop or in Studio since it was stored is not overwritten; it needs attention instead.

**Cancel** changes nothing. A run goes on by itself on the server; you can close the page, and **Stop** ends it after the step it is on.

### Needs attention

**Statistics** counts the texts that need a person and shows **Where they are**. The count opens exactly those texts in the editor. A text needs attention when the checks held a translation back (changed markup, a lost placeholder, a translated term), when the shop refused a write, or when a text was changed in the shop since Translatr wrote it.

**Fix automatically** clears the marks that need nobody, writes again what the shop refused, and translates again what the checks held, after you confirm with **Fix now**. What is left needs your decision.

A translation that lost only a number is written anyway and listed in the **Log** to check.

### The editor

The **Editor** lists Studio's pages and global sections and the shop's data by type, with the original beside each translation. You can:

- edit a translation, or **Edit as HTML**;
- **Translate with AI** to get a suggestion you check and save;
- **Accept as it is** to keep a flagged translation and write it;
- show **Needs attention** only, or **Display untranslated only**.

**Save** writes your texts to the shop or into Studio, or stores them until the next sync, as the kind of content is set. If a field changed in the shop after you opened it, the editor asks whether to keep your text or take the shop's.

### Terms and replacements

Under **Kept as written**, the never-translate list holds brand names, product names and codes that stay exactly as written in every language: up to 5,000 entries of up to 100 characters each. **Import CSV** adds terms from a file with a column named `term`; it removes nothing.

**Replacements** change a word in translations, for one language or **Every language**, at most 50 rules. They apply to every new translation, never to originals. **Apply to stored translations…** shows what would change first and applies only after **Apply replacements**. To translate a kept term a chosen way in one language, add it to the list and add a replacement for that language.

### Gone from the source

Translatr never removes a translation because a sync stopped finding its original. **Content data** lists under **Gone from the shop or Studio** the entities and fields the last complete sync no longer found. You review them and remove their translations with **Yes, remove them**; the shop and Studio are not changed.

**Not delivered from the shop** lists what a sync could not bring in, to **Sync again** or **Mark as handled**.

### Characters and your license

**Statistics** shows the month's characters against your Translatr package. **Configuration → Translation mode** chooses **Standard LLM** or **Adaptive LLM**, which adapts to your own translations and uses the quota about three times faster; both count toward one monthly quota.

The project's people are told when most of the month's characters are used and again when they are used up. Then translating stops until next month or a larger Translatr package; what is translated and written stays.

### Environments and turning Translatr off

A project has one translation. Under **Environments**, **Translated in** chooses the environment it is made and kept in, and **Studio delivered to** the other environments whose Studio receives it.

**Translatr for this project** on **Configuration** turns Translatr off after you confirm. Nothing is brought in, translated or written while it is off, and every translation and setting is kept. Turned on again, it goes on where it stopped.

### Log

The **Log** lists what was brought in, translated and written, and what failed or was held, with the reason and what to do. Entries are kept 90 days. **Open in editor** leads to the text.

### Related pages

- [Translatr product page](/offering/products/translatr)
- [Translations](/cockpit/features/translations)
- [Translatr changelog](/getting-started/changelogs/translatr-changelog)
