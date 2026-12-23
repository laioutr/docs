---
title: Studio
description: Visual storefront editor—layers, properties, preview, save and publish, and page SEO.
seo:
  title: Studio | Cockpit
sitemap:
  loc: /cockpit/features/studio
  lastmod: 2026-12-23
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-23
  commit: 1eadf3e3fe72
  sources:
    - apps/cockpit/src/features/project/studio/ui/TopBar/TopBarRender.tsx
    - apps/cockpit/src/features/project/studio/ui/fields/Query/QueryEditModal.tsx
    - apps/cockpit/src/features/project/studio/ui/fields/Rules/RulesField.tsx
    - apps/cockpit/src/features/project/studio/ui/SidebarProperties/PageProperties/PagePropertiesRender.tsx
    - apps/cockpit/src/plugins/instantpublish/trpc/router.ts
    - apps/cockpit/src/features/project/studio/utils/props/cloneProps.ts
    - apps/cockpit/src/features/project/studio/store/projectStore.ts
    - apps/cockpit/src/features/project/studio/ui/SidebarProperties/SectionProperties/SectionProperties.tsx
  entries:
    - laioutr@2026-12-22#when-you-save-a-section-as-a-global-section-studio-names-the
    - laioutr@2026-12-22#sections-and-blocks-that-show-shop-data-such-as-a-product-ba
    - laioutr@2026-12-22#every-role-that-may-deploy-an-environment-can-also-publish-i
    - laioutr@2026-12-22#people-with-one-of-their-organization-s-own-roles-no-longer-
    - laioutr@2026-12-08#mark-a-query-as-the-main-query-of-its-page-in-studios-query
    - laioutr@2026-11-16#where-an-environments-storefront-runs-instant-publish-savi
    - laioutr@2026-11-13#where-an-environment-runs-instant-publish-studios-top-bar
    - laioutr@2026-11-06#visibility-rules-can-be-added-and-edited-in-the-studio-panel
    - laioutr@2026-10-30#studio-asks-before-turning-off-path-translation-and-lists-th
    - laioutr@2026-09-23#the-studio-now-shows-which-environment-you-are-editing-with
    - laioutr@2026-09-17#rotate-the-phone-and-tablet-preview-in-studio-to-check-your
    - laioutr@2026-09-15#duplicate-page-variants-that-use-queries-the-copy-gets-its
    - laioutr@2026-08-24#link-fields-can-now-take-their-target-from-a-query-result-t
    - laioutr@2026-08-21#set-a-sorting-on-a-query-in-the-query-editor-to-change-the-d
    - laioutr@2026-08-11#the-selected-market-and-language-are-kept-in-the-url-so-a-r
    - laioutr@2026-08-01#studio-now-remembers-your-open-page-selection-and-preview
---

## Studio

**Studio** is the in-browser editor for your Laioutr storefront. Open it from the project sidebar to work on **pages, sections, and blocks** with a **live preview** of the frontend.

To inspect and edit Studio content from Claude Desktop, ChatGPT, or Cursor, [connect an AI assistant through Laioutr MCP](/agent-api/laioutr-mcp).

To have the look of your pages planned from a description or from your existing site and built here by the AI Developer, use the [Design Manager](/cockpit/features/design-manager).

### Layout

- **Top bar**: global Studio actions, the environment you are editing, the page switcher, market/language selection, **Undo** and **Redo**, preview device modes, the save status, **Publish**, and related controls.
- **Left sidebar (layers)** — hierarchical tree of the page: header, body, footer regions; add sections and blocks, duplicate, delete, and toggle visibility.
- **Center** — **preview** of the storefront (or a **debug** view when debug mode is enabled).
- **Right sidebar (properties)** — inspector for the selected page, section, or block.

A **command bar** at the bottom provides additional Studio commands (including optional debug tooling for advanced users).

Next to the project name, a badge names the environment you are editing. The production environment's badge is red; its tooltip says **You are editing the live environment. Publishing affects the public site.**

The preview device buttons switch between phone, tablet, laptop, desktop and full width. For the phone and tablet sizes, **Rotate viewport** turns the preview to landscape.

Studio keeps the open page, your selection, the preview's path, and the market and language (when they differ from the defaults) in the page address. A reload, or a link you send to a colleague, opens the same place.

### Pages

When a **page** is selected in the properties panel, you can:

- Rename the page and edit **URL path** (with validation and hints when the page type fixes the path).
- Configure **SEO** fields such as meta title and meta description.
- See the **Rules** group, which shows what rules are for; rules cannot be set on a page yet. Set them on sections and blocks (see [Rules on sections and blocks](#rules-on-sections-and-blocks)).
- **Duplicate** or **delete** the page where the product allows it. A duplicate gets its own copies of the queries the original uses and keeps its SEO fields.
- Work with **localized** fields; the UI indicates when content is localized or shown from a **fallback** language.
- Enable or remove **path translation** when supported for the page type. **Remove path translation** asks first and lists the translated paths it removes; every language then uses one path.

### Preview data for dynamic pages

A dynamic page such as **Product Detail Page** is one page configuration rendered for many products. When the connector supports it, the page properties panel shows a **Preview Data** field naming the product (or article, or recipe) currently on screen, with a searchable list to switch to a different one. Where the app cannot resolve a title, the field falls back to showing the page's route params.

Studio picks a first instance automatically when you open such a page, and clicking through the preview updates the field to whatever the preview navigated to. Your choice lasts for the Studio session only and is never saved into the project configuration, so it never affects what visitors see.

If the field is missing, the app providing that page type does not list its pages. The page still previews; you set the instance through the preview URL instead.

### Linking to a specific page

Link fields let you pick a page type and then a concrete page of that type from the same menu, so linking a banner to one product no longer means copying a slug out of the shop admin. The list is searchable and shows a thumbnail where the connector provides one.

**Enter params manually** stays at the top of that list. Use it for a page the list does not cover, or when the connector's list is unavailable.

### Sections and blocks

Selecting a **section** or **block** opens its properties: label, schema-driven fields (text, colors, icons, queries, etc.), and **rules**. If no schema is found for an element, Studio explains that **editing is limited** for that item.

Media and link fields can take their value from a field of a query result instead of a fixed value, so a banner can show the image of, and link to, the product its query returns.

### Rules on sections and blocks

A rule shows or hides a section or block depending on the market and the language the visitor sees. In the **Rules** group of the properties panel, **Add rule** opens the rule editor; **Edit rule** and **Remove rule** change it later. Once set, the panel describes the rule in a sentence, and the layer tree marks the element with **Has a visibility rule**.

On a global section, the panel says whether the rule applies **On this page** or **On every page that uses this global section**. If a rule names a market or language the project no longer has, the panel warns you and asks you to choose current ones.

Rules need a recent version of the storefront. On an older one, the panel says which frontend-core version it needs, and an existing rule is ignored there (the element shows everywhere) until you deploy that version.

### Queries

A field that shows shop data is bound to a query. Open the field's menu and choose **Edit Query** to open the **Edit Query** dialog. Besides the query itself, its **Limit**, **Label** and **URL Alias**, you can set:

- **Sorting**: the key of an order the connector offers, to change the default order of the results. An unknown key is ignored and the connector's default order is used.
- **Main query of the page**: the query's page number, sorting and filters go into the URL without a prefix, such as `?p=2` instead of `?products[p]=2`. Each variant of a page has one main query at most. If another query already is the main query, the dialog names it, and saving makes this one the only main query. The option is not offered for a query of a global section.

### Global sections

A global section is shared by every page that uses it: a change to it shows everywhere it is placed. **Save as template** in a section's properties opens **Save as Global Section**, where you give it a name and a short description. The **Templates** tab of the left sidebar lists the project's global sections; **Global Sections** in the **Add a Section** dialog places one on a page. In the layer tree a global section is marked **global**, and **Detach from global component** turns a placed one back into a section of its own page.

A global section can be on any page, so it cannot use the data of one page, such as the product of a product page. If fields of the section or of its blocks use such data, **Save as template** first lists them, and names the block for a field of a block. **Remove data sources and continue** opens **Save as Global Section**, and saving empties those fields: a bound field loses its value, and a text loses only its placeholder. The fields are then empty on this page too, and you can choose a new source in the global section. **Cancel** changes nothing.

### Layers actions

From the layers tree you can **add sections**, **add blocks** (known types by name or generic “add block”), **duplicate**, **delete**, and control **visibility** for sections and blocks.

A duplicate is placed just below the original. Sections and blocks that show shop data, such as a product banner or a product slider, can be duplicated too: the copy reads the same queries as the original, so it shows the same products.

### Saving and publishing

Studio saves your changes as you make them; the top bar shows **Saving…** and then **Saved**. Saving does not change what visitors see.

**Publish** puts your changes live. It needs the role a deployment needs, and it is disabled while changes are still being saved. Where the environment's storefront runs Instant Publish, **Publish** sends the content to the storefront, which serves it within seconds without a deployment, and Studio shows the storefront's answer; the top bar also shows since when the current version is live. Everywhere else, **Publish** deploys the environment.

Publishing instantly asks for the same permission as deploying: whoever may deploy the environment may publish it instantly, and nobody else may. An organization's own role needs no separate permission for it; the permission to deploy is enough. Everyone who works in Studio sees since when the current version is live, whether or not they may publish.

### Loading and errors

If Studio cannot load the project store or preview, you see a **loading** or **error** state with options to **retry** where applicable.

For **how to build sections and blocks in code**, see the **Frontend** documentation; this page describes only the **Cockpit Studio experience** for end users.
