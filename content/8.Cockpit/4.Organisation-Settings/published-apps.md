---
title: Published apps
description: The apps your organization publishes with admin pages in the Cockpit, their addresses, their audit secrets, and granting them to the clients you work for as a partner.
seo:
  title: Published apps | Cockpit
sitemap:
  loc: /cockpit/organisation/published-apps
  lastmod: 2026-12-01
  changefreq: monthly
  priority: 0.75
---

## Published apps (organization)

**Published apps** (`/o/{organization-slug}/appadmin/published`) lists the apps your organization publishes with their own [admin pages in the Cockpit](/apps/app-development/admin-pages). Owners and Developers of the organization see it.

At the top, the page says whether Laioutr approved your organization as an app publisher. Until it does, your apps' admin pages open nowhere: ask Laioutr, which approves partners it has an agreement with.

### For each app

| | What it is |
| --- | --- |
| Latest version | The version your package's `latest` tag points at: its manifest decides the pages |
| Admin address | The `admin.url` of that version, where your pages and their API answer |
| Audit address | Where your backend posts the audit events of what people did on your pages |
| Delivery secret | The secret your backend signs those events with. **Show secret** reveals it, and each read is recorded |

**Rotate secret** makes a new secret current at once. The one before is still accepted for a day, so put the new one into your backend within that day. After it, events signed with the old one are refused.

An app can also be marked:

- **Blocked by Laioutr**: its pages, sessions and audit events stop in every project.
- **Refused: passes for a Laioutr product**: its name or a menu entry reads as one of Laioutr's products or as Laioutr itself, so its pages open nowhere. Publish it under a name of its own.
- **Audit namespace taken**: another app's package name gives the same audit namespace and was published first, so this app's events are refused. Publish it under a package name of its own.

### Your clients

A partner in Laioutr's partner programme grants its own apps to the client organizations it works for. **Grant** asks first, then the client finds the app in **Package Management**, and its admin pages open in the projects that install it under your organization's name. **Withdraw** stops its pages in the client's projects: what is installed stays, but the next build can no longer read the app. Both are recorded in the audit log.

Only the client organizations linked to your organization in the partner programme are listed.
