---
title: Notifications
description: The organization's Notifications page. Owners choose the channels that tell the organization's people what happens, the bell, email and a Slack channel shared with Laioutr, and each person can turn email off for themselves.
seo:
  title: Organization notifications | Cockpit
sitemap:
  loc: /cockpit/organisation/notifications
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 0.75
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - apps/cockpit/src/plugins/notifications/README.md
    - apps/cockpit/src/plugins/notifications/manifest.json
    - apps/cockpit/src/plugins/notifications/ui/NotificationSettingsPage.tsx
    - apps/cockpit/src/plugins/notifications/ui/NotificationChannelsCard.tsx
    - apps/cockpit/src/plugins/notifications/ui/MyNotificationsCard.tsx
    - apps/cockpit/src/plugins/mail/business/EmailChannel.ts
    - apps/cockpit/src/plugins/slack/business/SlackChannel.ts
    - apps/cockpit/messages/en.json
  entries:
    - cockpit@2026-10-23#notifications-can-be-sent-by-email-and-to-a-slack-channel-th
---

## Notifications (organization)

The Cockpit tells the people of an organization what happens: a license limit running short, a failed agent run, an import that finished, and announcements from Laioutr. On the **Notifications** page the organization's Owners choose the channels these notifications travel over. What each notification says and who receives it is set by the feature that sends it; nobody configures that per notification.

### Access

Open **Notifications** in the organization's menu, after **Settings** (`/o/{organization-slug}/notifications`). Only **Owners** of the organization see the entry and change the channels.

### Who receives what

Each kind of notification names the roles that receive it, on the organization, the project or the environment it is about. For example, "A limit runs short" goes to the organization's Owners, while "Translatr characters running low" reaches everyone with a role on that project. A person only receives notifications about places they can reach, and never another organization's.

### For every person

The card **For every person** holds the channels that reach each person on their own:

- **Bell**: the bell in the Cockpit's header shows every notification a person may see. It is **Always on** and cannot be turned off.
- **Email**: sent to each person's own address. It is on until an Owner turns it off for the whole organization.

### Each person's own email switch

With the organization's email on, each person can still turn email off for themselves under **My account**, in the **Notifications** card. The bell keeps showing everything they may see. Emails the Cockpit sends say where to turn them off.

### Connect a Slack channel

The **Channels** card connects a Slack channel that receives the organization's notifications once, for everyone. Laioutr's app posts into it, so it works only with a channel the organization shares with Laioutr through Slack Connect.

1. In Slack, share the channel with Laioutr through Slack Connect, then invite the Laioutr Platform app into it with `/invite @Laioutr Platform`.
2. In the Cockpit, press **Add a channel**.
3. Enter a **Name** to tell the channel apart (for example `#shop-alerts`), the **Slack channel ID** (at the bottom of the channel's details in Slack, starting with C or G) and the **Language of its messages**: **English** or **German**.
4. Press **Connect**. The Cockpit posts a code into the channel.
5. Enter it under **Code from the Slack channel** and press **Confirm**. **Send code again** posts a new one if it expired. Until the channel is confirmed, it shows **Not confirmed** and receives nothing.
6. Switch the channel on. A connected channel sends nothing until an Owner switches it on; then it carries every notification the organization's people receive and Laioutr's announcements.

If Slack is listed as "(not available yet)", Laioutr has not set it up on the platform. A channel ID can be connected by one organization only.

### Manage a channel

Each connected channel shows its type, its channel ID and when it last received a message.

- The switch turns it on or off (**Off** while it is off).
- **Send a test message** checks that the channel takes messages.
- **Remove** asks you to confirm; the channel stops receiving notifications at once.

When several sends in a row do not arrive, the channel is marked **Failing** with its last error. Check the channel ID and whether the app is still in the channel, then send a test message.

### Related pages

- [Members](/cockpit/organisation/members)
- [Roles](/cockpit/organisation/roles)
- [Licenses](/cockpit/organisation/licenses)
