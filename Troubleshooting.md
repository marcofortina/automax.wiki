# Troubleshooting

This page collects operational troubleshooting notes from real runs.

## `python -m pytest -q` fails with `No module named pytest`

Cause: the virtual environment was created with documentation dependencies only, or without development extras.

Fix:

```bash
python -m pip install -e '.[dev]'
python -m pytest -q
```

## `mkdocs build --strict` cannot find Material, pymdownx or mkdocstrings

Cause: docs dependencies are not installed in the active virtual environment, or the system `mkdocs` command is being used.

Fix:

```bash
python -m pip install -e '.[docs]'
NO_MKDOCS_2_WARNING=1 mkdocs build --strict
```

Or explicitly:

```bash
.venv/bin/python -m pip install -e '.[docs]'
NO_MKDOCS_2_WARNING=1 .venv/bin/mkdocs build --strict
```

## Debian/Ubuntu reports `externally-managed-environment`

Cause: pip is trying to install into the system Python.

Fix:

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip setuptools wheel
python -m pip install -e '.[dev]'
```

Do not use `--break-system-packages` for normal development.

## GitHub Pages action fails with `Get Pages site failed`

Cause: GitHub Pages may not be enabled/configured for GitHub Actions.

Fix options:

- use `actions/configure-pages` with `enablement: true`;
- or enable it once manually in repository settings:
  - Settings -> Pages -> Build and deployment -> Source: GitHub Actions.

## Node.js 20 action deprecation warnings

Cause: unsupported GitHub Actions major versions may run on Node.js 20.

Fix: use current major versions that support Node.js 24, for example:

```text
actions/checkout@v6
actions/setup-python@v6
actions/configure-pages@v6
actions/upload-pages-artifact@v5
actions/deploy-pages@v5
```

## `automax resume` does not do what was expected

Check which mode is being used:

```bash
automax resume <run-id>
automax resume <run-id> --skip-successful
automax resume <run-id> --only-failed
automax resume <run-id> --from task.x:step.y:substep.z
```

Use:

```bash
automax runs show <run-id>
```

to inspect the failed node and available resume hints.

## A failed substep needs manual repair

Render the selected job scope and copy/pasteable recovery commands before
restarting from the following checkpoint:

```bash
automax inventory show --job job.yaml --inventory inventory.yaml --limit web01
automax secrets check --job job.yaml --inventory inventory.yaml --secrets secrets.yaml
automax vars render --job job.yaml --inventory inventory.yaml --limit web01
automax plan --diff --job job.yaml --inventory inventory.yaml --limit web01
automax commands render --job job.yaml --inventory inventory.yaml --limit web01
```

The rendered commands are masked for known secrets. Plugins that cannot safely
render a deterministic shell command are reported as unavailable with an explicit
reason instead of printing a guessed command. `plan --diff` also lists selected
substeps that have no deterministic file diff so operators can see the whole job
scope.

## First SSH run fails on unknown host key

Real runs reject unknown host keys. Prepare and verify a known_hosts file first:

```bash
automax ssh known-hosts scan --host web01.example.com --output ~/.ssh/automax_known_hosts
```

Then point the inventory or SSH settings to that file with
`missing_host_key_policy: reject`.

## Artifact files contain masked values

This is expected when output contains values known to the secret masking layer. Automax should prefer masking over leaking secrets.


## Network DNS config refuses symlinked resolv.conf

`network.dns.config` intentionally refuses to overwrite a symlinked
`/etc/resolv.conf` when `backend: auto` is used. Identify the real DNS manager
first: systemd-resolved, NetworkManager, resolvconf, cloud-init or a plain file.
Then choose the matching backend or use `force: true` only in a controlled lab.

## Partition changes are not visible

Use `storage.block.partition.scan` after partition changes. The plugin runs `partprobe`
with a `blockdev --rereadpt` fallback and can wait for `udevadm settle`. If the
kernel still keeps the previous table, check mounted filesystems, holders and
multipath maps before retrying.


## System operation recovery

For privileged system operations, prefer the purpose-built plugin family before
falling back to `command.remote.run`. LVM, network, PKI, package pinning, mount, log
and mail plugins expose `commands render` output and either `plan --diff` previews
or explicit no-diff reasons. `notify.mail.send` runs on the Automax controller, so SMTP
secrets and attachment paths must be available locally.
