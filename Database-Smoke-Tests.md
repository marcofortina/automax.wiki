# Database Smoke Tests

Automax database plugins are modular. SQLite is built in; PostgreSQL, MySQL/MariaDB and Oracle use optional drivers.

## SQLite

SQLite is mandatory and should be covered in normal tests because it requires no external service.

Expected plugin:

```text
database.sqlite.query
```

Validation areas:

- DDL;
- DML;
- SELECT;
- explicit transaction behavior;
- rollback on failure;
- output modes: `rows`, `scalar`, `json`, `none`.

## PostgreSQL

Optional driver:

```bash
python -m pip install -e '.[postgres]'
```

Recommended environment variables:

```bash
export AUTOMAX_POSTGRES_DSN='postgresql://automax:automax@127.0.0.1:5432/automax'
```

Expected plugin:

```text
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

Expected plugin:

```text
database.mysql.query
```

## Oracle

Optional driver:

```bash
python -m pip install -e '.[oracle]'
```

Oracle smoke is manual by default because it normally requires heavier infrastructure and driver/client setup.

Expected plugin:

```text
database.oracle.query
```

## Transaction policy

Database plugins should default to explicit transactional behavior:

- no implicit autocommit;
- commit on successful execution when requested;
- rollback on failure;
- output captured according to requested mode.

## Security expectations

Credentials should be provided through `env` or `file` secret providers, not hardcoded into job YAML.

Example intent:

```yaml
with:
  connection:
    dsn: "{{ secrets.database_dsn }}"
  query: "select 1"
  output: scalar
```
