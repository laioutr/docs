---
title: API keys
description: Organization keys on the organization's Settings, project and restricted keys in a project's settings; scopes, expiry, copy once, revoke, and last used.
seo:
  title: Organization API keys | Cockpit
sitemap:
  loc: /cockpit/organisation/api-keys
  lastmod: 2026-12-21
  changefreq: monthly
  priority: 0.75
docsSync:
  verified: 2026-12-21
  commit: 6b3e04437d38
  sources:
    - apps/cockpit/src/features/organization/settings/OrganizationSettingsPage.tsx
    - apps/cockpit/src/features/organization/api-keys/ui/ApiKeysCard.tsx
    - apps/cockpit/src/features/organization/api-keys/ui/CreateApiKeyDialog.tsx
    - apps/cockpit/src/features/organization/api-keys/ui/ApiKeyRow.tsx
    - apps/cockpit/src/lib/api-key/const/keyTypes.ts
    - apps/cockpit/src/lib/api-key/trpc/router.ts
    - apps/cockpit/src/features/project/settings/SettingsPage.tsx
    - apps/cockpit/messages/en.json
  entries:
    - cockpit@2026-10-23#products-are-set-up-step-by-step-and-api-keys-for-deploying
    - cockpit@2026-10-27#creating-a-projects-api-key-now-points-to-where-organizatio
    - assetr@2026-12-20#breaking-an-api-key-with-the-media-delete-permission-no

---

## API keys (organization)

API keys are created in two places:

- **Organization keys** for what belongs to the whole organization: publishing apps and the npm registry. They are on the organization's **Settings** page, in the **API Keys** card (`/o/{organization-slug}/settings#api-keys`, [open in the Cockpit](https://cockpit.laioutr.cloud/o/_/settings#api-keys)). Older links to `/o/{organization-slug}/api-keys` open this page.
- **Project keys** for one project: deploying it, reading its configuration, or letting an app outside Laioutr use its media. They are in the project's **Settings**, in its own **API Keys** card.

Only Owners see and manage API keys, in both places. Other members do not see the cards.

### Key types

The **Key type** decides what a key can reach.

| | Organization key | Server key of a project | Restricted key |
| --- | --- | --- | --- |
| Created in | organization **Settings** | project **Settings** | project **Settings** |
| Prefix | `orgKey_` | `orgKey_` | `rstk_` |
| Bound to | the organization | one project | one project |
| Scopes | `app:publish`, `registry:publish`, `registry:read`, and scopes a feature adds for its own routes | `project:read-rc`, `project:deploy` | `media:read`, `media:write`, `media:delete` |
| For | the CLI, a CI pipeline or your own API client that publishes apps or uses the npm registry | automation on a machine you control, such as the CLI and CI pipelines, acting on this project only | an app outside Laioutr |

A key for deploying or reading a project is always created in that project's settings: the organization's card does not offer those scopes. In the other direction, a project's key cannot carry the scopes of the whole organization; its create dialog says where those keys are made.

### Restricted keys

::since-version{version="0.51.0" packages="@laioutr-core/frontend-core" changelog="frontend"}
::

A restricted key is the credential to hand to a client you do not control: an internal tool, a partner's page, a desktop app. It cannot read your project configuration and cannot deploy; it reads, writes or deletes assets on the one project it is bound to, as its scopes allow. It reaches the storefront's `/api/public/*` routes. See [Assets](/data-api/management-api/assets) for the routes it opens, and note that the project must list an allowed origin before those routes answer at all.

The restricted scopes:

- **`media:read`**: browse and search the project's connected media libraries.
- **`media:write`**: upload assets to them, edit an asset's name, alt text and tags, move assets, and create, rename and move folders.
- **`media:delete`**: delete assets and empty folders. A delete is permanent and does not check where an asset is used, so grant it only to a client that must delete. The Laioutr media library refuses a delete from a key, also with this scope: its files and folders are deleted in Cockpit. See [Deleting on the Laioutr CDN](/data-api/management-api/assets#deleting-on-the-laioutr-cdn).

The origins allowed to call a project's public routes are set in the same project settings, under **Allowed origins**. See [Assets](/data-api/management-api/assets).

### What the other scopes are for

Organization scopes:

- **`app:publish`**: publish-related app operations (exact behavior is enforced by the Laioutr API).
- **`registry:publish`**, **`registry:read`**: npm registry access.

Scopes of a project's server key:

- **`project:read-rc`**: read the project's runtime configuration where the API allows it.
- **`project:deploy`**: trigger or manage the project's deployments where the API allows it.

You should grant **only the scopes** each integration needs.

### Key list

The organization's card lists the keys that belong to no single project. A project's card lists that project's keys. The table columns include:

- **Name**: label you gave the key (e.g. "CI pipeline").
- **Type**: **Machine** for a server key, with what it reaches underneath: the project's name, **Whole organization**, or **Only** a named package for a key limited to one package. **Web login** marks a key created when someone signs in to the npm registry. **Restricted** marks a restricted key, with its project underneath.
- **Key**: only a **prefix** is shown (`...` after the prefix); the full secret is **never** shown again after creation.
- **Scopes**: badges for each selected scope.
- **Last Used**: when the key was last used, or **Never** if unused.
- **Expires**: expiry date, **Never** if no expiry, or an **Expired** badge when past validity. Expired keys are dimmed.

Keys made before deploying keys belonged to a project are still listed on the organization's card, as **Whole organization**, so you can see and revoke them.

### Create key

**Create Key** opens **Create API Key**, where you set:

- **Key type**: in a project's settings only, **Server** or **Restricted**.
- **Name**: required.
- **Scopes**: **at least one** required (checkboxes), narrowed to the scopes the card and key type allow.
- **Expiration**: **No expiration**, or **30 days**, **60 days**, **90 days** or **1 year**.

After creation, the dialog shows the **full key once** with a **warning** to **copy it now**; it will **not** be shown again. Use the **Copy key** button, then **Done** to close.

### Revoke

Each row can **revoke** a key after a **confirmation** dialog (**Revoke Key**). Revocation **cannot be undone**; automations using that key will fail until you create a new key.

### Studio MCP server

The organization's Settings page also has the **Studio MCP server** card. When Laioutr has turned it on for your organization, it shows the server URL for [Laioutr MCP](/agent-api/laioutr-mcp) and how to add it to an MCP client. Laioutr MCP uses OAuth with your user account, not an API key.

### Security practices

- Store keys in **secrets** (CI variables, secret manager), not in git.
- Prefer **short expirations** for temporary work; rotate keys periodically.
- Revoke keys you no longer use or if you suspect leakage.
- For a restricted key that ships to a browser, treat the value as **published** and grant `media:read` alone unless the client genuinely uploads. There is no rate limiting on those routes, so **revocation is the control**: the **Last Used** column is how you spot a key being used by something you did not expect.
- Do not force an expiry on a restricted key held by a client with no backend: nothing there can renew it, so the expiry only schedules an outage.

For other **project-specific** secrets (secret key, NPM token), see the [project settings](/cockpit/settings/project-secret-key) pages.
