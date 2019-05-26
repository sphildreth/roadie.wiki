Steps I took to setup the [demo site](https://www.roadie.rocks) using Centos 7 (64 bit). This was setup using a cheap VPS with these specifications:
* 4 CPU Cores
* 4096MB (4GB) RAM
* 30GB SSD Storage
* 1Gbps Network

Here are the steps:
* Update packages
  * ```#yum upgrade```
* Create a non-root user with wheel access
  * ```# adduser username```
  * ```# passwd username```
  * ```# usermod -aG wheel username```
* Install Nano and Midnight Commander
  * ```sudo yum install -y nano mc```
* Install Nginx 
  * ```sudo yum install epel-release```
  * ```sudo yum install nginx```
  * ```sudo systemctl start nginx```
  * ```sudo firewall-cmd --permanent --zone=public --add-service=http```
  * ```sudo firewall-cmd --permanent --zone=public --add-service=https```
  * ```sudo firewall-cmd --reload```
  * ```setsebool -P httpd_can_network_connect 1```
* Setup Lets Encrypt
  * This requires your domain to have a DNS record. Ensure that your IP for your server resolves to a DNS address by creating at least the 'www.your_server.your_domain' DNS A record.
  * ```sudo yum install certbot-nginx```
  * Modify your Nginx configuration and setup your server name.
  * ```sudo systemctl reload nginx```
  * ```sudo certbot --nginx -d your_hostname.your_domain -d www.your_hostname.your_domain```
* Install MariaDB
* Create the database user 
* Create the database
* Install dotnet core
* Install screen

