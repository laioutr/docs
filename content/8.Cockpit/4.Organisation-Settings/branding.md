---
title: Branding
description: The organization's Branding page. Owners set a brand color that replaces the Laioutr purple in the Cockpit and in Studio, and upload a logo for the sidebar, the organization switcher and emails to members.
seo:
  title: Organization branding | Cockpit
sitemap:
  loc: /cockpit/organisation/branding
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 0.75
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - apps/cockpit/src/plugins/orgbrand/README.md
    - apps/cockpit/src/plugins/orgbrand/manifest.json
    - apps/cockpit/src/plugins/orgbrand/ui/BrandingPage.tsx
    - apps/cockpit/src/plugins/orgbrand/ui/BrandingNavEntry.tsx
    - apps/cockpit/src/components/branding/BrandColorPicker.tsx
    - apps/cockpit/src/lib/email/business/template-mailer.ts
    - apps/cockpit/messages/en.json
  entries:
    - cockpit@2026-10-20#every-organization-can-choose-its-own-brand-color-for-the-co
    - cockpit@2026-10-22#organizations-can-upload-their-own-logo-for-the-sidebar-the
    - cockpit@2026-10-23#branding-offers-a-custom-color-and-previews-it-as-the-cockpi
---

## Branding (organization)

On the **Branding** page an organization gives the Cockpit its own look: a brand color in place of the Laioutr purple, and its own logo. Both apply to everyone in the organization, including members who work in a single project.

### Access

Open **Branding** in the organization's menu, right after **Members & Roles** (`/o/{organization-slug}/orgbrand`). Every member of the organization sees the page. Only **Owners** change the logo or the color; everyone else reads "An Owner of this organization changes its branding."

### Logo

Under **Logo**, **Upload logo** adds the organization's logo. Once one is set, **Replace** swaps it and **Remove** takes it away. The file must be PNG, JPEG or WebP and at most 100 KB; a larger file is refused with a message. An SVG file is not accepted.

The logo appears:

- in the header of the organization's sidebar, in place of the first letter of its name,
- in the organization switcher,
- at the top of the emails the organization's members receive.

Invitations are the exception: an invitation to join the organization keeps the Cockpit's logo, or a White Label partner's for its client organizations, because its reader is not a member yet.

The logo is saved as soon as you upload or remove it.

### Brand color

The **Brand color** replaces the Laioutr purple wherever the Cockpit and Studio use it: buttons, active navigation, tiles and highlights.

- Pick one of the preset swatches, or **A color of your own** to choose any color.
- Type a value in **Hex value** as `#rrggbb`. A value in another form shows "Enter a color as #rrggbb."
- **Reset to standard** goes back to the Laioutr purple, marked **Laioutr purple (default)**.

Press **Save** to apply the color. It applies to everyone in the organization.

### Preview

The **Preview** beside the form shows the organization's name with its logo, a primary button, a product chip and the active navigation in the chosen color, before you save it.

### If a partner brands your organization

When a White Label partner brands its client organizations, the organization's own color and logo win inside the organization. Everything else the partner sets, such as its support address or own domain, stays the partner's.

### Related pages

- [Members](/cockpit/organisation/members)
- [General settings](/cockpit/organisation/general-settings)
