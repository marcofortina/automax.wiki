# Runtime Evidence Index

Automax runtime evidence can be indexed and retained with:

```bash
scripts/runtime-evidence-index.sh --verify
```

The default index is:

```text
dist/runtime-evidence-index.json
```

The index covers runtime validation pack runs under `dist/runtime-packs` and SSH runtime evidence under `dist/runtime-evidence`.

Use retention to keep evidence directories bounded:

```bash
AUTOMAX_RUNTIME_EVIDENCE_RETAIN=10 scripts/runtime-validation-packs.sh --pack package-only
scripts/runtime-evidence-index.sh --verify --retain 10
```

Retention keeps the latest N runtime validation runs per pack and the latest N SSH runtime evidence runs. The runtime evidence checksum file is rewritten after pruning.

`scripts/runtime-validation-packs.sh` and `scripts/runtime-evidence.sh` update the index automatically after they produce evidence. Use `AUTOMAX_RUNTIME_EVIDENCE_INDEX_UPDATE=0` only while debugging a narrow failure.
