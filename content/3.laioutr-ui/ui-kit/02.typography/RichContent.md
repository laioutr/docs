---
title: Rich Content
description: Renders HTML or markdown coming from a CMS or product description with the theme's typography applied.
playground:
  name: RichContent
  base: ui-kit-organisms-richcontent
  defaultStory: default
  height: 460px
links: []
seo:
  title: Rich Content
  description: Renders HTML or markdown coming from a CMS or product description with the theme's typography applied.
sitemap:
  loc: /laioutr-ui/ui-kit/typography/richcontent
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui-kit/src/runtime/app/assets/css/text-break.css
    - packages/ui-kit/src/runtime/app/assets/css/main.css
    - packages/ui-kit/src/module.ts
    - packages/ui-kit/src/runtime/app/components/RichContent/RichContent.vue
  entries:
    - "@laioutr-core/ui-kit@2.33.0#text-in-card-textgroup-and-richcontent-no-longer-wide"
---

## Overview

RichContent renders HTML or markdown coming from a CMS, product description, or any other source of formatted text. It applies the theme's typography to headings, lists, paragraphs, blockquotes, tables, and inline elements so CMS markup blends with the rest of the storefront without per-page CSS.

Pass HTML through the `html` prop (or a slot for static content). The component renders the value with `v-html` and does **not** sanitize it.

Long words do not widen the block past the viewport: the rendered content carries the global class `text-break`. Words of ten letters or more are hyphenated in the page language, and a run with no break point, such as words joined by non-breaking spaces, breaks inside the word. You can add `text-break` to your own text containers; use it on editorial text only, since a price inside it can break mid-number. To keep long words whole, set `hyphens: manual` on `.text-break`.

:::warning
RichContent does not sanitize input. Treat the `html` prop as a trust boundary: only pass content you have already sanitized server-side or that comes from a source you control. Passing raw user-submitted HTML opens an XSS vector.
:::

## Key Business & UX Benefits

- Theme typography applied to CMS markup automatically, so product descriptions and editorial content never visually clash with the rest of the storefront.
- Content editors paste rich descriptions from the CMS, Notion, or Word and the output stays on-brand without manual cleanup.
- One typography surface for every long-form block means brand refreshes update spacing, heading scale, and link color once instead of touching every CMS template.

:::tip
Pro-Tip from Larry: Sanitize on the server (DOMPurify, sanitize-html, or your CMS's renderer) before the markup reaches RichContent. The component will render whatever you give it.
:::

## Usage

::component-code{:name="LRichContent" story-id="ui-kit-organisms-richcontent--default"}
```vue-template
<LRichContent>
  ...
</LRichContent>
```
::

## Feature List

::features
---
items:
  - "`html` prop rendered via `v-html`, so any sanitized HTML or CMS output drops in without a per-tag mapping"
  - "Default slot accepts static markup, so the same component works for inline templates and CMS-driven content"
  - "Theme typography applied to headings, lists, paragraphs, blockquotes, tables, and inline elements via scoped selectors"
  - "Explicit non-sanitization is documented as a trust boundary: consumers sanitize server-side (DOMPurify, sanitize-html, or CMS renderer)"
  - "Single surface for long-form blocks, so brand refreshes update spacing and heading scale in one place"
---
::

## API Reference

::component-meta{:name="RichContent"}
::
