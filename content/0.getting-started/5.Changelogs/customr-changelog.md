---
title: Customr Changelog
description: Changelog for Customr, following Keep a Changelog.
seo:
  title: Customr Changelog
  description: Changelog for Customr, following Keep a Changelog.
sitemap:
  loc: /getting-started/changelogs/customr-changelog
  lastmod: 2026-12-31
  changefreq: weekly
  priority: 1.0

---

All notable changes to **Customr** are documented here, following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2026-12-31]

### Added

- A customer's value on Profiles is now what their orders through Checkoutr came to without tax, and Rules and privacy lists orders among the data and what each purpose may use them for.
- The Overview counts the customers you may reach with marketing, and Profiles has a filter that lists exactly them.
- Data sources shows Checkoutr once its carts, checkouts and orders reach Customr, with the time of its last event.
- Segments can ask whether a customer's email address is known, updated once a day, and Larry names a segment's fields as its page does, such as Customer since or Marketing by email.

### Changed

- The hosted sign-in page and its sign-in code email now appear in German for German storefronts, and in English otherwise.

## [2026-12-24]

### Added

- A new segment can start from a prebuilt one, and where Checkoutr is used, profiles show their orders, last order and an open checkout, with prebuilt segments for repeat buyers, loyal customers, win back, newsletter without purchase and cart abandoners.
- Larry can draft a segment from a description on the Segments page, or refine one from its page, as a new draft you check before publishing.
- Each project can set on Rules and privacy how many days its order and open-checkout traits look back and the numbers its prebuilt segments start with.

## [2026-12-14]

### Changed

- The CDP is called Customr again on its pages in the Cockpit, in its menu and in Studio.

## [2026-12-07]

### Fixed

- The CDP is listed in the Marketplace, where adding it installs its storefront app and Open leads to its Overview; its pages no longer turn into "does not answer" after a few seconds, and moving between them in the menu no longer reloads them.

## [2026-12-04]

### Changed

- Customr is now called CDP on its pages in the Cockpit, in its menu and in Studio.

## [2026-12-01]

### Added

- Your own systems, such as a CRM or an ERP, and connected apps can read your customer profiles, segments and consents and send events through Customr's API, with tokens you issue and revoke under API access.

## [2026-11-27]

### Added

- A segment's page shows where it is used, and published segments can show content on the storefront to the customers in them.

### Changed

- When customers confirm it's them before downloading or deleting their data, the sign-in page already holds their email.

### Fixed

- On a project that uses Checkoutr, a customer's timeline shows each started checkout once instead of twice.

## [2026-11-26]

### Added

- Clean up inactive customer profiles, and ask Larry to draft customer segments.
- Customr groups customers into segments you build in the rule editor, counted every day.
- Customr shows customers' marketing consents and how many can be reached by email and SMS.
- Customr shows how many active profiles a project used this month against its size.
- The profile list shows each customer's segments and how they can be reached at a glance.

## [2026-11-25]

### Changed

- Locking or unlocking a profile now asks for confirmation first.
- Customr's pages start loading sooner when you open them.

### Fixed

- A click right after closing a profile's identifiers is no longer lost.
- The profile list's filter and sorting texts are in German when the Cockpit is.
- Moving between Customr's pages keeps the language you chose in the address, and the browser tab names the page you are on.
- The clean-up settings keep Customr open in the menu, with Rules and privacy marked.

## [2026-11-23]

### Changed

- A profile is erased only once its name is typed to confirm, and the check is made by Customr itself.
- A profile's page has a link back to Profiles, and the breadcrumb ends with the person's name when the profile has one.
- Customr's pages, Data sources and Rules and privacy included, now form one Customr group in the project menu, and the review queue opens from Rules and privacy.
- Stopping a running clean-up of inactive profiles now asks for confirmation first.
- The link to a profile's possible duplicates opens the whole review queue.

### Removed

- A segment's page no longer lists where the segment is used.
- The Ask Larry buttons on the Overview's signals are not shown for now.
