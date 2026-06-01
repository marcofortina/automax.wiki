# Release Checks

Use the repository release check before creating a tag:

```bash
scripts/release-check.sh
```

The command is the single local gate for release readiness. It checks changelog coverage for the package version, generated plugin documentation, plugin smoke runbook indexes, plugin coverage gates, Python compatibility, tests, strict documentation builds and package smoke.

For targeted troubleshooting, the release check can skip the slow gates while keeping metadata and generated-reference checks active:

```bash
AUTOMAX_RELEASE_CHECK_SKIP_DOCS=1 \
AUTOMAX_RELEASE_CHECK_SKIP_PACKAGE=1 \
  scripts/release-check.sh
```

Keep the release record with:

- the `scripts/release-check.sh` output;
- package smoke output;
- runtime evidence from disposable hosts when runtime behavior changed;
- `dist/runtime-evidence-index.json` generated with checksum verification;
- JSONL event stream exported with `automax runs events`;
- runtime validation pack output from `scripts/runtime-validation-packs.sh`;
- approval gate files for executions that require sign-off;
- `automax plugins coverage --strict` output for builtin and release-loaded plugins.

Tag only after the release check is green and `CHANGELOG.md` contains the released version.

## Policy/risk preflight

The release check runs `scripts/policy-risk-preflight.sh --path examples --fail-on high` so committed example YAML does not carry unaccepted high-risk patterns.

## Database smoke

Release checks run local SQLite database smoke with:

```bash
scripts/database-smoke.sh --engine sqlite
```

External database smoke evidence can be attached when database behavior changes.

Package artifacts are validated with `scripts/package-release-smoke.sh`.

Example indexes are validated with `scripts/check-example-indexes.sh`.

Capability documentation is validated with `scripts/check-capability-docs.sh`.

External plugin index policy is checked with `scripts/check-plugin-index-policy.sh`.

Release readiness summaries are generated with `scripts/release-readiness-report.sh`.

Public documentation freeze is checked with `scripts/public-docs-freeze-check.sh`.
