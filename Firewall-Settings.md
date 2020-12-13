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
|   |                           | 20 | Allow LAN to ICMP to DMZ |
|   | [LAN-to-VPN](#lan-to-vpn) |    |  |
|   |                           | 1  | Allow established connections |
|   | [VPN-to-LAN](#vpn-to-lan) |    |  |
|   |                           | 10 | Allow SSH from VPN |
|   |                           | 15 | Allow VPN to connect to Splunk interface |
|   |                           | 20 | Allow VPN to collect DNS records |
|   |                           |    |  |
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
set firewall name LAN-to-WAN rule 2 description "allows all traffic from the LAN to the WAN"
```

***

#### WAN-to-DMZ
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
set firewall name WAN-to-DMZ rule 10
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
set firewall name DMZ-to-WAN rule 10
```

**Rule 15**
Allow web01 to update NTP
```
set firewall name DMZ-to-WAN rule 15
```

**Rule 20**
Allow outbound traffic from Zeek
```
set firewall name DMZ-to-WAN rule 20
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

**Rule 11**
Allow ssh sessions from MGMT

**Rule 15**
Allow LAN to Connect to HTTP on DMZ

**Rule 16**
Allow LAN to Connect to HTTPS on DMZ

**Rule 20**
Allow LAN to ICMP to DMZ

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

**Rule 15**
Allow VPN to connect to Splunk interface

**Rule 20**
Allow VPN to collect DNS records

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
