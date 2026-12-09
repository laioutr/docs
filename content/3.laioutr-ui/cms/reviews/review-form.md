---
title: Review Form
description: Form for submitting product ratings and written reviews, with star rating, short summary, and full review fields.
playground:
  name: ReviewForm
  base: ui-blocks-reviewform
  defaultStory: default
  height: 460px
seo:
  title: Review Form
  description: Form for submitting product ratings and written reviews.
sitemap:
  loc: /laioutr-ui/cms/reviews/review-form
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
aliases:
  - /laioutr-ui/cms/reviews/ratingform
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui/src/runtime/components/ReviewForm/ReviewForm.vue
    - packages/ui/src/runtime/components/ReviewForm/validateReviewForm.ts
    - packages/ui/src/runtime/components/ReviewForm/ReviewForm.stories.ts
    - packages/ui-kit/src/runtime/app/locale/en.ts
    - packages/ui-app/src/runtime/app/utils/reviewSubmitResult.ts
  entries:
    - "@laioutr-core/ui@2.38.0#the-product-review-dialog-tells-the-visitor-what-went-wrong-"
    - "@laioutr-core/ui@2.39.0#sectionproductreviews-shows-the-logged-in-customers-own-r"
---

## Overview

`ReviewForm` is the customer-facing form for star rating and written review submission. It fits inside `Review` (the section wrapper) or stands alone for dedicated review pages. The form bundles a product preview (image, brand, title), a `InputRating` widget, a short-summary input (capped at 120 characters with a live counter), and a longer review field. It emits `submit` with the captured `ReviewFormData` and `cancel` for the dialog dismiss path.

Field labels and placeholders are rendered from `$tl()` translation keys (for example `review.shortSummaryLabel`, `review.titlePlaceholder`), so localization happens at the translation layer rather than via props.

## Key Business & UX Benefits

- Capturing reviews inline on PDP raises submission rates compared to email-driven flows, growing the review base that drives future sales.
- Translation-key labels keep the form natural in every market, with copy living next to the rest of the storefront's locale strings.
- A short-summary field with a live character count nudges shoppers toward scannable headlines, which boosts read-through later on PDP.
- Editors place the form inside a review section or on a dedicated page in Studio, opening collection points where the audience already is.

:::tip
Pro-Tip from Larry: Use `ReviewForm` inside `Review` on PDPs so customers can submit reviews without leaving the product page.
:::

## Feature List

::features
---
items:
  - "Star rating, short summary (max 120 chars with live counter), and full review field in one form"
  - "Product preview header shows image, brand, and product title for context"
  - "Field labels and placeholders come from $tl() translation keys, so localization is locale-driven, not prop-driven"
  - "Emits submit with ReviewFormData (rating, shortSummary, yourReview) and cancel for dismissal"
  - "Fits inside Review (the section wrapper) or stands alone for dedicated review pages"
---
::

## Checks and errors

::since-version{version="2.38.0" packages="@laioutr-core/ui" changelog="ui"}
::

Before it sends anything, the form checks what every review backend shares: a rating is chosen and neither text is blank. A field that fails shows its `review.errors.*` message (`ratingRequired`, `summaryRequired`, `reviewRequired`) under it. Length limits differ per shop, so the form leaves those to the backend.

Pass a `submitHandler` to save the review from the form. It receives the `ReviewFormData` and resolves to a `ReviewSubmitResult`:

```ts [packages/ui/src/runtime/components/ReviewForm/ReviewForm.vue]
export interface ReviewSubmitResult {
  success: boolean;
  /** Shown above the form, for a failure that belongs to no single field. */
  message?: string;
  /** Shown under the fields the backend rejected. */
  fieldErrors?: Partial<Record<keyof ReviewFormData, string>>;
}
```

While the handler runs, the form keeps the visitor's input and the submit button shows its loading state. On `success: true` it emits `close`. Otherwise it shows `fieldErrors` under their fields and `message` above the form, or the generic `review.submitError` text when the result names neither. A field's error goes as soon as the visitor changes that field. Without a `submitHandler`, the form emits `submit` once the checks pass and leaves the rest to the parent.

## Editing an existing review

::since-version{version="2.39.0" packages="@laioutr-core/ui" changelog="ui"}
::

To let a customer change a review they wrote, start the form from it: `rating`, `summary` (the short summary) and `quote` (the review text) fill the fields, and `submitLabel` replaces the "Send Review" label, for example with "Save changes". `Review` does this for you when it gets an `ownReview` and an `updateHandler`.

```vue
<ReviewForm
  :rating="4"
  summary="Comfortable from the first day"
  quote="I wore them on three long walks and they never rubbed."
  submit-label="Save changes"
  :max-rating="5"
  color="accent"
  :brand="brand"
  :product-title="productTitle"
  :product-image="productImage"
  :submit-handler="saveReview"
/>
```

## API Reference

::component-meta{:name="ReviewForm"}
::
