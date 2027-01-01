---
title: Checkoutr Changelog
description: Changelog for Checkoutr, following Keep a Changelog.
seo:
  title: Checkoutr Changelog
  description: Changelog for Checkoutr, following Keep a Changelog.
sitemap:
  loc: /getting-started/changelogs/checkoutr-changelog
  lastmod: 2026-12-31
  changefreq: weekly
  priority: 1.0

---

All notable changes to **Checkoutr** are documented here, following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2026-12-31]

### Added

- The Orders list filters by fulfilled orders, and an environment without Checkoutr shows only how to connect it on the Overview.

### Fixed

- The Overview of an environment without Checkoutr now says that this environment is not connected yet, rather than that none is.

## [2026-12-30]

### Added

- An order's shipping groups show where each delivery goes and how many units of each line it ships, and its status counts every delivery on its own.
- Buyers can send some units of a line to up to four further addresses in the same country at checkout, change or remove them again, and choose a shipping method for each, while the line stays one line in the cart, wherever you switch on Further delivery addresses in the shipping settings.
- A shop under the EU threshold for sales to consumers in other EU countries can mark its VAT ID so, and those sales are taxed at its home country's rate wherever no One Stop Shop covers them.
- Checkoutr can compare every order with your process system's own calculation and notes any difference on the order's timeline, without ever holding the order back.
- Buyers on a French storefront receive their order emails in French.
- Explain this total on an order shows each step from its lines to the total it was placed at.
- Find an order on the Orders page by its number or the buyer's email.

### Changed

- The German Checkoutr admin now addresses you informally throughout, as the rest of the Cockpit does.
- Open steps of the Checkoutr setup now lead to the page where you finish them, and amounts like 1.234,56 are accepted wherever you type one.
- An environment with no order yet says so on the Orders page, instead of saying no order matches.

### Fixed

- The Overview's Setup card no longer marks the storefront connected for an environment Checkoutr is not connected to.

## [2026-12-28]

### Changed

- A process system's token stops working once the person who issued it leaves the organization or no longer holds the access it was issued with, and the project's people are told before a token ends.
- Each process system can keep up to 50 returns and 50 documents on an order, withdrawn ones included, so one system no longer takes another's room.
- Larry and other agents see whether a return has a reason, but never its text, which stays on the order's page.
- Only an Owner can give a process system's token a scope that writes, moves money or reads buyers' personal data, and no token template ticks buyers' data any more.
- The process API's OpenAPI description now opens only with a valid API token.

## [2026-12-24]

### Added

- Process systems can report returns and the invoices and credit notes they issue, and withdraw one they reported by mistake, and the order page shows them.
- Process systems receive an order's discounts both on its lines and as positions per tax rate, and pay-later payments list discounts, shipping's included, as lines of their own per tax rate.
- When you issue a token for a process system, you can start from a template for a process system, a warehouse, accounting or customer service.

## [2026-12-23]

### Added

- Process systems can read the orders changed since a moment, poll after poll without missing one, narrowed by payment state and market, and read an order's payments with the deadline to capture them.
- Checkout works out where each delivery of an order stands, cancelled items left out, and keeps every shipment in view, even one of an item no delivery holds.
- You can choose which payment methods the checkout offers, for the environment and for each market.
- A new Reverse charge setting, off by default, lets a business buyer whose VAT ID VIES confirms be charged no VAT where your registrations allow it.
- A payment method can be shown only for carts that meet a condition, such as a minimum cart value, a delivery country or a shipping method.
- A tax class can now be taxed at the buyer's billing address or in one fixed country, such as an event's venue, instead of the delivery address.
- Each market can set the order of its payment methods; where it does, the checkout preselects the first one offered.

### Changed

- A market that keeps its own list in the checkout settings now says that it replaces the environment's list as a whole.

## [2026-12-18]

### Changed

- Order emails are now sent in every project with Checkoutr, also where the Mailer app is not installed, and never count against the email quota.

## [2026-12-16]

### Added

- Larry and your own AI assistant can tell you this month's checkout payment volume and how much of it your license includes.

### Fixed

- A signed-in customer who opens a page of their orders past the last one now sees an empty page instead of an error.

## [2026-12-14]

### Added

- Your systems can now follow when an order expires unpaid or when lines are cancelled, and every webhook says which project and environment it belongs to.

### Changed

- Checkout is called Checkoutr again in the Cockpit, on its own pages, in its menu and in Studio.

## [2026-12-11]

### Changed

- Checkout starts with the tax classes Standard rate, Reduced rate and Not taxable, so a product that names none is taxed at the standard rate once Tax Basic has its rates.

## [2026-12-08]

### Added

- Larry and your own AI assistant over MCP can now do in Checkout what you can do on its pages, as you and after you confirm: page through orders, refund, capture and cancel, read and save settings, manage apps and process systems, and erase a buyer's data; a payment link they create is now copied on the order's page instead of being shown in the conversation.

## [2026-12-07]

### Added

- Process systems that receive every webhook type now also get order.authorized when an order's payment is authorised, and apps you install can connect a process system of their own, which the API access page shows as managed by the app.

### Fixed

- Moving between Checkoutr's pages in the menu no longer reloads them, and Checkoutr is listed in the Marketplace, where adding it installs its storefront app and Open leads to its Overview.
