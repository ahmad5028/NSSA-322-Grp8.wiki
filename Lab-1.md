Attach image of Architecture.

## Activity 0

Screenshots:
1. pfSense GUI System Information
2. pfSense GUI Interfaces
3. DNS Manager
4. DNS Validation

Record:

Windows pool: 192.168.10.100–192.168.10.199

Linux pool: 192.168.20.100–192.168.20.199

Infrastructure addresses .1–.99 were kept outside the pools.

Option 003 provides the correct pfSense gateway for each subnet.

Option 006 initially directs both networks to Windows DNS.

Option 015 initially uses ad.group8.test.

The Linux DNS settings will change after deploying IdM.

DHCPDNS username: svc_dhcpdns

DHCPDNS password: group8@dubai
***
## Windows Client Verification

The Windows client renewed its DHCP lease using:

`ipconfig /release`

`ipconfig /renew`

The resulting configuration was checked with:

`ipconfig /all`

The client received:

> IPv4 network: `192.168.10.0/24`

> Default gateway: `192.168.10.1` 

> DHCP server: `192.168.10.10` 

> DNS server: `192.168.10.10` 

> DNS suffix: `ad.group8.test`

Connectivity and DNS were tested using:

`ping 192.168.10.1`

`ping 192.168.10.10`
 
`nslookup g8-winserv.ad.group8.test`

The Windows client’s A record was then confirmed in Windows DNS.

***
## Rocky Linux Client Verification