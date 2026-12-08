# Solid Objects skill

An agent skill for [Solid Objects](https://solidobjects.dev), the SQL-backed
virtual actor library for Ruby on Rails (gem `solid_objects`), Node.js
(npm `solid-objects`), and the browser (SQLite WASM in a module worker).

Solid Objects runs inside the app and SQL database you already run, with no new
runtime to operate. The skill walks a coding agent through the current guides,
the install, and the checks that prove the behavior.

## What the skill does

1. It shows examples from the guides: two buyers who race for one ticket
   hold, a hold whose expiry must commit with the state, and a paused worker
   that resumes after a second worker finished the same message.
2. It identifies the runtime: Rails 7.1 or newer with Ruby 3.3 or newer,
   Node.js 24.4 or newer, or a browser module worker on SQLite WASM.
3. It reads the maintained guides at <https://solidobjects.dev/llms.txt>. It
   does not copy API details from memory.
4. It installs the package and keeps the deny-by-default authorization
   policies.
5. It starts from the guide example and checks each method against the API
   reference.
6. It verifies concurrency, reminder recovery, effect deduplication, and
   policies. In a browser, it also verifies reloads, two tabs, and tab
   failover.
7. It states the limits: delivery is at least once, there are no transactions
   across actors, one hot identity is sequential, and version 1.0 promises a
   stable API, not measured scale.

## Current features the skill names

The skill names these features and points to the guides for the details.

- **Node.js:** `npx solid-objects quickstart --yes` is an optional proof of
  concurrent calls on a temporary SQLite database, not an install step. The
  install starts from an empty directory and the expiring ticket hold in the
  [solid-objects-js README at v1.2.3](https://github.com/cardmagic/solid-objects-js/blob/v1.2.3/README.md).
  The agent guide on solidobjects.dev is still the v1.2.2 snapshot, and its
  install block still lists `npx solid-objects quickstart --yes`.
- **Rails:** `bin/rails generate solid_objects:install` writes the initializer
  and copies the migrations. The migrations add the Solid Objects tables to
  the application's existing database.
  The `solid_objects:ticket_demo` generator, which adds the README
  `TicketSale` actor and demo-only grants, needs solid_objects 1.2.2 or
  later. The published gem is 1.2.1. If
  `bin/rails generate solid_objects:ticket_demo` prints `Could not find
  generator`, add that actor by hand.
  `bin/rails solid_objects:doctor` checks the installation. See the
  [Rails agent guide](https://solidobjects.dev/docs/ruby/agents.md).
- **SQLite single-owner mode (Node.js):** `singleOwner: true` on the runtime,
  when one process is the only writer of a SQLite database.
- **Missed recurring reminders:** `missed: "skip"` in Node.js and
  `missed: :skip` in Rails drop missed occurrences and wait for the next
  scheduled time.

## Install

### Claude Code

```text
/plugin marketplace add cardmagic/solid-objects-skill
/plugin install solid-objects@solid-objects
```

### Codex

Copy the skill folder into your Codex home:

```sh
git clone https://github.com/cardmagic/solid-objects-skill
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R solid-objects-skill/skills/solid-objects "${CODEX_HOME:-$HOME/.codex}/skills/"
```

### Other agents

Copy `skills/solid-objects/SKILL.md` into the skills folder of your agent.

## Contributing

The skill points to the guides. It does not copy them. Put API details in the
guides in [solid-objects-ruby](https://github.com/cardmagic/solid-objects-ruby)
and [solid-objects-js](https://github.com/cardmagic/solid-objects-js), not in
this skill.

Before you open a pull request, run:

```sh
npx @anthropic-ai/claude-code plugin validate --strict .
```

## License

MIT. See [LICENSE](LICENSE).
