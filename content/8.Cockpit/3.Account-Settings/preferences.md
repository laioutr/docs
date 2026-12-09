---
title: Preferences
description: Your name, picture, Cockpit language and time zone on My account, and the light or dark theme.
seo:
  title: Account preferences | Cockpit
sitemap:
  loc: /cockpit/account/preferences
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 0.7
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - apps/cockpit/src/features/account/profile/ui/AccountSettings.tsx
    - apps/cockpit/src/features/account/profile/OrganizationAccountPage.tsx
    - apps/cockpit/src/features/account/profile/AccountPage.tsx
    - apps/cockpit/src/components/sidebars/SideBarOrganization.tsx
    - apps/cockpit/src/lib/user/const/avatar.ts
    - apps/cockpit/src/plugins/appearance/ui/ColorModeToggle.tsx
    - apps/cockpit/src/plugins/appearance/manifest.json
    - apps/cockpit/messages/en.json
  entries:
    - cockpit@2026-10-22#my-account-now-opens-inside-your-organization-and-roles-sit
    - cockpit@2026-10-22#you-can-upload-your-own-picture-on-my-account-it-shows-wher
    - cockpit@2026-10-24#the-language-chosen-on-my-account-now-stays-when-moving-to-o

---

## Preferences

Account preferences apply to **your user**, not to a single storefront project: they are the same in every organization you belong to. Open **My account** at the bottom of the sidebar; it opens inside the organization you are working in. An account that does not belong to an organization yet finds the same settings under **Account** → **Preferences** in the sidebar.

### Language

The **Language** section lets you choose the **Cockpit UI locale**. After you change it, menus, dialogs, and built-in copy use the selected language where translations exist. The language stays when you move to other pages.

### Time zone

Times in the Cockpit — deployments, an environment's history, reports, the audit log — are shown in **your own time zone**, the one your browser runs in. Nothing needs to be set for that: the Cockpit picks the zone up on your first visit.

Under **Time zone** you can switch to **UTC** instead. This helps when your team works across time zones, or when you compare Cockpit times with logs from other systems that use UTC. Switch back to **Your time zone** at any time.

The choice is kept **in the browser you made it in**. On another browser or device, times start in that browser's own time zone until you choose UTC there too.

### Profile information

The **Profile Information** card holds your picture and your name.

- **Picture**: **Upload picture** adds a PNG, JPEG or WebP image of at most 100 KB. It shows wherever the Cockpit shows you: members, Studio, content and deployments. **Replace** swaps it and **Remove** deletes it. Without a picture, the Cockpit shows a generated avatar.
- **First Name** and **Last Name** are both required. **Save** stores them; your sign-in email address is shown beside the button.

### Light and dark theme

The theme is not set on **My account**. Use the moon or sun button in the Cockpit header (**Switch to dark mode** / **Switch to light mode**) to switch between the light and the dark theme. Studio's top bar has the same switch. The choice is kept in the browser you made it in.

### More on My account

The same page also holds:

- **Change E-Mail** and **Change Password** (see [Security](/cockpit/account/security)).
- **npm registry sessions**: the sessions created when you log in to the Laioutr npm registry from a terminal. **Revoke** ends one you no longer use.
- **Notifications**: whether you receive notification emails (see [Notifications](/cockpit/account/notifications)).
- **Larry Copilot usage**: where you and your organization stand against the free allowance of Larry Copilot.
- **Log Out** at the top of the page.
