---
title: Notifications
description: The notification bell in the Cockpit header and the email switch on My account that you set for yourself.
seo:
  title: Account notifications | Cockpit
sitemap:
  loc: /cockpit/account/notifications
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 0.7
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - apps/cockpit/src/plugins/notifications/README.md
    - apps/cockpit/src/plugins/notifications/manifest.json
    - apps/cockpit/src/plugins/notifications/ui/MyNotificationsCard.tsx
    - apps/cockpit/src/plugins/notifications/ui/NotificationBell.tsx
    - apps/cockpit/src/plugins/notifications/business/NotificationPreferences.ts
    - apps/cockpit/src/plugins/mail/business/EmailChannel.ts
    - apps/cockpit/src/features/account/profile/NotificationsRouteLayout.tsx
    - apps/cockpit/messages/en.json
  entries:
    - cockpit@2026-10-23#notifications-can-be-sent-by-email-and-to-a-slack-channel-th

---

## Notifications

The Cockpit tells you about things that concern you in two ways: the **bell** in the header, and **email**. What you receive depends on your role: each kind of notification goes to the roles it concerns, for example a notice about a project to the people with access to that project. You never receive notifications of another organization.

### The bell

The bell in the Cockpit header lists what concerns you, newest first, and shows how many items you have not read yet. It holds announcements Laioutr makes to everyone, notices from the products you use, and answers to reports you sent.

- Opening an item marks it as read.
- **Mark all as read** clears the count.
- When there is nothing new, the bell says so.

The bell is always on. You cannot turn it off, and it always shows everything you may see.

### Email

Notifications also reach you by email, in your Cockpit language, at your confirmed email address. Email is on unless you turn it off.

To turn email off for yourself:

1. Open **My account** at the bottom of the sidebar.
2. In the **Notifications** card, switch **Email** off.

The Cockpit confirms that your choice is saved. Switch **Email** on again at any time. With email off you receive no notification emails, while the bell keeps showing everything.

Your choice applies only to you. Your organization's Owners decide which channels send at all: if they turn email off for the organization, nobody in it receives notification emails, whatever their own switch says. Owners can also connect a Slack channel that receives the organization's notifications.

The organization's channels are described under [Notifications](/cockpit/organisation/notifications) in the organization settings.
