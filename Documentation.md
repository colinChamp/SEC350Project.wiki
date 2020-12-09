
# Systems Used
### Nagios Host
* Hostname: ca01
* Operating System: centOS 7 (64-bit)
* Network: LAN
* RAM: 2gb
* Storage: 2, 16gb Disks
> System used to host Nagios service, originally used as a certificate authority, but usage changed for this project.
# Installation Process
### ca01

For the installation of Nagios, we need to disable SELinux: ` setenforce 0 `
And modify the SELinux config file: ` vim /etc/selinux/config `
  * 