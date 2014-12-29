### Databases

- `maintain` is the original Maintain database.
- The Cyder setting *MIGRATION_DB* (conventionally `maintain_sb`) names a database that holds a sanitized version of the Maintain database.

### Migration

`manage.py maintain_migrate -q` truncates *MIGRATION_DB*, copies some data from `maintain` to *MIGRATION_DB*, and fixes some inconsistencies that interfere with `maintain_migrate -t`. It typically takes a few seconds.

`manage.py maintain_migrate -t` migrates data from *MIGRATION_DB* to Cyder's database. It typically takes several hours.