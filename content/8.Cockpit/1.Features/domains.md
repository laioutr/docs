---
title: Domains
description: Connect your own domains once per project, see the DNS records each one needs, check every step up to a secure connection, and decide whether a domain delivers the storefront or redirects.
seo:
  title: Domains | Cockpit
sitemap:
  loc: /cockpit/features/domains
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - apps/cockpit/src/plugins/domains/README.md
    - apps/cockpit/src/plugins/domains/manifest.json
    - apps/cockpit/src/plugins/domains/business/domainRoles.ts
    - apps/cockpit/src/plugins/domains/const/displayStatus.ts
    - apps/cockpit/src/plugins/domains/ui/DomainsPage.tsx
    - apps/cockpit/src/plugins/domains/ui/DomainDetailPage.tsx
    - apps/cockpit/src/plugins/domains/ui/ConnectDomainModal.tsx
    - apps/cockpit/messages/en.json
  entries:
    - laioutr@2026-10-27#own-domains-are-connected-on-the-new-domains-page-which-set
    - laioutr@2026-10-28#a-markets-domains-are-chosen-from-the-domains-set-up-on-the
    - laioutr@2026-10-28#the-domains-list-shows-where-a-redirecting-domain-sends-visi
    - laioutr@2026-10-28#domains-set-up-at-the-hosting-show-their-dns-records-and-ape
    - laioutr@2026-11-10#laioutr-cloud-domains-show-their-ownership-record-and-each-
    - cockpit@2026-11-26#a-market-in-draft-on-your-own-domain-is-pointed-out-because
    - cockpit@2026-11-30#the-domains-page-says-what-holds-a-laioutr-cloud-domain-back
---

## Domains

The **Domains** page is where a project's own domains are connected, once per project. For each domain it shows which DNS records to set at the company where the domain is registered, checks every step up to a secure connection, and lists the markets that use it. Which market answers on which domain is then chosen in each market's settings.

Open **Domains** from the **Project** section of the project sidebar, beside **Environments**, or go to [Domains](https://cockpit.laioutr.cloud/o/_/p/_/domains).

### Who may use it

- **Project Manager** and the roles above it (**Developer**, **Owner**) open the page and change domains.
- Your own domains need a plan that includes them. Without one, a domain shows **Not in your plan**, and nothing reaches the hosting until an Owner of the organization adds such a plan on the **Licenses** page.

### The list

The list shows every domain of the project, with **Domain**, **Used in**, **Status** and a filter by **Environment**. Next to your own domains it lists the addresses the project already has: the **Laioutr default** address and the hosting's own address (**Hosting default**), both marked **No DNS setup needed**. A domain that was set up directly at the hosting, not on this page, is marked **set up at the hosting**.

**Used in** names the markets that answer on a domain, or **Redirects to** and the target for a redirecting domain. **Market settings** in the header leads to the markets.

Each status says what happens next. Hover it for the hint.

| Status | What to do |
| --- | --- |
| **Connected** | Nothing. The domain reaches your storefront securely |
| **Set the DNS records** | Add the records shown on the domain at your DNS provider, then check again |
| **DNS records wrong** | A record points elsewhere. Open the domain to see which one to change |
| **Waiting for HTTPS** | The records are right; the certificate takes a few minutes. Check again later |
| **Waiting for ownership proof** | Add the TXT record shown on the domain |
| **Connected when a market picks it** | Laioutr Cloud: pick the domain in a market's settings |
| **Connected when a market uses its target** | Laioutr Cloud: a market must use the domain this one redirects to |
| **Laioutr connects this domain** | The Laioutr team connects it and answers in your reports |
| **Not in your plan** | Add a plan that includes your own domains |
| **Hosting refused** | Open the domain to see why and what to do |
| **No hosting yet** | Connect a hosting to the environment first, under **Hosting › Provider** |
| **Not checked yet** | Open the domain and check it |

### Connect a domain

1. Press **Connect existing domain** and enter the domain, such as `www.example.com`, without `https://` or a path.
2. Choose the **Environment** the domain is for. Its hosting decides which DNS records the domain needs, until a market of another environment uses it.
3. **Connect domain**. The domain's page opens.

The Cockpit adds the domain to the environment's hosting before it shows any DNS record, so following the steps never takes a live site down. Where a record you are about to replace still points to a live site, the page warns that saving it moves that site to Laioutr.

### On Laioutr Cloud

Laioutr Cloud serves many customers, so it connects a domain only once you have proven it is yours. The steps come in this order, and the dialog and the domain's page say which one is next:

1. **Prove the domain is yours.** Add the TXT record the page shows, named as your provider asks for it (such as `_laioutr-verify.www`), and press **Check the TXT record**.
2. **Add a path.** Under **Paths & languages** on the domain's page, add the path it answers on (the root, or a path such as `/de`) and the language each path serves, then **Save paths**.
3. **Pick it in a market.** In a market's settings, tick the domain and path and save. Laioutr Cloud connects the domain when the market is saved.
4. **Set the DNS records.** The domain's page now shows them. First come the records that only verify the domain (**Prepare your domain**); they change nothing for your live site. Then, once the domain is verified, the record that moves your visitors (**Go live**).

Set the records within 7 days. After that the domain is dropped and its page offers **Connect again**.

### What a domain does

Under **What the domain does**, choose its **Role**:

- **Delivers the storefront**: the domain serves your storefront.
- **Redirects to another domain**: visitors are sent to another domain of the project that delivers the storefront. Choose it under **Redirect to**, then **Save role**.

On Laioutr Cloud a root domain such as `example.com` cannot deliver the storefront; it only redirects, to a subdomain such as `www.example.com`. When you connect a root domain there, the dialog offers **Connect www.example.com instead**, or to connect both and let the root redirect to the `www` domain. Each domain needs a TXT record of its own. For a root domain the page asks for an A and an AAAA record pointing to Laioutr's redirect.

A domain a market answers on keeps delivering the storefront: take it out of the markets first. A domain another domain redirects to also keeps delivering, so redirects never chain. A hosting that cannot redirect offers only the storefront role.

### DNS records and checks

The **DNS records** section lists each record with its **Type**, **Name**, **Current value**, the value to **Set to** and whether it was **Found**. **Copy** copies a value. The name `@` stands for the domain itself; some providers want the full name instead. A record to delete, such as an old address that still sends part of your visitors to the previous server, is named as such. If your DNS is at Cloudflare and a record is proxied, the page asks you to switch it to "DNS only".

**Check now** (later **Check again**) runs the checks: the domain is on the hosting, the DNS records point to it, the domain answers over HTTPS, and the secure connection (TLS) works. Each failing step is named with its reason. DNS changes can take from a few minutes up to 48 hours.

### Used in markets

The domain's page lists the markets that use it under **Used in markets**. Markets are set per environment in their own settings; **Assign in markets** leads there. When a market on the domain is in Draft, the page says that search engines do not index it on this domain until you set it Active. An address no market uses shows the project's default market.

### Change or remove a domain

**Domain settings** in the domain's header holds:

- **Change environment**: check the domain against another environment's hosting. Not possible while a market uses the domain.
- **Remove domain**: takes the domain out of the project. A domain a market still uses must be removed from the market first. Its DNS records at your provider stay unchanged; delete them there if you no longer need them.

A domain set up directly at the hosting cannot be removed here.

### Limits

- A project connects up to 100 domains, each with up to 50 paths.
- Connecting a domain automatically with your DNS provider is not available: you set the records at your provider yourself.

### Related pages

- [Markets](/cockpit/features/markets)
- [Environments](/cockpit/features/environments)
- [Laioutr Cloud](/hosting/laioutr-cloud)
