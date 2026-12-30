---
title: Consentr
description: Show a consent banner on your storefront with Consentr. Buy it in a size, install its app, then set the banner's texts, layout and colours per domain, preview them and publish them to your shop.
seo:
  title: Consentr | Cockpit
sitemap:
  loc: /cockpit/features/consentr
  lastmod: 2026-12-30
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-30
  commit: 01cfd7f35a4c
  sources:
    - apps/cockpit/src/plugins/consentr/README.md
    - apps/cockpit/src/plugins/consentr/manifest.json
    - packages/app-consentr/laioutr.manifest.json
    - packages/app-consentr/CHANGELOG.md
    - apps/consentr-api/admin/src/messages/en.json
    - apps/consentr-api/src/plugins/banner/README.md
  entries:
    - consentr@2026-12-22#consentr-can-be-bought-for-a-project-in-the-sizes-xs-s-m-and
    - consentr@2026-12-23#consentrs-banner-page-lets-you-set-the-consent-banners-texts
---

## Consentr

Before a storefront sets analytics or marketing cookies, its visitors decide whether they may. **Consentr** shows them the consent banner and passes their choice to the storefront's consent purposes, so tracking and third-party services run only where the visitor agreed. The banner appears for each market in the language of the page.

## Get Consentr

Consentr needs two things in a project:

- **A Consentr licence** for the project, bought in the [Marketplace](/cockpit/features/marketplace) in one of four sizes.
- **The app `@laioutr-app/consentr`**, installed in each environment that should show the banner, through [Package Management](/cockpit/features/package-management). The app has no settings: every deployment carries the banners of production's markets, and an environment that is not production shows the banner of the same market in production.

| Size | Domains with a consent banner | Banner impressions per month |
| --- | --- | --- |
| XS | 1 | 50,000 |
| S | 1 | 200,000 |
| M | 3 | 1,000,000 |
| L | 10 | 5,000,000 |

Consentr makes one domain for each hostname of production's markets. Both figures are counted per project, the impressions per calendar month. Past a size nothing stops: the banner keeps showing, and the organization's Owners are told when the project nears and reaches what its size includes, with the next size that includes more.

A deployment of an environment with the app needs Consentr's banners. When Consentr cannot give them, the deployment is refused with the reason, for example that the project has no Consentr licence or that Consentr is still being set up for it. Deploy again a few minutes later, or remove the app.

## The Banner page

Open the project sidebar under **Consentr**, then **Banner**, or go to [Banner](https://cockpit.laioutr.cloud/o/_/p/_/appadmin/consentr). The page shows one domain's banner at a time: choose it under **Domain**. A project with no domain yet says so; Consentr sets up a banner for each domain once production is deployed.

- **Texts**: what the banner says, in each language of the domain: **Headline**, **Text**, **Accept button**, **Reject button** and **Settings link**, and the addresses of your **Privacy policy** and **Imprint**, each an https address or empty. Texts are plain text. A language the banner cannot hold texts for says so, and the banner shows one of its other languages there.
- **Layout**: **Bar** along the bottom of the page, **Box** in the middle or **Corner** in a bottom corner. **Reject next to Accept** puts both buttons side by side; without it, visitors reject in the settings. **Wait for a choice first** keeps visitors from using the page until they choose.
- **Colours**: **Background**, **Text**, **Button** and **Quiet button**; the banner's other colours follow from them. **From the storefront's tokens** takes the background, the text and the primary colour of the storefront's design.
- **Preview**: the banner as your changes draw it, on **Desktop** or **Phone**. The shop shows it only once it is published.

**Save and publish** asks you to confirm, then publishes the domain's banner. Visitors see it within about a minute, or within 15 minutes when the page says so. **Discard** goes back to what is published. Opening another domain with changes that are not published asks before it drops them. The page says when the banner was last published and by whom. When someone else published the same banner after you opened it, your publish is refused: reload to see their change.

**Copy to other domains** publishes this domain's banner, as it is published, to the domains you choose: its layout, its colours, and its texts in the languages they share. Their own banners are replaced, which the dialog asks you to confirm. Publish or discard your changes first.

Every publish and copy is recorded in the audit log as **Banner published** or **Banner copied to other domains**.

## Who can do what

Everyone with access to the project as a Content Manager or above opens the Banner page, changes the banner and publishes it. The colours **From the storefront's tokens** also need a role that reaches the storefront's design; otherwise the page says so.

## Related pages

- [Marketplace](/cockpit/features/marketplace)
- [Package Management](/cockpit/features/package-management)
- [Consentr product description](/offering/products/consentr)
