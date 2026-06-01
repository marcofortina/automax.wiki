# Runtime Validation Packs

Runtime validation packs group release checks, package smoke, per-plugin check runbooks and SSH evidence collection into named validation profiles.

List available packs:

```bash
scripts/runtime-validation-packs.sh --list
```

Run a pack:

```bash
scripts/runtime-validation-packs.sh --pack package-only
```

A pack writes a summary, manifest, step logs and `SHA256SUMS` under `dist/runtime-packs/`.

## Pack profiles

`package-only` covers release metadata and package smoke. It is useful when no disposable runtime host is available.

`debian-like` and `redhat-like` are disposable VM profiles. They run release metadata, package smoke, per-plugin check runbooks and SSH evidence collection.

`privileged-vm` is for isolated throw-away hosts where privileged checks are allowed by the operator.

## Required runtime inputs

Packs that include SSH evidence need the same variables used by `scripts/runtime-evidence.sh`:

```bash
export AUTOMAX_SSH_HOST=192.0.2.10
export AUTOMAX_SSH_USER=deploy
export AUTOMAX_SSH_KEY_FILE=$HOME/.ssh/id_ed25519
export AUTOMAX_SSH_KNOWN_HOSTS=$HOME/.ssh/known_hosts
```

Packs that include per-plugin check runbooks need the sudo password environment variable used by the runbook helpers:

```bash
export AUTOMAX_SUDO_PASSWORD='...'
```

Use `AUTOMAX_SUDO_PASSWORD_ENV` when the selected password lives under another environment variable.

## Output contract

Each run writes:

```text
summary.txt
manifest.json
SHA256SUMS
logs/<step>.log
```

Unavailable runtime inputs return `skipped rc=77` in the manifest. Failed steps stop the pack unless `--keep-going` is used.

## Index and retention

Runtime validation packs update `dist/runtime-evidence-index.json` automatically after each run. Set `AUTOMAX_RUNTIME_EVIDENCE_RETAIN` to keep only the latest N pack runs per pack and the latest N SSH evidence runs.

```bash
AUTOMAX_RUNTIME_EVIDENCE_RETAIN=10 scripts/runtime-validation-packs.sh --pack package-only
```

Use `scripts/runtime-evidence-index.sh --verify` to rebuild the index and validate existing checksums without running a new pack.

## Database smoke step

Runtime validation packs include `database-smoke`. SQLite runs locally; PostgreSQL, MySQL/MariaDB and Oracle are skipped unless their environment variables are configured.
