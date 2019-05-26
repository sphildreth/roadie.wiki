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
  * Now log in as this new user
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
  * [this](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-centos-7) is a good reference article from  DigitalOcean.
  * This requires your domain to have a DNS record. Ensure that your IP for your server resolves to a DNS address by creating at least the 'www.your_server.your_domain' DNS A record.
  * ```sudo yum install certbot-nginx```
  * Modify your Nginx configuration and setup your server name.
  * ```sudo systemctl reload nginx```
  * ```sudo certbot --nginx -d your_hostname.your_domain -d www.your_hostname.your_domain```
* Install MariaDB
  * ```sudo nano /etc/yum.repos.d/MariaDB.repo```
  * ```sudo yum install MariaDB-server MariaDB-client -y```
  * ```sudo firewall-cmd --zone=public --permanent --add-port=8080/tcp```
  * ```sudo firewall-cmd --reload```
  * ```sudo systemctl start mariadb```
  * ```sudo systemctl enable mariadb```
  * ```sudo mysql_secure_installation``` (remember the root password you provide here)
* Create the database user 
* Create the database
  * ```mysql -u root -p roadie < roadie.sql``` (found here)
* Install dotnet core
* Install screen

