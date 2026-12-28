---
title: Markets
description: Define storefront markets with name, currency, flag, domains, and default language routing in the Cockpit project settings.
seo:
  title: Markets | Cockpit
sitemap:
  loc: /cockpit/features/markets
  lastmod: 2026-12-28
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-28
  commit: 0332cbccde4e
  sources:
    - apps/cockpit/src/features/project/markets/MarketsOverviewPage.tsx
    - apps/cockpit/src/features/project/markets/MarketSettingsPage.tsx
    - apps/cockpit/src/features/project/markets/ui/MarketDomainsEditor.tsx
    - apps/cockpit/src/plugins/domains/ui/MarketDomainsPicker.tsx
    - apps/cockpit/src/plugins/domains/README.md
    - apps/cockpit/src/plugins/environments/event/MoveMarketsToTenantAddress.ts
    - apps/cockpit/src/features/project/markets/hooks/useDeleteMarket.tsx
    - apps/cockpit/src/lib/hosting/business/DeployWaits.ts
  entries:
    - cockpit@2026-11-26#a-language-a-market-still-needs-cant-be-deleted-and-deleti
    - cockpit@2026-11-26#a-market-in-draft-on-your-own-domain-is-pointed-out-because
    - cockpit@2026-11-26#after-you-change-markets-or-languages-the-page-says-the-cha
    - cockpit@2026-11-26#when-production-moves-to-laioutr-cloud-its-markets-move-fro
    - laioutr@2026-10-28#a-markets-domains-are-chosen-from-the-domains-set-up-on-the
    - laioutr@2026-11-04#markets-on-laioutr-cloud-can-now-choose-the-projects-cloud
    - laioutr@2026-11-06#on-laioutr-cloud-every-market-can-choose-the-projects-clou
    - cockpit@2026-12-23#everyone-on-a-project-now-sees-when-a-change-to-markets-or-l

---

## Markets

**Markets** group how your storefront is exposed for a region or segment: **name**, **currency**, **visual flag**, and the **domains** (URLs) that visitors use, each mapped to a **language** you maintain under **Translations**. Open **Markets** from the project sidebar under **Settings**. Markets belong to the environment you have open: each environment keeps its own.

Adding, changing and deleting markets, and choosing the default market, needs the Project Manager role or higher. A role that may only look at markets sees each market's page read-only, with a note that the role does not include changing it.

### Overview

The markets page lists every market in a table with the columns **Market**, **Domain**, **Language**, **Currency** and **Status**. The **Market** column shows the market's flag, name and slug; the project's default market comes first and carries a **Default market** badge. **Status** reads **Active** or **Draft**. A market without a domain shows **No domain yet**. The row menu offers **Settings** and **Delete** (see [Deleting a market](#deleting-a-market)).

If you have no markets yet, an **empty state** explains how to get started and offers **Add market**.

### Default market

Below the list, **Default market** picks which market the storefront treats as primary. It decides:

- the `x-default` hreflang, which tells search engines where to send visitors whose language you don't publish;
- the primary URL of every page, the one that isn't an alias;
- what visitors get when they reach a hostname you haven't assigned to any market;
- which market Studio opens on.

Only **active** markets can be chosen. Leaving it unset (**No default market chosen**) falls back to whichever active market happens to sort first, and the page names that market so you can see what you're getting. Set it explicitly on any project with more than one market. Otherwise `x-default` can end up pointing at a market that isn't your main one.

### Market status

Every market is either **Active** or **Draft**, set under **General settings**.

**Draft** means configured but not launched. The market's own domain still works, so you can open it and check the market before go-live, but:

- nothing on the storefront links to it: it stays out of market switchers, hreflang alternates, and `x-default`;
- its pages are served with `noindex, nofollow`, so search engines don't index them.

New markets are created as **Draft**. Set a market to **Active** once its domains and languages are right and you want visitors on it.

The current default market cannot be set to Draft. Assign another default market first.

On production, the markets page warns when a market in **Draft** answers on one of your own domains, because search engines don't index it until you set it **Active**.

::callout{type="info"}
Draft is not the same as the **not deployed yet** warning in Studio's market switcher. Not-deployed means the market exists in Cockpit but isn't in the deployed build. Draft means it is deployed and reachable, just not launched.
::

### Creating a market

**Add market** opens the **Create a market** dialog, where you set up the basics before saving:

- **General settings**
  - **Name** — required; used as the display name and drives the market’s **slug** when created.
  - **Currency** — choose from a searchable list (name and code).
  - **Status**: either **Active** or **Draft**; new markets default to **Draft** (see [Market status](#market-status)).
  - **Market Image**: an optional **Icon** picker with country flags and a **Global** option. The Cockpit uses it only to make markets easy to recognize.
- **Domains**: the domains and paths the market answers on (see [Choosing a market's domains](#choosing-a-markets-domains)).

**Save & Create** creates the market and returns you to the list.

### Choosing a market's domains

A market's domains are chosen from the domains set up on the project's **Domains** page. The **Domains** card lists each domain with its paths, shown as the address and its language (for example `example.com/de · German`). Tick an entry to add it to the market and untick it to remove it. Paths and their languages are set on the domain itself, not in the market; **Manage domains** opens the **Domains** page.

- Each domain and path belongs to one market of the environment. An entry another market uses shows **Used by the market** with that market's name and cannot be ticked.
- An entry whose language the environment does not have yet is shown but cannot be ticked. Add the language under **Translations** first.
- A domain that is not connected yet, connected for another environment, or has no path yet is listed with a link to finish it on the **Domains** page.
- Before you save, the card lists what saving adds and what it removes.
- **Primary domain** picks the market's main domain. A domain becomes eligible as primary once it is saved in the market and connected.

On Laioutr Cloud, a domain is connected when a market that picks it is saved, and a domain you take out of every market stays connected until you remove it on the **Domains** page. The card also offers the project's own Cloud address. Only one market can use it, so every further market needs a domain of its own. When production moves to Laioutr Cloud, its markets move from the generated Laioutr address to the Cloud address by themselves.

If your role does not include the **Domains** page, the **Domains** card shows rows instead: enter a host, optionally with a path (`shop.example.com` or `shop.example.com/path`), and pick the **language** for it from the languages you added under **Translations**. **Add domain** adds a row, and the row menu deletes one (the last row cannot be deleted). The same domain can appear only once per market.

### Editing a market

Open a market via its name, flag, or **Settings**. The detail view shows:

- A **Markets** link back to the list.
- The market **title** and **Delete market** (with the same confirmation as deleting from the list).
- **General Settings** card: same fields as creation (name, currency, status, flag).
- **Domains** card: the market's domains, chosen as described in [Choosing a market's domains](#choosing-a-markets-domains). In the rows view, the row menu's **Default language** marks a saved domain as the market's default.
- **Save changes** / **Cancel** at the bottom.

If you rename the market, the **slug** may update; when it does, Cockpit can **redirect** you to the URL that matches the new slug.

### Hints on the page

The market editor may remind you to add **missing languages** in **Translations** so every domain can be assigned a language. A **documentation** link in the footer points to further reading outside the Cockpit.

Markets are part of the environment's build. While a saved change to a market, the default market or a [language](/cockpit/features/translations) waits for a deployment, the market pages say that it takes effect with the next deploy of the environment, and offer **Deploy** if your role may deploy it. Everyone who can open these pages sees the notice, whoever saved the change.

The notice goes once a deployment that carries the change is under way. It comes back if that deployment fails, or if you go back to a deployment from before the change. An environment last deployed before the end of December 2026 may show it only to the person who saved the change, until its next deployment.

### Deleting a market

**Delete** in the row menu, or **Delete market** on the market's page, asks for confirmation first. Deleting cannot be undone. When the market answers on your own domains, the confirmation names them: they stay connected and keep answering, and after the next deploy they show the default market, until another market uses them or you remove them on the **Domains** page.

### How this connects to Studio

**Studio** uses your **markets** and their **languages** for the market/language switcher in the top bar, and opens on the **default market**. Draft markets stay listed and editable there, since you configure a market before launching it, and are marked **Draft**. Getting markets and domains right ensures editors preview the storefront in the correct **locale and URL context**.
