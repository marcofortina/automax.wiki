# Design Decisions

This page records the main technical decisions behind Automax. It is intentionally decision-oriented; stable reference material belongs in GitHub Pages.

## Jobs and runtime inputs are external to the source tree

Automax installs an engine, a CLI, builtin plugins and schemas. Operational inputs are external:

- job YAML;
- static inventory YAML or dynamic inventory provider definitions;
- variables YAML;
- secrets YAML.

Example:

```bash
automax run   --job /srv/automax/jobs/deploy.yaml   --inventory /srv/automax/inventory/prod.yaml   --vars /srv/automax/vars/prod.yaml   --secrets /srv/automax/secrets/prod.yaml
```

Rationale: the same installed engine must run different automation repositories without coupling job, inventory, variable or secret definitions to the Python package.

## Job model: task / step / substep

The execution hierarchy is:

```text
Job
  Task[]
    Step[]
      Substep[]
```

Task, step and substep IDs must be stable because they are used in state, resume and troubleshooting.

## One SSH connection per step

A step opens one SSH connection and executes all its substeps in that step context. The connection is closed after the step.

Rationale:

- limits long-lived SSH state;
- gives clear failure boundaries;
- preserves context between substeps in the same step;
- avoids accidental global shell state across unrelated steps.

## Runtime context is explicit, not shell magic

Automax should not rely on hidden shell state between steps. Values that must survive should be stored as outputs, registered values, artifacts or state.

## Runtime flow control is explicit

Jobs can branch and loop inside the YAML DSL without hiding control flow inside
shell scripts:

- scalar `if` / `then` / `else` chooses one nested substep branch after previous
  registered outputs are available;
- list-style `if` supports ordered `when` branches plus an optional final `else`,
  matching normal `IF` / `ELSE IF` / `ELSE` pseudocode without duplicate YAML keys;
- `switch` / `case` / `default` selects one branch when several paths compare
  the same value;
- `retry` / `do` repeats a nested block until all children succeed or attempts
  are exhausted;
- `for` / `in` / `do` repeats nested substeps over a list value, including lists
  returned by `*.list` and facts plugins;
- loop bodies expose the declared variable name, `item`, and `loop.index`,
  `loop.index0`, `loop.first`, `loop.last`, `loop.length`;
- `break` and `continue` control only the active `for` loop;
- `block` groups nested substeps under one condition, tag set or logical id;
- `set` / `let` stores flow values without shell glue;
- `echo` prints operator-visible rendered values without invoking a command plugin;
- `assert` raises a deliberate flow failure when a native Jinja condition is false;
- `sleep` pauses without shelling out to `sleep`;
- `noop` records explicit no-op branches or placeholders;
- `fail` raises a deliberate flow failure with a rendered message;
- `try` / `rescue` / `always` keeps recovery and teardown in YAML;
- plugin results remain available through `register` and `outputs.*`, so flow
  commands reuse the same result contract.

Flow nodes do not run plugins themselves. They select, retry, repeat, group, assign, print, pause or
control nested substeps, which keeps state, resume diagnostics and output
registration based on the same plugin result model.

## State store is local SQLite by default

Each run receives a generated run ID and writes state below a state directory, usually `.automax/runs/<run-id>/`.

Rationale:

- resume requires persisted execution state;
- local SQLite is simple and inspectable;
- no central database is required by the default product model;
- a centralized state backend can be designed later if multi-controller execution requires it.

## Inventory providers are explicit

Inventory can be static or dynamic. Supported provider families are:

- `file`: load inventory from a YAML file;
- `command`: execute a controller-side command and parse YAML or JSON output;
- `http`: fetch inventory from an HTTP endpoint returning YAML or JSON.

Rationale: host discovery is infrastructure-specific. Automax should support dynamic host discovery without baking cloud or CMDB assumptions into the engine.

## Secret providers are explicit

Supported secret providers are:

- `env`: read from environment variables;
- `file`: read from local files;
- `command`: execute a controller-side command and use stdout as the secret value;
- `vault`: read through the HashiCorp Vault CLI;
- `aws_secrets_manager`: read through the AWS CLI;
- `azure_key_vault`: read through the Azure CLI;
- `gcp_secret_manager`: read through the Google Cloud CLI;
- `onepassword`: read through the 1Password CLI.

Command and external secret manager providers run on the controller. They stay explicit, timeout-bound and maskable in runtime state and output.

## Canonical plugin names only

Public plugin names should be explicit and canonical, for example:

```text
fs.file.template
fs.dir.create
fs.dir.remove
fs.file.create
fs.file.remove
fs.file.line.check
fs.path.stat
fs.permission.mode.check
fs.permission.mode.set
fs.symlink.create
fs.symlink.get
fs.symlink.remove
system.systemd.daemon.reload
database.sqlite.query
```

Rationale: clean DSL, clean docs, and predictable automation files.

## Error interpretation is separate from failure handling

Automax separates result interpretation from control flow:

- `errorPolicy` normalizes plugin results, return codes and stdout/stderr diagnostics;
- `retry` decides whether a failed result should be attempted again;
- `failurePolicy` decides whether execution stops or continues if the node still fails.

This keeps enterprise validators and prechecks usable when some non-zero return codes or diagnostic lines are expected. For example, an Oracle RAC precheck can return `rc=1` while containing only known diagnostics. Automax can mark that substep as `warning` and continue, while still failing on unexpected `ORA-*` or `CRS-*` diagnostics.

## Security scanning is part of the release gate

The repository runs CodeQL in addition to unit tests, documentation builds, packaging smoke checks and Python compatibility guards.

## Generated plugin reference

Plugin metadata is the source of truth for generated plugin documentation. Manual docs explain behavior and examples; generated docs list canonical parameters.

## Deploy plugins require real workflow evidence

Automax already has the primitives required for deploy flows:

- `data.transfer.upload`;
- `data.archive.tar.extract`;
- `fs.symlink.create`;
- `system.service.restart`;
- `network.http.check`;
- `network.http.wait`.

Dedicated `deploy.*` plugins should be introduced only after real workflows show the right abstraction.
