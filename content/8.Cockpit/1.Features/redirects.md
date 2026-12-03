---
title: Redirects
description: Manage URL redirects for a project environment in Cockpit—source and target paths, permanent vs temporary, bulk edits, CSV import and export.
seo:
  title: Redirects | Cockpit
sitemap:
  loc: /cockpit/features/redirects
  lastmod: 2026-12-03
  changefreq: monthly
  priority: 0.8

---

## Redirects

**Redirects** let you send visitors from an old **URL path** to a new **destination**—for example after a relaunch, a renamed page, or consolidating content. In the Cockpit, they are managed **per project** and **per project environment** (the same environment your storefront configuration uses).

Open **Redirects** from the project sidebar (next to **Markets** and **Translations**). The page sits under **Settings** in the breadcrumbs.

### What you see

The overview explains that you are **managing URL redirects** for the current environment. The main area is a **table** of rules. When nothing is configured yet, an **empty state** invites you to **add a redirect** or **import from CSV**.

### Each redirect (one row)

For every rule you set:

- **Source path** — the incoming path on your site (must **start with `/`**). Click the cell to type or edit it. A source can hold a [pattern](#patterns) that covers many paths; Cockpit marks those rows with a small **pattern** badge.
- **Target path** — where the visitor should end up. This can be **another path on your site** (starting with `/`) or a **full web address** (`http` or `https`) if you need to send traffic elsewhere. It can reuse what a pattern in the source matched.
- **Language** — the language the redirect applies to. **All languages** applies it everywhere. A language-specific redirect applies only where a visitor's market and address resolve to that language — for example, the same old path can lead to `/producten/…` in Dutch and `/produkty/…` in Polish. If a rule names a language that is no longer set up in the environment, the row shows **Unknown language**, and the redirect applies nowhere until you choose another language.
- **Permanent** — when enabled, the rule is treated as a **lasting move** (browsers and search engines usually remember it more strongly). When off, it behaves as a **temporary** redirect.
- **Enabled** — turn a rule **off** without deleting it; disabled redirects do not apply.

Rows you have just added or changed are visually highlighted until you save.

### Patterns

A **pattern** lets one rule cover many paths, such as every product under a category you renamed. You write it in the source path, and the target can reuse what it matched.

| Pattern | Matches | Source | Target | Example |
| --- | --- | --- | --- | --- |
| `:name` | Exactly one path segment | `/p/:slug` | `/products/:slug` | `/p/runner` → `/products/runner` |
| `**` | Every path below, at any depth | `/blog/**` | `/magazine` | `/blog/2024/summer-sale` → `/magazine` |
| `**:name` or `:name+` | Every path below, kept as `:name` | `/shop/:path+` | `/products/:path` | `/shop/men/runner` → `/products/men/runner` |

A few rules decide what a pattern can do:

- `**`, `**:name` and `:name+` only work as the last segment of the source; Cockpit refuses them anywhere else. `/blog/**` does not match `/blog` itself, so add a second rule for that path. At the top level, `/**` and `/:path+` also match `/`.
- A pattern takes the whole segment. `/:slug.html` matches every one-segment path, with or without `.html`, and the target cannot reuse its value.
- The target fills in `:name` from the source. A name the source does not have stays in the target as written, so check the spelling.
- A full web address as target can reuse a value in its path, as in the example below, but its host must be written out: `https://:region.example.com/` is refused.
- Cockpit refuses `:name?` and `:name*`, in the source and in the target. CSV import skips rows with a refused pattern and names the segment.

Matching is case-sensitive: `/Blog/**` does not match `/blog/news`. A trailing slash makes no difference, on the source or on the request. The query string is not part of the match; the visitor's query is carried over to the target, so `/p/runner?color=red` leads to `/products/runner?color=red`.

When several rules match one request, the more specific one wins. The storefront compares the paths segment by segment from the left: fixed text beats `:name`, which beats `**`. With rules for `/products/sale` and `/products/:slug`, a request for `/products/sale` follows the first. When two matching rules are equally specific, the one for the visitor's language wins over the one for all languages.

#### Example: send images to an image host

Your images moved to a separate image host, and every old image URL under `/data/images/` should answer with a 301 to the same path there. One rule covers all of them:

| Field | Value |
| --- | --- |
| Source path | `/data/images/:path+` |
| Target path | `https://img.example.com/data/images/:path` |
| Language | All languages |
| Permanent | On |

A request for `/data/images/products/runner-blue.jpg?width=800` then leads to `https://img.example.com/data/images/products/runner-blue.jpg?width=800`. `:path` carries everything after `/data/images/`, at any depth, and the visitor's query string comes along.

### Saving your changes

When you edit paths or toggles, a **floating bar** appears at the bottom showing how many **unsaved changes** you have. Use **Save** to store everything valid, or **Discard** to reload the list from the server and drop local edits. If something is invalid (for example a missing path or a source that does not start with `/`), Cockpit shows a short **error** under the field so you can correct it before saving.

### Toolbar: search, filters, add, import, export

When **no rows are selected**, the toolbar offers:

- **Search** — finds redirects whose **source or target** contains what you type (there is a short delay while you type).
- **Status filter** — **all**, **enabled only**, or **disabled only**.
- **Type filter** — **all**, **permanent only**, or **temporary only**.
- **Language filter** — **any language**, **for all languages** only, or one language.
- **Add redirect** — inserts a **new row** at the top so you can fill in source, target, and options.
- **Import CSV** — choose a `.csv` file from your computer (see below).
- **Export CSV** — downloads a spreadsheet of **all** redirects for this environment (filename includes your **project slug**).

Long lists are split into **pages** (50 rules per page). Use **Previous** / **Next** and read the line that shows which page you are on and how many redirects exist in total.

If filters or search hide every row but redirects still exist, a **no results** message explains that nothing matches the current view.

### Working with many rows at once

Select one or more rows with the checkboxes. While a selection is active, the toolbar is replaced by a **bulk action** bar. You can **enable**, **disable**, **set permanent**, **set temporary**, or **delete** everything selected. **Delete** asks for confirmation and shows how many rules will be removed.

Unsaved **new** rows that were never saved can be removed from the list without hitting the server; already saved rules are deleted only after you confirm.

### Importing and exporting CSV

**Export** produces a file with column headers **`source`**, **`target`**, **`locale`**, **`permanent`**, and **`enabled`**, one redirect per line. You can edit that file in a spreadsheet app and **import** it again to apply bulk changes.

**Import** expects a header row. **`source`**, **`target`**, and **`permanent`** are required columns; **`enabled`** is optional (if you omit it, new or updated rows default to **enabled**). Acceptable values for true/false columns are the usual forms such as **true/false**, **yes/no**, or **1/0** (as shown in any error messages if a row fails).

**`locale`** is optional — an empty cell, or a file without the column, means all languages. A language code the environment does not have is reported as a skipped row. A file that names the column **`language`** or **`lang`** instead of **`locale`** is refused, so its rows are not imported as rules for all languages by mistake.

After import, an **Import results** dialog summarizes how many redirects were **added or updated**. If some lines could not be read, you can expand **skipped rows** to see the **row number**, **field**, and **reason**—fix the file and import again if needed.

Duplicate rows for the same **source** and **language** in one file are resolved by keeping the **last** one.

### Access and effect on the live site

Who can open **Redirects** depends on your **organization roles**; admins can grant access to redirect management separately from other project tasks where that is configured.

Redirects are **stored with your project environment**. They become part of the configuration your storefront uses; **when** they appear on the live site follows your normal **publish or deploy** process for that project—plan a deploy or sync if your team requires one after changes.
