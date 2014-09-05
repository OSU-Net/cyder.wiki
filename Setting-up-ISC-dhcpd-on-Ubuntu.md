Ubuntu uses AppArmor to restrict certain programs' actions. The `isc-dhcp-server` package provides an AppArmor configuration file that only allows `dhcpd` to see and modify configuration files and logs in certain default locations. Here's the simplest way to fix this:

1. Edit the file `/etc/apparmor.d/usr.sbin.dhcpd` so that the `/usr/sbin/dhcpd { ... }` block includes the line `/** r,`
2. Restart the AppArmor service by running `service apparmor restart` as root