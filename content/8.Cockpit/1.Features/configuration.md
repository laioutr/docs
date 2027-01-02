---
title: Configuration
description: Enter the settings your installed apps need, per environment, test each connection, and know when saved values reach the storefront.
seo:
  title: Configuration | Cockpit
sitemap:
  loc: /cockpit/features/configuration
  lastmod: 2027-01-02
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2027-01-02
  commit: 8bcf70129d0a
  sources:
    - apps/cockpit/src/plugins/appsettings/README.md
    - apps/cockpit/src/plugins/appsettings/ui/SettingsField.tsx
    - apps/cockpit/src/plugins/appsettings/ui/SettingsFieldList.tsx
    - apps/cockpit/src/plugins/environments/ui/AppConfigDrawer.tsx
    - apps/cockpit/src/plugins/environments/ui/EnvironmentAppsCard.tsx
    - apps/cockpit/src/plugins/environments/manifest.json
    - apps/cockpit/src/lib/app/business/installer.ts
    - apps/cockpit/messages/en.json
  entries:
    - cockpit@2026-11-26#an-apps-settings-open-in-one-place-the-configure-panel-in
    - cockpit@2026-11-26#deploying-warns-you-when-an-apps-required-settings-are-stil
    - cockpit@2026-11-17#grouped-app-settings-show-each-value-as-its-own-field-only
    - cockpit@2026-11-03#an-apps-configuration-can-be-edited-as-json-when-its-versio
    - drift@2027-01-02
---

## Configuration

Your storefront's apps need to know which shop, which search account or which tracking property to talk to, and with which credentials. The **Configure** panel of an app is where you enter those settings, for one environment at a time. Each app decides which settings it asks for; the Cockpit shows them as a form and stores what you save.

### Where it appears

An app's settings open in one place: the **Configure** panel in **Package Management**. Open **Settings → Package Management** in the project sidebar for the environment you work in, and press **Configure** on the app's row. The panel is titled **Configure** followed by the app's name. There is no separate Configuration page or menu entry.

When a required setting of an installed app is still empty, its row in Package Management shows **Settings missing**, with the labels of the empty settings.

The panel shows the settings in sections. Each section says whether it is **Complete** or how many settings are missing, and folds open or closed. **Save settings** stays at the bottom of the panel. If you close the panel with unsaved changes, the Cockpit asks first, so a change you typed is not lost by accident.

Package Management needs the **Project Manager** role on the environment. Saving and testing an app's settings needs the **Developer** role there.

### An app version without declared settings

When the installed version of an app declares no settings, the panel says so and offers **Edit raw configuration (for developers)**. It opens a **Configuration (JSON)** editor whose content goes into the storefront's build as it is and reaches the app as its options. You only need it when the app's documentation asks for an option it does not offer as a setting.

::callout{type="warning"}
This text is stored unencrypted, goes into the storefront's build and can be read by every member of the project. Do not put credentials there. Values that are already stored encrypted stay hidden and are kept as they are; the editor cannot change them.
::

### Settings belong to one environment

Every environment has its own values. Saving the API token on **stage** leaves **main** untouched, so a rehearsal environment can point at a test account while production keeps the live one.

When you [copy one environment into another](/cockpit/features/environments#copying-between-environments) with **App settings** ticked, the values travel with the copy, secrets included.

::callout{type="warning"}
A new environment starts with a copy of its source's app settings, including the connection to your live shop. Change them in the new environment's **Configure** panels before you deploy it if it must not write to the live shop.
::

### Secrets

Tokens, keys and passwords are **secrets**. Once saved, the Cockpit stores a secret encrypted and never shows it again:

- A stored secret of 20 characters or more shows as bullets and its **last four characters** (`•••••••• 3f9a`), so you can tell which token is set. A shorter one shows only that it is stored.
- To replace a secret, type the new value. Leaving the field empty keeps the stored one.
- An optional secret has a **Remove** button. It is removed when you save; **Keep** undoes that before saving.

Some apps ask for a **group of settings** that belong together, for example an address and a token. The panel shows each value of the group as its own field under the group's label: the address stays readable, and only the token is stored encrypted and hidden. A group that an older app version stored encrypted as one value now shows field by field too. If the Cockpit cannot read a stored group, it says so and offers **Remove group**, so you can type new values.

Some apps ask for a credential as **JSON**. Such a value is stored encrypted as a whole and shows only as **Stored and hidden**, never any part of it. To change one value inside it, paste the whole JSON again with the change.

### Testing a connection

A section can have a **Test connection** button. It sends one read-only request to the app's service with the values on screen (unsaved changes included, and stored secrets for fields you left empty) and tells you whether it worked or what failed: a missing value, an address the app may not be tested against, no answer, refused credentials, or an unexpected answer.

The test changes nothing in the service and nothing in the Cockpit. Run it before you save, so a wrong token turns up while you still have it in front of you.

### Saving is not deploying

**Save settings** stores the values for this environment. It does not start a deployment, and the running storefront keeps the settings it was built with. Saved settings take effect with the environment's **next deployment**.

The Cockpit refuses to save while a required setting is empty, and says which one.

When you deploy while an app's required settings are still empty, the deploy confirmation names each such app and its empty settings, with **Configure** to open its panel. It does not stop the deploy: an app may still read the value from its host's environment. Unless the host provides the value, the storefront fails where it needs it.

### When the panel offers no settings

The **Configure** panel reads an app's settings from the `laioutr.manifest.json` of the version the environment's next deployment installs. A version in the Laioutr registry brings that file when it is published, and the app does not have to be listed in the catalog. A version on npmjs.org brings it when its publisher runs `laioutr app release`.

When the panel can offer neither a form nor the JSON editor, it says why:

| What the panel says | What helps |
| --- | --- |
| The version declares settings that do not validate. The app's row in **Package Management** then also shows a **Settings invalid** badge. | The app's publisher fixes the manifest and publishes a new version. For an app on npmjs.org, they also run `laioutr app release` for it. |
| The version is not released to the Cockpit yet. This concerns an app on npmjs.org that follows its major or a tag and has earlier versions released. | The app's publisher runs `laioutr app release` for that version. |
| The registry cannot say which version a followed tag points to, or which release of its major the app installs next. | The tag may be gone, no release of the major may fit the environment's Laioutr Core version, or the registry did not answer. Open the panel again later, or choose another version in [Package Management](/cockpit/features/package-management#change-an-apps-version). |

For an app you publish yourself, see [Releasing an App](/apps/app-development/releasing-an-app).

## For app developers

Which settings an app asks for, how each is shown and how its connection test works is declared in the app's [`laioutr.manifest.json`](/apps/app-development/app-manifest).
