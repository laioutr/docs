---
title: Project secret key
description: The project secret key authenticates requests to your Laioutr project; reveal one environment's secret on project settings after you confirm.
seo:
  title: Project secret key | Cockpit
sitemap:
  loc: /cockpit/settings/project-secret-key
  lastmod: 2026-12-09
  changefreq: monthly
  priority: 0.7
docsSync:
  verified: 2026-12-09
  commit: 5b6c72624fff
  sources:
    - apps/cockpit/src/features/project/settings/SettingsPage.tsx
    - apps/cockpit/src/features/project/settings/ui/EnvironmentSecretReveal.tsx
    - apps/cockpit/src/plugins/storefrontsecrets/README.md
    - apps/cockpit/messages/en.json
  entries:
    - cockpit@2026-11-27#project-settings-show-the-secret-of-one-environment-you-choo
---

## Project secret key

The secret key **authenticates requests to the project**: an environment's deployments carry it, and it proves that environment when its `laioutrrc.json` is fetched. On **Project → Settings → General**, the **Access** card shows it as **Environment secret**.

### Who can see it

Only roles that may configure hosting see the **Environment secret** field: **Owners** and **Developers** of the project by default. A role held on a single environment does not reveal it.

### How to reveal it

1. Choose the **environment** in the field's dropdown. It starts on the environment you are working in.
2. Press **Show**. The Cockpit asks you to confirm: **Reveal the secret of** followed by the environment's name. The confirmation says that the environment carries the project's secret, which every environment of the project carries.
3. Confirm with **Reveal secret**. The value appears, and **Copy** copies it.

Each reveal is recorded in the audit log with your name. Choosing another environment, or **Hide**, hides the value again, so one secret is on the page at a time.

### What it is for

The field is meant for local work: fetch the environment's `laioutrrc.json` with `laioutr rc fetch -p <organization>/<project> -e <environment> --project-secret <secret>`. Without `-e`, the CLI fetches the `main` environment's file.

### Security

The same settings page reminds you to **keep secrets safe** and not share them. Whoever holds the project's secret can fetch the `laioutrrc.json` of every environment and call every storefront of the project as the Cockpit does. Store it in a **secret manager** or environment variables, not in source control.

If you believe a key has been compromised, follow your security process and contact **Laioutr support** for rotation or remediation options available for your plan.
