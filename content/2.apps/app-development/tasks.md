---
title: Tasks
description: Run work outside a request, such as imports, exports, syncs and short jobs that must not get lost. Define tasks in your app or project, start them from a cron, an event, Cockpit or your server code, and test them without an engine.
seo:
  title: Tasks
  description: Define tasks and durable tasks in a Laioutr app or project, start them from a cron, an event, Cockpit or server code, and test and run them locally.
sitemap:
  loc: /apps/app-development/tasks
  lastmod: 2026-12-21
  changefreq: monthly
  priority: 1
changelogKeys:
  - startTask
  - BuildManifest
docsSync:
  verified: 2026-12-21
  commit: 6b3e04437d38
  sources:
    - packages/core-types/src/tasks/types.ts
    - packages/frontend-core/src/runtime/lib/tasks/limits.ts
    - packages/frontend-core/src/runtime/lib/tasks/catalogue.ts
    - packages/frontend-core/src/runtime/server/imports/tasks.ts
    - packages/frontend-core/src/runtime/server/lib/tasks/hatchet/context.ts
    - packages/frontend-core/src/module/tasks.ts
    - packages/frontend-core/src/module/buildManifestFile.ts
    - packages/frontend-core/src/module/installedPackages.ts
  entries:
    - frontend-core@0.96.0#add-tasks-functions-of-an-app-or-a-project-that-run-outside
    - orchestr@0.96.0#add-tasks-functions-of-an-app-or-a-project-that-run-outside
    - frontend-core@0.98.0#the-build-manifest-outputlaioutrbuildmanifestjson-n
    - drift@2026-12-18
    - frontend-core@0.99.0#a-build-no-longer-fails-because-of-its-build-manifest-tasks
---

::since-version{version="0.96.0" packages="@laioutr-core/frontend-core, @laioutr-core/orchestr" changelog="frontend"}
::

## What a task is

A **task** is a function of your app or project that runs outside a request. It has a typed input, retries and a
time limit. On Laioutr Cloud it runs on task pods of its own, never on the pods that serve your visitors, so an import
that moves gigabytes does not slow your storefront. [Tasks on Laioutr Cloud](/hosting/laioutr-cloud/tasks) describes
where tasks run and their limits.

There are two kinds:

- A **task** does work. One attempt is one call of its `run` function. A failed attempt is retried from the
  beginning.
- A **durable task** coordinates. It runs tasks as steps, sleeps, and waits for events. Each step's result is
  recorded. After a wait or a restart, `run` starts again from its first line and gets the recorded results back.

A **run** is one execution of a task, with one or more attempts. A run starts in one of four ways: **Run now** in
Cockpit, a cron in the task's definition, an event, or `startTask()` in your server code.

Tasks are part of your build. The same build serves your pages and runs your tasks, so a task calls your app's code
directly, with your app's settings.

## When to use a task

| Work | Use |
| --- | --- |
| An import, an export or a sync that takes minutes | A task. For longer work, a durable task that runs one task per page or batch. |
| Work on a schedule that needs your app's code and settings | A task with `on.cron`. |
| Work that a webhook or another system starts, and that must not get lost | An [incoming webhook](/apps/app-development/incoming-webhooks) on Laioutr Cloud, or a route of your app that checks the caller and calls `emitTaskEvent()` or `startTask()`. |
| A process that waits for another system, such as an export becoming ready | A durable task with `ctx.waitForEvent()`. |

Use something else for:

- **Work the visitor waits for.** Answer in the request or in an [orchestr action](/frontend/orchestr/actions). An
  action can start a task for the slow part and return its run id.
- **A short write after the response,** such as a cache entry. Use
  [`event.waitUntil`](/frontend/orchestr/recipes/userland-cache-patterns#background-writes-that-dont-block-the-response).
- **A schedule that lives in another system,** such as your ERP's own jobs. Keep it there. A task's cron runs only code
  of your storefront's build.
- **One step that takes longer than an hour, or a wait longer than an hour.** Split the work into smaller tasks.
  [Limits](/hosting/laioutr-cloud/limits#tasks) has the numbers.
- **Keeping files or large results.** Store them in a system of your own and pass references: a run's input and output
  are at most 1,000,000 bytes of JSON.
- **Storefronts that are not on Laioutr Cloud.** Only Laioutr Cloud runs tasks. Elsewhere, `startTask()` throws
  `TasksUnavailableError`.

::note
**Laioutr tasks are not Nitro's tasks.** Nitro has its own experimental task feature in `server/tasks/`. Laioutr tasks
live in folders you register, and the build refuses a project folder named `server/tasks`.
::

## Define a task in an app

List your app's task folders in `registerLaioutrApp`, next to its orchestr folders:

```ts [src/module.ts]
import { createResolver, defineNuxtModule } from '@nuxt/kit';
import { registerLaioutrApp } from '@laioutr-core/kit';
import { name, version } from '../package.json';

export default defineNuxtModule({
  meta: { name, version, configKey: name },
  async setup() {
    const { resolve } = createResolver(import.meta.url);

    await registerLaioutrApp({
      name,
      version,
      orchestrDirs: [resolve('./runtime/server/orchestr')],
      taskDirs: [resolve('./runtime/server/tasks')],
    });
  },
});
```

Each file in a task folder holds one task, as its default export. Define it through your app's orchestr chain, the
same chain your query and action handlers use:

```ts [src/runtime/server/middleware/defineMediaSync.ts]
import { defineOrchestr } from '#imports';

export const defineMediaSync = defineOrchestr.meta({ app: '@acme/app-media-sync', label: 'Media Sync' });
```

```ts [src/runtime/server/tasks/syncImages.ts]
import { useRuntimeConfig } from '#imports';
import { z } from 'zod/v4';
import { createCatalogueClient, listChangedAssets } from '../client';
import { defineMediaSync } from '../middleware/defineMediaSync';

export default defineMediaSync.task({
  name: 'sync-images',
  description: 'Sends the image URLs of assets changed in the last hours to the catalogue system.',
  input: z.object({ hours: z.number().int().min(1).max(72).default(24) }),
  on: { cron: { expression: '45 2-21 * * *', timeZone: 'Europe/Berlin' } },
  concurrency: { max: 1, whenFull: 'skip' },
  timeout: '30m',
  run: async ({ hours }, ctx) => {
    const catalogue = createCatalogueClient(useRuntimeConfig());
    const since = new Date(Date.now() - hours * 3_600_000);
    let sent = 0;
    for (const asset of await listChangedAssets({ since, signal: ctx.signal })) {
      // The catalogue replaces an entry with the same id, so sending an asset twice is safe.
      await catalogue.putImage({ id: asset.id, url: asset.url }, { signal: ctx.signal });
      sent++;
    }
    ctx.log.info('sent image URLs', { sent });
    return { sent };
  },
});
```

The chain gives a task its `.meta()` and nothing else: the app it belongs to and its label. A chain whose `app` names
another package than the app whose folder holds the file is a [build problem](#build-checks). A task has no request, so the chain's
`.use()` middlewares and `.extendRequest()` initwares do not run for it, and `run` gets no orchestr context. It gets
its input and `ctx`.

The task's id is `<app segment>.<name>`. The app segment is the last part of the package name, after `__` where there
is one, without a leading `app-`. For `@acme/app-media-sync` the task above is `media-sync.sync-images`. Two apps in
one build with the same segment fail the build.

## Define a task in a project

A project registers its own task folders under the `laioutr` key, with paths relative to the project's root:

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  laioutr: {
    tasks: { dirs: ['laioutr-tasks'] },
  },
});
```

A project's tasks use `defineOrchestr` itself, and their ids start with `project.`:

```ts [laioutr-tasks/cleanup.ts]
import { defineOrchestr } from '#imports';
import { z } from 'zod/v4';

export default defineOrchestr.task({
  name: 'cleanup',
  description: 'Removes entries older than the given number of days.',
  input: z.object({ olderThanDays: z.number().int().min(1).default(30) }),
  run: async ({ olderThanDays }) => ({ removed: 0, olderThanDays }),
});
```

This task's id is `project.cleanup`.

## Options

| Option | Task | Durable task | Meaning |
| --- | --- | --- | --- |
| `name` | yes | yes | Lowercase letters and digits, in words joined by `-`. Part of the task's id. |
| `description` | yes | yes | Shown in Cockpit. |
| `input` | yes | yes | A zod object schema from `zod/v4`. See [Input and output](#input-and-output). |
| `run(input, ctx)` | yes | yes | The function. Its return value is the run's output. |
| `retries` | yes | yes | Attempts after the first one fails. Default 2 for a task, 0 for a durable task. The wait between attempts doubles each time, up to 60 seconds. |
| `timeout` | yes | — | Time for one attempt: `'30s'`, `'5m'`, `'1h'`. Default `'5m'`, at most `'1h'`. |
| `weight` | yes | — | How many of a task pod's 5 slots one run takes, 1 to 5. Default 1. A run with weight 5 takes all of them, so no other task runs beside it. |
| `on.cron` | yes | yes | A cron, or a list of crons. See [Crons](#crons). |
| `on.event` | yes | yes | An event name, or a list. See [Events](#events). |
| `on.manual` | yes | yes | Whether Cockpit offers **Run now**. Default `true`. |
| `concurrency` | yes | yes | `{ max, by?, whenFull? }`. See [Concurrency](#concurrency). |

`runtime` is reserved. Setting it is a [build problem](#build-checks).

## Input and output

`startTask()` checks the input before it starts a run, and every attempt checks it again, whatever started the run.

- **The input travels as JSON.** Write the schema for its JSON form: a `Date` arrives as a string, so a `z.date()`
  field refuses it. Use `z.coerce.date()`, or a string you convert in `run`.
- **A run whose input does not match fails at once, without retries.** Another attempt would get the same input. This
  is how a wrong event payload or a wrong **Run now** input shows up.
- **A task with a cron starts with the input `{}`.** Every field needs a default or must be optional. The build reports a
  [problem](#build-checks) otherwise and names the fields.

The output is what `run` returns. It must be JSON, at most 1,000,000 bytes of it. A larger output fails the attempt:
store a large result elsewhere and return a reference. A task may return nothing.

## Code that runs in a task

A task has no request. Code it calls must not need one.

- `trackServerAnalytics()` works. A task can report an analytics event such as a purchase. A listener of the analytics hook then gets no request event.
- `useRuntimeConfig()` and `useStorage()` work. `useRuntimeConfig()` gives the environment's values; an app setting
  with values per market gives its base value.
- `useEvent()` throws, so code that needs the request does not work in a task: reading a cookie or a header, the
  visitor, the market of a request.
- **Keep your app's client setup in a function that needs no request.** Call that function from your chain's
  `extendRequest` and from your tasks, so both build the client the same way. `createCatalogueClient` above is such a
  function.
- **Call your app's functions directly, never your storefront's URL.** A request to the storefront reaches the pods
  that serve your visitors, which is the load tasks exist to keep away from them.
- **Pass `ctx.signal` to every call that can take time,** so a cancel or a timeout stops the work.

## The context

| Member | Task | Durable task | What it does |
| --- | --- | --- | --- |
| `ctx.signal` | yes | yes | An `AbortSignal`. It aborts when the attempt times out, when the run is cancelled, and when the attempt's task pod stops. |
| `ctx.log.info`, `.warn`, `.error` | yes | yes | `(message, fields?)`. A line in the run's log. `fields` holds strings, numbers and booleans. See [Logs and traces](#logs-and-traces). |
| `ctx.idempotencyKey` | yes | yes | The same for every attempt of one run. Send it with a write to another system, so a retried attempt does not write twice. |
| `ctx.attempt` | yes | yes | 1 for the first attempt. |
| `ctx.trigger` | yes | yes | What started the run: `{ type: 'event', name, id }`, `{ type: 'cron', expression }` or `{ type: 'manual' }`. The same for every attempt. A direct run and a child run are `manual`. |
| `ctx.run(task, input)` | — | yes | Runs a task or a durable task as a child of this run and returns its output. A step. |
| `ctx.sleep(duration)` | — | yes | Sleeps: `'30s'`, `'10m'`. A step. |
| `ctx.waitForEvent(name, { match?, timeout })` | — | yes | Waits for the next event of that name whose payload has the fields of `match`. Returns the payload, or `undefined` after the timeout. A step. |
| `ctx.now()` | — | yes | A `Promise<Date>` that stays the same when `run` replays. A step. |
| `ctx.continueAsNew(input)` | — | yes | Ends this run and starts a new run of the same task with `input`. |

## Durable tasks

A durable task runs tasks as steps and keeps the result of each step. Here it imports every asset of an external
system, one page per child run:

```ts [src/runtime/server/tasks/importPage.ts]
import { z } from 'zod/v4';
import { fetchAssetPage, saveAssets } from '../client';
import { defineMediaSync } from '../middleware/defineMediaSync';

export default defineMediaSync.task({
  name: 'import-page',
  description: 'Imports one page of assets.',
  input: z.object({ cursor: z.string().nullable() }),
  on: { manual: false },
  retries: 3,
  run: async ({ cursor }, ctx) => {
    const page = await fetchAssetPage(cursor, { signal: ctx.signal });
    await saveAssets(page.items, { idempotencyKey: ctx.idempotencyKey });
    return { count: page.items.length, nextCursor: page.nextCursor };
  },
});
```

```ts [src/runtime/server/tasks/importAll.ts]
import { z } from 'zod/v4';
import { defineMediaSync } from '../middleware/defineMediaSync';
import importPage from './importPage';

export default defineMediaSync.durableTask({
  name: 'import-all',
  description: 'Imports all assets, one page at a time.',
  input: z.object({ cursor: z.string().nullable().default(null) }),
  concurrency: { max: 1 },
  run: async (input, ctx) => {
    let cursor = input.cursor;
    for (let page = 1; page <= 50; page++) {
      const result = await ctx.run(importPage, { cursor });
      if (!result.nextCursor) return { done: true };
      cursor = result.nextCursor;
    }
    return ctx.continueAsNew({ cursor });
  },
});
```

### How a durable task runs

`ctx.run`, `ctx.sleep`, `ctx.waitForEvent` and `ctx.now` are **steps**. The result of each step is recorded. When a
durable task waits, or its task pod restarts, `run` starts again from its first line. Each step it already took returns
its recorded result at once, without running again, until `run` reaches the first new step.

So:

- **The code between steps runs again on every replay.** It must have no side effects and do no heavy work. Put side
  effects in a task you run with `ctx.run`.
- **Decide only from the input and from step results.** A value that changes between replays, such as `Date.now()` or
  `Math.random()`, can send a replay down another path. Use `ctx.now()` for the time.
- **Do not change the order of the steps between deploys.** A run that waits during a deploy replays on the new code.
  If its steps no longer match what was recorded, the run fails. A change inside a task that a step runs is always
  safe.
- **A durable run lasts one hour at most,** its sleeps and waits included. For a longer process, end the run with
  `ctx.continueAsNew(input)`, which starts a fresh run with a short history. No single sleep or wait can outlast the
  hour.
- **A child that fails after its last retry makes `ctx.run` throw in the parent.** A durable task has no retries by
  default; its children retry as their own options say.
- **A child run cannot continue as new.** In a run started with `ctx.run`, `ctx.continueAsNew()` throws: return a value
  instead.
- **Start other tasks with `ctx.run`, not with `startTask()`.** A `startTask()` call between steps runs again on every
  replay and starts a new run each time.
- **Log lines are written again on each replay.** Each line carries the invocation it was written in, so you can tell
  a replayed line from a new one.

### Wait for an event

A durable task can wait for another system. Here it requests an export and waits until a webhook reports it ready:

```ts [src/runtime/server/tasks/publishExport.ts]
import { z } from 'zod/v4';
import { defineMediaSync } from '../middleware/defineMediaSync';
import publishFile from './publishFile';
import requestExport from './requestExport';

export default defineMediaSync.durableTask({
  name: 'publish-export',
  description: 'Requests an export, waits until it is ready, then publishes it.',
  input: z.object({ exportId: z.string() }),
  on: { event: 'media-sync.export-requested' },
  run: async ({ exportId }, ctx) => {
    await ctx.run(requestExport, { exportId });
    const ready = await ctx.waitForEvent<{ exportId: string; url: string }>('media-sync.export-ready', {
      match: { exportId },
      timeout: '30m',
    });
    if (!ready) throw new Error(`Export ${exportId} was not ready within 30 minutes.`);
    await ctx.run(publishFile, { url: ready.url });
    return { published: exportId };
  },
});
```

```ts [src/runtime/server/handlers/exportReady.ts]
import { defineEventHandler, emitTaskEvent } from '#imports';
import { readSignedBody } from '../client';

export default defineEventHandler(async (event) => {
  // The route answers anyone, so it checks the sender's signature before it trusts the body.
  const { exportId, url } = await readSignedBody(event);
  await emitTaskEvent('media-sync.export-ready', { exportId, url });
  return { received: true };
});
```

`match` compares top-level fields of the payload, each with a string, a number or a boolean. Its keys are plain field
names: letters, digits and `_`, not starting with a digit.

## Triggers

### Crons

```ts
on: { cron: '0 3 * * *' } // 03:00 UTC
on: { cron: { expression: '45 2-21 * * *', timeZone: 'Europe/Berlin' } }
on: { cron: ['0 6 * * 1-5', { expression: '0 12 * * *', timeZone: 'America/New_York' }] }
```

- A cron has five fields: minute, hour, day of month, month and day of week.
- A cron written as a string runs in UTC. Give a time zone, as an IANA name, for a schedule that must keep its local
  time when the clocks change.
- Two runs of one cron are at least 5 minutes apart. A shorter interval is a [build problem](#build-checks).
- A cron run starts with the input `{}`.
- Crons run only in production environments. In other environments and in local development they are off; see
  [Environments](/hosting/laioutr-cloud/tasks#environments) and [Run tasks locally](#run-tasks-locally).
- A cron that fires while its last run is still running starts a second run. Add `concurrency: { max: 1, whenFull:
  'skip' }` when runs must not overlap.

### Events

`on.event` names one event or a list. `emitTaskEvent(name, payload)` starts every task that lists the event, with the
payload as its input, and wakes the durable tasks that wait for it.

- The payload is a JSON object of at most 1,000,000 bytes.
- `emitTaskEvent()` does not check the payload against any schema. Each task the event starts checks it against its
  own input schema, and a run whose payload does not match fails without retries.
- An event reaches only the tasks of the environment it was emitted in.
- Start your event names with your app's segment, such as `media-sync.export-ready`, so they do not collide with
  another app's.

On Laioutr Cloud, an outside system can reach a task through an [incoming webhook](/apps/app-development/incoming-webhooks):
you declare it, and each verified delivery becomes an event. Elsewhere, or for a sender the webhook does not fit, use a
route of your app, which your module registers with `addServerHandler`. The route checks the caller and then calls
`emitTaskEvent()` or `startTask()`, as in [Wait for an event](#wait-for-an-event).

### Run now

With `on.manual` left at `true`, Cockpit offers **Run now** for the task, with a form drawn from its input schema. Set
it to `false` for a task that only makes sense as a step of another, like `import-page` above. Crons, events and your
code still start it.

### Concurrency

Without `concurrency`, runs of a task are not limited beyond the room on the task pods.

| Option | Meaning |
| --- | --- |
| `max` | At most this many runs of the task at once in the environment. |
| `by` | A field of the input. `max` then counts per value of that field: `{ max: 1, by: 'catalogId' }` runs one import per catalogue at a time. A plain field name: letters, digits and `_`, not starting with a digit. |
| `whenFull` | `'queue'` (default): a new run waits for a free place. `'skip'`: a new run that finds no place is cancelled, and shows as cancelled. |

## Start a task from server code

`startTask`, `emitTaskEvent` and `tasksAvailable` are server auto-imports. They work in any server code of your
build: routes, orchestr handlers, and tasks.

```ts [src/runtime/server/handlers/startImport.ts]
import { createError, defineEventHandler, startTask, tasksAvailable } from '#imports';
import { TaskInputError, TaskStartError } from '@laioutr-core/core-types/tasks';
import importAll from '../tasks/importAll';

export default defineEventHandler(async () => {
  if (!tasksAvailable()) {
    throw createError({ statusCode: 503, message: 'media-sync: imports need tasks, which this storefront does not have.' });
  }
  try {
    const handle = await startTask(importAll, {});
    return { runId: handle.runId };
  } catch (error) {
    if (error instanceof TaskInputError) throw createError({ statusCode: 400, data: error.issues });
    if (error instanceof TaskStartError) {
      throw createError({ statusCode: 503, message: 'media-sync: the import could not be confirmed. Check the runs before starting it again.' });
    }
    throw error;
  }
});
```

`startTask(task, input)` takes the definition you import from the task's file, so it starts only tasks of the same
build. It checks the input against the schema and returns as soon as the run is started, with a handle:

| Member | What it is |
| --- | --- |
| `runId` | The run's id. `undefined` when the run was not started (local development with tasks off). |
| `started` | `false` only in local development with tasks off. |
| `result()` | Waits until the run ends and gives its output. After `ctx.continueAsNew()`, it follows to the last run. It rejects when the run fails. |

`result()` waits for the whole run. Do not await it in a request a visitor waits for.

What `startTask()` and `emitTaskEvent()` throw:

| Error | When | What to do |
| --- | --- | --- |
| `TaskInputError` | The input does not match the schema, is not JSON, or is larger than 1,000,000 bytes. Only `startTask()`. | Its `issues` hold the zod issues; a route can answer 400 with them. |
| `TasksUnavailableError` | The build has no task engine: a storefront not on Laioutr Cloud. | Call `tasksAvailable()` first where your app must also work without tasks. |
| `TaskStartError` | The task engine did not confirm the start within 5 seconds, or answered with an error. Its `cause` holds what went wrong. | **The run can still start.** Do not start it again blindly: you may get two runs. |
| `Error` | The task is not a task of this build, or the event payload is larger than 1,000,000 bytes. | Fix the code: register the task's folder, or send a smaller payload. |

The error classes come from `@laioutr-core/core-types/tasks`.

## What your task must handle

A task runs on machines that restart, behind networks that fail. The platform does not drop a started run silently:
it completes, fails or is cancelled. In return, your code must handle the following.

- **A task can run more than once.** A failed attempt is retried from its first line. An attempt whose task pod is
  lost, because it ran out of memory or its machine was replaced, is retried or started again from its first line.
  Make the work idempotent: send `ctx.idempotencyKey` with every write to another system, or save your progress and
  continue from it.
- **One start can become two runs.** After a `TaskStartError` the run can still start, so starting again can give two
  runs. An event emitted twice starts its tasks twice. Each run has its own `ctx.idempotencyKey`. Where two runs must
  never overlap, use `concurrency`.
- **`ctx.continueAsNew()` can, rarely, start the next run twice,** when the task pod is lost between starting the next
  run and ending this one. Keep each run of a chain idempotent.
- **Runs have no promised order.** Runs of a task run side by side and end in any order. Where order matters, run the
  steps one after another in a durable task.
- **A durable task replays.** See [How a durable task runs](#how-a-durable-task-runs).
- **A cancel, a timeout or a stopping task pod aborts `ctx.signal`.** Stop the work when it aborts.
- **No personal data in inputs, outputs, log lines, error messages or event payloads.** They are kept with the run and
  shown in Cockpit. Pass an id, and read the person's data when the task runs.

[Deploys and restarts](/hosting/laioutr-cloud/tasks#deploys-and-restarts) says what happens to runs when you deploy.

## Test a task without an engine

`runTaskForTest` from `@laioutr-core/frontend-core/testing` runs a task the way the engine runs it, in your test
process:

```ts [src/runtime/server/tasks/publishExport.test.ts]
import { runTaskForTest } from '@laioutr-core/frontend-core/testing';
import { describe, expect, it, vi } from 'vitest';
import publishExport from './publishExport';

// The child tasks run for real, so the client they call is mocked.
vi.mock('../client');

describe('publish-export', () => {
  it('publishes the export once it is ready', async () => {
    const result = await runTaskForTest(
      publishExport,
      { exportId: 'e1' },
      { events: { 'media-sync.export-ready': [{ exportId: 'e2', url: 'https://example.com/e2' }, { exportId: 'e1', url: 'https://example.com/e1' }] } },
    );
    expect(result.output).toEqual({ published: 'e1' });
    expect(result.children.map((child) => child.taskName)).toEqual(['request-export', 'publish-file']);
  });

  it('fails when the export is not ready in time', async () => {
    await expect(runTaskForTest(publishExport, { exportId: 'e1' })).rejects.toThrow('not ready within 30 minutes');
  });
});
```

What it does:

- It checks the input against the schema and throws `TaskInputError` when it does not match.
- It replays a durable task from its first line after each new `ctx.run`, `ctx.sleep` or `ctx.waitForEvent`, as the
  engine does, so a test sees the effect of code between steps. A `ctx.now()` does not start a replay.
- `ctx.run` runs the child task directly. `ctx.sleep` moves a virtual clock and does not wait. `ctx.now()` reads that
  clock.
- `ctx.waitForEvent` takes the first payload in `events[name]` that matches `match`. With none, it returns `undefined`
  and moves the clock by the timeout.
- `ctx.continueAsNew()` ends the test run; the result's `continuedAs` holds the next input.
- An error thrown in `run` is thrown to the test. There are no retries.
- `ctx.signal` never aborts, and `ctx.idempotencyKey` is `test-run-<task id>`.

Options: `attempt` sets `ctx.attempt` (default 1), `trigger` sets `ctx.trigger` (default `{ type: 'manual' }`), `events` holds the payloads per event name, and `now` is the start
of the virtual clock.

The result holds `output`, `logs` (each line with its level, message, fields and invocation), `invocations`,
`children` (each child's task name and input), `continuedAs` and `sleptMs`.

A task file imports its chain, and the chain comes from `#imports`. Run these tests in the same test setup as your
app's other server code, which resolves `#imports`.

## Run tasks locally

Tasks are off in `nuxi dev` by default: the dev server starts no task engine and downloads nothing. Turn them on in
`nuxt.config`, or with `LAIOUTR_TASKS_DEV=1`:

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  laioutr: {
    tasks: { dirs: ['laioutr-tasks'], dev: true },
  },
});
```

Then, if the build has at least one task, the dev server starts a local task engine, registers the build's tasks and
runs them itself. Its log then says `[laioutr] Local task engine: tasks registered: …`.

- **macOS or Linux, on x64 or arm64, with Node.js 22 or newer.** On Windows, run the project in WSL.
- **The first start downloads about 100 MB.** The engine keeps its data per project in
  `node_modules/.cache/laioutr-tasks/`. Each start writes a token to the system keyring (the Keychain on macOS).
- **Crons do not run locally,** because your local settings often reach a real shop or a real backend. Set
  `LAIOUTR_TASK_CRONS=on` to run them. **Run now**, events and `startTask()` work.
- **Nuxt restarts when you add or remove a task file.** An edit of a task file reloads the server, as for any server
  file.

### The page `/__laioutr/tasks`

With local tasks on, the dev server serves `/__laioutr/tasks`. It lists the tasks of the build with their crons and
events, offers **Run now** with a JSON input for each task that allows it, and shows the last 20 runs of the past
24 hours: status, input, output, error and up to 100 log lines each, every line marked with its invocation. Problems
the build found in your task files are listed above the tasks.

::warning
**The page has no sign-in.** With `nuxi dev --host`, anyone who reaches your dev server can read your runs' inputs and
outputs and start tasks.
::

### With tasks off

In `nuxi dev` with tasks off, or when the local engine could not start:

- `startTask()` still checks the input. It then logs one warning and returns a handle with `started: false`. Its
  `result()` rejects with `TasksUnavailableError`.
- `emitTaskEvent()` logs one warning and does nothing.
- The two share that warning: the dev server logs it once, for whichever of them is called first.

A built storefront never does this: without a task engine, both throw `TasksUnavailableError`.

### When the local engine does not start

The dev server never fails because the engine cannot start. When it cannot, it logs one warning that names the cause,
and runs on with tasks off:

| Cause | Fix |
| --- | --- |
| Native Windows | Run the project in WSL. |
| Another operating system or CPU than those above | None: tasks stay off there. |
| The download failed: offline, or behind a proxy | The download does not use `HTTPS_PROXY`. The warning says how to use a copy you downloaded yourself. |
| The engine did not start within 120 seconds | Restart `nuxi dev`. If it happens again, see the next row. |
| A dev server that was killed hard left the engine's database running, which blocks the next start | Stop the process that uses the data folder the warning names. |
| A port was taken | Restart `nuxi dev`. |

## Build checks

`nuxt build` checks every task file and reports one line per problem, each naming its file. It reports a problem when:

- a file's default export is not a task definition;
- a name is not lowercase words joined by `-`, or two tasks have the same id;
- the input is not a zod object schema;
- an app's task is defined through another app's chain, or a project's task through an app's chain;
- `runtime` is set, a durable task has a `weight`, or a weight is not 1 to 5;
- a timeout is not a duration of 1 second to 1 hour, or `retries` is not a whole number of 0 or more;
- `concurrency.max` is not a whole number of 1 or more, or `concurrency.by` is not a field of the input;
- a cron does not have five fields, is not valid in its time zone, runs more often than every 5 minutes, or belongs
  to a task whose input does not accept `{}`.

Since version 0.99.0, a problem in a task file does not stop the build. The build log gets a warning that says
`The build goes on, but its build manifest lists no tasks, so no task of this build runs.`, followed by
`The tasks of this build have problems:` and the problem lines. The build manifest is then written without a task
list, so no task of that build runs, including the tasks without a problem. Up to version 0.98.0, the same problems
failed the build on every host.

Two problems still stop the build: two apps with the same app segment, and a project task folder named
`server/tasks`.

In `nuxi dev` the problems of a task file are warnings, and the tasks without a problem still run. The two problems
that stop the build stop `nuxi dev` as well.

Every build writes `.output/laioutr/build-manifest.json`, which lists its tasks for Cockpit. It may be 256 KiB at
most. Above that, the build logs the same warning, which says how large the task part is, and writes the manifest
without a task list. Shorten task descriptions or input schemas. When the manifest cannot be written at all, the
build removes the file, logs a warning and goes on, and no task of that build runs.

A build with tasks on a Nitro preset that does not run on Node writes a build manifest without a task list and
checks no task file. It logs a warning, and none of its tasks run.

### Installed packages in the build manifest

::since-version{version="0.98.0" packages="@laioutr-core/frontend-core" changelog="frontend"}
::

The build manifest also names what the build installed, under `packages`: `@laioutr-core/frontend-core` and, where
the build can resolve them, `@laioutr-core/canonical-types`, `@laioutr-core/cloud-runtime` and every app of the
project's `laioutrrc.json`. Each entry maps the package name to the installed version. A build without tasks writes
the manifest too, with an empty task list. When the build cannot read what it installed, it logs a warning and writes
the manifest without `packages`.

```json [.output/laioutr/build-manifest.json]
{
  "schemaVersion": 1,
  "tasks": [],
  "packages": {
    "@laioutr-core/frontend-core": "0.98.0",
    "@acme/shop": "1.2.0"
  }
}
```

The type is `BuildManifest` from `@laioutr-core/core-types/build-manifest`. `packages` is optional there.

## Logs and traces

Each `ctx.log` line goes two ways:

- into the run's log, which Cockpit and `/__laioutr/tasks` show. A message longer than 1,000 characters is cut there
  and ends with `…[cut]`;
- to the console, in full, through `console.info`, `console.warn` or `console.error` as its level says. The line is a
  JSON object: `message` first, then your fields, `taskId`, `runId`, `attempt` and `invocation`.

Each attempt is a span `laioutr.task.run` of kind consumer, with the attributes `laioutr.task.id`,
`laioutr.task.attempt`, `laioutr.task.run_id` and `laioutr.task.kind`. It starts a trace of its own. When your code
started the run, the span links to the span that started it: `laioutr.task.start` for `startTask()`,
`laioutr.task.emit` for `emitTaskEvent()`.
