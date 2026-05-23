# Known Limitations

This page documents product boundaries and operational constraints.

## Secret providers

Supported providers are `env`, `file` and `command`. Native providers such as Vault, AWS Secrets Manager, Azure Key Vault, GCP Secret Manager and 1Password are not implemented yet.

## Deploy plugins

There is no dedicated `deploy.*` plugin family yet. Use explicit primitives instead:

- `data.transfer.upload`;
- `data.archive.tar.extract`;
- `fs.symlink.create`;
- `system.service.restart`;
- `network.http.check`;
- `network.http.wait`.

## Inventory model

Dynamic inventory is supported through `file`, `command` and `http` providers. Advanced group inheritance, child groups, native cloud inventory providers and complex host selection are roadmap items.

## Error policy validation

`errorPolicy` supports expected diagnostics, explicit failure patterns, accepted return codes and warning status. It should be validated with real enterprise tools such as Oracle RAC `runcluvfy`, database prechecks, installer validators and internal platform checks before publishing workflow-specific recommendations.

## Linux operations validation

Linux operations plugins exist for account access, firewall, kernel tuning, mounts, package repositories, SELinux/AppArmor, cron and facts gathering. They still need real-host validation across supported distributions before release claims are made for each operating-system family.

File ACL plugins are not implemented yet and remain future work.

## Runtime validation

Unit tests cover engine behavior, metadata, documentation and local plugin behavior. SSH behavior still needs validation on real hosts before release claims are made for specific operating systems.

## Database validation

SQLite is covered locally. PostgreSQL, MySQL/MariaDB and Oracle need optional smoke environments.
