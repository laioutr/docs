---
title: Review
description: Product review display section with rating summary, sort and filter controls, and a Write a Review dialog.
playground:
  name: Review
  base: ui-sections-review
  defaultStory: default
  height: 460px
jiraIssueId: LUI-153
seo:
  title: Review
  description: Product review display section with rating summary, sort and filter controls.
sitemap:
  loc: /laioutr-ui/cms/reviews/review
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 1.0
aliases:
  - /laioutr-ui/cms/reviews/reviewsection
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - packages/ui/src/runtime/components/Review/Review.vue
    - packages/ui/src/runtime/components/ReviewItem/ReviewItem.vue
    - packages/ui/src/runtime/components/Review/Review.stories.ts
    - packages/ui-app/src/runtime/app/section/SectionProductReviews.vue
    - packages/ui-app/src/runtime/app/composables/useOwnReview.ts
    - packages/ui-app/src/runtime/app/utils/reviewSubmitResult.ts
    - packages/ui-kit/src/runtime/app/locale/en.ts
    - packages/canonical-types/src/lib/ecommerce/review/get-own-review.action.ts
  entries:
    - "@laioutr-core/ui@2.17.0#review-now-reports-the-write-review-intent-instead-of-hand"
    - "@laioutr-app/ui@2.17.0#sectionproductreviews-now-sends-a-visitor-who-wants-to-wri"
    - "@laioutr-core/ui-kit@2.17.0#added-the-reviewlogin-string-in-all-seven-shipped-locale"
    - "@laioutr-app/ui@2.31.0#sectionproductreviews-loads-the-current-customer-in-the-br"
    - "@laioutr-core/ui@2.38.0#the-product-review-dialog-tells-the-visitor-what-went-wrong-"
    - "@laioutr-core/ui@2.39.0#sectionproductreviews-shows-the-logged-in-customers-own-r"
---

## Overview

`Review` is the review-display section used on product detail pages. It bundles a rating summary, a rating progress-bar filter, sort and filter dropdowns, the per-review list (rendered via `ReviewItem`), pagination, and a "Write a Review" button that opens a `ReviewForm` dialog.

Sort options cover Newest, Oldest, Rating low-to-high, and Rating high-to-low. Filter options narrow the list by star count. The component emits `pageChange`, `sortChange`, and `filterChange` so the parent can fetch the matching review page from its backend.

## Key Business & UX Benefits

- A populated review section on PDP is one of the strongest conversion levers in commerce, and this component ships the whole display experience as a unit.
- Star-count filters and four sort orders help shoppers find the review that resolves their specific objection, cutting cart abandonment.
- The "Write a Review" entry point opens a form dialog inline, so reading and writing happen on the same page rather than via a separate flow.
- Pagination and emitted events keep the section compatible with any review API, so backend swaps don't require redesign.

:::tip
Pro-Tip from Larry: Use `Review` on PDP so customers can read and write reviews in one place.
:::

## Feature List

::features
---
items:
  - "Bundles rating summary, rating progress-bar filter, sort and filter dropdowns, ReviewItem list, and pagination"
  - "Sort options: Newest, Oldest, Rating low-to-high, Rating high-to-low; filter by star count"
  - "'Write a Review' button opens a ReviewForm dialog so writing happens on the same page as reading"
  - "Emits pageChange, sortChange, and filterChange so the parent fetches matching pages from its review API"
  - "ReviewItem renders each review with consistent layout and metadata"
---
::

## Login and submit events

::since-version{version="2.17.0" packages="@laioutr-core/ui" changelog="ui"}
::

`Review` does not log anyone in or store a review itself. It reports what the visitor wants and leaves the rest to you:

- Without `isLoggedIn`, "Write a Review" opens a login prompt. Its primary button (the `review.logIn` string) closes the prompt and emits `login`. You decide where the visitor goes.
- With `isLoggedIn` and no `submitHandler`, the dialog emits `submit` with the `ReviewFormData` (`rating`, `shortSummary`, `yourReview`) and closes.

```vue
<Review :rating="rating" :reviews="reviews" @login="login" @submit="onSubmit" />
```

A `Review` rendered without a `login` listener still shows the prompt, but its button logs nobody in.

## Saving a review

::since-version{version="2.38.0" packages="@laioutr-core/ui" changelog="ui"}
::

Pass a `submitHandler` to save the review from the dialog. It receives the `ReviewFormData` and resolves to `{ success, message?, fieldErrors? }`. The dialog stays open with the visitor's text until the handler resolves to `success: true`, and cannot be dismissed while the save runs. `fieldErrors` shows a message under the field it names (`rating`, `shortSummary` or `yourReview`), and `message` shows above the form. See [Review Form](/laioutr-ui/cms/reviews/review-form) for how the form checks its fields before it calls the handler.

## Own review

::since-version{version="2.39.0" packages="@laioutr-core/ui" changelog="ui"}
::

Pass the logged-in customer's review of the product as `ownReview` (`rating`, `summary`, `quote` and an optional `isPublished`). `Review` shows it under "Your review", with a "Waiting for approval" badge when `isPublished` is `false`.

- With an `updateHandler`, the button reads "Edit your review" and opens the dialog filled with the review and a "Save changes" button. `updateHandler` takes the same data and resolves to the same result as `submitHandler`.
- Without an `updateHandler`, the review is shown read-only and the write button is withheld.

```ts [packages/ui/src/runtime/components/Review/Review.stories.ts]
const args = {
  isLoggedIn: true,
  ownReview: {
    rating: 4,
    summary: 'Comfortable from the first day',
    quote: 'I wore them on three long walks and they never rubbed. The sole grips well on wet stone.',
    isPublished: false,
  },
  updateHandler: async () => ({ success: true }),
};
```

`ReviewItem` can leave out `author` and `date`, as it does for the customer's own review.

## In the Product Reviews section

The Product Reviews section in Studio (`SectionProductReviews`) renders `Review` for the product its query is bound to and wires all of the above:

- It loads the current customer in the browser, never during server-side rendering, so a cached page carries no visitor's name or email. On a full page load, the dialog shows the login prompt until the customer has loaded.
- The login prompt runs the `ecommerce/auth/login-oauth` action, so it works with whichever connector answers it.
- It saves a new review through `CreateReviewAction` and shows the success toast only once the review is saved. A refusal appears under the field it concerns (a missing rating, a text below the shop's minimum length) or above the form (a second review of the same product, disabled reviews, an expired session). These texts are the `review.errors.*` strings, shipped in every locale.
- Where the connector serves `GetOwnReviewAction` (`ecommerce/product/reviews/get-own`), it shows the customer's own review. Where it also serves `UpdateOwnReviewAction` (`ecommerce/product/reviews/update-own`), the customer edits it in the dialog. Without these actions, the section works as before.
- When a new review is refused as a second one, the section loads the first. Where it can be edited, the open form says so, and its next submit replaces the existing review.

:::warning
The section trusts the `success` that the review action returns. A connector that resolves `success: false` for a saved review makes every review read as failed. With `@laioutr/app-shopware`, use version 0.21.0 or later.
:::

### LReview

::component-meta{:name="Review"}
::

### LReviewItem

::component-meta{:name="ReviewItem"}
::
