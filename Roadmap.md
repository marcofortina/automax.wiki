# Roadmap

This page tracks Automax project direction. Stable user documentation belongs in GitHub Pages; this page is for planning and operational priorities.

## Foundation

Automax provides the following core capabilities:

- YAML-driven job execution.
- External job, inventory, variable and secret files.
- Dynamic inventory providers: `file`, `command`, `http`.
- Secret providers: `env`, `file`, `command`, `vault`, `aws_secrets_manager`, `azure_key_vault`, `gcp_secret_manager`, `onepassword`.
- Task / step / substep execution model.
- One SSH connection per step.
- Local SQLite run state below `.automax/runs/`.
- Resume support with explicit checkpoint addressing.
- `--only-failed` and `--skip-successful` resume modes.
- Advanced `errorPolicy` handling with warning state for expected failures.
- SSH and command timeout controls.
- Secret masking in state, command output and artifacts.
- Artifact capture, inspection and portable run evidence export commands.
- `automax runs show`, `automax runs export` and `automax runs bundle` for operator-oriented run summaries and portable evidence.
- Masked pre-run operator review packs with `automax review`, combining strict validation, selected targets, secret status, rendered vars, capability requirements, check preview, diff/manual preview coverage and operator commands.
- Job-scoped preflight inspection: `automax inventory show`, `automax secrets check` and `automax vars render`.
- Safe SSH known_hosts scanning with explicit fingerprint verification.
- Job-scoped check and diff previews: `automax plan --check` and `automax plan --diff`, with all selected substeps represented.
- Manual recovery command rendering with `automax commands render`, including explicit unavailable reasons.
- Block storage, LVM, udev, multipath, runtime network checks, PKI, package pinning, advanced mounts, log/journal, swap, limits/PAM, hosts, resolver, chrony, environment, reboot, controller-side mail and download operation plugins.
- Builtin plugin families and YAML flow-control primitives:
  - `command.local.run`, `command.remote.run`
  - `if` / `then` / `else`, list-style `if` branches, `switch` / `case` / `default`, `retry` / `do`, `for` / `in` / `do`, `block`, `set` / `let`, `echo`, `assert`, `sleep`, `noop`, `fail`, `try` / `rescue` / `always`, `break` / `continue`
  - `fs.*`
  - `data.archive.*`, `data.compression.*`, `data.download.*`, `data.transfer.*`, `data.backup.*`, `data.restore.*`
  - `database.<engine>.check`, `database.<engine>.query`
  - `identity.user.*`, `identity.group.*`
  - `network.connectivity.*`, `network.dns.*`, `network.firewall.*`, `network.http.*`, `network.link.*`, `network.route.*`
  - `os.*`, `os.package.*`
  - `security.*`
  - `storage.*`
  - `system.host.*`, `system.service.*`, `system.systemd.*`, `system.kernel.*`, `system.process.*`, `system.cron.*`, `system.journal.*`, `system.log.*`
  - `device.udev.*`
  - `notify.mail.send`
  - `container.image.*`, `container.container.*`, `container.compose.*`
  - `kubernetes.*`, `helm.*`
  - account access helpers: `security.ssh.authorized_key.add/check/remove`, `security.sudo.dropin`, `identity.user.password.set/expire`, `identity.user.lock`, `identity.user.unlock`
- Canonical plugin registry.
- Structured plugin metadata.
- Generated plugin reference.
- Plugin coverage matrix with strict quality gates for metadata, manual preview, diff preview and dry-run behavior.
- External plugin SDK workflow for skeleton generation, metadata checks, ZIP packaging, package verification, locked install/update/uninstall and direct `--plugin-path` loading.
- Documentation site built with MkDocs Material.
- GitHub Actions CI and GitHub Pages workflow.
- CodeQL security scanning workflow.
- Extended SSH smoke script for real host validation.
- Runtime evidence suite that runs the SSH smoke and exports Markdown, JSON, ZIP bundle and checksums.
- Policy/risk preflight for committed examples and operator YAML review.
- Append-only JSONL run event stream with `automax runs events`.
- Approval gates with secret-free JSON approval files for reviewed plans.
- Runtime validation packs for package-only, Debian-like, Red Hat-like and privileged disposable VM validation.
- Database smoke checks for SQLite and optional PostgreSQL, MySQL/MariaDB and Oracle targets.
- Release readiness check for changelog coverage, generated plugin docs, runbook indexes, strict plugin coverage, tests, docs and package smoke.

## Near-term priorities

Package release smoke is part of the release gate for stable tags.

### 1. Real runtime validation

Validate Automax against real systems with named runtime validation packs, not only unit tests:

- `scripts/runtime-validation-packs.sh --pack package-only` for release/package checks without a lab host;
- `scripts/runtime-validation-packs.sh --pack debian-like` on a disposable Debian-like host;
- `scripts/runtime-validation-packs.sh --pack redhat-like` on a disposable Red Hat-like host;
- SSH smoke on at least one Linux host;
- privileged SSH smoke on a disposable VM;
- package manager smoke on supported distributions;
- systemd smoke with a safe test service;
- transfer/artifacts smoke;
- resume smoke after intentional failure.

### 2. Database smoke evidence

Use `scripts/database-smoke.sh` for local SQLite smoke and optional external database health checks. Keep external database smoke opt-in through environment variables because PostgreSQL, MySQL/MariaDB and Oracle require real services and optional drivers.

### 3. Container and orchestration operations

Use Docker/Podman plugins for target-side container tasks and Kubernetes/Helm plugins for controller-side orchestration tasks:

- keep Docker and Podman selection explicit with the `backend` parameter;
- run Kubernetes and Helm commands from the controller with explicit kubeconfig/context values;
- keep destructive operations guarded with `confirm: true`;
- prefer checked values files over inline secret values for chart operations.

### 4. External plugin management

Use controlled management for externally maintained plugins:

- create a plugin collection with `automax plugins init`;
- run `automax plugins check` and `automax plugins coverage --plugin-path` in CI;
- package plugins with `automax plugins package`;
- verify package manifests and checksums with `automax plugins verify-package`;
- publish deterministic package indexes with `automax plugins index`;
- load verified ZIP packages directly with `--plugin-path`;
- install verified ZIP packages into controlled plugin directories with `automax plugins install`;
- replace installed packages with `automax plugins update` after verification;
- remove installed packages and lock entries with `automax plugins uninstall`;
- use `automax plugins installed` to verify lock-file checksums before loading installed plugin directories.

For shared plugin repositories, publish verified ZIP packages together with `automax-external-plugin-index-v1` JSON indexes and clear retention/signing policies.

### 5. Approval-gated execution

Use approval files when an environment requires explicit sign-off before execution:

- create approval files from secret-free review surfaces;
- verify approval files before execution with `automax run --approval`;
- keep approval files with the change or release record;
- use expiry timestamps for bounded maintenance windows.

### 6. CLI operator ergonomics

Improve day-to-day operator UX based on real runs:

- keep `automax review` useful as the single pre-run attachment for change records and handovers;
- keep `automax runs show` compact and useful;
- refine run summaries from runtime feedback;
- improve error messages for invalid YAML, missing inventory targets and missing secrets;
- continue expanding deterministic manual command renderers plugin-family by plugin-family;
- add examples for common failure, warning and retry flows.

### 7. Release checks

For each tagged release:

- keep `CHANGELOG.md` aligned with the package version;
- run `scripts/release-check.sh`;
- keep generated plugin documentation and plugin smoke runbook indexes fresh;
- keep package smoke validation green for sdist and wheel artifacts;
- keep `automax plugins coverage --strict` green for builtin and release-loaded plugins;
- attach runtime evidence from disposable hosts when runtime behavior changed;
- decide PyPI publishing timing.

## v1.0.0 stabilization

The v1.0.0 release is a stabilization tag: no new feature scope, only release gates, evidence, package validation, documentation freeze and version tagging.

## Ideas under evaluation

These items are valid directions, but they need real workflows before being designed as public interfaces:

- deploy release/rollback plugins;
- advanced inventory group hierarchy;
- native cloud inventory providers;
- centralized state backend.

## Product boundaries

The 0.1.0 product boundary is intentional:

- external job locations only;
- explicit canonical plugin names only;
- no implicit plugin aliases;
- no hardcoded job locations inside the source tree;

## Enterprise Linux operation plugins

Implemented plugin families cover cross-distro package pinning, platform/backend facts, persistent network backends, backend-aware resolver management, system trust-store CA installation, extended LVM operations, filesystem ACL/attribute/quota management, systemd unit/timer/tmpfiles/sysusers resources, alternatives, auditd, SSH configuration, SELinux port/fcontext rules, kernel boot parameters and structured sudo management.

## Operations catalog

Automax includes separate plugins for database health checks,
rsync transfers, operational backup/restore, advanced filesystem gates, process
assertions, iptables, user/session hardening, certificate operations,
alternatives discovery, SSH key generation, container operations and controller-side orchestration commands.

## Readback and security operation coverage

The plugin scope includes explicit readback, assertion and security-operation coverage
while keeping backend-specific plugin families separate:

- firewall readback and exports: `network.firewall.firewalld.status`, `network.firewall.firewalld.list`,
  `network.firewall.firewalld.zone`, `network.firewall.nftables.list`, `network.firewall.nftables.export`, `network.firewall.iptables.list`,
  `network.firewall.iptables.policy`, `network.firewall.iptables.chain`;
- package inspection: `os.package.version.check`, `os.package.owner`, `os.package.files`,
  `os.package.verify`, `os.package.clean`;
- network checks, facts and bridge operations: `network.link.bridge`,
  `network.link.check`, `network.link.facts`, `network.route.check`,
  `network.route.facts`, `network.dns.check`, `network.connectivity.port.check`, `network.connectivity.port.wait`;
- storage readback: `storage.lvm.facts`, `storage.lvm.*.scan`, `storage.lvm.lv.check`, `storage.mount.facts`, `storage.mount.check`,
  `storage.fstab.validate`, `storage.swap.facts`, `storage.swap.check`, `storage.fs.facts`, `storage.fs.check`,
  `storage.usage.disk.check`, `storage.usage.inode.check`, `storage.quota.get`, `storage.quota.check`, `storage.quota.facts`;
- host operations: `system.host.reboot`, `system.host.poweroff`, `system.host.check`, `system.host.wait`;
- SSH operational checks: `security.ssh.fingerprint`, `security.ssh.public_key`,
  `security.ssh.host_keygen`, `security.ssh.authorized_key.check/remove`, `security.sshd.validate`;
- certificate assertions: `security.pki.cert.fingerprint`, `security.pki.cert.key_match.check`,
  `security.pki.cert.san.check`, `security.pki.cert.subject.check`, `security.pki.cert.issuer.check`,
  `security.pki.trust.install_bundle`;
- cron readback: `system.cron.entry.list`, `system.cron.entry.remove`, `system.cron.validate`;
- transfer and firewall safeguards for checksums, backups, ordered
  firewall insertion, persistent nftables files and secret-safe SSH keygen.

Near-term work should focus on evidence and release consistency:

- keep `scripts/release-check.sh` green before tagging;
- collect repeatable runtime evidence packs with `scripts/runtime-evidence.sh` for selected plugin families on disposable hosts;
- document capability coverage for controller-side and target-side tools.

PAM hardening is covered by explicit service-scoped plugins:
`security.pam.access`, `security.pam.faillock`, `security.pam.pwhistory`,
`security.pam.succeed_if`, `security.pam.service_line`, `security.pam.validate`,
`security.pam.stack.facts` and `security.authselect.check`.

## Operational runtime smoke coverage

Runtime smoke coverage targets disposable Debian-like and Red Hat-like VMs for package, archive, filesystem, block, AppArmor, auditd, udev, kernel/sysctl, sudo/PAM and firewall flows.

## Backup and restore operations

Backup and restore provides explicit primitives:

- `data.backup.manifest.create` for deterministic backup inventory and optional content checksums;
- `data.backup.prune` for age/count-based retention with `confirm: true`;
- `data.backup.rotate` for numbered generation rotation with `confirm: true`;
- `data.restore.preview` for read-only restore planning;
- `data.restore.verify` for post-restore verification.

File generation exposes an explicit `atomic` option on `fs.file.write` and
`fs.file.template`, defaulting to true, so generated content can be installed through
a temporary path and final rename where possible.

## Dependency preflight and explicit redaction policy

Automax provides OS-aware job-scoped capability requirements, target OS inspection, missing dependency installation, and shared secret redaction policy checks. Operators can inspect target release data with `automax os info --inventory ...`; capability requirements are derived from the selected job plan, can be rendered per target with `automax capabilities requirements`, can be installed with `automax capabilities install --sudo-password-env ...`, and are enforced implicitly by normal `automax run` executions before remote tools are invoked. Sudo-enabled runs can pass `automax run --sudo-password-env ...` so target accounts do not need temporary NOPASSWD sudoers drop-ins. Redaction policy checks are exposed through `security.secret.redact.check`, `security.secret.scan_output` and `security.secret.scan_preview`.
