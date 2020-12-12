# Nagios Installation Process

### System: [Nagios](https://github.com/colinChamp/SEC350Project/wiki/Network-Environment#nagios-host)


This system was previously used as a certificate authority for our environments.
#### Disable SELinux 
* We will need to stop enforcing SELinux: ` setenforce 0 `
* And modify the config file: `vim /etc/selinux/config `
  * Change the line ` enforcing ` to ` disabled `

#### Prepare the System 
* Nagios requires a few other services to run properly, these can be installed: ` yum install httpd php php-cli gcc glibc glibc-common gd gd-devel net-snmp openssl-devel wget unzip
-y `
* The service will also need a new user: ` useradd nagios `
* Change the password of this user using `passwd nagios`
* And its own group: ` groupadd nagcmd `
* Modify the group to add nagios: ` usermod -a -G nagcmd nagios `
* And modify the group to add apache: ` usermod -a -G nagcmd apache `

#### Download and Compile Nagios
* We will install the Nagios file to our temp directory: ` cd /tmp `
* Download Nagios: ` wget https://assets.nagios.com/downloads/nagioscore/releases/nagios-4.1.1.tar.gz `
* And the accompanying assets: ` wget http://www.nagios-plugins.org/download/nagios-plugins-2.1.1.tar.gz `
* Extract the program: ` tar zxf nagios-4.1.1.tar.gz `
* And extract the assets: ` tar zxf nagios-plugins-2.1.1.tar.gz `
* Navigate to the new Nagios directory: ` cd nagios-4.1.1 `
* Compile Nagios using the newly created group: ` ./configure --with-command-group=nagcmd `
  * ` make all `
  * ` make install `
  * ` make install-init `
  * ` make install-config `
  * ` make install-commandmode `
  * ` make install-webconf `

#### Create a password for the web GUI admin
* You will be prompted to create a password for the nagiosadmin: ` htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin `

#### Compile the Nagios Plugins
* Navigate to the Nagios plugins in the temp directory: ` cd /tmp/nagios-plugins-2.1.1 `
* And compile the plugins using the nagios user and group: `./configure --with-nagios-user=nagios --with-nagios-group=nagios --with-openssl `
  * ` make all `
  * ` make install `

#### Start Nagios
* Configure your local firewall to allow http traffic: ` firewall-cmd --add-port=80/tcp --permanent `
* Then reload the firewall: ` firewall-cmd --reload `
* Additionally edit `/etc/httpd/conf/httpd.conf` changing `Listen 80` to `Listen 0.0.0.0:80` this forces use of ipv4
* Now start http for Nagios's web GUI: ` systemctl start httpd `  
* Then Start Nagios: `service nagios start` After doing this it will be usable with systemctl

#### Connect to the Nagios Web Interface
* If Nagios started properly you should now be able to connect to the interface at: ` 172.16.150.14/nagios `
* You will receive a popup to login, this will be to your nagios admin account you assigned a password to previously: Username ` nagiosadmin ` Password 
` previously created ` 

![image](https://user-images.githubusercontent.com/47866693/101989421-2d5beb80-3c6e-11eb-91e1-ce7f16a01620.png)