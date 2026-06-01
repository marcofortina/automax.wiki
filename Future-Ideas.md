# Future Ideas

This page captures candidate capabilities that are useful but not yet committed to the active roadmap.

## Operator policy controls

Potential future controls:

- reusable named error policies;
- policy files for production safety gates;
- approval gates for high-risk operations;
- danger/risk summaries in `automax explain` and `automax plan`.

## Additional secret providers

The generic `command` provider covers many integrations through external CLIs. Native providers can still be added later when they provide clear operational value:

- HashiCorp Vault;
- AWS Secrets Manager;
- Azure Key Vault;
- Google Secret Manager;
- Custodia;
- 1Password.

Native integrations should remain secret providers, not ordinary execution plugins.

## Deploy plugins

Possible deploy family:

```text
deploy.release
deploy.rollback
deploy.atomic_file
deploy.atomic_dir
```

Automax already provides lower-level primitives:

- `data.transfer.upload`;
- `data.archive.tar.extract`;
- `fs.dir.create` / `fs.dir.remove`;
- `fs.file.create` / `fs.file.remove`;
- `fs.symlink.create` / `fs.symlink.remove`;
- `system.service.restart`;
- `network.http.check`;
- `network.http.wait`.

## Inventory improvements

Dynamic inventory is supported through `file`, `command` and `http` providers. Possible future improvements:

- group variables;
- child groups;
- host pattern matching;
- richer `--limit` and `--exclude` selectors;
- inventory validation reports;
- native cloud inventory providers if real workflows justify them.

## PAM hardening

Automax provides an explicit PAM hardening set:

```text
security.pam.access
security.pam.faillock
security.pam.pwhistory
security.pam.succeed_if
security.pam.service_line
security.pam.validate
security.pam.stack.facts
security.authselect.check
```

Future PAM work should preserve the same rules: no broad `/etc/pam.d/*` template
rewrites, service-scoped changes only, backups by default for mutating plugins,
manual commands that show exact line changes, and read-only validation before
login-affecting changes.

## Runtime evidence packs

Automax can export and bundle stored run evidence. Useful next work is not another broad plugin namespace, but repeatable evidence packs for real hosts. Candidate packs:

- account access and sudo;
- package managers;
- systemd and services;
- firewall and network checks;
- storage and filesystem safeguards;
- database optional-driver smoke;
- backup and restore operations.

Each pack should include the job, inventory shape, command line, run summary and
selected artifacts so release claims can be verified outside unit tests.

## External plugin distribution

The SDK can create, check, package, verify, install and load external plugin
packages. ZIP packages include Automax compatibility metadata and per-file
SHA-256 checksums, verified packages can be passed directly to `--plugin-path`,
and `automax plugins install` records local package checksums in
`automax-plugins.lock.json`. Candidate follow-up work should be based on real
extension repositories:

- optional signed plugin package manifests;
- published sample plugin collections;
- CI templates for external plugin projects.

## Documentation and release consistency

Candidate checks:

- generated plugin reference is fresh against runtime metadata;
- plugin index and runbook index match files and registry data;
- package smoke builds sdist/wheel, runs `twine check` and validates an installed wheel;
- plugin coverage matrix remains green with `automax plugins coverage --strict`;
- capability requirements are documented per plugin family and OS family.

## Central state backend

Potential backend:

- PostgreSQL state store;
- artifact object store;
- multi-controller coordination.

Add this only when a real use case requires it.

## Operational plugin coverage

The plugin set includes broad operational coverage:

- package management hardening for install/remove/upgrade;
- safe archive extraction and checksum verification;
- file mutation validation for write/template/line/replace;
- block-device safety assertions;
- AppArmor mode/assert/validate operations;
- auditd rules facts, watch/syscall builders, search and backlog assertions;
- udev validation/test/facts;
- kernel module blacklist/status and boot-parameter assertions;
- sysctl assert/facts/drop-in management;
- user/group and sudo readback assertions;
- mount/fstab assertions and fstab removal guardrails;
- timedatectl/chrony time sync helpers;
- PAM include/module/order assertions and backup/restore;
- backend-specific firewall extras for firewalld, nftables, iptables and UFW.

Dangerous rollback, reset, delete, restore or removal operations require an explicit `confirm: true` field in the job so Automax can run unattended while still forcing risk acceptance into version-controlled job input.


## Runtime evidence suite

Runtime evidence collection is available through `scripts/runtime-evidence.sh`. Future work in this area should focus on additional lab profiles and documented evidence expectations for each plugin family, not on replacing the existing evidence export commands.
