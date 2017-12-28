# VM was unable to reach internet
## VM said "No Mirrors Found"

Tried Pinging to Google.com and said network unreachable.

VM wasn't able to reach out since there was no default gateway defined and was only able to communicate locally. So in order to set a default gateway permanently on CentOS

go to /etc/sysconfig/network and vi "network" 
added `GATEWAY=192.168.1.1` which is my home's default gateway to the internet.

A default gateway is a remote host or router that your Linux host forwards traffic to when the destination IP address of outgoing traffic does not match any route in your local routing table. Configuring a default gateway on CentOS is quite straightforward.

