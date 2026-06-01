# Approval gates

Approval gates bind a reviewed Automax plan to a secret-free JSON approval file. They are useful when a change record, ticket or release process requires explicit sign-off before execution.

## Workflow

Create the approval from the same job, inventory, vars and selectors that will be executed:

```bash
automax approval create \
  --job job.yaml \
  --inventory inventory.yaml \
  --vars vars.yaml \
  --approved-by change-1234 \
  --reason "Approved maintenance window" \
  --output approval.json
```

Verify it before handover or execution:

```bash
automax approval verify \
  --job job.yaml \
  --inventory inventory.yaml \
  --vars vars.yaml \
  --approval approval.json
```

Run with the gate:

```bash
automax run \
  --job job.yaml \
  --inventory inventory.yaml \
  --vars vars.yaml \
  --secrets secrets.yaml \
  --approval approval.json
```

Approval files are secret-free. Create and verify them without `--secrets`; the run may still use `--secrets` because the gate compares the secret-free review digest.

## What is checked

The approval digest covers the reviewed job shape, inputs, selected targets, rendered variables, capability requirements, check preview, diff preview, manual command coverage, resume points and warnings.

Verification fails when:

- the selected plan no longer matches the approval file;
- inventory, vars, filters or tags differ from the reviewed inputs;
- the approval has expired;
- the approval file is malformed or uses an unsupported version.
