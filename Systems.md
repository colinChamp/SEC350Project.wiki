
# Network Index
| Name |  Network |
| -- | -- |
| [Edge Firewall](#edge-firewall) | WAN, DMZ, and LAN |
| [Web Server](#web-server) | DMZ |
| [Windows Server & Domain Controller](#windows-server-&-domain-controller) | LAN |
| [Windows Client](#windows-client)  | LAN |
| [Management Firewall](#management-firewall) | LAN and MGMT |
| [System Logs](#system-logs) | MGMT |
| [Nagios Host](#nagios-host) | MGMT  |
| [Zeek](#zeek) |  DMZ and MGMT |
|   |   |

![image](https://user-images.githubusercontent.com/47866693/101946969-b8c97400-3bbd-11eb-80be-840870c3b229.png)

## Systems

### Edge Firewall
* **Hostname:** edge01-(yourname)
* **Operating System:** Debian GNU/Linux 10 (64-bit)
* **Network:** WAN, DMZ, and LAN
* **IP Address:** 172.16.150.14
* **RAM:** 1gb
* **Processors:** 1
* **Storage:** 8gb Disks
> VYOS router acting as outwards facing firewall, controls traffic between WAN, DMZ, and LAN. 
> [Configuration File](https://github.com/colinChamp/SEC350Project/blob/master/edge01-jaredCFG)
### Web Server
* **Hostname:** web01-(yourname)
* **Operating System:** CentOS 7 (64-bit)
* **Network:** DMZ
* **IP Address:** 172.16.50.5
* **RAM:** 2gb
* **Processors:** 1
* **Storage:** 2, 16gb Disks
> Apache web server that is accessible from the WAN and segmented on the DMZ.

### Windows Server & Domain Controller
* **Hostname:** srv01-(yourname)
* **Operating System:** Microsoft Windows Server 2016 or later (64-bit)
* **Network:** LAN
* **IP Address:** 172.16.150.5
* **RAM:** 4gb
* **Processors:** 2
* **Storage:** 32gb Disks
> Windows server that acts as the domain controller for the other windows client. This is also the DNS server for the environment.
![image](https://user-images.githubusercontent.com/47866693/102020425-28b73600-3d47-11eb-88d4-8a65c2dda694.png)
### Windows Client
* **Hostname:** btv01-(yourname)
* **Operating System:** Microsoft Windows 10 (64-bit)
* **Network:** LAN
* **IP Address:** 172.16.150.5
* **RAM:** 4gb
* **Processors:** 1
* **Storage:** 2, 40gb Disks
> Windows server that acts as the domain controller for the other windows client. This is also the DNS server for the environment.

### Management Firewall
* **Hostname:** fw-mgmt-(yourname)
* **Operating System:** Debian GNU/Linux 10 (64-bit)
* **Network:** LAN and MGMT
* **IP Address:** 172.16.150.3, 172.16.200.2
* **RAM:** 1gb
* **Processors:** 1
* **Storage:** 8gb Disks
> Management firewall, controls traffic between LAN and MGMT.
> [Configuration File](https://github.com/colinChamp/SEC350Project/blob/master/fw-mgmt-jaredCFG)

### System Logs
* **Hostname:** syslog01-(yourname)
* **Operating System:** CentOS 7 (64-bit)
* **Network:** MGMT
* **IP Address:** 172.16.200.10
* **RAM:** 2gb
* **Processors:** 1
* **Storage:** 2, 16gb Disks
> Hosts splunk and network logs.

### Nagios Host
* **Hostname:** nagios-(yourname)
* **Operating System:** centOS 7 (64-bit)
* **Network:** MGMT
* **IP Address:** 172.16.200.8
* **RAM:** 2gb
* **Processors** 1
* **Storage:** 2, 16gb Disks
> System used to host Nagios service, originally used as a certificate authority, but usage changed for this project.

### Zeek
* **Hostname:** zeek01-(yourname)
* **Operating System:** Ubuntu Linux (64-bit)
* **Network:** MGMT and DMZ
* **IP Address:** 172.16.50.4, 172.16.2000.13
* **RAM:** 1gb
* **Processors** 1
* **Storage:** 16gb Disks
> Does zeek things.



