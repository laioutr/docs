---
title: Customr
description: Work with the customer profiles of your storefront in the Cockpit. Find and export profiles, build segments, decide possible duplicates, answer a person's data request and see where the data comes from.
seo:
  title: Customr | Cockpit
sitemap:
  loc: /cockpit/features/customr
  lastmod: 2026-12-31
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-31
  commit: aa9ae6b3fa7e
  sources:
    - apps/cockpit/src/plugins/customr/README.md
    - apps/cockpit/src/plugins/customr/manifest.json
    - packages/app-customr/laioutr.manifest.json
    - apps/customr-api/admin/src/messages/en.json
    - apps/customr-api/admin/src/features/segments/SegmentPage.tsx
    - apps/customr-api/src/plugins/larry/README.md
    - packages/customr-contract/src/segmentStarts.ts
    - packages/customr-contract/src/segmentSettings.ts
    - packages/customr-contract/src/contract.json
    - packages/customr-contract/src/traits.ts
    - packages/customr-contract/src/inboundEvents.ts
    - packages/customr-contract/src/consents.ts
    - packages/customr-contract/src/segments.ts
  entries:
    - customr@2026-12-17#larry-and-your-own-mcp-client-reach-every-customr-page-they
    - customr@2026-12-07#the-cdp-is-listed-in-the-marketplace-where-adding-it-instal
    - customr@2026-12-01#your-own-systems-such-as-a-crm-or-an-erp-and-connected-app
    - customr@2026-11-27#a-segments-page-shows-where-it-is-used-and-published-segme
    - customr@2026-11-26#clean-up-inactive-customer-profiles-and-ask-larry-to-draft
    - customr@2026-11-26#customr-groups-customers-into-segments-you-build-in-the-rule
    - customr@2026-11-26#customr-shows-customers-marketing-consents-and-how-many-can
    - customr@2026-11-26#customr-shows-how-many-active-profiles-a-project-used-this-m
    - customr@2026-11-25#locking-or-unlocking-a-profile-now-asks-for-confirmation-fir
    - customr@2026-11-23#a-profile-is-erased-only-once-its-name-is-typed-to-confirm
    - customr@2026-11-23#customrs-pages-data-sources-and-rules-and-privacy-included
    - customr@2026-12-14#the-cdp-is-called-customr-again-on-its-pages-in-the-cockpit
    - customr@2026-12-24#a-new-segment-can-start-from-a-prebuilt-one-and-where-checko
    - customr@2026-12-24#larry-can-draft-a-segment-from-a-description-on-the-segments
    - customr@2026-12-24#each-project-can-set-on-rules-and-privacy-how-many-days-its-
    - drift@2026-12-27
    - customr@2026-12-30#a-customers-value-on-profiles-is-now-what-their-orders-throu
    - customr@2026-12-30#data-sources-shows-checkoutr-once-its-carts-checkouts-and-or
    - customr@2026-12-30#the-overview-counts-the-customers-you-may-reach-with-marketi
    - customr@2026-12-30#segments-can-ask-whether-a-customers-email-address-is-known
---

## Customr

**Customr** keeps every customer of your storefront exactly once: one profile with the email, customer number and phone they are known by, their addresses, their consents and a timeline of what they did. In the Cockpit you look customers up, group them into segments, decide which profiles belong to the same person, and answer a person who asks for their data or its deletion. What Customr offers as a product is described on the [Customr product page](/offering/products/customr).

Open Customr from the project sidebar under **Customr**, or go to [Customr](https://cockpit.laioutr.cloud/o/_/p/_/appadmin/customr). The group holds **Overview**, **Profiles**, **Segments**, **Data sources** and **Rules and privacy**.

### What a project needs

- **The Customr storefront app.** Add Customr from the Marketplace, which installs its storefront app. One environment carrying the app opens Customr for the whole project; without it, the **Customr** group is not shown. See [Apps](/cockpit/features/apps).
- **A license that includes Customr.** Usage is counted in active profiles per month. The **Overview** shows "Active profiles this month" against what your license includes. Going past it stops nothing.

Customr keeps only the production environment's events. Every project's customers are kept apart, even when two projects hold the same email.

### Who may do what

| Who | What they can do |
| --- | --- |
| Content Manager and above | See customers; import and export profiles; share saved views; create and publish segments and set the numbers behind them; lock profiles; download a person's data; issue API tokens |
| Project Manager and Owner | Also merge profiles, decide the review queue, undo merges, delete profiles and run the clean-up |

## Overview

The **Overview** shows who the customers are and how they can be reached:

- **Profiles**, **With customer account** and **Visitors**, each with its change against an earlier day.
- **With marketing consent**: the customers you may reach with marketing, by email or SMS. A profile counts when it can be reached for marketing over at least one channel, in the sense of **Reachability per channel** below. Visitors are not counted.
- **Key events today** against yesterday.
- **Data quality**: profiles with a customer number, merges made automatically, how many wait in the review queue, and how many known profiles have a consent.
- **Happening now**: new profiles and merges as they happen.
- **Signals from Larry**: possible duplicates to decide, inactive profiles to clean up, and published segments that changed by a fifth or more in a week, each with a link to where you act.
- **Reachability per channel**: how many profiles are reachable by email and by SMS. Reachable means the contact point is known and the consent to marketing over that channel is given.

You can arrange the five figure cards at the top (**Profiles**, **With customer account**, **With marketing consent**, **Visitors** and **Key events today**): drag a card to move it, or use its menu to change its size. With the keyboard, press Space to pick a card up, the arrow keys to move it and Space again to drop it. The arrangement is kept in your browser.

While a project has no profiles yet, the page offers the import.

## Profiles

**Profiles** lists every person and every company account once. Search by **Name, email or customer no.**, narrow the list with the chips (**All**, **With customer account**, **Without customer account**, **With marketing consent**, **Visitors**, **Company accounts**) and the filters, and choose the columns under **Columns**. **With marketing consent**, as a chip or as the **Marketing consent** filter, lists exactly the customers the Overview counts as reachable with marketing.

- **Views** saves the filters, the columns and the page size as a view, never the search. Tick **Share with everyone who sees Customr in this project** to share it.
- **Export** downloads the list as a CSV in the columns shown, the latest profiles first, with the list's filters and search. Each export is recorded in the audit log.
- **Import** reads a CSV file of customers or contacts, for example from a CRM, a shop or a spreadsheet. Each row needs a customer number or an email. You match each column to a field, see how many rows are valid and how many profiles are new, and download the refused rows to correct them. A row may also state marketing consents with their date.

### A profile's page

Open a profile from the list. Its page shows **Contact points and consents**, **Traits**, **Segments** (the published segments it is in), **Addresses** and the **Timeline**. The header offers:

| Button | What it does |
| --- | --- |
| **Identifiers** | Lists the identifiers the profile is known by, and its **Merge history** |
| **Lock profile** / **Unlock profile** | While a profile is locked, a new customer number with its email gets a profile of its own instead of joining it. Asks you to confirm. |
| **Data request** | Downloads everything Customr holds about the person: the data as JSON and the profile's fields as CSV |
| **Delete** | Deletes the profile for good, see below |

When the profile has possible duplicates, the header also links to the review queue with the number of open conflicts.

### Order traits

Where the project uses Checkoutr, **Traits** also shows what the buyer ordered there:

- **Recent orders**: how many orders the profile placed in the last 150 days.
- **Last order**: when the newest of them was placed.
- **Checkout without order**: when the buyer last started a checkout in the last 7 days that no order followed for at least 60 minutes. An order placed after it clears the trait.
- **Order value without tax**: what the orders of the last 150 days came to, each order's total less its tax. It counts the orders as they were placed, before cancellations or refunds, and in the currency most of them were paid in. The **Profiles** list shows it in its **Order value** column.

Customr calculates traits once a day, and these four only once it has received an event from the project's Checkoutr. An order or a checkout of a buyer who gave no consent to analytics is not kept, so it does not count. A buyer who ticks the checkout's box to keep the order in their customer profile gives that consent for the order, which is then kept (see [Consent boxes in the checkout](/checkout/storefront#consent-boxes-in-the-checkout)). You change the days and minutes under [Traits and segments](#traits-and-segments).

### A person's data request and erasure

A person who asks what you hold about them gets the files **Data request** downloads.

A person who asks to be deleted: open their profile and press **Delete**. The dialog lists what goes at once: the profile with its traits and consents, its identifiers and addresses, every event of its timeline, and its recorded merges. Type the person's name or the profile's ID to confirm, then press **Delete profile**. This cannot be undone. A later event with the same customer number or email makes a new profile, as for any new customer.

Emails sent to the person through [Channels](/cockpit/features/channels) stay in its delivery log; the dialog links there, where you erase them with the request about one address.

## Merges and the review queue

Customr joins profiles by itself where the rules allow it, and every merge can be undone. **Rules and privacy → Profile merging** shows the rules, read only:

- A customer number always finds its own profile.
- A new customer number joins the profile that holds its email, unless that profile is locked.
- An email or a phone number that another profile already holds never joins the two by itself: the pair waits in the review queue.

Open the queue with **Open review queue** on **Rules and privacy**. Each pair shows what the two profiles share and which one keeps both. Choose **Merge** to move everything of one profile to the other, or **Keep apart** so the pair is never offered again. Two profiles that both hold a customer account are never merged, and neither is a locked profile: keep them apart, or unlock it first.

To undo a merge, open the profile that kept both, press **Identifiers**, and choose **Undo** on the merge in its **Merge history**. The profile that joined becomes a profile of its own again, with its identifiers, addresses and events.

## Segments

A segment holds every profile its conditions describe, for example customers in one language who were active in the last 30 days. Build its conditions in the rule editor on **Segments → New segment** from the profile's fields, its traits and its consents. **Profiles in segment** counts while you edit.

**Email known** asks whether a profile holds an email address. Customr updates it once a day, so a profile that gains or loses an address counts from the next daily run. It says nothing about marketing: to reach only customers who agreed, add the consent, such as **Marketing by email**, as a condition of its own.

- **Save as draft** keeps it without counting it every day.
- **Publish** asks you to confirm; a published segment is counted once a day over the project's profiles. **Back to draft** stops that.
- **Used in** lists where Laioutr's products use the segment.
- **Delete** removes the segment and the sizes counted for it, after you confirm.

### Start from a prebuilt segment

While a new segment is still untouched, **Start from a prebuilt segment** offers ready-made ones. **Use** fills in the name, the description and the conditions; nothing is saved until you save. Check them and change what you need.

| Prebuilt segment | Who is in it, with the default numbers |
| --- | --- |
| **New profiles** | Profiles Customr has known for less than 30 days, imported ones included |
| **Repeat buyers** | At least 2 orders in the last 150 days |
| **Loyal customers** | At least 3 orders in the last 150 days |
| **Win back** | At least 2 orders in the last 150 days, but none in the last 60 days |
| **Newsletter without purchase** | Agreed to marketing emails and ordered nothing in the last 150 days |
| **Cart abandoners** | Started a checkout in the last 7 days and placed no order since, for at least 60 minutes |

All but **New profiles** read the [order traits](#order-traits), so they are offered only once the project's Checkoutr sends its events to Customr.

### Traits and segments

**Rules and privacy → Traits and segments** holds the numbers behind the order traits and the prebuilt segments, for the whole project. A Content Manager and above can change them.

| Setting | Default | Allowed |
| --- | --- | --- |
| **Orders counted over (days)** | 150 | 7 to 150 |
| **Checkouts looked for over (days)** | 7 | 1 to 30 |
| **Checkout open for (minutes)** | 60 | 15 to 1,440 |
| **New profiles: known for at most (days)** | 30 | 1 to 365 |
| **Repeat buyers: orders at least** | 2 | 2 to 100 |
| **Loyal customers: orders at least** | 3 | 2 to 100 |
| **Win-back: last order older than (days)** | 60 | 7 to 150 |
| **Cart abandoners: checkout within (days)** | 7 | 1 to 30 |

The first three change the traits themselves: a change applies from the next daily run, and every segment that uses the trait then counts over the new days. The others are the numbers a prebuilt segment starts with, so a change leaves saved segments as they are. **Win back** is offered only while its days are fewer than the days orders are counted over, and **Cart abandoners** only while its days are no more than the days checkouts are looked for over.

### Draft and refine with Larry

[Larry Copilot](/larry-ai/larry-copilot) can count a rule and draft a segment for you. **From description** on the **Segments** page opens Larry with the request begun: add which customers you mean and send it. **Refine with Larry**, under the conditions of a saved segment, does the same for that segment.

Larry names a segment's fields as its page does, such as **Customer since** or **Marketing by email**. He shows his draft as a card and saves it only once you confirm, always as a new draft. A refinement leaves the segment it started from unchanged. You open the draft, check its size and publish it yourself. Larry can also delete a segment, as described under [Larry and MCP clients](#larry-and-mcp-clients).

## Data sources

**Data sources** shows where the profiles come from:

- **Platform events**: views, cart and search events the storefront sends, with when the last one arrived. Events are kept only while a customer is signed in or a visitor has consented to the processing of their data. The card counts how many events were **Not kept for lack of consent** in the last days, without saying whose. **Details** shows two more figures, described below.
- **Import and API**: the last CSV import, the **Server API** status, the **Import** button and **API access**.
- **Checkoutr**: shown once the project's Checkoutr has sent carts, checkouts or orders to Customr, with when its last event arrived. Like the storefront's, its events are kept only with the visitor's consent and only from production, and the profiles' [order traits](#order-traits) come from them.

### What happens before a visitor signs in or consents

A visitor who has given the consent to analytics but has not signed in yet, and has not consented to the processing of their data, is not sent to Customr. Their browser keeps what they do instead: at most the last 200 events of the last 7 days, in the browser's own storage on your storefront's domain. When the visitor signs in, the browser sends what it kept and the events join the profile of the customer who signed in. When the visitor consents to the processing of their data, the events join the visitor's own profile. If neither happens, the events never leave the browser, and the oldest are dropped as new ones come in. Withdrawing the analytics consent drops them at once.

**Events from browser histories joined a profile** counts how many events reached a profile this way in the last days.

**Visitor profiles now** counts the visitors who consented to the processing of their data but are not known by a customer account or an email yet. Each such visitor gets a profile of their own, and the **Visitors** chip on **Profiles** lists them. Customr makes at most 1,000 new visitor profiles per project and day (UTC); a consent past that number makes no profile and its events are not kept.

### API access

**API access** issues tokens for your own systems, such as a CRM or an ERP, and for apps you connect. Choose a name, the scopes (**Read profiles**, **Read personal data**, **Read segments**, **Read consents**, **Send events**) and how many days the token lasts. A token is shown once. **Revoke** refuses every system that holds it within a minute.

## Clean-up

**Rules and privacy → Clean-up** counts the profiles without activity and without a consent in force for the months the project chose. **Show profiles** lists them. **Delete** removes them for good once you type their number; the deletion runs in the background, can be stopped, and never touches a locked profile. **What data may be used for** shows, read only, what each purpose may use profile and contact data, orders and website behaviour for: the service always, marketing and advertising only with the person's consent to that purpose.

## Larry and MCP clients

[Larry Copilot](/larry-ai/larry-copilot) and your own MCP client connected to the [Laioutr MCP server](/agent-api/laioutr-mcp) reach every Customr page through the `customr_*` tools. They can:

- read the Overview's activity, signals and active profiles this month
- search profiles, and read a profile with its timeline, segments and merge history
- save and delete views of the profile list
- lock or unlock a profile, erase it, undo a merge, or continue a merge that is still moving its events
- read the review queue and decide a possible duplicate
- list segments and where they are used, draft a new segment, save a refinement of an existing one as a new draft, and delete one; publishing a segment and changing a saved one stay on its page
- read the merge rules, preview the clean-up, start it and stop it
- read the data sources and Customr's settings, and change the settings
- list API tokens and revoke one

Each tool needs the same role as the action on its page, so a Content Manager's assistant cannot erase or merge profiles. Changing settings through an assistant takes a Project Manager or Owner, also for the numbers under [Traits and segments](#traits-and-segments). Every change waits for your confirmation before it runs, and it is recorded in the audit log under your name, as a change on the page is.

People reach the assistant by their initials: email addresses and phone numbers are masked, an address keeps only its country and whether it is a default, and an API token is shown without its first characters. Draft segments and counts name nobody.

Some actions stay on their pages because they hand out personal data or a secret: the profile export, a person's data request, the import and issuing an API token.

## Related pages

- [Customr product page](/offering/products/customr)
- [Channels](/cockpit/features/channels)
- [Larry Copilot](/larry-ai/larry-copilot)
- [Laioutr MCP](/agent-api/laioutr-mcp)
- [Customr changelog](/getting-started/changelogs/customr-changelog)
