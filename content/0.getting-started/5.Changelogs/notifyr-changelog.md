---
title: Notifyr Changelog
description: Changelog for Notifyr, following Keep a Changelog.
seo:
  title: Notifyr Changelog
  description: Changelog for Notifyr, following Keep a Changelog.
sitemap:
  loc: /getting-started/changelogs/notifyr-changelog
  lastmod: 2026-12-29
  changefreq: weekly
  priority: 1.0

---

All notable changes to **Notifyr** are documented here, following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2026-12-29]

### Changed

- **Breaking:** Your app now sends a Firebase App Check token whenever it registers a device to keep, so nobody else can register devices with your public app key; removing a device still works without one.

### Fixed

- An environment without an app key now says that Laioutr issues one within the hour once Notifyr is installed in that environment.
- Checkout's order emails now appear among Notifyr's default templates, ready to be sent through Notifyr.
- The Devices card on Notifyr's Settings page shows the environment's app key with Copy and Replace to whoever may use API access.

## [2026-12-28]

### Added

- Your app can now register its devices with Notifyr, using an app key you copy and replace on the Notifyr page, so campaigns reach those devices.

## [2026-12-16]

### Added

- Channels has a Push page where your agency connects your app's Firebase project by giving an account of its own one role, with no key to hand over, and sets a test topic for staging.

## [2026-11-04]

### Added

- Notifyr sends forms and withdrawals by email and logs every message in one place.
