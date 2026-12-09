---
title: Members
description: Invite users with one role each, see each member's role and projects, send an invitation again, open a member profile, remove members, and leave the organization.
seo:
  title: Organization members | Cockpit
sitemap:
  loc: /cockpit/organisation/members
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 0.75
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - apps/cockpit/src/plugins/members/README.md
    - apps/cockpit/src/plugins/members/ui/MembersPage.tsx
    - apps/cockpit/src/plugins/members/ui/InviteMembersDialog.tsx
    - apps/cockpit/src/features/organization/members/ui/useInviteMembers.ts
    - apps/cockpit/src/lib/organization/const/organizationPages.ts
    - apps/cockpit/src/lib/organization/manifest.json
    - apps/cockpit/messages/en.json
  entries:
    - cockpit@2026-12-04#members--roles-has-a-send-invitation-again-button-for-peopl
    - cockpit@2026-10-22#my-account-now-opens-inside-your-organization-and-roles-sit
    - cockpit@2026-10-14#the-members--roles-page-shows-each-members-role-and-projec
    - cockpit@2026-10-07#members-are-invited-and-changed-with-one-role-each-chosen-f
    - cockpit@2026-09-30#the-member-list-shows-each-members-own-roles-and-where-they
---

## Members (organization)

**Members & Roles** in the organization's menu (`/o/{organization-slug}/members`) lists everyone in the organization: active members and **invited** people who have not accepted yet. Every member with a role on the organization can open it. The page has two tabs: **Members** and, for Owners, **Roles** with the organization's [custom roles](/cockpit/organisation/roles).

### Toolbar

- **Invite members** (in the header, for Owners) opens a dialog to invite people by **email**. You can enter several addresses at once, separated by commas or spaces; the dialog says how many invitations go out and names an address that is not an email address. You choose **one role** for the invitation, from the roles you may give. **Send invitation** sends the invitations and the list refreshes.
- **Filter by name or email** narrows the list as you type.
- **Leave organization** asks you to confirm, then removes **you** from the organization. You lose access to its projects; an Owner can invite you again. The last member or the only Owner cannot leave.

### Member rows

The table has three columns:

- **Member**: avatar, display name (or email if no name) and email. The name opens the member's profile (`/o/{org}/user/{userId}`).
- **Role**: the member's role, any custom roles they hold, and an **Invited** tag while the invitation is not accepted.
- **Projects**: **All projects** for a member whose role covers the whole organization. For Owners, the projects and environments a member reaches when they work only in single projects.

### Send an invitation again

For a person who was invited but has not accepted, Owners see **Send invitation again** beside the row's menu. It sends a fresh link and keeps the role the person was invited with. This helps when a company mail filter opened the first link before the person did. If the person changed in the meantime, for example was removed or holds another role, nothing is sent and the list shows them as they are now.

### Row menu

- **View member** opens the same member profile.
- **Remove from the organization** (for Owners) asks you to confirm. The member loses access to the organization and its projects.
