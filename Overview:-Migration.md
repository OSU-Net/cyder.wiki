### Databases

- `maintain` is the original Maintain database
- MIGRATION_DB (typically `maintain_sb`) is a slightly processed version of the Maintain database

### Migration

`manage.py maintain_migrate -q` truncates MIGRATION_DB, copies some data from `maintain` to MIGRATION_DB, and fixes some inconsistencies. It should take less than a minute.

`manage.py maintain_migrate -t` migrates data from MIGRATION_DB to Cyder's database. It typically takes several hours.