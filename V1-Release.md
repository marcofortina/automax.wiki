# v1.0.0 Release

The v1.0.0 release is a stabilization tag. It should not add new feature scope beyond the release readiness, package, evidence and documentation gates already present.

```bash
python -m ruff check src tests scripts
PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 PYTHONPATH=src pytest -q
scripts/release-check.sh
scripts/release-readiness-report.sh --output-dir dist/release-readiness --run-checks
git tag -s v1.0.0 -m "Automax 1.0.0"
```

Keep release readiness output, package smoke output, runtime evidence indexes and release check logs with the release record.
