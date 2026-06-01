# Automax Wiki

Automax is a YAML-driven SSH automation engine focused on external job definitions, external inventory, resumable execution and modular plugins.

This wiki is **not** the canonical user manual. The canonical documentation lives in GitHub Pages and in the repository documentation under `docs/`.

Use this wiki for material that changes frequently or that is operational in nature:

- roadmap and project direction;
- design decisions and trade-offs;
- contributor workflow notes;
- runtime validation notes;
- manual SSH and database smoke procedures;
- troubleshooting from real failures;
- candidate roadmap items that are not yet part of the public manual.

## Canonical documentation

Primary documentation:

- GitHub Pages: `https://marcofortina.github.io/automax/`
- Repository: `https://github.com/marcofortina/automax`
- Plugin reference: generated from plugin metadata with `automax docs generate-plugins`

## Product shape

Automax provides:

- external YAML jobs;
- external static or dynamic inventory, variables and secrets files;
- task / step / substep execution model;
- one SSH connection per step;
- local SQLite run state;
- resume from failed runs;
- `--only-failed` and `--skip-successful` resume modes;
- advanced `errorPolicy` normalization for expected command failures;
- SSH and command timeout controls;
- secret masking in runtime state, command output and artifacts;
- artifacts captured per run;
- portable run evidence export and ZIP bundles with `automax runs export` and `automax runs bundle`;
- runtime evidence collection for real SSH lab hosts through `scripts/runtime-evidence.sh`;
- runtime validation packs through `scripts/runtime-validation-packs.sh`;
- runtime evidence index and retention through `scripts/runtime-evidence-index.sh`;
- policy/risk preflight for committed examples and operator YAML review;
- approval gates with secret-free JSON approval files;
- append-only JSONL run event stream exported with `automax runs events`;
- release readiness checks through `scripts/release-check.sh`;
- masked pre-run operator review packs with `automax review`;
- job-scoped operator inspection commands: `automax inventory show`, `automax secrets check`, `automax vars render`, `automax plan --check`, `automax plan --diff`;
- safe SSH host-key collection with `automax ssh known-hosts scan`;
- manual recovery command rendering with `automax commands render`;
- plugin registry with canonical plugin names;
- `automax plugins list`, `automax plugins describe`, `automax plugins coverage` and `automax plugins audit`;
- external plugin SDK commands for creating, checking, packaging, verifying, indexing, installing, updating and removing external plugins; verified ZIP packages can be loaded directly or from locked plugin directories through `--plugin-path`;
- generated plugin reference from metadata;
- plugin coverage matrix and strict quality gates for metadata, previews and dry-run behavior;
- GitHub Actions CI, GitHub Pages publishing and release metadata guardrails;
- CodeQL security scanning;
- dynamic inventory providers: `file`, `command`, `http`;
- secret providers: `env`, `file`, `command`, `vault`, `aws_secrets_manager`, `azure_key_vault`, `gcp_secret_manager`, `onepassword`;
- Linux operations plugins for storage, LVM, network runtime changes, runtime checks, PKI, package pinning, mounts, logs, account access, firewall, kernel tuning, package repositories, SELinux/AppArmor, cron and facts gathering;
- container and orchestration plugins for Docker, Podman, Kubernetes and Helm workflows;
- archive helpers for tar/zip plus standalone gzip, bzip2 and xz compression;
- controller-side SMTP notifications through `notify.mail.send`.

## Non-goals for the wiki

Do not duplicate the full user manual here. If content belongs to stable documentation, add or update it in `docs/` and publish it through GitHub Pages.

The wiki should capture why decisions were made, how runtime validation is performed, what remains planned, and how to troubleshoot real environments.

- Package release smoke validates sdist/wheel artifacts from an installed wheel.

- Example index checks keep runbooks, runtime packs and documentation navigation aligned.

- Capability requirements document target-side and controller-side tool expectations.

- A sample external plugin collection validates the SDK packaging flow.
