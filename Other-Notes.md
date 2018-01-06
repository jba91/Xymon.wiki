# VM was unable to reach internet
## VM said "No Mirrors Found"

Tried Pinging to Google.com and said network unreachable.

Clean cache
`yum clean all`

VM wasn't able to reach out since there was no default gateway defined and was only able to communicate locally. So in order to set a default gateway permanently on CentOS

go to /etc/sysconfig/network and vi "network" 
added `GATEWAY=192.168.1.1` which is my home's default gateway to the internet.

Restart the network
`systemctl restart network`

A default gateway is a remote host or router that your Linux host forwards traffic to when the destination IP address of outgoing traffic does not match any route in your local routing table. Configuring a default gateway on CentOS is quite straightforward.

Figure out how to get Yum to work and Telnet to work. Test if Port 80 can reach the Repo server. 

Use `clean all` to clear all cache and repositories and then you'll be able to `yum update`.

