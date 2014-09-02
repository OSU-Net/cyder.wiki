To migrate data from Maintain, use the following command:
```
python manage.py maintain_migrate -t
```
You will need appropriate permissions to get through the step that runs `rndc reload`.

`dns_migrate` and `dhcp_migrate` are deprecated. Do not use them.

Note that in order to test migrations, you will need to have ```bind9``` installed and configured locally. See [[Setting-up-bind]] for more info.

SPECIAL WARNING: Make sure your bind config is set up to allow underscores in hostnames, or else the check-name validation can cause bind to ignore entire zone files.