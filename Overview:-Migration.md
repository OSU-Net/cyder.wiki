### Databases

- `maintain` is the original Maintain database
- MIGRATION_DB (typically `maintain_sb`) is a slightly processed version of the Maintain database

### Migration

`manage.py maintain_migrate -q` copies some data from `maintain` to MIGRATION_DB and fixes some inconsistencies

`manage.py maintain_migrate -t` migrates data from MIGRATION_DB to Cyder's database