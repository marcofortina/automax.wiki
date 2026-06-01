# Policy and risk preflight

Policy/risk preflight scans Automax YAML before runtime validation, release checks or operator handover.

Run the default examples scan:

```bash
scripts/policy-risk-preflight.sh
```

Scan selected paths:

```bash
scripts/policy-risk-preflight.sh \
  --path jobs \
  --path environments/prod \
  --fail-on medium
```

Write a JSON report:

```bash
scripts/policy-risk-preflight.sh \
  --path examples \
  --format json \
  --output dist/policy-risk-preflight.json
```

The default release gate scans committed examples and fails on unaccepted high-risk findings.

## Checks

The preflight reports:

- inline secret-looking scalar values;
- insecure flags such as `insecure: true` or `tls_verify: false`;
- `shell: true` command execution;
- destructive plugin operations without `confirm: true`;
- unpinned container images and `latest` tags;
- Helm `set` entries that look like secret values;
- commands that download content and pipe it to a shell.

`*.local.yaml` and `*.local.yml` are skipped because they are operator-local inputs and may contain workstation-only values.

## Accepted findings

Use local, explicit acceptance only when the risk is intentional and reviewed:

```yaml
risk_accepted: true
```

Accepted findings are still reported but do not fail the preflight.
