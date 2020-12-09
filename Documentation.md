
# Systems Used
### Nagios Host
* Hostname: nagios-colin
* Operating System: centOS 7 (64-bit)
* Network: LAN
* RAM: 2gb
* Processors 1
* Storage: 2, 16gb Disks
> System used to host Nagios service, originally used as a certificate authority, but usage changed for this project.
# Installation Process
### System- **nagios-colin**
#### Disable SELinux 
* We will need to stop enforcing SELinux: ` setenforce 0 `
* And modify the config file: `vim /etc/selinux/config `
  * Change the line ` enforcing ` to ` disabled `

#### Prepare the System 
* Nagios requires a few other services to run properly, these can be installed: ` yum install httpd php php-cli gcc glibc glibc-common gd gd-devel net-snmp openssl-devel wget unzip
-y `
* The service will also need a new user: ` useradd nagios `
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
` ./configure --with-command-group=nagcmd
` make all `
` make install `
` make install-init `
` make install-config `
` make install-commandmode `
` make install-webconf `


