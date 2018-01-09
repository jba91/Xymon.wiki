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

DNS Domain Name System
* a protocol within the set of standards for how computers exchange data in the internet. 
* It's basic job is to turn a user-friendly domain name like "example.com" into an IP address that computers can identify each other with. 
* Computers and other network devices on the internet use an IP address to route your request to the site you're trying to reach; similar to calling a telephone number to reach 
* But instead of relying on an address book, DNS does the job for you. You connect through a Domain Name Server or DNS server.
* The Computer
