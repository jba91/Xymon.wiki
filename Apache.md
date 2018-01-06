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
