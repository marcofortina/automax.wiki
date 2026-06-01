# Runtime Smoke Tests

Automax has unit tests, but SSH automation must also be validated against real hosts.

The base runtime smoke script is:

```bash
scripts/ssh-smoke.sh
```

The runtime evidence suite wraps the SSH smoke and exports portable evidence:

```bash
scripts/runtime-evidence.sh
```

Runtime validation packs group release metadata, package smoke, per-plugin check runbooks and SSH evidence collection:

```bash
scripts/runtime-validation-packs.sh --pack debian-like
```

## Required environment

Minimum non-privileged smoke:

```bash
export AUTOMAX_SSH_HOST=192.0.2.10
export AUTOMAX_SSH_USER=deploy
export AUTOMAX_SSH_KEY_FILE=$HOME/.ssh/id_ed25519
export AUTOMAX_SSH_HOST_KEY_POLICY=reject
./scripts/ssh-smoke.sh
```

Use a disposable VM or lab host. Do not run privileged smoke on production systems.

## What the base smoke should cover

The non-privileged smoke should validate safe primitives:

- `command.remote.run`;
- filesystem operations in a temporary remote directory;
- archive creation/extraction under a temporary remote directory, including standalone gzip/bzip2/xz helpers;
- upload/download/sync transfer operations;
- check/wait behavior;
- artifacts capture;
- timeout handling;
- state and resume-compatible run layout.

## Optional privileged smoke

Privileged checks should be explicitly enabled.

Package manager smoke:

```bash
export AUTOMAX_SSH_SMOKE_PKG=1
./scripts/ssh-smoke.sh
```

Systemd smoke:

```bash
export AUTOMAX_SSH_SMOKE_SYSTEMD_SERVICE=ssh
./scripts/ssh-smoke.sh
```

User/group smoke:

```bash
export AUTOMAX_SSH_SMOKE_PRIVILEGED=1
./scripts/ssh-smoke.sh
```

Only run these on disposable systems or dedicated test VMs.

## Expected evidence

Before the smoke run, generate a masked review pack for the selected job and
inventory. For the normal SSH smoke evidence workflow, run the suite directly:

```bash
AUTOMAX_SSH_HOST=192.0.2.10 \
AUTOMAX_SSH_USER=deploy \
scripts/runtime-evidence.sh
```

The suite runs `scripts/ssh-smoke.sh`, exports Markdown and JSON evidence,
creates an evidence ZIP bundle and writes `SHA256SUMS` under
`dist/runtime-evidence/`. Operators can still run the individual commands when
collecting evidence manually:

```bash
automax review --job job.yaml --inventory inventory.yaml --output review.md
automax plugins coverage --format=markdown --output plugin-coverage.md
automax plugins coverage --strict
automax runs export <run-id> --output evidence.md
automax runs export <run-id> --format json --output evidence.json
automax runs bundle <run-id> --output automax-evidence.zip
```

The bundle should be accompanied by a short operator note:

```text
Date:
Commit:
Host OS:
Python version:
Smoke mode: base / package / systemd / privileged
Result:
Notes:
```

## Failure handling

If the smoke fails:

1. keep the run ID;
2. inspect state with `automax runs show <run-id>`;
3. inspect artifacts with `automax artifacts list <run-id>`;
4. retry with `automax resume <run-id> --only-failed` if appropriate;
5. document the failure in Troubleshooting if it is environment-specific.

## Storage and host prerequisite smoke

Run these only on disposable lab hosts or throw-away block devices:

- `storage.block.facts` and `storage.block.identity` on visible test devices;
- `storage.block.scan` and `storage.block.partition.scan` after presenting or changing lab LUNs;
- `storage.block.partition.apply`, `storage.block.signatures.wipe` and `storage.fs.create` only against explicitly allocated disposable devices;
- `device.udev.rule.set`/`device.udev.reload`/`device.udev.trigger` with throw-away rule paths first;
- `storage.multipath.status` on hosts where multipath is intentionally configured;
- `network.dns.config`, `os.hosts.entry.add`, `os.time.chrony.servers.set`, `security.pam.limits` and `os.limits.dropin` on lab images before production.

Always capture `automax review`, `automax plugins coverage --strict`, `automax plan --check`, `automax plan --diff`, `automax commands render` and the exported run evidence with the smoke record.

## Operations smoke

For operations coverage, capture safe smoke evidence for:

- `os.alternatives.list` and `os.alternatives.get` against a known system alternative such as `editor` or `python`;
- `security.ssh.keygen` in a temporary directory with disposable key material;
- `data.transfer.rsync` against a temporary local/remote directory pair;
- read-only checks such as `database.sqlite.check`, `storage.usage.disk.check`, `storage.usage.inode.check`, `system.process.check` and `system.process.count.check`.

Do not run destructive restore, iptables restore or hardening plugins on production hosts. Use disposable VMs and keep `automax review`, `automax plan --check`, `automax plan --diff`, `automax commands render` and the exported run evidence with the smoke record.

## Backup completeness smoke

On disposable hosts, capture smoke evidence for:

- `data.backup.file.create` and `data.backup.directory.create` creating artifacts under a temporary backup root;
- `data.backup.manifest.create` generating an inventory for that backup root;
- `data.backup.verify` validating checksum sidecars;
- `data.restore.preview` planning a restore without changing state;
- `data.restore.apply` and `data.restore.verify` against temporary restore targets only;
- `data.backup.prune` and `data.backup.rotate` only with `confirm: true` and throw-away artifacts.

Keep `automax review`, `automax plan --check`, `automax plan --diff`, `automax commands render` and the exported run evidence with the smoke record.

## Evidence index

After collecting runtime evidence, refresh and verify the evidence index:

```bash
scripts/runtime-evidence-index.sh --verify
```

Use `AUTOMAX_RUNTIME_EVIDENCE_RETAIN` to keep local evidence storage bounded.

## Policy/risk preflight

Run `scripts/policy-risk-preflight.sh` before runtime validation packs when changing job YAML, secrets examples or container/orchestration samples.

## Event stream evidence

Runtime evidence bundles include `events/events.jsonl` and `events/events.json`. Use `automax runs events RUN_ID --state-dir .automax/runs` to export the same stream directly for CI summaries, dashboards or audit collectors.
