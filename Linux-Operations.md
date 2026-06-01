# Linux Operations

Automax includes Linux operations plugin families for common host administration workflows. The canonical syntax and examples live in GitHub Pages; this wiki page tracks operational scope and validation notes.


## Storage and host operation plugins

Implemented storage and cluster-prerequisite families:

- `storage.block.facts`
- `storage.block.identity`
- `storage.block.scan`
- `storage.block.partition.scan`
- `storage.block.partition.apply`
- `storage.block.signatures.wipe`
- `storage.fs.create`
- `device.udev.rule.set`
- `device.udev.reload`
- `device.udev.trigger`
- `device.udev.settle`
- `storage.multipath.status`
- `storage.multipath.add`
- `storage.multipath.reload`
- `storage.multipath.remove`
- `storage.swap.add`
- `storage.swap.remove`
- `os.limits.dropin`
- `os.login.defs.set` / `os.login.defs.get` / `os.login.defs.check`
- `security.pam.limits`
- `security.pam.access` / `security.pam.faillock` / `security.pam.pwhistory` / `security.pam.succeed_if`
- `security.pam.service_line` / `security.pam.validate` / `security.pam.stack.facts` / `security.authselect.check`
- `os.hosts.entry.add` / `os.hosts.entry.remove` / `os.hosts.entry.check` / `os.hosts.facts`
- `os.hostname.set` / `os.hostname.get` / `os.hostname.check`
- `network.dns.config`
- `os.time.status` / `os.time.timezone.set` / `os.time.timezone.get` / `os.time.timezone.check`
- `os.time.ntp.set` / `os.time.ntp.get` / `os.time.ntp.check`
- `os.time.chrony.servers.set` / `os.time.chrony.servers.get` / `os.time.chrony.servers.check`
- `os.time.chrony.sources.check` / `os.time.chrony.tracking.check`
- `os.env.set` / `os.env.get` / `os.env.check` / `os.env.remove` / `os.env.facts`
- `system.host.reboot` / `system.host.poweroff` / `system.host.check` / `system.host.wait`
- `data.download.url`
- `storage.lvm.pv.add` / `storage.lvm.vg.add` / `storage.lvm.lv.add` / `storage.lvm.lv.extend` / `storage.lvm.pv.scan` / `storage.lvm.vg.scan` / `storage.lvm.lv.scan` / `storage.fs.resize`
- `network.link.interface` / `network.link.bond` / `network.link.vlan` / `network.route.add` / `network.route.remove` / `network.dns.config`
- Runtime checks: `network.connectivity.port.check`, `network.connectivity.port.wait`, `network.http.request`, and the `system.process.*` family
- `security.pki.trust.install_ca` / `security.pki.key.permissions` / `security.pki.cert.expiry.check`
- `os.package.hold.add` / `os.package.hold.remove` / `os.package.version.pin` / `os.package.repo.priority.set`
- `storage.mount.remount` / `storage.fs.resize` / `storage.mount.check`
- `system.log.grep` / `system.journal.collect` / `system.journal.grep` / `system.log.export`
- `notify.mail.send`
- `os.facts` / `os.arch.check` / `os.platform.facts` / `network.dns.facts`
- `storage.lvm.lv.snapshot` / `storage.lvm.lv.thin_pool` / `storage.lvm.lv.remove` / `storage.lvm.vg.remove` / `storage.lvm.pv.remove`
- `fs.acl.set` / `fs.attr.set` / `fs.attr.get` / `fs.attr.check` / `storage.quota.set` / `storage.quota.get` / `storage.quota.check` / `storage.quota.facts`
- `system.systemd.unit` / `system.systemd.timer` / `system.systemd.tmpfiles` / `system.systemd.sysusers`
- `data.backup.file.create` / `data.backup.directory.create` / `data.backup.verify` / `data.restore.apply`
- `data.backup.manifest.create` / `data.backup.prune` / `data.backup.rotate` / `data.restore.preview` / `data.restore.verify`
- `os.alternatives.set` / `os.alternatives.get` / `os.alternatives.list` / `os.alternatives.check`
- `security.audit.rule` / `security.audit.status` / `security.audit.reload`
- `security.ssh.config` / `security.ssh.known_hosts` / `security.ssh.keygen`
- `security.selinux.port` / `security.selinux.fcontext`
- `system.kernel.boot_param.add` / `system.kernel.boot_param.remove` / `system.kernel.boot_param.check`
- `security.sudo.rule` / `security.sudo.validate` / `security.sudo.check`

Operational notes:

- collect `storage.block.facts` and `storage.block.identity` before destructive block changes;
- use `storage.block.identity`/`scsi_id` output as input for explicit udev and multipath rules;
- keep `storage.block.partition.apply`, `storage.block.signatures.wipe` and `storage.fs.create` behind `plan --check`, `plan --diff` and operator review;
- treat `plan --diff` as a full job-shape preview: file-backed operations show diffs/plans, while runtime-only or read-only operations show explicit reasons instead of silent gaps;
- keep backups enabled for partition tables, signatures and managed configuration files unless a disposable lab explicitly says otherwise;
- use `network.dns.config` carefully because `/etc/resolv.conf` may be a symlink or owned by systemd-resolved, NetworkManager, resolvconf or cloud-init;
- use `system.host.reboot` / `system.host.poweroff` for confirmed host power actions; use `system.host.check` and `system.host.wait` for SSH-authenticated host reachability before/after external maintenance events;
- use LVM, network, PKI, package pinning, mount, systemd, sudo, SSH, auditd, SELinux, runtime-check and log/journal plugins before falling back to opaque shell commands;
- prefer `os.platform.facts` and `network.dns.facts` before persistent cross-distro changes;
- remember that `notify.mail.send` is controller-side: SMTP credentials and attachments belong to the Automax controller, not to remote targets.

## Account access

Implemented families:

- `identity.user.check`
- `identity.user.lock`
- `identity.user.unlock`
- `identity.user.password.set` / `identity.user.password.expire`
- `identity.group.check` / `identity.group.member.add` / `identity.group.member.check` / `identity.group.member.list` / `identity.group.member.remove`
- `security.ssh.authorized_key.add` / `security.ssh.authorized_key.check` / `security.ssh.authorized_key.remove`
- `security.sudo.dropin`

Operational notes:

- use `security.ssh.authorized_key.add`, `security.ssh.authorized_key.check` and `security.ssh.authorized_key.remove` instead of ad-hoc `echo >> ~/.ssh/authorized_keys` commands;
- use `security.sudo.dropin` with validation enabled before installing privileged rules;
- treat `identity.user.password.set` as sensitive because hashes and commands may appear in job definitions if operators are careless;
- use `identity.user.password.expire` when an account must change password at subsequent login.

## Firewall

Implemented families:

- `network.firewall.firewalld.port`
- `network.firewall.firewalld.service`
- `network.firewall.firewalld.rich_rule`
- `network.firewall.firewalld.reload`
- `network.firewall.ufw.rule`
- `network.firewall.ufw.status`
- `network.firewall.ufw.enable`
- `network.firewall.ufw.disable`
- `network.firewall.nftables.validate`
- `network.firewall.nftables.apply`

Design choice: Automax keeps backend-specific firewall plugins instead of hiding `firewalld`, `ufw` and `nftables` behind one generic abstraction. Firewall backends have different persistence, reload and validation models, so explicit plugin names are safer.

## Kernel tuning

Implemented families:

- `system.kernel.sysctl.get`
- `system.kernel.sysctl.set`
- `system.kernel.sysctl.persist`
- `system.kernel.sysctl.reload`
- `system.kernel.module.load`
- `system.kernel.module.unload`
- `system.kernel.module.persist`
- `system.kernel.boot_param.add` / `system.kernel.boot_param.remove` / `system.kernel.boot_param.check`

Operational notes:

- prefer sysctl drop-ins under `/etc/sysctl.d/`;
- keep runtime and persistent changes explicit;
- use `system.kernel.boot_param.add`, `system.kernel.boot_param.remove` and `system.kernel.boot_param.check` only with review because they change or inspect persistent GRUB defaults in `/etc/default/grub`.

## Mounts and fstab

Implemented families:

- `storage.mount.add`
- `storage.mount.remove`
- `storage.mount.check`
- `storage.fstab.add`
- `storage.fstab.check`
- `storage.fstab.remove`
- `storage.swap.add`
- `storage.swap.remove`
- `storage.swap.check`

Operational notes:

- `storage.mount.*` is runtime mount state: mount, unmount, remount and check what is currently active;
- `storage.fstab.*` is persistent boot-time mount configuration: add/check/remove entries that survive reboot;
- `storage.swap.*` is runtime swap state: enable, disable and check active swap;
- persistent boot-time swap configuration belongs in `storage.fstab.*`, not in `storage.swap.*`;
- verify device identifiers, filesystems and options before applying to production.

## Package repositories

Implemented families:

- `os.package.install` / `os.package.remove` / `os.package.check`
- `os.package.query` / `os.package.facts` / `os.package.files` / `os.package.owner` / `os.package.verify`
- `os.package.hold.add` / `os.package.hold.remove` / `os.package.hold.check` / `os.package.hold.list`
- `os.package.version.check` / `os.package.version.pin`
- `os.package.key.add` / `os.package.key.remove` / `os.package.key.list` / `os.package.key.check`
- `os.package.repo.add` / `os.package.repo.remove` / `os.package.repo.list` / `os.package.repo.check`
- `os.package.repo.priority.set` / `os.package.repo.priority.check`

Supported operating-system families include Debian/Ubuntu and Red Hat-like systems.

Operational notes:

- repository/key management is privileged and distribution-specific;
- run in lab environments before production;
- keep package repository definitions reviewable in job YAML or variables.

## SELinux and AppArmor

Implemented families:

- `security.selinux.mode`
- `security.selinux.boolean`
- `security.selinux.context`
- `security.selinux.fcontext`
- `security.selinux.port`
- `security.selinux.restorecon`
- `security.apparmor.status`
- `security.apparmor.profile`
- `security.apparmor.reload`

Operational notes:

- SELinux and AppArmor changes can weaken host security if used carelessly;
- keep security-module changes explicit and audited;
- prefer precise booleans, profiles and context rules over broad disablement.

## Cron

Implemented families:

- `system.cron.entry.add`
- `system.cron.file`

Operational notes:

- Automax uses `/etc/cron.d` style entries for explicit ownership and auditability;
- avoid modifying user crontabs implicitly;
- keep environment lines explicit.

## Facts gathering

Implemented families:

- `os.facts`
- `os.facts`
- `network.link.facts`
- `os.package.facts`
- `system.service.facts`

Facts support conditional workflows, reports and diagnostics. Distribution-specific facts should be validated on real Debian/Ubuntu and Red Hat-like hosts before release claims are made.

## ACLs, attributes and quotas

Implemented families:

- `fs.acl.set`
- `fs.acl.get`
- `fs.acl.check`
- `fs.acl.restore`
- `fs.attr.set`
- `fs.attr.get`
- `fs.attr.check`
- `fs.permission.mode.get` / `fs.permission.mode.check` / `fs.permission.mode.set`
- `fs.permission.owner.get` / `fs.permission.owner.check` / `fs.permission.owner.set`
- `storage.quota.set`

Operational notes:

- `fs.acl.set` creates a `getfacl` backup by default before changing ACLs;
- `fs.acl.get` provides readback before or after ACL changes;
- `fs.acl.check` is a read-only predicate for expected ACL state and reports the boolean result in `data.matches`;
- `fs.acl.restore` applies ACLs from explicit `getfacl` backup files;
- `fs.attr.set` wraps `chattr` and should be used carefully for immutable/append-only flags; non-recursive attribute changes are idempotent and return `changed=false` when already satisfied;
- `fs.attr.get` reads attributes with `lsattr`;
- `fs.attr.check` is a read-only predicate for expected attribute state and reports the boolean result in `data.matches`;
- `fs.permission.*.get` reads current mode or owner/group, `fs.permission.*.check` returns predicate data, and `fs.permission.*.set` performs idempotent chmod/chown changes;
- `storage.quota.set`, `storage.quota.get`, `storage.quota.check` and `storage.quota.facts` cover quota assignment, point lookup, read-only validation and mountpoint inventory; they assume the target filesystem quota feature is already enabled.

## Type-strict filesystem resources

Filesystem path operations are split by exact type:

```text
fs.dir.create / fs.dir.remove / fs.dir.check / fs.dir.wait
fs.file.create / fs.file.remove / fs.file.check / fs.file.wait
fs.file.line / fs.file.line.check / fs.file.read / fs.file.write / fs.file.replace / fs.file.template
fs.path.copy / fs.path.find / fs.path.move / fs.path.stat
fs.symlink.create / fs.symlink.remove / fs.symlink.get / fs.symlink.check / fs.symlink.wait
```

Directory and regular-file operations reject symlinks, even if the symlink target
has the requested type. Symlink operations match symlinks only. `fs.*.check`
returns `ok=true` with `data.exists=false` for an absent path and fails only
when a different path type exists at the same location or a technical error
prevents the check from running. `*.wait` uses `retries` and `interval`.

`fs.symlink.get` reports literal target, resolved target, `data.target_exists`
and `data.broken`. Broken symlinks are not failures because active/passive
cluster filesystems can intentionally point at targets that are not mounted on
the current node. `fs.symlink.check target=...` compares the literal target and
returns `data.matches=false` on mismatch without failing.

`fs.dir.remove` removes empty directories by default and accepts
`recursive: true` for directory trees. It still refuses protected root-level
paths such as `/`, `/etc`, `/usr`, `/var` and `/tmp`.

## Operation plugins

Implemented families:

- `database.sqlite.check`
- `data.transfer.rsync`
- `os.alternatives.get`
- `os.alternatives.list`
- `security.ssh.keygen`
- `data.backup.file.create`
- `data.backup.directory.create`
- `data.restore.apply`
- `data.backup.verify`
- `storage.mount.bind`
- `storage.usage.disk.check` (`min_free_mb`, `min_free_percent`, `max_used_percent`)
- `storage.usage.inode.check` (`min_free_inodes`, `min_free_percent`, `max_used_percent`)
- `system.process.signal`
- `system.process.check`
- `system.process.count.check`
- `network.firewall.iptables.rule`
- `network.firewall.iptables.save`
- `network.firewall.iptables.restore`
- `security.sshd.config`
- `os.login.defs.set`
- `security.password.policy`
- `security.authselect.profile`
- `security.pki.csr.generate`
- `security.pki.cert.self_signed`
- `security.pki.cert.chain.check`
- `security.pki.cert.install_keypair`
- `security.pki.cert.expiry_report`

Operational notes:

- firewall backends remain intentionally separate: firewalld, UFW, nftables and iptables;
- destructive restore/runtime replacement plugins require explicit confirmation or a test-only mode where applicable;
- read-only checks report `changed=false`; condition-false results stay `ok=true` and expose booleans such as `data.exists`, `data.matches`, `data.reachable`, `data.valid`, `data.compliant`, `data.active` or `data.enabled`;
- `os.alternatives.get` and `os.alternatives.list` are read-only discovery helpers for validating system alternatives before applying `os.alternatives.set`;
- `security.ssh.keygen` wraps `ssh-keygen` for controlled key creation, refuses overwrite unless explicitly requested and keeps private key material on the target host;
- plugins include manual command rendering or an explicit preview reason.

## Backup completeness

Backup completeness separates backup and restore operations from generic shell
commands. Use `data.backup.manifest.create` after creating artifacts, `data.backup.prune` or
`data.backup.rotate` for explicit retention, `data.restore.preview` before restore
and `data.restore.verify` after restore. Destructive retention operations
require `confirm: true` in the job definition, not an interactive prompt.

`fs.file.write` and `fs.file.template` expose `atomic: true` by default for generated file
installation via temporary paths and final rename where possible.

## Target OS inspection

Use `automax os info` to inspect the operating-system facts Automax will use
for OS-aware capability planning and dependency installation. The command reads
`/etc/os-release` on each selected target and reports release details, normalized
OS family and package manager.

```bash
automax os info --inventory inventory/prod.yaml
automax os info --inventory inventory/prod.yaml --limit web --format json
```

`os.facts` reports distro release details, kernel name/release/version, hostname and CPU architecture with both raw and normalized values such as `x86_64`, `x86`, `arm64` or `arm`. The reported OS family is `debian`, `rhel` or `unknown`; the same
normalized value is used by `automax capabilities requirements`,
`automax capabilities install` and normal `automax run` preflight checks.

## OS-aware job-scoped dependency preflight

Automax derives remote executable requirements from the selected job plan. It
first reads `/etc/os-release` on each target and filters the requirement set for
the real OS family, either DEBIAN-like or RHEL-like. Backend-specific plugins
that do not match the target OS are reported as skipped requirements instead of
forcing irrelevant tools.

```bash
automax capabilities requirements \
  --job jobs/site.yaml \
  --inventory inventory/prod.yaml
```

Normal `automax run` performs OS detection and capability preflight implicitly
before executing selected remote substeps. The `--preflight-capabilities` flag
is available for explicit operator checks, while the normal run path is preflighted by
default when the selected plan requires remote tools. If selected substeps use
`sudo` and the target account requires a password, run with
`--sudo-password-env ENV_NAME` instead of installing a NOPASSWD sudoers drop-in.

```bash
export AUTOMAX_SUDO_PASSWORD='...'
automax run \
  --job jobs/site.yaml \
  --inventory inventory/prod.yaml \
  --sudo-password-env AUTOMAX_SUDO_PASSWORD
```

Install only missing dependency packages for the selected job and target OS:

```bash
export AUTOMAX_SUDO_PASSWORD='...'
automax capabilities install \
  --job jobs/site.yaml \
  --inventory inventory/prod.yaml \
  --sudo-password-env AUTOMAX_SUDO_PASSWORD
```

The explicit preflight primitives are:

```text
os.capability.check
automax.plugin.requirements
```
