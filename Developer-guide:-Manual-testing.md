### Testing in IE 11

There's an RDP server with IE 11 at `nws-term4.nws.oregonstate.edu`. Connect to it with `rdesktop` like this:

`rdesktop -g 1800x900 nws-term4.nws.oregonstate.edu`

or with `xfreerdp` like this:

`xfreerdp -d ONID -u $username -g 1800x900 nws-term4.nws.oregonstate.edu`

If you're serving Cyder from your workstation, remember to configure your firewall appropriately.