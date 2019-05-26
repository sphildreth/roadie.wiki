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
* Install Screen, Nano and Midnight Commander
  * ```sudo yum install -y screen nano mc```
* Install Nginx 
  * ```sudo yum install epel-release```
  * ```sudo yum install nginx```
  * ```sudo systemctl start nginx```
  * ```sudo firewall-cmd --permanent --zone=public --add-service=http```
  * ```sudo firewall-cmd --permanent --zone=public --add-service=https```
  * ```sudo firewall-cmd --reload```
  * Modify the nginx.conf file to have the port forwarding to proxy to Roadie.Api running (default is at port 5555)
    * ```server {
	listen 8080 ssl http2;

        ssl_certificate /etc/letsencrypt/live/jamz.sphildreth.com/fullchain.pem; # managed by Certbot
        ssl_certificate_key /etc/letsencrypt/live/jamz.sphildreth.com/privkey.pem; # managed by Certbot
        include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
        ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by 

    	location / { 
    	    proxy_pass http://localhost:5555;
    	}
    }```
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
* Create the database and the database user
  * ```mysql -u root -p```
  * ```create database roadie CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;```
  * ```grant all privileges on roadie.* to roadie@'localhost' identified by 'some_password_you_like';```
  * ```flush privileges;```
  * ```\q```
  * ```mysql -u root -p roadie < roadie.sql``` (found [here](https://github.com/sphildreth/roadie-dotnetcore/blob/master/roadie.sql))
* Install dotnet core
  * ```sudo rpm -Uvh https://packages.microsoft.com/config/rhel/7/packages-microsoft-prod.rpm```
  * ```sudo yum update```
  * ```sudo yum install dotnet-sdk-2.2```
  * ```dotnet --version```
* Create a new screen instance and run the server
  * ```screen```
  * Modify the appsettings.json file in the Roadie.Api folder ensure the connection string has the server, user and password setup above for MariaDB.
  * ```dotnet Roadie.Api.Dll`


