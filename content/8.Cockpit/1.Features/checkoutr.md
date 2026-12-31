---
title: Checkoutr
description: Work with Checkoutr in the Cockpit. Follow orders and refund, capture or cancel them, see payment and shipping methods per market, set up the checkout per environment and market, and connect process systems.
seo:
  title: Checkoutr | Cockpit
sitemap:
  loc: /cockpit/features/checkoutr
  lastmod: 2026-12-31
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-31
  commit: aa9ae6b3fa7e
  sources:
    - apps/checkoutr-api/admin/src/features/orders/ShippingGroupsCard.tsx
    - apps/checkoutr-api/src/plugins/shipping/manifest.json
    - apps/checkoutr-api/admin/src/features/orders/totalExplanation.ts
    - apps/checkoutr-api/src/plugins/orders/business/orderRows.ts
    - apps/checkoutr-api/admin/src/features/shared/typedMoney.ts
    - apps/checkoutr-api/admin/src/features/overview/OverviewPage.tsx
    - apps/checkoutr-api/src/plugins/remote-sources/README.md
    - apps/checkoutr-api/admin/src/messages/en.json
  entries:
    - checkoutr@2026-12-08#larry-and-your-own-ai-assistant-over-mcp-can-now-do-in-check
    - checkoutr@2026-12-07#process-systems-that-receive-every-webhook-type-now-also-get
    - checkoutr@2026-12-07#moving-between-checkoutrs-pages-in-the-menu-no-longer-reloa
    - checkoutr@2026-12-11#checkout-starts-with-the-tax-classes-standard-rate-reduced-r
    - checkoutr@2026-12-14#checkout-is-called-checkoutr-again-in-the-cockpit-on-its-own
    - checkoutr@2026-12-14#your-systems-can-now-follow-when-an-order-expires-unpaid-or
    - checkoutr@2026-12-24#process-systems-can-report-returns-and-the-invoices-and-cred
    - checkoutr@2026-12-24#when-you-issue-a-token-for-a-process-system-you-can-start-fr
    - checkoutr@2026-12-23#you-can-choose-which-payment-methods-the-checkout-offers-for
    - checkoutr@2026-12-23#each-market-can-set-the-order-of-its-payment-methods-where-i
    - checkoutr@2026-12-23#a-payment-method-can-be-shown-only-for-carts-that-meet-a-con
    - checkoutr@2026-12-23#a-tax-class-can-now-be-taxed-at-the-buyers-billing-address-o
    - checkoutr@2026-12-23#a-market-that-keeps-its-own-list-in-the-checkout-settings-no
    - checkoutr@2026-12-28#a-process-systems-token-stops-working-once-the-person-who-is
    - checkoutr@2026-12-28#larry-and-other-agents-see-whether-a-return-has-a-reason-but
    - checkoutr@2026-12-28#only-an-owner-can-give-a-process-systems-token-a-scope-that
    - checkoutr@2026-12-30#a-shop-under-the-eu-threshold-for-sales-to-consumers-in-othe
    - checkoutr@2026-12-30#checkoutr-can-compare-every-order-with-your-process-systems
    - checkoutr@2026-12-30#find-an-order-on-the-orders-page-by-its-number-or-the-buyers
    - checkoutr@2026-12-30#explain-this-total-on-an-order-shows-each-step-from-its-line
    - checkoutr@2026-12-30#open-steps-of-the-checkoutr-setup-now-lead-to-the-page-where
    - checkoutr@2026-12-30#an-environment-with-no-order-yet-says-so-on-the-orders-page
    - checkoutr@2026-12-24#an-orders-shipping-groups-show-where-each-delivery-goes-and
    - checkoutr@2026-12-24#buyers-can-send-some-units-of-a-line-to-up-to-four-further-a
    - checkoutr@2026-12-31#the-orders-list-filters-by-fulfilled-orders-and-an-environme
    - checkoutr@2026-12-31#the-overview-of-an-environment-without-checkoutr-now-says-th
---

## Checkoutr

**Checkoutr** is the project's own checkout. In the Cockpit you follow its orders, act on them, see which payment and shipping methods each market offers, and set the checkout up. What Checkoutr is and what it does for buyers is described on the [Checkoutr product page](/offering/products/checkout).

Open Checkoutr in the project sidebar under **Checkoutr**, or go to [Checkoutr](https://cockpit.laioutr.cloud/o/_/p/_/appadmin/checkoutr). Its pages are **Overview**, **Orders**, **Payments**, **Shipping and tax**, **Apps**, **API and agents**, **API access**, **Buyer data**, **Settings** and **Health**.

Every page shows the environment you chose in the Cockpit's menu. To look at another environment, switch it there. An environment appears once the Checkoutr app is installed in it and the project's license includes Checkoutr; until then the page says it is not shown here.

### Who may do what

| Who | What they can do |
| --- | --- |
| Content Manager and above | See the checkout: every page except **API access** and **Buyer data** |
| Project Manager and above | Also refund, capture, cancel, create payment links and change the settings |
| Developer and above | Also open **API access**: add process systems, issue API tokens that only read, revoke tokens and set webhooks |
| Owner | Also issue API tokens that write, move money or read buyers' personal data, connect payment apps, and export or erase a buyer's data |

### Get Checkoutr

Add Checkoutr to a project in the Marketplace. Adding it installs its storefront app, and **Open** leads to its **Overview**. The next deployment connects the storefront to Checkoutr; nobody types a key or an address. Then set up the environment's markets (see [Markets](/cockpit/features/markets)), shipping, tax and at least one payment method.

### Overview

**Overview** says whether the checkout of this environment is ready and what needs you:

- **Setup** checks that the storefront is connected, that every market has a shipping method, that a payment app is installed and connected, that at least one payment method is ready, that a tax source is set, and whether a process system is connected. Each open step has **Set up**, which leads to the page where you finish it: **Apps** for the payment app, **Payments** for the payment methods, **Shipping and tax** for the shipping methods, **Settings** for the tax source and **API access** for a process system. A process system is optional: without one, orders are kept in Checkoutr. A storefront that is not connected yet is connected in the Cockpit: install the Checkoutr app on the environment and deploy it.
- **Needs attention** lists partially paid orders, payment methods that are not ready, authorized payments close to their capture deadline, events a receiving system did not take, and paid orders the process system has not acknowledged.
- Tiles show **Orders today**, the **Completion rate** from cart to order, **Open payments** and **Not acknowledged**.
- **Latest orders**, a **Checkout funnel** over the last days, and the **Connections** to payment apps, tax sources and discounts.

An environment Checkoutr is not connected to yet shows only that: the notice says that this environment is not connected yet, and that Checkoutr appears once its app is installed in this environment and the project's license includes Checkoutr. Setup, figures and orders appear after that.

Payments in production are live; every other environment takes test payments only.

### Orders

**Orders** lists every order of the environment with its **Payment**, **Fulfilment** and **Process system** state. Filter by **All**, **Pending payment**, **Paid**, **Not acknowledged**, **Partially fulfilled**, **Fulfilled**, **Expired**, **Partially paid** or **Cancelled**. An environment without any order yet says so. **Partially fulfilled** and **Fulfilled** go by what was shipped, so a paid order that shipped is listed under them and still under **Paid**.

To find an order, type its number or the buyer's email into the search and press **Search**. A text with an `@` is read as an email, compared without regard to case, and lists that buyer's orders in this environment, newest first; any other text finds the order with exactly that number. The search looks only within the filter you chose. A buyer with very many orders may not be listed whole, and the page says so: search by the order's number to find one for certain. **Clear** goes back to the list.

**Export** writes the newest orders under the filter, at most 5,000, into a CSV file with each buyer's name, after you confirm. The export is recorded in the audit log.

An order's page shows its lines and totals, the buyer and addresses, its payments, shipping groups, tax, a withdrawal if one was declared, the returns and documents its process systems reported, and a **Timeline** of everything that happened, including each order email and whether it was sent. States are derived from the payments and from the process system's reports; nobody sets them by hand.

Each shipping group is one delivery, with its method, its cost and estimate, and how many units of each line it ships. A group that goes to a further delivery address names the address it goes to. A shipment a process system reported stands under the delivery it names, or under the one delivery all its lines belong to; a shipment that spans deliveries, or carries a line split over several of them, is listed apart under **Reported shipments**.

**Returns and documents** appears once a process system has reported one. It lists each **Return announced** or **Return received** with its lines and the reason, and each **Invoice** or **Credit note** with its number and, where the system sent one, its link. An entry the system withdrew stays, struck through and marked **Withdrawn**. These entries are records only: a return or a credit note gives no money back, so use **Refund** for that.

**Explain this total**, beside the order's lines, opens the steps from the lines to the total the order was placed at: the value of the lines, each discount or surcharge, the shipping, what reverse charge relieved, and the VAT, added to a net market's prices or included in a gross market's. The steps are read as the order stored them when it was placed, and nothing is calculated again. Should the stored parts not add up to the stored total, the dialog says so.

Whoever may act on orders finds these buttons on the order's page. Each opens a dialog that says what will happen, and nothing moves until you confirm. Type an amount as you write it, such as `1234.56`, `1234,56`, `1.234,56` or `1 234,56`. A single separator is read as the decimal point, so `1.234` in euros is refused rather than read as 1,234 euros. A shipping method's price and free-from value on **Settings** are read the same way.

- **Refund** sends an amount back to the buyer through the payment apps that took it. A refund cannot be undone.
- **Capture** captures an amount of what the buyer authorised. What is captured can only be refunded.
- **Cancel** refunds everything the order took, or releases what is only authorised, and cancels the order. A cancelled order cannot be paid again.
- **Payment link** creates a payment for what the order has not taken yet. You copy the link and send it to the buyer; the order is paid once they pay it.

A refund that a payment app has not confirmed can be sent again with **Send again**. Use **Mark as not refunded** only after you checked in the payment app that no money went back; its amount can then be refunded again.

### Payments

**Payments** shows, per market, which payment methods a buyer is offered, in which order, from which app, whether each is ready and whether it is **In checkout**. A method in the checkout that has a condition is marked **where its rule allows**. The page also shows the environment's **Capture timing** and the connected **Payment apps**. The page is read only: methods are brought in and activated in the payment apps, and which of them the checkout offers, their order, their conditions and the capture timing are set under **Settings**.

If a market offers none because every method chosen for it was taken off Checkoutr's list, the page says so. Choose its methods again in **Settings**.

### Apps and payment apps

**Apps** lists the extension points of the checkout, what serves each, and the installed apps with how many of their methods are ready. **Open app** opens an app's own page.

On a payment app's page, an Owner connects the app through the provider's own pages; nobody types a key. **Set up Laioutr Payments by Mollie** opens a new account for your business; **Connect my existing account** connects one you already have. You finish at the provider in a new tab, come back, and confirm the account with **Confirm connection**. The page then shows the connection, whether it takes test or real payments, its **Methods and readiness** with **Fix at the provider** for a method that is not ready, and the **Payouts** of the last 90 days. **Refresh** reads the state again. **Disconnect** removes the app's methods from this environment's checkout at once; payments already taken stay as they are.

### Shipping and tax

**Shipping and tax** shows the shipping methods each market offers, how several deliveries are priced, where each line's tax comes from, the tax registrations, the tax classes and the Tax Basic rates. **Edit settings** leads to **Settings**.

### Settings

**Settings** holds the checkout's settings in the tabs **General**, **Payments**, **Shipping**, **Tax** and **Discounts**. Under **Settings of**, choose the environment or one of its markets. A market inherits a setting from the environment until it overrides it; a list such as the shipping methods is overridden as a whole. A market that keeps a list of its own says so beside it: entries you add to the environment's list later do not reach that market. Each group is saved on its own. Switching to another market with unsaved changes asks you first.

- **General**: the **Checkout type**, whether a market's **Prices** include tax, **Guest checkout**, the **Order numbers** (a **Prefix** and which number leads) and the **Shop name** used in the order emails. Order emails go through the project's [Email channel](/cockpit/features/channels). Here you also set the **Remote totals check**: your process system's own calculation, which Checkoutr asks at every order, as described below.
- **Payments**: the methods the checkout offers, their order and their conditions, described under [Choose the payment methods](#choose-the-payment-methods), and the **Capture timing**, **Immediately**, **Manually, on the order** or **At shipment**. An order keeps the timing it was placed under.
- **Shipping**: what the buyer pays when an order is split into several deliveries, what a method's free-from value is compared with, **Further delivery addresses**, and the **Shipping methods**. Switched on, **Further delivery addresses** lets a buyer send part of the order to up to four further addresses in the delivery country; each address is a delivery of its own and costs as the setting for several deliveries says. It is off by default. Each method has a **Name**, a **Price** and **Currency**, a **Free from** value or **Never free**, what it **Carries**, the countries it **Delivers to**, a delivery estimate in working days and, if you like, a **Carrier**. Without a method that carries a line, that line cannot be ordered.
- **Tax**: the **Tax classes**, the **Tax Basic** switch with its rates per country, and the **Registrations** (an own VAT ID or a One Stop Shop registration). A VAT ID of an EU country offers the box **Under the EU threshold**: tick it on one registration when your sales to consumers in other EU countries stay under the EU threshold, and Tax Basic taxes those sales in that country, at its rate, wherever no registration of yours covers the other EU country. Only one registration keeps the mark. **Shipping and tax** then marks the registration **under the EU threshold**. The checkout starts with the classes **Standard rate**, **Reduced rate** and **Not taxable**; an environment that already stores its own classes keeps them. The first class of the list is the class of every line whose catalogue names none, so such a product is taxed at the delivery country's standard rate once Tax Basic is switched on and has a rate and a registration for that country. Under **Taxed where**, a class is taxed at the **Delivery address** (the default), at the **Buyer's seat (billing address)** or in **A fixed country**, which you choose under **Country of the supply**. Use a fixed country for tickets to an event, for example.
- **Discounts**: how discount amounts are allocated and handed on, and who calculates discounts.

On **Tax** and **Discounts** you can also set a remote source: a service of your own that answers the tax of a line, or the promotions and codes of a cart. On **General**, the **Remote totals check** is your process system's calculation of a cart, such as your ERP's: at every order Checkoutr asks it what it would charge. A difference shows on the order's **Timeline** as what the process system calculates beside what the order was placed at, and an answer that did not come within 1.5 seconds, or did not read, shows as totals not compared, with the reason. The order is never held back. See [Totals check of a process system](/checkout/remote-sources#totals-check-of-a-process-system). Type its https address and key, then **Test typed** to check them before you **Save source**; **Test** checks the source already held. The key is never shown again; **Replace key** and **Remove** ask for confirmation first.

#### Choose the payment methods

Three settings on the **Payments** tab decide what a buyer can pay with. Each can be overridden per market.

| Setting | What it does | Left empty |
| --- | --- | --- |
| **Payment methods offered** | The checkout offers only the methods you tick, of those a payment app has ready | Every ready method is offered |
| **Order of the payment methods** | The methods you add come first, in this order, and the other offered methods follow. The first offered method that is no wallet button is selected for the buyer, whose own choice wins. | The payment apps' order, with nothing selected |
| **When a payment method is shown** | A method with a condition is shown only for carts the condition holds for | Each method is shown wherever it is offered |

A condition compares the **Cart value**, the **Delivery country**, **Customer signed in**, the **Shipping classes of the lines** or the **Shipping methods chosen**. Offer an invoice only above a certain cart value, for example. An amount is compared in its own currency only: on a cart in another currency the condition does not hold. The delivery country is unknown until the buyer has entered an address. A condition that it is Germany does not hold until then, while a condition that it is not Germany already does.

The checkout does not only hide a method. It also refuses it when it is chosen, when the order is placed and when a wallet opens.

### API and agents

**API and agents** lists what Larry Copilot and your own AI assistant over MCP may do in Checkoutr. They can do what the person they work for can do on Checkoutr's pages, with that person's role and in the environment chosen in the Cockpit: read the checkout's figures and health, search orders, show an order and explain its total, refund, capture and cancel, decide a refund that is waiting, create a payment link, read and save settings, test or remove a remote source, see payment apps and payouts and disconnect an app, add and remove process systems, revoke a token, choose a webhook's types or remove it, send a webhook again, and erase a buyer's data.

Every change is confirmed with you first, on Larry's card or in your MCP client, and is recorded in the audit log as made by an agent for you. A payment link an assistant creates is copied on the order's page; the assistant never sees it.

Some things are done only on the pages: exporting orders or a buyer's data, connecting a payment app, setting a remote source's address and key, issuing a token, and setting a webhook's address or a new secret. An assistant sees a buyer by their initials only, never their name, email, a token or a secret. Of a return it sees whether there is a reason, not the text; read the reason on the order's page. See [Larry Copilot](/larry-ai).

### API access

**API access** is where a Developer or Owner connects the environment's process systems, such as an ERP, an order management system or a warehouse. They read paid orders and report shipments, cancellations, returns, invoices and credit notes through Checkoutr's REST API.

- **Add a process system** with a name, for every market or only some. The markets are chosen once and cannot be changed later. An environment holds up to 10 process systems.
- **Issue token** gives the system an API token with the scopes you choose and a validity of 30, 90, 180 or 365 days, up to 10 live tokens per system. A Developer can choose the scopes that read orders, events and settings. All other scopes are shown greyed out as **Owners only**: those that write, move money or read buyers' personal data. A token that captures or refunds needs **Amount limits** in one currency, per call and per day; they cannot be changed later. The token is shown once; copy it then. **Start from a template** ticks the scopes for one kind of system: **Process system (ERP)**, **Warehouse and shipping**, **Accounting and reporting** or **Customer service**. You can change the scopes before you issue the token. No template includes capturing, refunding or reading buyers' personal data, and for a Developer a template ticks only the scopes a Developer can give. The scopes and routes are described under [Process API](/checkout/process-api).
- A token depends on the person who issued it. It ends when that person leaves the organization or can no longer open **API access**, and a token with an Owner's scope also ends when they are no longer an Owner. A token issued before Checkoutr recorded this for each token ends only in the first two cases. Issue a token for a system that runs for years as someone who stays. The Cockpit notifies the issuer 30 days, 7 days and 1 day before a token expires.
- **Webhook** sets the https address that receives the webhook types you choose, signed as Standard Webhooks. **New secret** replaces the signing secret. The types and what each webhook carries are listed under [Webhooks](/checkout#webhooks).
- The webhook deliveries are listed with their status. A delivery given up on can be sent again with **Send again**; the system may receive it twice and drops the repeat by its webhook id.
- **Revoke** ends a token, and **Remove system** revokes all of its tokens and stops its webhook. Neither can be undone.

A process system that an installed app connected is shown as managed by that app and is changed through the app, not here.

### Buyer data

When a buyer asks what the checkout holds of them, or asks for erasure, an Owner finds them on **Buyer data** by the email they ordered with. **Export** gives a file of their orders and carts. **Erase** removes their carts and keeps their orders without their name, email or street. Erasing cannot be undone.

### Health

**Health** shows whether the checkout's data can be read, whether actions reach the Cockpit's audit log and whether storefronts can prove they belong to the project. It lists the **Capture deadlines** of authorized payments, **Handover issues** with events a receiving system did not take, and failing **Webhooks**.

### Related pages

- [Checkoutr product page](/offering/products/checkout)
- [Checkout](/checkout) for developers
- [Process API](/checkout/process-api)
- [Storefront pages and sections](/checkout/storefront)
- [Checkoutr changelog](/getting-started/changelogs/checkoutr-changelog)
