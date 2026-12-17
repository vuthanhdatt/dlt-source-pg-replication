# dlt-source-pg-replication

The [`pg_replication`](https://github.com/dlt-hub/verified-sources/tree/master/sources/pg_replication)
verified source for [dlt](https://dlthub.com), packaged as an installable
distribution.

```bash
pip install "dlt-source-pg-replication @ git+https://github.com/vuthanhdatt/dlt-source-pg-replication@v1.0.2"
```

```python
from pg_replication import init_replication, replication_resource, replication_slot_exists
```

## Why this exists

dlt ships verified sources by *copying* them into your project: `dlt init
pg_replication duckdb` writes a `pg_replication/` directory next to your code,
and from then on those ~3,100 lines are yours to carry. They are not on PyPI
under any name.

For one project that is fine. For a repository whose point is to show a data
platform, it is 3,100 lines of someone else's code sitting in front of the
hundred lines that are actually the platform. This repository holds the copy
instead, so consumers can pin a version and read nothing.

## It is unmodified, and stays that way

Every file under `pg_replication/` is byte-identical to upstream
`sources/pg_replication/` at commit
[`dd4b64c`](https://github.com/dlt-hub/verified-sources/commit/dd4b64c0708fe45cac9343e98c53a5b52a1290c4)
(2026-11-15). Nothing here patches, wraps or "improves" it. That is the whole
discipline of the repository: a fix belongs upstream, and anything
project-specific belongs in the project.

Verify it yourself:

```bash
for f in pg_replication/*.py; do
  diff <(curl -fsSL "https://raw.githubusercontent.com/dlt-hub/verified-sources/dd4b64c0708fe45cac9343e98c53a5b52a1290c4/sources/${f}") "$f"
done
```

### Re-syncing

```bash
cd "$(mktemp -d)" && dlt init pg_replication duckdb
```

Copy the resulting `pg_replication/` over this one, bump `version` in
`pyproject.toml` to match `pg_replication/version.py`, and tag. If upstream has
changed a dependency bound, change it here too — the point of the package is
that the bounds the source imposes travel with it.

## Dependency bounds, and the one that matters

`sqlalchemy>=2.0.30,<2.1` is not caution. `helpers.py` reflects the source
schema through SQLAlchemy and hands the connection to psycopg2 type adapters;
SQLAlchemy 2.1 makes psycopg **v3** the default driver for a bare
`postgresql://` URL, and those adapters reject a psycopg v3 connection. The
failure is at run time, inside the replication read, and it does not look like
a dependency problem.

The bound lives here rather than in each consumer because it is a fact about
this source, not about any project that uses it.

## Licence

Apache-2.0, as upstream. See `LICENSE` and `NOTICE`.
