## Firewall Rules
| System |  Firewall | Rule Number | Description |
| -- | -- | -- | -- |
| [Edge Firewall](Systems#edge-firewall) |  |  |
|   | [WAN-to-LAN](#wan-to-lan) | 1 | Allow established connections |
|   |                           | 25 | Allow rw01 to establish an RDP connection to srv01 |
|   | [LAN-to-WAN](#lan-to-wan) |   |  |
|   |                           |   |  |
|   | [WAN-to-DMZ](#wan-to-dmz) |   |  |
|   |                           |   |  |
|   | [DMZ-to-WAN](#dmz-to-wan) |   |  |
|   |                           |   |  |
|   | [DMZ-to-LAN](#dmz-to-lan) | 1 | Allow established connections |
|   |                           |   |  |
|   | [LAN-to-DMZ](#lan-to-dmz) |   |  |
|   |                           |   |  |
|   | [LAN-to-VPN](#lan-to-vpn) |   |  |
|   |                           |   |  |
|   | [VPN-to-LAN](#vpn-to-lan) |   |  |
|   |                           |   |  |
| [Management Firewall](Systems#management-firewall) |   |   |  |
|   | [LAN-to-MGMT](#lan-to-mgmt)  |   |  |
|   |   |   |  |
|   | [MGMT-to-LAN](#mgmt-to-lan)  |   |  |
|   |   |   |  |

### Edge01

#### WAN-to-LAN
Default-action drop <br>
enable-default-log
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
enable-default-log

**Rule 2**
Allow all
```
set firewall name LAN-to-WAN rule 2 action accept
set firewall name LAN-to-WAN rule 2 description "allows all traffic from the LAN to the WAN"
```


#### WAN-to-DMZ
**Rule 1**
Allow established connections
```
set firewall name WAN-to-DMZ rule 1 action accept
set firewall name WAN-to-DMZ rule 1 state established enable
```

**Rule 10**

#### DMZ-to-WAN

**Rule 1**
**Rule 10**
**Rule 15**
**Rule 20**

#### LAN-to-DMZ
Default-action drop <br>
enable-default-log

**Rule 1**
**Rule 10**
**Rule 11**
**Rule 15**
**Rule 16**
**Rule 20**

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
