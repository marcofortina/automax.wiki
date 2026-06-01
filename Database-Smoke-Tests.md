# Database Smoke Tests

Automax database smoke checks are controller-side and use the same database health plugins exposed in normal jobs.

## Script

```bash
scripts/database-smoke.sh --list
scripts/database-smoke.sh --engine sqlite
scripts/database-smoke.sh --engine all
```

The default output directory is:

```text
dist/database-smoke/
```

Each run writes `summary.txt`, `summary.json` and one log per selected engine.

## SQLite

SQLite is mandatory and local. It requires no external service and runs in release checks and runtime validation packs.

Expected plugins:

```text
database.sqlite.check
database.sqlite.query
```

## PostgreSQL

Optional driver:

```bash
python -m pip install -e '.[postgres]'
```

Recommended environment variable:

```bash
export AUTOMAX_POSTGRES_DSN='postgresql://automax:automax@127.0.0.1:5432/automax'
```

Expected plugins:

```text
database.postgres.check
database.postgres.query
```

## MySQL / MariaDB

Optional driver:

```bash
python -m pip install -e '.[mysql]'
```

Recommended environment variables:

```bash
export AUTOMAX_MYSQL_HOST=127.0.0.1
export AUTOMAX_MYSQL_PORT=3306
export AUTOMAX_MYSQL_USER=automax
export AUTOMAX_MYSQL_PASSWORD=automax
export AUTOMAX_MYSQL_DATABASE=automax
```

Expected plugins:

```text
database.mysql.check
database.mysql.query
```

## Oracle

Optional driver:

```bash
python -m pip install -e '.[oracle]'
```

Oracle smoke remains optional because it normally requires heavier infrastructure and driver/client setup.

Recommended environment variables:

```bash
export AUTOMAX_ORACLE_DSN='db01.example.com/FREEPDB1'
export AUTOMAX_ORACLE_USER=automax
export AUTOMAX_ORACLE_PASSWORD=automax
```

Expected plugins:

```text
database.oracle.check
database.oracle.query
```

## Runtime validation

Runtime validation packs include a `database-smoke` step. Optional engines are skipped unless their environment variables are configured.

## Security expectations

Credentials should be provided through environment variables or configured secret providers, not hardcoded into job YAML.
