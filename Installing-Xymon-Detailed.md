# Installing Xymon

RHEL6 has all of the necessary tools except fping included in the core distribution.

`groupadd xymon`

Make a group called "Xymon"

`useradd -g xymon -m xymon`

Create a user, "xymon", create a group called "xymon" and make the home directory `/home/xymon`.

`yum install gcc make`

Install gcc make. GCC is a compiler written in C++ produced by GNU project supporting various programming languages. 



`wget http://fping.org/dist/fping-3.2.tar.gz`
`tar zxf fping-3.2.tar.gz`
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
