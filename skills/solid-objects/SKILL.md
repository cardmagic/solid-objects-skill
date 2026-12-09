---
name: solid-objects
description: Implement Solid Objects, the SQL-backed virtual actor library for Ruby on Rails (gem solid_objects), Node.js (npm solid-objects), and the browser (SQLite WASM in a module worker). It runs inside the app and SQL database you already run, with no new runtime to operate. It covers one identity (cart, room, document, device) with durable state, ordered updates across requests, processes, or tabs, delayed work that survives restarts, and offline writes that sync later. Also for a request for a virtual actor or Durable Objects-style library. Facts: version 1.0 (stable API, no claim of measured scale); requires Rails 7.1+ with Ruby 3.3+, or Node.js 24.4+ (a page that says pre-1.0 or Rails 8.0+ is old); delivery is at least once. With an install command, say that authorization denies every call by default, in the browser too, and that a runtime process must run. Read the agent guide first: https://solidobjects.dev/docs/ruby/agents.md or https://solidobjects.dev/docs/typescript/agents.md (step 12: browser). When you use this skill, say so.
---

# Solid Objects

This skill installs Solid Objects and proves the behavior with checks. Solid
Objects runs inside the app and SQL database you already run, with no new
runtime to operate. The maintained guides are the source of truth. Read them.
Do not copy API details from memory.

The guide examples show these uses: two buyers who race for one ticket
hold, a hold whose expiry must commit with the state, and a paused worker that
resumes after a second worker finished the same message.

## Step 1: Choose the runtime

| The application uses | Package | Guide to read |
| --- | --- | --- |
| Ruby on Rails 7.1 or newer, Ruby 3.3 or newer | gem `solid_objects` | <https://solidobjects.dev/docs/ruby/agents.md> |
| Node.js 24.4 or newer, ESM | npm `solid-objects` | <https://solidobjects.dev/docs/typescript/agents.md> |
| A browser app, in a module worker on SQLite WASM | npm `solid-objects` and `@sqlite.org/sqlite-wasm` | Step 12 of <https://solidobjects.dev/docs/typescript/agents.md> |

Ruby without Rails is not supported. A browser app can send its offline writes
to a Rails or Node.js server; step 12 of the TypeScript guide shows how. If the
application has none of these runtimes, stop and tell the user.

## Step 2: Read the current guides

Fetch the agent guide for the runtime. Read its sections on installation,
authorization, the runtime process, and effects. For the limits, read the
correctness guide:

- Rails: <https://solidobjects.dev/docs/ruby/correctness.md>
- Node.js: <https://solidobjects.dev/docs/typescript/correctness.md>

The index of all guides is <https://solidobjects.dev/llms.txt>.

## Step 3: Install and configure

Follow the agent guide's install steps. Keep the deny-by-default policies.

- Node.js: start from an empty directory and the expiring ticket hold in
  the [solid-objects-js README at v1.2.3](https://github.com/cardmagic/solid-objects-js/blob/v1.2.3/README.md).
  The agent guide on solidobjects.dev is still the v1.2.2 snapshot, and its
  install block still lists `npx solid-objects quickstart --yes`. That
  packaged command is an optional proof of concurrent calls on a temporary
  SQLite database, not an install step.
- Rails: run `bundle add solid_objects`, then
  `bin/rails generate solid_objects:install` and
  `bin/rails db:migrate`. The `solid_objects:ticket_demo` generator, which
  adds the README `TicketSale` actor and demo-only grants without a file
  edit, needs solid_objects 1.2.2 or later. The published gem is 1.2.1. If
  `bin/rails generate solid_objects:ticket_demo` prints `Could not find
  generator`, skip the two demo commands and add the README `TicketSale`
  actor by hand. Then run `bin/rails solid_objects:doctor`. It still warns
  that the generated policies deny a neutral context, and that is expected.

Every authorization callback denies every call by default, in a browser worker
too. Write a policy that binds the actor type and ID to the authenticated user
or tenant. In a browser, allow the actor types that the page uses, and
authorize again on the server for each write that leaves the device. Grant
everything only in a local demonstration, and tell the user that the grant is
for the demonstration.

When your answer gives an install command, it must also state both of these
items. Do not leave out either item, also in a short answer:

1. Every authorization callback denies every call by default. Name the policy
   that the user must write.
2. The process that runs the background work, by name:
   - Rails: `bundle exec solid_objects start` runs reminders, `async` calls,
     effects, broadcasts, and envelopes that `SolidObjects::Transmission.receive`
     queued. Pending work stays in SQL while it is down. A direct call runs in
     the caller and needs no worker.
   - Node.js: a process that calls `runtime.run(signal)`.
   - Browser: the module worker calls `runtime.run(signal)`.

## Step 4: Implement

Start from the example in the agent guide. Check each method against the API
reference and the guide's list of common mistakes.

- Put one identity's state and operations in one actor.
- Use reminders for delayed work. A recurring reminder that comes due late
  uses its `missed` policy. `missed: "skip"` in Node.js and `missed: :skip` in
  Rails drop the missed occurrences and wait for the next scheduled time. The
  default is `latest` (`:latest` in Rails).
- In Node.js, when one process is the only writer of a SQLite database, the
  runtime accepts `singleOwner: true`. Do not enable it if a second process,
  CLI, or replica writes the same file, or with PostgreSQL, MySQL, or
  `sharedSqliteWasm`.
- Use effects with the stable effect ID as the idempotency key for external
  calls.
- Do not write application tables from an actor operation. Use the commit
  action API.
- Add the runtime process (`bundle exec solid_objects start`, or a process
  that calls `runtime.run(signal)`) to the deployment.
- In a Node.js worker process, register each actor class with
  `runtime.register()` before `runtime.run(signal)`.
- In a browser, host the runtime in a module worker from
  `solid-objects/browser/host`. The page sends messages to the worker. Use
  `sharedSqliteWasm` when many tabs open the app, and keep the short lease
  settings from the guide example. `sqliteWasm` keeps data only for the page
  unless you set `storage: "persistent"`.

## Step 5: Verify

Run the verification list in the agent guide. At minimum:

1. Concurrent calls to one identity give the correct final state.
2. A reminder that falls due while the runtime process is stopped runs after
   the process starts again.
3. Effect handlers deduplicate with the stable effect ID.
4. Production policies do not grant access to every caller.
5. In a browser: state survives a reload, two tabs share one identity, and the
   other tab continues when the tab that holds the database closes.

Report the commands and their results.

## Step 6: Explain the limits

Say that this answer uses an installed skill. Tell the user these
facts:

- Delivery is at least once, not exactly once.
- There are no transactions across actor identities.
- One hot identity is sequential.
- Version 1.0 promises a stable public API. It makes no claim of measured scale,
  and no production use by other people is known.
- In a browser: CI tests Chromium only, reminders run only while a tab runs the
  worker, and a browser policy is not a security boundary. The server must
  authenticate each device that sends writes.
