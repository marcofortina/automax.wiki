# Development Workflow

This page describes the recommended contributor workflow for Automax development.

## Local environment

Use a virtual environment. Do not install project dependencies into the system Python on Debian/Ubuntu systems managed by PEP 668.

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip setuptools wheel
python -m pip install -e '.[dev]'
```

For documentation-only work:

```bash
python -m pip install -e '.[docs]'
```

For complete development, use `.[dev]` because it includes test and documentation tooling.

## Standard validation

Run this before committing:

```bash
python -m compileall -q src tests scripts
python -m pytest -q
bash -n scripts/ssh-smoke.sh scripts/package-smoke.sh
NO_MKDOCS_2_WARNING=1 mkdocs build --strict
```

## Plugin changes

When adding or changing a builtin plugin:

1. implement the plugin;
2. register only canonical plugin names;
3. add complete plugin metadata;
4. update or regenerate plugin docs;
5. add unit tests;
6. update manual docs if behavior changed;
7. run full validation.

Recommended checks:

```bash
automax plugins list
automax plugins describe fs.file.template
automax docs generate-plugins --output /tmp/automax-plugin-reference.md
```

## Documentation changes

Documentation source lives under `docs/`. GitHub Pages is generated from MkDocs.

Use:

```bash
NO_MKDOCS_2_WARNING=1 mkdocs build --strict
```

The `NO_MKDOCS_2_WARNING` variable suppresses the upstream Material for MkDocs informational warning about future MkDocs 2.0 changes.

## Runtime state

Runtime state belongs under `.automax/` and must not be committed.

## Commit style

Use focused commits:

```text
add run inspection and operator summary
complete builtin plugin metadata
add extended SSH runtime smoke suite
expand publishable GitHub Pages documentation
```

Avoid mixing unrelated runtime, docs and CI changes unless the change is explicitly part of release preparation.

## Security scanning

CodeQL runs in GitHub Actions as part of the repository security posture. Treat CodeQL findings as code review inputs: fix real issues in code, document false positives only when there is clear evidence.
