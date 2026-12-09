---
title: Select
description: Dropdown select for choosing a single option from a predefined list.
playground:
  name: Select
  base: ui-kit-molecules-select
  defaultStory: default
  height: 460px
jiraIssueId: LUI-134
links:
  - label: Figma
    icon: i-simple-icons-figma
    to: https://www.figma.com/design/L5EsT6m0VoOXsqqDHXtCe3/laioutr-SHOP?node-id=103-223391&t=wABQtnJ0GubOC0US-4
    target: _blank
seo:
  title: Select
  description: Dropdown select for choosing a single option from a predefined list.
sitemap:
  loc: /laioutr-ui/ui-kit/form/select
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui-kit/src/runtime/app/components/Select/Select.vue
    - packages/ui-kit/src/runtime/app/composables/useFieldContext.ts
    - packages/ui-kit/src/runtime/app/locale/en.ts
  entries:
    - "@laioutr-core/ui-kit@2.25.5#select-always-has-an-accessible-name-a-select-without"
    - "@laioutr-core/ui-kit@2.29.0#select-renders-an-item-with-type-label-only-as-a-grou"
    - "@laioutr-core/ui-kit@2.29.0#select-renders-the-selected-items-label-in-the-server-htm"
---

## Overview

Select renders a trigger button that opens a floating panel of options with keyboard navigation. Use it when the user must pick exactly one value from a known set: country, sort key, category filter, currency. For short, fully visible lists (three or four options), [`InputRadio`](/laioutr-ui/ui-kit/form/input-radio) usually reads better.

Trigger styling lives on the nested `trigger` config rather than a top-level prop, so set the size with `:trigger="{ size: 's' }"`. Pass `prioritizePosition` to keep the dropdown anchored to a specific edge of the trigger.

## Key Business & UX Benefits

- A single dropdown primitive covers country, sort, currency, and filter pickers, so every "choose one" surface in the product behaves the same way.
- Keyboard navigation and typeahead are built in, which keeps power users (and accessibility audits) happy without per-screen tuning.
- Position pinning prevents the floating panel from flipping over critical content, protecting visibility of the option list on dense layouts.
- A single trigger styling contract keeps catalog tools and account screens visually coherent, reducing the bespoke select treatments that creep in over time.

:::tip
Pro-Tip from Larry: Set the trigger size via `:trigger="{ size: 's' }"`.
:::

## Usage

::component-code
---
:name: LSelect
story-height: 250px
story-id: ui-kit-molecules-select--sort
---
```vue-template
<LSelect
  trigger-icon="actions/sort"
  trigger-text="Sort by"
  v-model="value"
  :trigger="{ size: 's' }"
  :items="[
    { label: 'Price', value: 'price' },
    { label: 'Name', value: 'name' },
    { label: 'Date', value: 'date' },
  ]"
/>
```
::

## Headings and separators in the list

Each entry in `items` takes an optional `type`. Leave it out, or set `'item'`, for an option the user can pick. Set `'label'` to render the entry's `label` as a group heading, and `'separator'` to draw a dividing line. Headings and separators are never selectable and never count as a match for the `v-model` value. Every entry still needs a unique `value`, because the list uses it as the key.

## Server rendering

The trigger shows the label of the item that matches `v-model` already in the server-rendered HTML, so a select with a value does not flash its placeholder and change width when the page hydrates. The trigger text carries `data-placeholder` only when no item matches the value.

## Accessibility

The trigger is a combobox, which takes no name from the text it shows. Select names it, in this order, from its own `label`, the `label` of a surrounding [`Field`](/laioutr-ui/ui-kit/form/field), its `placeholder`, and finally the translated default placeholder ("Select an option" in English). Set `label` whenever the visible text alone does not say what the user is choosing, for example on a sort select that shows only the current sort key.

Attributes you set on `<LSelect>`, such as `aria-label`, `aria-labelledby`, `class` or `data-*`, go to the trigger button. An `aria-label` there replaces the name Select works out itself.

## Feature List

::features
---
items:
  - "`items` accepts `{ label, value }` objects, so country, sort, currency, and filter pickers all share one data shape"
  - "Nested `trigger` config (e.g. `:trigger=\"{ size: 's' }\"`) sets trigger styling without flooding the top-level prop list"
  - "`triggerIcon` and `triggerText` configure the resting state separately from the selected value, useful for 'Sort by' patterns"
  - "`prioritizePosition` anchors the dropdown to a specific edge of the trigger, so panels don't flip over critical content"
  - "Built on reka-ui, so keyboard navigation, typeahead, and focus return ship with the primitive"
  - "v-model holds the option's `value`, so consumers store a plain string instead of the option object"
---
::

## API Reference

::component-meta{:name="Select"}
::
