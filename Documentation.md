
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
