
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
### nagios-colin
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

#### Download and install Nagios
