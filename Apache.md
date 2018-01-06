### What is a Web Server?
A Web Server is a computer system that hosts websites. It runs web server software such as Apache which provides access to host webpages over the internet. Any Computer can be used a web server, as long it is connected to the Internet and has the appropriate software installed. They typically host multiple websites. 

The browser splits the URL into 3 parts:
**"http://" **- indicates that the document you want to access can be retrieved from the webserver that understands the HyperText Transfer Protocol. 

"www.example.com" - Hostname of the computer

"/doc/sample.html" - Virtual path to the document in google.com's web server. 

The browser contacts a DNS, to know the IP address which full qualified domain name is called www.example.com.

The browser establishes a connection channel with the web server on the computer which IP was given by the DNS server and requests the document on the host whose name is www.exampe.com and the virtual path is "/doc/sample.html". The browser has to specify in the request of the hostname because many modern web servers  have the ability to serve more than one host from a single computer with a single IP address; known as virtual hosting. 

# Installing Apache
`yum install httpd`

## Configure Apache
Make Apache listen on port 80

`cd /etc/httpd/conf/http.conf`

Make Apache listen on port 80

`LISTEN ipaddress:80`

Set DocumentRoot 

`vi /etc/httpd/conf/httpd.conf`

`DocumentRoot = "/usr/local/xymon/server/www/html`

### Configure firewalld to allow Apache traffic
Allow web traffic on Apache:

`firewall-cmd --zone=public --permanent --add-service=http`
`firewall-cmd --zone=public --permanent --add-service=https`
`firewall-cmd --reload`


