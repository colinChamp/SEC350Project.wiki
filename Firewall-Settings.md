Full VYOS config files for edge01 can be found [here](https://github.com/colinChamp/SEC350Project/blob/master/edge01-jaredCFG) and Management config can be found [here](https://github.com/colinChamp/SEC350Project/blob/master/fw-mgmt-jaredCFG) 

## Firewall Rules
| System |  Firewall | Rule Number | Description |
| -- | -- | -- | -- |
| [Edge Firewall](Systems#edge-firewall) |  |  |
|   | [WAN-to-LAN](#wan-to-lan) |    |  |
|   |                           | 1  | Allow established connections |
|   |                           | 25 | Allow rw01 to establish an RDP connection to srv01 |
|   | [LAN-to-WAN](#lan-to-wan) |    |  |
|   |                           | 2  | Allow all traffic |
|   | [WAN-to-DMZ](#wan-to-dmz) |    |  |
|   |                           | 1  | Allow established connections |
|   |                           | 10 | Allow WAN to access web01 via HTTP  |
|   | [DMZ-to-WAN](#dmz-to-wan) |    |  |
|   |                           | 1  | Allow established connections |
|   |                           | 10 | Allow web01 to connect to Champlain.edu |
|   |                           | 15 | Allow web01 to update NTP |
|   |                           | 20 | Allow outbound traffic from Zeek |
|   | [DMZ-to-LAN](#dmz-to-lan) |    |  |
|   |                           | 1  | Allow established connections |
|   |                           | 10 | Allow DMZ to send logs to syslog01 |
|   |                           | 15 | Allow ICMP pings to srv01 |
|   |                           | 16 | Allow ICMP pings to syslog01 |
|   |                           | 17 | Allow ICMP pings to nagios |
|   |                           | 20 | Allow SSH communication for Nagios |
|   | [LAN-to-DMZ](#lan-to-dmz) |    |  |
|   |                           | 1  | Allow established connections |
|   |                           | 10 | Allow srv01 to ssh to DMZ |
|   |                           | 11 | Allow ssh sessions from MGMT |
|   |                           | 15 | Allow LAN to Connect to HTTP on DMZ |
|   |                           | 16 | Allow LAN to Connect to HTTPS on DMZ |
|   |                           | 20 | Allow ICMP pings to DMZ |
|   | [LAN-to-VPN](#lan-to-vpn) |    |  |
|   |                           | 1  | Allow established connections |
|   | [VPN-to-LAN](#vpn-to-lan) |    |  |
|   |                           | 10 | Allow SSH from VPN |
|   |                           | 15 | Allow VPN to connect to Splunk interface |
|   |                           | 20 | Allow VPN to collect DNS records |
|   | [DMZ-to-VPN](#dmz-to-vpn) |    |  |
|   |                           |  1 | Allow established connections |
|   | [VPN-to-DMZ](#vpn-to-dmz) |    |  |
|   |                           | 10 | Allow ssh to DMZ |
|   |                           | 15 | Allow the VPN zone to connect to the webserver in the DMZ |
| [Management Firewall](Systems#management-firewall) |   |   |  |
|   | [MGMT-to-LAN](#mgmt-to-lan)  |    |  |
|   |                              |  1 | Allow established connections |
|   | [LAN-to-MGMT](#lan-to-mgmt)  |    |  |
|   |                              |  1 | Allow established connections |
|   |                              | 10 | Allow systems to deliver logs to syslog01 |
|   |                              | 11 | Allow Windows systems to deliver logs to splunk via TCP|
|   |                              | 15 | Allow srv01 to connect to the Splunk interface on syslog01 |
|   |                              | 16 | Allow VPN to connect to the Splunk interface on syslog01 |
|   |                              | 20 | Allow ICMP to syslog01 |
|   |                              | 21 | Allow ICMP to Nagios |
|   |                              | 25 | Allow NTP to syslog01 for time sync |
|   |                              | 30 | Allow srv01 to SSH to syslog01 |
|   |                              | 31 | Allow srv01 to SSH to Nagios |
|   |                              | 32 | Allow DMZ to SSH to Nagios |
|   |                              | 35 | Allow srv01 to connect to the Nagios Web interface |
|   |                              | 40 | NSClinet port for Nagios to monitor Windows |
|   |                              |  |  |

### Edge01

#### WAN-to-LAN
Default-action drop <br>
enable-default-log  <br>

**Rule 1**
Allow established connections
```
set firewall name WAN-to-LAN rule 1 action accept
set firewall name WAN-to-LAN rule 1 description "Allow previously established connections"
set firewall name WAN-to-LAN rule 1 state established enable
```

**Rule 25**
Allow rw01 to establish an RDP connection to srv01
```
set firewall name WAN-to-LAN rule 25 action accept
set firewall name WAN-to-LAN rule 25 description "Allow rw01 to establish an RDP connection to srv01"
set firewall name WAN-to-LAN rule 25 destination address 172.16.150.5
set firewall name WAN-to-LAN rule 25 destination port 3389
set firewall name WAN-to-LAN rule 25 protocol tcp
set firewall name WAN-to-LAN rule 25 source address 10.0.17.144
```

***

#### LAN-to-WAN
Default-action drop <br>
enable-default-log  <br>

**Rule 2**
Allow all
```
set firewall name LAN-to-WAN rule 2 action accept
set firewall name LAN-to-WAN rule 2 description "Allow all traffic from the LAN to the WAN"
```

***

#### WAN-to-DMZ
Default-action drop <br>
enable-default-log  <br>

**Rule 1**
Allow established connections
```
set firewall name WAN-to-DMZ rule 1 action accept
set firewall name WAN-to-DMZ rule 1 description "Allow previously established connections"
set firewall name WAN-to-DMZ rule 1 state established enable
```

**Rule 10**
Allow WAN to access web01 via HTTP
```
set firewall name WAN-to-DMZ rule 10 action accept
set firewall name WAN-to-DMZ rule 10 description "Allow WAN to access web01 via HTTP"
set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.5
set firewall name WAN-to-DMZ rule 10 destination port 80
set firewall name WAN-to-DMZ rule 10 protocol tcp
```

***

#### DMZ-to-WAN

**Rule 1**
Allow established connections
```
set firewall name DMZ-to-WAN rule 1 action accept
set firewall name DMZ-to-WAN rule 1 description "Allow previously established connections"
set firewall name DMZ-to-WAN rule 1 state established enable
```

**Rule 10**
Allow web01 to connect to Champlain.edu
```
set firewall name DMZ-to-WAN rule 10 action accept
set firewall name DMZ-to-WAN rule 10 description "Allow web01 to connect to Champlain.edu
set firewall name DMZ-to-WAN rule 10 destination address 208.115.107.132
set firewall name DMZ-to-WAN rule 10 destination port 80
set firewall name DMZ-to-WAN rule 10 protocol tcp
```

**Rule 15**
Allow web01 to update NTP
```
set firewall name DMZ-to-WAN rule 15 action accept
set firewall name DMZ-to-WAN rule 15 description "Allow Web01 to update NTP"
set firewall name DMZ-to-WAN rule 15 destination port 123 
set firewall name DMZ-to-WAN rule 15 protocol udp
set firewall name DMZ-to-WAN rule 15 source address 172.16.50.5
```

**Rule 20**
Allow outbound traffic from Zeek
```
set firewall name DMZ-to-WAN rule 20 action accept
set firewall name DMZ-to-WAN rule 20 description "Allow outbound traffic from Zeek"
set firewall name DMZ-to-WAN rule 20 source address 172.16.50.4
```
***

#### DMZ-to-LAN
Default-action drop <br>
enable-default-log

**Rule 1**
Allow established connections
```
set firewall name DMZ-to-LAN rule 1 action accept
set firewall name DMZ-to-LAN rule 1 description "Allow previously established connections"
set firewall name DMZ-to-LAN rule 1 state established enable
```

**Rule 10**
Allow logs to be sent the the syslog server
```
set firewall name DMZ-to-LAN rule 10 action accept
set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall name DMZ-to-LAN rule 10 destination port 514
set firewall name DMZ-to-LAN rule 10 protocol udp
```

**Rule 15**
Allow ICMP pings to srv01
```
set firewall name DMZ-to-LAN rule 15 action accept
set firewall name DMZ-to-LAN rule 15 description "Allow ICMP pings to srv01"
set firewall name DMZ-to-LAN rule 15 destination address 172.16.150.5
set firewall name DMZ-to-LAN rule 15 protocol icmp
```

**Rule 16**
Allow ICMP pings to syslog01
```
set firewall name DMZ-to-LAN rule 16 action accept
set firewall name DMZ-to-LAN rule 16 description "Allow ICMP pings to syslog01"
set firewall name DMZ-to-LAN rule 16 destination address 172.16.200.10
set firewall name DMZ-to-LAN rule 16 protocol icmp
```

**Rule 17**
Allow ICMP pings to nagios
```
set firewall name DMZ-to-LAN rule 17 action accept
set firewall name DMZ-to-LAN rule 17 description "Allow ICMP pings to nagios"
set firewall name DMZ-to-LAN rule 17 destination address 172.16.200.8
set firewall name DMZ-to-LAN rule 17 protocol icmp
```

***

#### LAN-to-DMZ
Default-action drop <br>
enable-default-log  <br>

**Rule 1**
Allow established connections
```
set firewall name LAN-to-DMZ rule 1 action accept
set firewall name LAN-to-DMZ rule 1 description "Allow previously established connections"
set firewall name LAN-to-DMZ rule 1 state established enable
```

**Rule 10**
Allow srv01 to ssh to DMZ
```
set firewall name LAN-to-DMZ rule 10 action accept
set firewall name LAN-to-DMZ rule 10 description "Allow srv01 to ssh to DMZ"
set firewall name LAN-to-DMZ rule 10 destination port 22
set firewall name LAN-to-DMZ rule 10 protocol 22
set firewall name LAN-to-DMZ rule 10 source address 172.16.150.5
```

**Rule 11**
Allow ssh sessions from MGMT
```
set firewall name LAN-to-DMZ rule 11 action accept
set firewall name LAN-to-DMZ rule 11 destination port 22
set firewall name LAN-to-DMZ rule 11 protocol tcp
set firewall name LAN-to-DMZ rule 11 source address 172.16.150.3
```

**Rule 15**
Allow LAN to Connect to HTTP on DMZ
```
set firewall name LAN-to-DMZ rule 15 action accept
set firewall name LAN-to-DMZ rule 15 description "Allow LAN to connect to HTTP on Web01"
set firewall name LAN-to-DMZ rule 15 destination port 80
set firewall name LAN-to-DMZ rule 15 destination address 172.16.50.5
set firewall name LAN-to-DMZ rule 15 protocol tcp
```

**Rule 16**
Allow LAN to Connect to HTTPS on DMZ
```
set firewall name LAN-to-DMZ rule 15 action accept
set firewall name LAN-to-DMZ rule 15 description "Allow LAN to connect to HTTPS on Web01"
set firewall name LAN-to-DMZ rule 15 destination port 443
set firewall name LAN-to-DMZ rule 15 destination address 172.16.50.5
set firewall name LAN-to-DMZ rule 15 protocol tcp
```

**Rule 20**
Allow ICMP pings to DMZ
```
set firewall name LAN-to-DMZ rule 20 action accept
set firewall name LAN-to-DMZ rule 20 description "Allow ICMP pings to DMZ"
set firewall name LAN-to-DMZ rule 20 destination address 172.16.50.0/29
set firewall name LAN-to-DMZ rule 20 protocol icmp
```

***

#### LAN-to-VPN
Default-action drop <br>
enable-default-log  <br>

**Rule 1**
Allow established connections
```
set firewall name LAN-to-VPN rule 1 action accept
set firewall name LAN-to-VPN rule 1 description "Allow previously established connections"
set firewall name LAN-to-VPN rule 1 state established enable
```

***

#### VPN-to-LAN
Default-action drop <br>
enable-default-log  <br>

**Rule 10**
Allow SSH from VPN
```
set firewall name VPN-to-LAN rule 10 action accept
set firewall name VPN-to-LAN rule 10 description "Allow ssh from VPN"
set firewall name VPN-to-LAN rule 10 destination port 22
set firewall name VPN-to-LAN rule 10 protocol tcp
```

**Rule 15**
Allow VPN to connect to Splunk interface
set firewall name VPN-to-LAN rule 15 action accept
set firewall name VPN-to-LAN rule 15 description "Allow ssh to connect to the splunk port"
set firewall name VPN-to-LAN rule 15 destination port 8000
set firewall name VPN-to-LAN rule 15 protocol tcp

**Rule 20**
Allow VPN to collect DNS records
set firewall name VPN-to-LAN rule 20 action accept
set firewall name VPN-to-LAN rule 20 description "Allow VPN to collect DNS records"
set firewall name VPN-to-LAN rule 20 destination port 53
set firewall name VPN-to-LAN rule 20 protocol udp

***
#### DMZ-to-VPN
Default-action drop <br>
enable-default-log  <br>

**Rule 1**
Allow established connections
```
set firewall name DMZ-to-VPN rule 1 action accept
set firewall name DMZ-to-VPN rule 1 description "Allow previously established connections"
set firewall name DMZ-to-VPN rule 1 state established enable
```

***
#### VPN-to-DMZ
Default-action drop <br>
enable-default-log  <br>

**Rule 10**
```
set firewall name VPN-to-DMZ rule 10 action accept
set firewall name VPN-to-DMZ rule 10 description "Allow ssh from VPN"
set firewall name VPN-to-DMZ rule 10 destination port 22
set firewall name VPN-to-DMZ rule 10 protocol tcp
```
**Rule 15**
```
set firewall name VPN-to-DMZ rule 15 action accept
set firewall name VPN-to-DMZ rule 15 description "Allow the VPN zone to connect to the webserver in the DMZ"
set firewall name VPN-to-DMZ rule 15 destination port 80
set firewall name VPN-to-DMZ rule 15 protocol tcp
```

***


### FW-MGMT
#### MGMT-to-LAN
**Rule 1**
Allow all connections
```
set firewall name MGMT-to-LAN rule 1 action accept
```
#### LAN-to-MGMT
**Rule 1**
Allow established connections
```
set firewall name LAN-to-MGMT rule 1 action accept
set firewall name LAN-to-MGMT rule 1 state established enable
```

**Rule 10**
Allow systems to deliver logs to syslog
```
set firewall name LAN-to-MGMT rule 10 action accept
set firewall name LAN-to-MGMT rule 10 description "Allow systems to deliver logs to syslog"
set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 10 destination port 514
set firewall name LAN-to-MGMT rule 10 protocol udp
```

**Rule 11**
Allow windows systems to deliver logs to splunk with TCP
```
set firewall name LAN-to-MGMT rule 11 action accept
set firewall name LAN-to-MGMT rule 11 description "Allow windows systems to deliver logs to splunk with TCP"
set firewall name LAN-to-MGMT rule 11 destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 11 destination port 514
set firewall name LAN-to-MGMT rule 11 protocol tcp
```

**Rule 15**
Allow srv01 to connect to the splunk web app on syslog
```
set firewall name LAN-to-MGMT rule 15 action accept
set firewall name LAN-to-MGMT rule 15 description "Allow srv01 to connect to the splunk web app on syslog"
set firewall name LAN-to-MGMT rule 15destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 15 destination port 8000
set firewall name LAN-to-MGMT rule 15 protocol tcp
set firewall name LAN-to-MGMT rule 15source address 172.16.150.5
```

**Rule 16**
Allow VPN to connect to Splunk interface
```
set firewall name LAN-to-MGMT rule 16 action accept
set firewall name LAN-to-MGMT rule 16 description "Allow VPN to connect to Splunk interface"
set firewall name LAN-to-MGMT rule 16 destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 16 destination port 8000
set firewall name LAN-to-MGMT rule 16 protocol tcp
set firewall name LAN-to-MGMT rule 16 source address 172.16.99.0/24
```

**Rule 20**
Allow ICMP to syslog from LAN
```
set firewall name LAN-to-MGMT rule 20 action accept
set firewall name LAN-to-MGMT rule 20 description "Allow ICMP to syslog from LAN"
set firewall name LAN-to-MGMT rule 20 destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 20 protocol icmp
```

**Rule 21**
Allow LAN to ping MGMT
```
set firewall name LAN-to-MGMT rule 21 action accept
set firewall name LAN-to-MGMT rule 25 description "Allow LAN to ping MGMT"
set firewall name LAN-to-MGMT rule 21 destination address 172.16.200.8
set firewall name LAN-to-MGMT rule 21 protocol icmp
```

**Rule 25**
Allow NTP to syslog01 for time sync
```
set firewall name LAN-to-MGMT rule 25 action accept
set firewall name LAN-to-MGMT rule 25 description "Allow NTP to syslog01 for time sync"
set firewall name LAN-to-MGMT rule 25 destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 25 destination port 123
set firewall name LAN-to-MGMT rule 25 protocol udp
```
**Rule 26**
Allow NTP to ca for time sync
```
set firewall name LAN-to-MGMT rule 26 action accept
set firewall name LAN-to-MGMT rule 26 description "Allow NTP to ca for time sync"
set firewall name LAN-to-MGMT rule 26 destination address 172.16.200.11
set firewall name LAN-to-MGMT rule 26 destination port 123
set firewall name LAN-to-MGMT rule 26 protocol udp
```

**Rule 30**
Allow srv01 to SSH to syslog
```
set firewall name LAN-to-MGMT rule 30 
set firewall name LAN-to-MGMT rule 30 action accept
set firewall name LAN-to-MGMT rule 30 description "Allow srv01 to SSH to syslog"
set firewall name LAN-to-MGMT rule 30 destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 30 destination port 22
set firewall name LAN-to-MGMT rule 30 protocol tcp
set firewall name LAN-to-MGMT rule 30 source address 172.16.150.5
```
**Rule 31**
Allow srv01 to SSH to nagios
```
set firewall name LAN-to-MGMT rule 31 action accept
set firewall name LAN-to-MGMT rule 31 description "Allow srv01 to SSH to nagios"
set firewall name LAN-to-MGMT rule 31 destination address 172.16.200.8
set firewall name LAN-to-MGMT rule 31 destination port 2022
set firewall name LAN-to-MGMT rule 31 protocol tcp
set firewall name LAN-to-MGMT rule 31 source address 172.16.150.5
```

**Rule 32**
Allow ssh connection from DMZ for Nagios
```
set firewall name LAN-to-MGMT rule 32 action accept
set firewall name LAN-to-MGMT rule 32 description "Allow ssh connection from DMZ for Nagios"
set firewall name LAN-to-MGMT rule 32 destination address 172.16.200.8
set firewall name LAN-to-MGMT rule 32 destination port 22
set firewall name LAN-to-MGMT rule 32 protocol tcp
```
**Rule 35**
Allow srv01 to connect to the nagios web client
```
set firewall name LAN-to-MGMT rule 35 action accept
set firewall name LAN-to-MGMT rule 35 description "Allow srv01 to connect to the nagios web client"
set firewall name LAN-to-MGMT rule 35 destination address 172.16.200.8
set firewall name LAN-to-MGMT rule 35 destination port 80
set firewall name LAN-to-MGMT rule 35 protocol tcp
set firewall name LAN-to-MGMT rule 35 source address 172.16.150.5
```
**Rule 40**
NSClinet port for Nagios to monitor Windows
```
set firewall name LAN-to-MGMT rule 40 action accept
set firewall name LAN-to-MGMT rule 40 destination port 12489
set firewall name LAN-to-MGMT rule 40 protocol tcp_udp
```