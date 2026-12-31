---
title: Channels
description: Send your website's emails through Laioutr. Choose who receives each form, send from the project's preset address or your own mailbox, and follow every message in one delivery log.
seo:
  title: Channels | Cockpit
sitemap:
  loc: /cockpit/features/channels
  lastmod: 2026-12-31
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-31
  commit: aa9ae6b3fa7e
  sources:
    - apps/checkoutr-api/src/plugins/messages/business/templates.ts
    - apps/checkoutr-api/src/plugins/messages-notifyr/README.md
    - apps/cockpit/src/plugins/channels/README.md
    - apps/cockpit/src/plugins/channels/const/channels.ts
    - apps/cockpit/src/plugins/channel-email/manifest.json
    - apps/cockpit/messages/en.json
    - apps/channels-api/README.md
    - apps/cockpit/src/plugins/channel-push/README.md
    - apps/cockpit/src/plugins/channels/ui/logDetails.ts
    - apps/notifyr-api/src/plugins/campaigns/README.md
    - apps/notifyr-api/src/plugins/overview/README.md
  entries:
    - cockpit@2026-11-09#when-an-own-mailbox-refuses-the-login-the-message-now-names
    - cockpit@2026-12-08#the-ai-tools-you-connect-over-mcp-no-longer-see-email-addres
    - checkoutr@2026-12-18#order-emails-are-now-sent-in-every-project-with-checkoutr-al
    - notifyr@2026-12-28#your-app-can-now-register-its-devices-with-notifyr-using-an-
    - notifyr@2026-12-29#an-environment-without-an-app-key-now-says-that-laioutr-issu
    - notifyr@2026-12-29#the-devices-card-on-notifyrs-settings-page-shows-the-environ
    - notifyr@2026-12-29#your-app-now-sends-a-firebase-app-check-token-whenever-it-re
    - checkoutr@2026-12-30#buyers-on-a-french-storefront-receive-their-order-emails-in
    - channels@2026-12-31#the-delivery-log-shows-a-waiting-forms-emails-and-that-it-is
    - notifyr@2026-12-31#a-campaign-can-no-longer-be-sent-where-the-environment-has-n
    - notifyr@2026-12-31#the-overview-says-what-an-open-channels-check-means-and-that
---

## Channels

**Channels** are the ways a project talks to its people and its visitors. Forms, the withdrawal button and apps such as the [Calendar](/cockpit/features/calendar) send through a channel, never through a connection of their own. So every message is in one delivery log, counted once, and protected by the same limits.

Open **Channels** from the **Project** section of the sidebar, beside **Environments** and **Domains**:

| Page | What it shows |
| --- | --- |
| **Overview** | What the delivery log adds up to: messages this month, the delivered rate, bounces and complaints, what waits, usage against the limit, and what needs attention |
| **Delivery log** | Every message, with its status and whether it counted, and what the website sent (**Received from the website**) |
| **All channels** | The channels of this project and whether each is connected |
| **Settings** | Messages waiting to be sent, the schedule that sends them, and how long the delivery log is kept |

[Open Channels in the Cockpit](https://cockpit.laioutr.cloud/o/_/p/_/channels)

### All channels

| Channel | Connection |
| --- | --- |
| Email | **Connected** where the [Essentials Mailer](/apps/essentials/mailer) app is installed in the environment, **Not set up** otherwise |
| Web and app push | **Not set up** until the Notifyr app is installed in the environment and Firebase access is given on the [Push](#the-push-channel) page. **In preparation** while Laioutr finishes the platform side, with nothing for you to change. **Connected** once access is set |
| SMS, WhatsApp, Chat | **Planned**: not built yet, nothing to install, nothing sent |

A channel that is **Not set up** shows the app it needs and a button to add it. That button, like **Add Notifyr** wherever a page says a channel cannot be sent from this environment, opens the Marketplace's apps searched for that app, so its card is the one in front of you. Until the app is installed, that channel sends nothing from the environment, and a product that sends through it says so on its own settings. The exception is the [order emails of Checkoutr](#order-emails-of-checkoutr), which go out without the Essentials Mailer.

## The Email channel

The Email channel sends what your website and your apps email to your team and your visitors. It is on in every environment that has the **Essentials Mailer** app; only the [order emails of Checkoutr](#order-emails-of-checkoutr) go out without it. Open it with **Open** on **All channels**, or directly at [Email](https://cockpit.laioutr.cloud/o/_/p/_/channel-email). Its tabs are **Overview**, **Recipients**, **Sender**, **Protection & privacy** and **Delivery log**.

The header has **Send a test email to me**: a test email goes to your own address with the settings in force. It is logged and never counts toward the project's emails.

### How a submission travels

```mermaid
flowchart LR
  F["Website<br/>form or withdrawal button"]
  S[("Laioutr Channels service<br/>stores it, answers at once")]
  C["Cockpit<br/>recipients, limits, quota"]
  P["Preset Laioutr address<br/>or your own mailbox"]
  R(["Recipients' mailboxes"])
  L["Delivery log"]

  F --> S
  S --> C
  C --> P
  P --> R
  C --> L
```

1. A visitor submits a form or the withdrawal button. The storefront's Essentials Mailer posts it to Laioutr's Channels service.
2. The service checks that the request comes from your project, stores the submission and answers at once. The visitor reads that it was received.
3. The Cockpit takes it from there, usually within seconds and at most about a minute later. It checks the spam protection and the limits, applies the form's rule and the project's monthly quota, and sends the emails.
4. Every email goes into the delivery log. The submission itself appears under **Delivery log -> Received from the website** with how it ended.

Because the visitor is answered before the Cockpit sends anything, what happens at the monthly quota (held or not sent) is not shown on the website. The Owners are told instead.

Storefronts send this way from version 0.1.4 of the Essentials Mailer. Where the Channels service cannot take a submission, the Mailer falls back to the storefront's own SMTP server if one is configured: see [How a submission is delivered](/apps/essentials/mailer#how-a-submission-is-delivered).

The emails are written in German or English, in the visitor's language where it is one of the two, and in English otherwise.

### Order emails of Checkoutr

Every project with [Checkoutr](/cockpit/features/checkoutr) sends its order emails to the buyer, with or without the Essentials Mailer: the order confirmation, the payment reminder, the shipping notice, the cancellation, the refund and the receipt of a withdrawal the buyer declares for an order.

- **They never count** toward the included emails, and they still go out when the month's emails are used up.
- Without the Essentials Mailer, they come from the project's preset Laioutr address. With it, they come from the sender you set under [Sender](#sender), your own mailbox included.
- Outside production they go to your team instead of the buyer, as every email does.
- They are written in English, German or French: in the first language of the market's languages that is one of the three, so a Swiss market in French (`fr-CH`) gets French and one in German (`de-CH`) German, and in English where none is.
- Each one that is sent is in the delivery log. The order's **Timeline** in Checkoutr says whether an email was sent and, if not, why.

### Recipients

A form goes to the first of these that has a confirmed address:

1. **Form rule**: addresses set for that form.
2. **Default recipients**: addresses that receive every form without a rule of its own.
3. **Organization Owners**: when nothing else is confirmed, so a form never ends up without a destination.

**Add email address** sends the new address a confirmation email. Forms are delivered there only after the click, so a form can never be used to send mail to any address. Until then the address shows **Awaiting confirmation**, and **Resend link** sends the email again. A rule's new addresses confirm the same way; until they do, that form goes to the default recipients.

#### Form rules

**Forms on the website** lists every form that has sent at least once. The withdrawal button is always listed. **Edit** opens the form's rule:

| Setting | What it does |
| --- | --- |
| Recipients | **Default recipients**, or **Own addresses for this form** (separated by commas) |
| Subject | Empty means the standard subject. `{form}`, `{name}` and `{order}` are filled in from the submission |
| Reply-to | **The address the visitor entered**, or **No reply-to address** |
| Acknowledgement to the visitor | A short confirmation that the message arrived, sent to the address the visitor entered. It repeats nothing the visitor typed |

For the withdrawal button, the consumer always receives the withdrawal confirmation. Only where the notice to your team goes, its subject and its reply-to can be changed.

### Sender

The Sender tab decides which address the emails come from. The recipients stay the same either way.

- **Sender name** and **Reply-to address** apply to every email. Without a reply-to address, answers to system emails go nowhere.
- **Preset Laioutr address**: created with the project, nothing to set up. Each project has an address of its own, `no-reply+<project id>@mail.laioutr.site`, with the project's name as the display name. Emails from it count toward the included emails.
- **Own mailbox (SMTP)**: your own address, through your mail server, with no monthly limit. Enter **Server**, **Port** (`587` with STARTTLS or `465` with TLS), **Encryption**, **Username**, **Password** and **From address**, then **Check and save**, or **Test and send a test email to me**. **Forget mailbox** goes back to the preset address.

With your own mailbox:

- Emails through it are never counted toward the included emails. The protection limits below still apply.
- If your server refuses an email, nothing is sent from Laioutr's address instead. The reason is shown in plain words on the Sender tab and in the delivery log, for example a refused login or a blocked port.
- When your server refuses the login, check the password first: iCloud, Gmail, Yahoo and most mailboxes with two-factor login need an app-specific password here, not the password you log in with. The username is usually the mailbox's full address.
- Confirmation links to new recipients still come from the preset Laioutr address.
- Your domain must allow your mail server to send for it (SPF, DKIM, DMARC). Laioutr checks none of that; whether emails arrive is up to your mail provider.
- The password is stored sealed and never shown again. Leave the field empty to keep it.
- Mailbox checks are limited, by default to 10 an hour per environment.

### Protection & privacy

**Environments.** Stage and dev never reach real recipients. Every email from an environment other than the production `main` goes to the default recipients instead (or the Owners, where none is confirmed) and says so at the top. These emails are not counted. Only Laioutr support can switch this off.

**What protects the forms:**

| Check | What it does |
| --- | --- |
| Hidden trap field | On by default. Catches simple bots that fill in every field: such a submission is answered as received and nothing is sent |
| Submission limit | On by default. At most 5 submissions a minute from the same connection, where the website sends a client key |
| Invisible bot check | Off by default. Switched on, every submission without the check's token is refused. The Essentials Mailer does not send one yet, so keep it off until it does |
| Emails to visitors | By default at most 10 emails a day to one address a visitor typed, and 60 an hour to all visitors together. The license sets both, and they are always on |
| Order emails | By default at most 20 a day to one address per environment |
| Notifications to the team | By default at most 120 form notifications an hour per environment. Withdrawals are not counted here |
| Test emails | By default at most 10 test emails a day per environment |
| Resending from the delivery log | By default at most 20 emails resent a day per environment |
| Report delivery failures | On by default. A bounced email, a spam complaint or an email the provider refused tells the Owners in the Cockpit and by email |

**Keep emails for resending.** By default no text of any email is stored. Then an email that fails, bounces or meets a limit cannot be sent again. An Owner can switch keeping on by accepting, on behalf of the organization, that it is responsible for the personal data in the emails kept. With keeping on, the text of every email this environment sends is kept for the period the platform sets (30 days unless shown otherwise on the page), then deleted for good. Meanwhile an email can be opened and resent from the delivery log. The confirmation link to a new recipient is never kept. If the accepted text changes, nothing more is kept until an Owner accepts the new version.

**Requests about one address.** When a person asks what this environment's messages hold about them, an Owner enters the address and chooses:

- **Export as JSON**: the log entries sent to it or about it, the kept texts, and website submissions it sent that still wait to be processed.
- **Erase...**: deletes the kept texts and waiting submissions, replaces the address with "erased" in the delivery log, and takes it off the default recipients and form rules. This cannot be undone.

Both are recorded in the audit log, without the address.

## The Push channel

The Push channel sends notifications to your app through your own Firebase project (Firebase Cloud Messaging). Its page opens in environments where the Notifyr app is installed: **Open** on **All channels**, or directly at [Push](https://cockpit.laioutr.cloud/o/_/p/_/channel-push). The page sets up two things, the access to your Firebase project and a test topic. A campaign of Notifyr reaches the devices your app registers, see [Register your app's devices](#register-your-apps-devices).

Each environment has its own access, and only Project Managers and Owners change it.

### Firebase access through Laioutr's account

By default, your agency gives an account that Laioutr makes for this environment alone the right to push in your Firebase project. No key leaves your Google organization, and no other environment can push into your project.

1. Press **Create the account** and copy its address with **Copy the address**.
2. In Google Cloud, open **IAM** of your Firebase project (**Open IAM**), choose **Grant access**, paste the address as the new principal and give it only the role **Firebase Cloud Messaging API Admin**.
3. Enter your **Firebase project ID** (in Firebase under **Project settings -> General -> Project ID**) and press **Check and save**.

Before anything is saved, Firebase checks the access with a test message that reaches no device. A role you have just given can take a few minutes to work. If your Google organization only allows accounts of its own domain, its admin has to allow this one first.

### Firebase access with a service account key

Where your organization allows service account keys, **Use a service account key instead** takes a key of your own:

1. In the Google Cloud console of your Firebase project, create a service account under **IAM & Admin -> Service accounts** with only the role **Firebase Cloud Messaging API Admin**.
2. Open it, go to **Keys -> Add key -> Create new key** and choose JSON.
3. Choose the downloaded file, or paste its contents, and press **Check and save**.

The file is read in your browser and sent only to Laioutr. Firebase checks it the same way, then it is stored encrypted and never shown again. At most 5 checks a minute are allowed per environment.

### Replacing or removing access

**Replace access** gives the environment another Firebase project or key. **Remove access** stops the environment's pushes at once. With Laioutr's account, Laioutr deletes the account it made; remove the role you gave it in your Firebase project too. With a key, the key is deleted at Laioutr and your service account stays in Firebase as it is. Saving and removing access are recorded in the audit log.

### Test topic

Outside production every push goes only to the **Test topic**, a Firebase topic you subscribe your test devices to, never to your customers' devices. Without a topic nothing is pushed from that environment. A topic uses letters, digits and `-`, `_`, `.`, `~`, `%` only. In production the test topic does not apply.

### Register your app's devices

Your own Android or iOS app registers the devices it runs on with Notifyr, so that campaigns reach them. It proves which environment it belongs to with that environment's **app key** (`nfa_...`). The key is built into your app and is public like the app itself. It registers and removes devices and reads nothing else.

Because anyone can read the key out of your app, a registration that keeps a device also proves that it comes from a genuine build of your app: it carries a **Firebase App Check** token in the `X-App-Attestation` header. The token must be issued for the Firebase project this environment pushes to, the one its access on the [Push page](#the-push-channel) belongs to. Set up App Check for your app in Firebase, with Play Integrity on Android and App Attest on iOS, and fetch a fresh token before each registration. A development build uses App Check's debug provider; keep its debug tokens out of your production Firebase project.

Find the key and the **Registration address** under **App devices** on the [Settings page of Notifyr](https://cockpit.laioutr.cloud/o/_/p/_/appadmin/notifyr/settings). Laioutr issues one key for every environment Notifyr is installed in, within the hour. Until then the card says that the environment has no app key yet. Developers and Owners, who may use Notifyr's **API access**, see the key whole and can **Copy** it and **Replace key**; everyone else sees its first characters. A replaced key stops working, so build the new one into your app and release it. The card also counts the devices a campaign reaches.

```bash [Terminal]
curl -X PUT https://api.laioutr.cloud/notifyr/v1/devices \
  -H "Authorization: Bearer nfa_..." \
  -H "X-App-Attestation: <Firebase App Check token>" \
  -H "Content-Type: application/json" \
  -d '{
    "token": "<Firebase registration token>",
    "platform": "ios",
    "pushPermission": true,
    "marketingConsent": { "given": true, "at": "2026-12-28T09:00:00Z", "version": "2026-01" },
    "attributes": {}
  }'
```

The answer is `{ "registered": true, "subscribe": [...], "unsubscribe": [...] }`. Subscribe the device to the Firebase topics under `subscribe` and unsubscribe it from those under `unsubscribe`.

- A device is kept only while push is allowed on it and the person agreed to marketing. Otherwise it is removed and nothing of it is kept.
- A registration without an App Check token, or with one that is expired, forged or issued for another Firebase project, is refused with `403` and `app not attested`, and nothing is kept. When the token cannot be checked at that moment, the answer is `503` with `app not checked`: try again later.
- Leaving needs no token. Removing a device, and a registration that withdraws push or marketing, work without one, so a device that can no longer prove itself still stops receiving campaigns.
- `attributes` takes only the attributes and values declared in the environment's Notifyr settings.
- Remove a device with `DELETE` on the same address and the body `{ "token": "..." }`, for example on sign-out.
- A device is also removed when the push service reports it gone, or after 270 days without a registration (the card shows the number in force). Register again when the token, the permission, the consent or the chosen values change.

The full description is served as OpenAPI 3.1 at `https://api.laioutr.cloud/notifyr/v1/devices/openapi.json`.

An environment without the Notifyr app has no app key, so no new device registers there. If no device was registered there before either, a campaign of that environment would reach nobody: Notifyr refuses to schedule it, test it or send it now, and says why. Notifyr's **Overview** says the same, and counts the devices a campaign of the environment reaches. It also checks that messages can be handed to Channels. Laioutr's team looks after that connection, so while the check is open nothing is needed from you.

## What counts, and the monthly quota

Every project with the Essentials Mailer includes **200 emails a month**, sent from the preset Laioutr address. Only emails of the production environment are counted, and all of the project's counted emails share the 200. The month starts again on the 1st (German time).

| Counts | Never counts |
| --- | --- |
| Form notification to the team | Laioutr's own notices to the Owners (limits, bounces) |
| Acknowledgement to the visitor | Confirmation links to new recipients |
| Withdrawal notice and confirmation | Test emails |
| Emails from apps, such as the calendar's booking emails | Emails through your own mailbox |
| | Emails of stage and dev environments |
| | Order emails of Checkoutr |

The Email channel's **Overview** shows **This month**: the emails used of the included ones, what waits to be sent, and when the month starts again.

**At the limit every counted email stops, withdrawals included.** Forms, acknowledgements, a withdrawal's notice and confirmation, and booking emails send nothing more until more volume is added or the month turns:

- Where the environment keeps emails for resending, they **wait** (status **Held**) and can be sent once there is room.
- Otherwise they are **not sent** at all (status **Skipped**), and the delivery log says so.

Sending emails the law requires, such as the confirmation of a withdrawal, is your business's responsibility. The Owners are told at **80 %** and at **100 %** of the included emails, with what stops and the way out.

**More volume** is a request to the Laioutr team: **Ask for more** on the Overview. No email packages are on sale yet, and nothing is charged.

## Delivery log

The log lists every message to your people and your visitors, through any channel and through the Cockpit's own mail. It is a record and is never edited. It is not an inbox: the messages themselves arrive in the recipients' mailboxes.

- **Messages**: time, channel, purpose, product, recipient, status and whether it counted. Filter by channel, status, product, sender and counted, or search by recipient or purpose. Each status chip counts the messages your other filters choose, and **All** is their sum.
- **Received from the website**: what the website sent through Channels, when it arrived, when it was processed, the form, and how it ended (for example **Sent**, **Held at the quota**, **Not sent at the quota**, **Caught by the trap**, **Too many**). A link opens the emails it made. A submission that still waits for another try shows how often it was tried, that it is tried again by itself, and the emails its tries made so far, so you can see why they did not go. What a visitor typed is cleared once it is processed.

A click anywhere on a row opens the message.

A form counts as sent only once its notice to your team went out. When your own mail server refuses that notice for a passing reason (unreachable, or a temporary refusal), the form is tried again on its next run, to the same recipient. Any other refusal ends the submission as failed, and the Owners are told. The visitor gets nothing while the notice to your team has failed. For an email your own mail server refused, the log shows the server's reply code and the step at which it refused, in words you and your IT can act on.

| Status | Meaning |
| --- | --- |
| Queued | Waiting to be handed to the provider |
| Held | Waiting for room under a limit |
| Sent | Handed to the provider |
| Delivered | Accepted by the recipient's server |
| Accepted | Accepted by your own mail server, which reports nothing after that |
| Bounced | The recipient's server rejected it |
| Complained | The recipient marked it as spam |
| Failed | The provider or your mail server refused it |
| Skipped | Stopped at a limit and not sent |
| Unknown | Handed over more than a day ago, with no outcome since. It may have arrived |
| Check · nothing sent | A check of your own mailbox. No email was sent |

Opening a message shows its delivery events and its details under readable names, such as **Form**, **Order ID** or **Copy of message**, and a sentence where the message was a test or went to the team because the environment is not production. Values the reader cannot act on are left out. Where its text is kept, **Show text** opens it (each opening is recorded in the audit log) and **Resend** sends it again as a new entry, only while the address still receives these emails. A held email cannot be opened; it is only sent.

## Settings

**Waiting to be sent** lists kept messages that did not reach their recipients:

- **Send unsent**: messages never handed to the provider, held at a limit or not taken. They go within the license's limits.
- **Resend undelivered**: messages the provider took that then bounced or failed. They are never sent again by themselves, because one may have arrived after all.

**Send unsent messages automatically** sends unsent messages by themselves after 1, 2, 3, 5, 8, 12 or 24 hours. It is **Off** by default, and waits while keeping is off.

**How long the delivery log is kept**: 1, 3, 6 or 12 months, up to the period the platform sets (12 months unless the page says otherwise). Shortening the period deletes every older entry for good at the next daily cleanup.

## Notices to the Owners

The Owners receive these through the Cockpit's notifications:

- **Email not delivered**: an email bounced, was marked as spam or was refused. Never with the recipient's address.
- **Messages not sent at a limit**: the license had no room, so messages were held or not sent. Once per project, limit and period.
- **Messages not handed over**: a product could not hand a message to the channel at all, so it is not in the delivery log.
- **Website submissions not processed**: a form or withdrawal could not be processed after every try, so nobody received it.
- The 80 % and 100 % notices of the monthly quota.

## Who may do what

| Role | Can |
| --- | --- |
| Project Manager | Open Channels and the Email channel, change recipients, form rules and the sender, send test emails, open and resend kept emails, send unsent messages, change the Channels settings, and set the Push channel's Firebase access and test topic |
| Owner | Everything above, switch keeping emails on by accepting the text, and export or erase one address |
| Laioutr support | Switch off the redirect of stage and dev |

## Larry Copilot

Larry Copilot and the AI tools you connect to the project over MCP work in the environment you are in. They can:

- read the channels, the delivery log, the Overview and the quota, and list what the website sent and how much of it waits;
- send unsent messages or resend undelivered ones, and read and change the Channels settings;
- on the Email channel, manage the default recipients and the form rules, change the sender name and reply-to address, send a test email to you, stop keeping email texts, and go back to the preset Laioutr address from your own mailbox;
- on the Push channel, read the setup, create the environment's account and connect a Firebase project that has given it the role;
- for an Owner, erase what the environment holds about one address.

Larry shows each change first and makes it once you confirm. Email addresses are hidden from him and from MCP tools because they run on external models: open them on the page. To erase an address, you type it in the conversation, and the address you typed is used while the model only sees a placeholder.

Some things stay on the pages: reading a kept email's text, exporting what the messages hold about an address, your own mailbox's login and password, an Owner accepting the text for keeping emails, handing over a Firebase key and removing Firebase access.
