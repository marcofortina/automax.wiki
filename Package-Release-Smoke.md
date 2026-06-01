# Package Release Smoke

Package release smoke verifies the distributable artifacts, not only the source checkout.

```bash
scripts/package-release-smoke.sh --output-dir dist/package-release-smoke
```

The smoke builds sdist and wheel, runs metadata checks when available, installs the wheel in a temporary virtual environment and executes deterministic CLI checks from the installed package.
