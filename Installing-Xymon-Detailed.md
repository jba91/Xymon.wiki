# Installing Xymon

RHEL6 has all of the necessary tools except fping included in the core distribution.

`groupadd xymon`

Make a group called "Xymon"

`useradd -g xymon -m xymon`

Create a user, "xymon", create a group called "xymon" and make the home directory `/home/xymon`.

`yum install gcc make`

Install gcc make. GCC is a compiler written in C++ produced by GNU project supporting various programming languages. 

Get fping
`wget http://fping.org/dist/fping-3.2.tar.gz`

## fping description
fping is a program like ping which uses the Internet Control Message Protocol ( ICMP ) echo request to determine if a target host is responding. fping differs from ping in that you can specify any number of targets on the command line, or specify a file containing the lists of targets to ping. Instead of sending to one target until it times out or replies, fping will send out a ping packet and move on to the next target in a round-robin fashion. In the default mode, if a target replies, it is noted and removed from the list of targets to check; if a target does not respond within a certain time limit and/or retry limit it is designated as unreachable. fping also supports sending a specified number of pings to a target, or looping indefinitely (as in ping ). Unlike ping, fping is meant to be used in scripts, so its output is designed to be easy to parse.

Extract the files using the **tar** command
`tar zxf fping-3.2.tar.gz`

The tar command on Linux is often used to create .tar.gz or .tgz archive files, also called “tarballs.” This command has a large number of options, but you just need to remember a few letters to quickly create archives with tar. The tar command can extract the resulting archives, too.


`cd fping-3.2`
`./configure`
`make && make install`
`cd ..`

`yum install pcre-devel openssl-devel openldap-devel rrdtool-devel`
`cd xymon-4.3.10`
`./configure --server`
`make && make install`

Copy `rpm/xymon-init.d `to `/etc/init.d/xymon` and make sure it is executable. Edit `/etc/init.d/xymon` and change `/usr/lib/xymon` in the DAEMON line to the directory where you installed Xymon - e.g. `/home/xymon`.

Configure Apache with the Xymon definitions:
`ln -s /home/xymon/server/etc/xymon-apache.conf /etc/httpd/conf.d/`

To enable automatic start of Xymon and apache:

`chkconfig httpd on`
`chkconfig --add xymon`
`chkconfig xymon on`
