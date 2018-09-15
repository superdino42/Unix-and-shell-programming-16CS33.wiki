
Command:networkctl
        Query the status of network links. networkctl may be used to introspect the state of the network links
        as seen by systemd-networkd.
        systemd-networkd is a system service that manages networks. It detects and configures network devices as 
        they appear, as well as creating virtual network devices.Network configurations applied before networkd is 
        started are not removed, and static configuration applied by networkd is not removed when networkd exits. 
        Dynamic configuration applied by networkd may also optionally be left in place on shutdown. This ensures 
        restarting networkd does not cut the network connection, and, in particular,that it is safe to transition 
        between the initrd and the real root,and back. Basically networkctl is a frontend to systemd-networkd 
        services.
Options:
        -a --all
           Show all links with status.

        -h --help
           Print a short help text and exit.




![](https://github.com/superdino42/Unix-and-shell-programming-16CS33/blob/master/Screen%20Shot%202018-09-15%20at%206.46.11%20PM.png)




Output:
1. command is showing links.
2. -a option is showing all possible links with options 
3. -h option is printing a help text and exit 