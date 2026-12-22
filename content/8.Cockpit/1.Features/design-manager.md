---
title: Design Manager
description: Plan the look of your storefront's pages as a design project, from a description or from your existing site, and have the AI Developer build each task in Studio while the Design Manager checks the result.
seo:
  title: Design Manager | Cockpit
  description: Create a design project from a described look or from your existing site, plan it into tasks per page, header and footer, build them in Studio with the AI Developer, check, accept and compare with the deployed storefront.
sitemap:
  loc: /cockpit/features/design-manager
  lastmod: 2026-12-22
  changefreq: monthly
  priority: 0.8
docsSync:
  verified: 2026-12-22
  commit: eb0a3c824b2d
  sources:
    - apps/cockpit/src/plugins/ai-agent-designer/README.md
    - apps/cockpit/src/plugins/ai-agent-designer/manifest.json
    - apps/cockpit/src/plugins/ai-agent-designer/const/taskStates.ts
    - apps/cockpit/src/plugins/ai-agent-designer/business/nextStep.ts
    - apps/cockpit/src/plugins/ai-agent-designer/business/TaskComparer.ts
    - apps/cockpit/src/plugins/ai-agent-designer/ui/DesignManagerPage.tsx
    - apps/cockpit/src/plugins/ai-agent-designer/ui/page/TaskBoard.tsx
    - apps/cockpit/src/plugins/ai-agent-designer/ui/chat/NewProjectForm.tsx
    - apps/cockpit/src/plugins/ai-agent-designer/ui/chat/FromSiteStart.tsx
    - apps/cockpit/src/plugins/ai-agent-designer/ui/chat/ProjectView.tsx
    - apps/cockpit/src/plugins/ai-agent-designer/ui/chat/TaskView.tsx
    - apps/cockpit/src/plugins/ai-agent-designer/ui/chat/RequirementComposer.tsx
    - apps/cockpit/src/plugins/siteimport/README.md
    - apps/cockpit/src/plugins/siteimport/manifest.json
    - apps/cockpit/src/plugins/siteimport/ui/SiteImportFlow.tsx
    - apps/cockpit/src/plugins/ai-agent-developer/business/DeveloperExecutor.ts
    - apps/cockpit/messages/en.json
  entries:
    - cockpit@2026-11-26#the-ai-designer-turns-your-prompt-and-reference-pictures-int
    - cockpit@2026-11-26#the-ai-designer-now-starts-in-projects-whose-license-include
    - cockpit@2026-11-27#the-ai-designer-plans-a-design-into-tasks-per-page-or-sectio
    - cockpit@2026-11-30#a-design-project-shows-its-next-step-with-one-button-marks-e
    - cockpit@2026-11-30#a-design-task-the-design-manager-sends-back-for-changes-is-n
    - cockpit@2026-11-30#the-menu-of-a-design-project-with-plan-again-and-delete-open
    - cockpit@2026-12-01#a-design-task-now-changes-only-the-page-or-global-section-it
    - cockpit@2026-12-02#the-design-manager-can-start-a-design-project-from-a-site-yo
    - cockpit@2026-12-02#a-design-task-can-now-create-the-page-it-designs-when-your-p
    - cockpit@2026-12-02#a-page-of-your-site-with-a-cookie-banner-or-a-chat-button-is
    - cockpit@2026-12-03#the-design-manager-can-compare-your-deployed-storefront-with
    - cockpit@2026-12-03#the-design-manager-checks-a-task-on-a-long-page-by-what-the
    - cockpit@2026-12-04#the-design-manager-now-finishes-its-check-of-large-sections
    - cockpit@2026-12-04#logos-and-photos-from-more-image-services-now-come-into-your
    - cockpit@2026-12-10#a-design-task-you-reopen-in-the-design-manager-now-replaces
---

## Design Manager

You want a new look for your storefront: a calmer home page, a darker footer, or the pages of the site you run today rebuilt on Laioutr. The **Design Manager** turns that into a **design project**. It splits the look into one **task** per page, header or footer, the **AI Developer** builds each task in Studio, and the Design Manager checks every result before it accepts it. You read and change each task before anything is built, and every step asks you to confirm first.

[Open the Design Manager in the Cockpit](https://cockpit.laioutr.cloud/o/_/p/_/ai-agent-designer)

### Who sees it

The Design Manager is in the project sidebar, right below **Studio**. You see it when both of these hold:

- The project's license includes the Design Manager. Without it the menu has no entry. An Owner of the organization can change the license (see [Licenses](/cockpit/organisation/licenses)).
- You hold the **Content Manager** role or above in the project, or a custom role that allows the Design Manager (see [Roles](/cockpit/organisation/roles)).

The page always shows the environment you are in. A design project belongs to the environment it was created in: its tasks target that environment's Studio, and another environment does not list it.

### The page

The header has **New design project**. Below it, the environment's design projects are listed with the most recently changed first. Each card names the project, the start of the look you described (or the site it was imported from), who started it and when, its tasks per status and its last activity. Choose a card to see its tasks on a board with three columns:

| Column | Task statuses |
|---|---|
| **Waiting for you** | Draft, Ready, Reopened, Held, Refused |
| **In progress** | Building, Checking |
| **Done** | Accepted |

A card on the board opens its task in a window over the page. **Open project** opens the same window at the project's plan: the list of tasks on the left and the open task on the right. The page address keeps the project and the task, so you can reload the view or send the link to a colleague.

Above the plan, the project always names its **Next step** with one button: plan the tasks, finish a task that has no page or no description, mark the tasks ready (**Mark all ready**), start building, answer the AI Developer, fix a held task, or, once every task is accepted, go to the environment's deployments.

### Create a design project

**New design project** offers two ways.

#### Describe the look

Choose **Describe the look**, give the project a **Name** and describe **The look you want** in your own words (between 10 and 4,000 characters). Only the look of pages can be asked for here: no code, apps, data or settings. **Create design project** saves it. Creating it calls no AI and costs nothing; the tasks are planned in the next step.

You can add a reference picture to each task once the project is planned (see [Add a requirement or a picture](#add-a-requirement-or-a-picture)).

#### From my existing site

Choose **From my existing site** to rebuild a site your organization already runs, on any platform. The flow has four steps, one at a time:

1. **Site**: prove the site is your organization's. Enter the site's address and an email address at its domain, or at a domain above it (`office@example.com` for `shop.example.com`). Any mailbox there works. **Send code** sends a one-time code to that address; type it back and press **Prove domain**. The address is used once and is not stored. The proof belongs to the organization, covers the domain's subdomains and lasts 90 days, and every Owner of the organization gets a notification. A domain proven before is offered at once with **Use this site**. Nothing of the site is read before its domain is proven.
2. **Key pages**: the Cockpit reads the home page, its navigation and the sitemap, and lists the site's pages. The home page and the navigation's pages are chosen to begin with. Choose the key pages to rebuild, at most 10.
3. **Capture**: after you confirm, every chosen page is pictured on a desktop and on a phone, and its texts and images are read. This takes about a minute per page and changes nothing on the site. Cookie banners and chat buttons are left out of the pictures. You can close the window; capturing goes on and you continue here.
4. **Design project**: **Create design project** asks you to confirm and names the likely cost. The site's header, its footer and each captured page become tasks of a new project named after the site, each with its picture. The Design Manager then describes each picture into its task's description, one task after another, and shows each task's state while it runs. A task it could not describe says why, so you know what to add. With every task described, the project opens.

On the same step, **Copy images** copies the images of the captured pages into the environment's media library, so the new pages use the copies rather than the old site. This needs [Assetr](/cockpit/features/assetr) on the environment's storefront, and the copies count against its storage.

A captured page becomes a task on the Studio page of the same name or path. Where your project does not have that page yet, the task gets no page, and you choose one for it, or a new page (see [Create a missing page](#create-a-missing-page)).

### Plan the tasks

For a project made from a described look, **Plan tasks** asks you to confirm and names the likely cost. The Design Manager reads the look you described, the pages and global sections of the environment's Studio, and the page types your storefront offers. It plans one task per page or global section, each with a title, a target and a design description. A project holds at most 12 tasks. A look that is not page design is refused with the reason, and nothing is written. Nothing is built at this step.

**Plan again**, in the project's **More actions** menu, plans the look once more. It replaces only the draft tasks nobody changed since they were planned; its confirmation is red and says how many it replaces. Tasks a person renamed, gave a target, a requirement or a picture, or added by hand stay.

You can edit the plan freely, without an AI call:

- Rename a task, or choose its target from **Page, global section or new page**, then **Save**.
- Move a task up or down in the plan.
- **Add task** with a title and a target.
- **Delete task**, after a confirmation. Nothing in Studio changes.

The design description itself is never edited by hand. It changes only through a requirement.

### Add a requirement or a picture

Open a task and write a **Requirement** at the bottom (between 3 and 2,000 characters), such as "make the headline larger and the button warm orange". **Send** asks you to confirm and names the likely cost. The Design Manager merges it into the task's description and writes the whole description again, or says why it does not take it. Both are kept in the task's **History**.

**Set picture** adds one example picture to the task: PNG, JPEG or WebP, up to 1 MB. A new picture replaces the one before. After you confirm, the Design Manager describes what the picture shows in the task's description. The AI Developer never sees the picture itself, only the description.

A requirement you write while the task is being built is kept for the next round. After the check, the Design Manager merges it and reopens the task, instead of accepting it.

Each Design Manager answer (planning, a requirement, a picture, a comparison) is paid in [credits](/larry-ai/ai-credits). If the credits or their limits do not cover it, nothing is changed and the history notes why.

### Build

A draft or reopened task with a target and a description can be marked ready: **Mark ready** on the task, or **Mark all ready** in the next step. Then:

- **Start building** hands every ready task to the AI Developer. The project then keeps building until you **Pause** it.
- **Start** on one ready task builds that task alone.

The confirmation says how many tasks start, that each changes the environment's Studio, that the change goes live with the next deployment and is not undone, what one AI Developer task likely costs, and anything that stands in the way of a start. The AI Developer receives the task's design description and its one page or global section, nothing else, and changes only that place. It never publishes. A description that holds an address, code or a command is not handed on; the task is held and you reopen it with a clarification of the look alone.

Tasks run one after another, or as many at once as your plan's AI Developers allow. When every AI Developer is busy, the next task starts once one finishes. Two tasks of the same page or global section never build at once. While a task is built, its history shows the AI Developer's steps. When the AI Developer asks you something, the next step says so: open the task and choose one of the answers.

You can leave the page while the project builds. The notification bell tells you when you are needed.

::warning
The AI Developer builds designs in the **production** environment only. You can create and plan design projects in any environment, but a build started elsewhere is refused with **The AI Developer carries out designs in the production environment only.** and the project stops building.
::

Building also needs a repository connected to the project with the AI Developer's workflow file; Laioutr support sets these up. Where design tasks are not yet enabled for your organization, the confirmation says **Design tasks are not available in this organization yet.**

**Pause** stops further starts; a task being built finishes and is checked when you go on. **Resume** starts the next ready tasks again, after a confirmation.

### Check, accept and reopen

When the AI Developer's round has ended, the Design Manager checks the result. It reads what the environment's Studio holds for the task's page or global section, and compares it with the task's description and picture. It does not rely on what the AI Developer reported.

- If it matches, the task is **Accepted** and the next ready task starts.
- If it does not, the Design Manager sends the AI Developer a list of changes. After three rounds that still do not match, the task is **Held**.

While the project builds, checks happen by themselves. **Go on** runs them at once, for example after a pause. A task is also held when its page or global section is gone from Studio, when its round stopped before it was done, or when the Design Manager could not reach Studio for hours. A held task says why in its history.

An accepted or held task changes only through a clarification. Its composer then reads **Reopen**: the Design Manager merges your clarification into the description, and once it does, the task is ready again and is built anew. A rebuild replaces the sections the task built before instead of adding them a second time. It never removes a section the task did not create, or one someone changed since. Where it cannot be sure, it removes nothing, holds the task and tells you which duplicate to delete in Studio.

A refused task (one the Design Manager did not take as page design) takes a new requirement instead; once the Design Manager accepts it, the task is reopened.

When every task is accepted, the next step points to the environment's [Deployments](/cockpit/features/deployments). Deploy to see the new design on the storefront.

### Compare with the original

After a deployment, **Compare with the original** pictures each accepted task's place on the deployed storefront, the same way the original was pictured, and asks the Design Manager whether the two look alike. The original is the task's picture: the captured page of an imported site, or the example picture you set. The comparison reads the two pictures alone.

The confirmation names the storefront's address, when its deployment started, the tasks that are compared, those left out with the reason, and the likely cost. A task is left out when:

- it is not accepted, or has no picture;
- it was accepted after the deployment started, so the storefront does not show it yet;
- its page has no address of its own: an address that depends on shop data, a variant shown by condition, or a global section that no page places in its header or footer.

Each result is kept in the task's history with the storefront's picture: **it matches** with a reason, or **it differs** with the differences. **Show both pictures** puts the original and the deployed storefront side by side. A comparison changes nothing else. On the newest comparison that differs, **Reopen with these differences** reopens the task with them as a clarification, after a confirmation.

### Create a missing page

A task can target a page your project does not have yet: choose **New page** of one of the storefront's page types as its target. Planning does the same where the look needs a page the project lacks. The Cockpit creates the page in Studio when the task is handed to the AI Developer, of that page type, named as the task and with the path Studio gives that type. The build confirmation says so. The AI Developer then designs the new page; it does not change the path.

### Delete a design project

**Delete** in the project's **More actions** menu removes the project with its tasks, their history and pictures, after a confirmation. Nothing in Studio changes: what was built stays. While a project is building, pause it before you delete it.
