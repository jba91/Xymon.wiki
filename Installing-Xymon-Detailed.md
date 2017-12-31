Follow the directions [here](http://tecdistro.com/how-to-install-xymon-monitoring-system/)

The `Find -name` command will be your best friend incase you can't find your files.


## Step 1: Get the Prereq.
`yum update`
`# yum install xinetd gcc fping libpcre rrdtool pcre-devel openssl-devel openldap-devel c-ares libcares.so.2 rrdtool-devel`

Install a handful of open-source stuff packages that xymon requires. 

`yum install httpd`
install Apache

## Step 2: Download Package fping, install and configure it to the server.  
The purpose of the make utility is to determine automatically which pieces of a large program need to be recompiled, and issue the commands to recompile them. you can use make with any programming language whose compiler can be run with a shell command. In fact, make is not limited to programs. You can use it to describe any task where some files must be updated automatically from others whenever the others change.  utility for building and maintaining groups of programs.

`# cd /usr/local/`
`# wget http://fping.sourceforge.net/download/fping.tar.gz`
`# tar -zxvf fping.tar.gz`
`# cd fping-2.4b2_to/`
`# ./configure`
`# make`
`# make install`

## Step 3: Download Xymon Source Files
`# wget http://sourceforge.net/projects/xymon/files/latest/download`


## Step 4: Create Xymon User
`useradd xymon`


## Step 5: Xymon Installation and Configuration
`# tar -zxvf download`
`# mkdir /usr/local/xymon`
`# chown xymon:apache xymon`
`# cd xymon-4.3.20/`
`# ./configure`
Configuration script for Xymon

This script asks a few questions and builds a Makefile to compile Xymon

Checking your make-utility
Checking pre-requisites for building Xymon

## Step 6 : Install Xymon
`make`
`make install`

## Step 7: Start Xymon
Go to where xymon.sh is in the example case its in /usr/local/xymon/server/bin/xymon.sh
`/usr/local/xymon/server/bin/xymon.sh start`
Xymon started

## Step 8: Concatenate Config file

`# cat /usr/local/xymon/server/etc/xymon-apache.conf >> /etc/httpd/conf/httpd.conf`