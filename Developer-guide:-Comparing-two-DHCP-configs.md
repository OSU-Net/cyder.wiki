Before doing this, make sure the DHCP build directories are properly set.

1. Build the `dhcpd.conf.data` file in the staging area by running `manage.py dhcp_build`.
2. Compare that file to the Maintain config by running `manage.py dhcpd_compare $FILE1 $FILE2` or `manage.py dhcpd_compare2 $FILE1 $FILE2`. The differences will be printed to stdout.

`dhcpd_compare` is much faster than `dhcpd_compare2`, but the output of `dhcpd_compare2` is more concise and easier to read.