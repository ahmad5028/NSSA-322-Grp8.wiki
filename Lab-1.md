Attach image of Architecture.

# Activity 0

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

## Overview
Activity 0 established the networking foundation for the Windows Active Directory and Linux IdM environments. pfSense routed traffic between the two internal networks, while Windows Server provided centralized DNS and DHCP services. DHCP relay allowed the Rocky Linux client to obtain a lease from the Windows DHCP server across a different subnet.

The internal networks were:


Network | Address | Gateway
-- | -- | --
Windows network | 192.168.10.0/24 | 192.168.10.1
Linux network | 192.168.20.0/24 | 192.168.20.1

## pfSense Configuration
pfSense was configured with three interfaces:

Interface | Adapter | Address | Purpose
-- | -- | -- | --
WAN | vmx0 | DHCP from RLES | External connectivity
LAN | vmx1 | 192.168.10.1/24 | Windows gateway
LINUX/OPT1 | vmx2 | 192.168.20.1/24 | Linux gateway

The WAN interface received an address from the RLES network. During configuration, the observed address was 192.168.204.114/20, although this address may change because it is assigned through DHCP.

The LAN and LINUX interfaces did not use upstream gateways. Their addresses were used as the default gateways for their respective clients.

# Put image 1 here 

Figure 1. pfSense interface configuration showing the external WAN interface and the separate Windows and Linux gateway addresses.
##Screenshot 1: pfSense interface summary

***

## DNS Configuration

Windows Server was configured as the authoritative DNS server for the Active Directory domain:

ad.group8.test

The server used:

> Hostname: g8-winserv.ad.group8.test
> IP address: 192.168.10.10

The Active Directory-integrated forward lookup zone was:

> ad.group8.test

The corresponding reverse lookup zone was:

> 10.168.192.in-addr.arpa

The forward zone translated hostnames into addresses, while the reverse zone translated addresses back into hostnames.

The Windows Server A record was:

> g8-winserv.ad.group8.test → 192.168.10.10

Dynamic DNS updates were enabled so DHCP clients could be registered automatically. The DHCP server used the dedicated account:

> GROUP8AD\svc_dhcpdns

The DHCP update setting was changed from updating only on client request to always registering the required DNS records.

The Windows client record was also confirmed in the ad.group8.test zone after its DHCP lease was renewed.

The IdM-integrated idm.group8.test zone and bidirectional conditional forwarding were configured later during Activities 1 and 2.

***

## DHCP Configuration

Windows Server was authorized in Active Directory as the DHCP server.

Authorization was verified using:

Get-DhcpServerInDC

The output identified:

> IP address: 192.168.10.10
> DNS name: g8-winserv.ad.group8.test

Two active IPv4 scopes were created.

### Windows scope
> Network:       192.168.10.0/24
> Address range: 192.168.10.100–192.168.10.199


Option | Purpose | Value
-- | -- | --
003 | Default router | 192.168.10.1
006 | DNS server | 192.168.10.10
015 | DNS suffix | ad.group8.test

## Linux scope
> Network:       192.168.20.0/24
> Address range: 192.168.20.100–192.168.20.199

Option | Purpose | Final Value
-- | -- | --
003 | Default router | 192.168.20.1
006 | DNS server | 192.168.20.10
015 | DNS suffix | idm.group8.test

Before IdM was installed, the Linux scope temporarily used 192.168.10.10 and ad.group8.test. After the IdM server was available, the scope was updated to use IdM DNS and the IdM domain suffix.

The dynamic pools began at .100, leaving lower addresses available for gateways, servers and future reservations.

The main servers used static addresses outside the DHCP pools:

> Windows Server: 192.168.10.10
> IdM Server:     192.168.20.10

No current infrastructure server depended on a DHCP reservation because the key servers were configured statically. The unused address space below .100 was retained for future static systems or reservations.

## Screenshot 2: DHCP scopes and options

# Put image 2 here 

Figure 2. Authorized Windows DHCP server showing the active Windows and Linux scopes and their router, DNS server and domain-name options.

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

The rocky linux client received an address from the Linux DHCP scope through pfSense relay.

Its configuration was checked using:

`ip addr`

`ip route`

`cat /etc/resolv.conf`

Connectivity was tested using:

`ping -c 4 192.168.20.1`

`ping -c 4 192.168.10.10`

Results confirmed:
> An address from `192.168.20.100–199`

> Default gateway `192.168.20.1`

> A valid DNS server and search suffix

> Communication with pfSense

> Routing to the Windows Server

> Successful DHCP relay

### Screenshot 3

<img width="877" height="549" alt="image" src="https://github.com/user-attachments/assets/e79a18ac-9108-4c9f-9583-f785752eb258" />

> <i>Figure 3. Client validation showing the assigned address, default gateway, DNS information and successful communication across the Windows and Linux networks.</i>

***

## Design Decisions

The Windows and Linux environments were placed on separate `/24` networks to create a clear boundary between the two directory environments and to demonstrate routing and DHCP relay.

Windows Server was used as the central DHCP server for both networks. This kept address pools, lease information, scope options and dynamic DNS updates in one location.

The dynamic address pools began at `.100`, while infrastructure servers used static addresses below the pool. This reduced the risk of address conflicts and left space for future servers and reservations.

Windows DNS was authoritative for `ad.group8.test` because Active Directory depends on DNS to locate domain controllers, Kerberos, LDAP and other AD services.

***

## Troubleshooting Summary

### Windows systems could reach the gateway but not each other

> Both Windows systems could ping `192.168.10.1`, but they could not initially ping each other. The pfSense LAN rule already allowed IPv4 traffic, so the issue was traced to Windows Firewall. After the required ICMPv4 rule was enabled, both machines could communicate.

### Client DNS record was missing

The Windows client received a valid DHCP lease, but its A record did not initially appear in DNS. DHCP was configured to always register records using `GROUP8AD\svc_dhcpdns`. After renewing the client lease, the A record appeared in `ad.group8.test`.

### Administrative networking command failed

The command `arp -d *` returned an elevation error. Opening PowerShell or Command Prompt as Administrator resolved the issue.

***

## Activity 0 Result

The final environment had:

* Correct pfSense interface assignments
* Separate Windows and Linux networks
* Windows forward and reverse DNS zones
* Secure dynamic DNS updates
* An authorized Windows DHCP server
* Active DHCP scopes for both networks
* Correct DHCP options 003, 006 and 015
* DHCP relay from the Linux network
* Correct Windows and Linux client addressing
* Correct default gateways
* Working DNS resolution
* Working routing between both internal networks

This networking foundation allowed the IdM server, AD trust, SSSD, HBAC and centralized sudo services to be configured in the later activities.

***

# Activity 1: Deploy Red Hat Identity Management

A RHEL 9.5 server was provisioned as the Red Hat Identity Management server. Red Hat IdM provides centralized Linux authentication, Kerberos, LDAP, certificate services, and integrated DNS.

***

## Overview

Setting | Configuration
-- | -- 
Hostname | idm1.idm.group8.test
IP address | 192.168.20.10/24
Default gateway	| 192.168.20.1
DNS domain | idm.group8.test
Kerberos realm	| IDM.GROUP8.TEST
NetBIOS name | GROUP8IDM
Reverse DNS zone | 20.168.192.in-addr.arpa
DNS forwarders | 8.8.8.8, 8.8.4.4

***

## IdM Installation

Settings:
> Hostname: idm1.idm.group8.test

> Domain: idm.group8.test

> Realm: IDM.GROUP8.TEST

> Integrated DNS: enabled

> Reverse DNS zone: 20.168.192.in-addr.arpa

> DNS forwarders: 8.8.8.8 and 8.8.4.4

***

# Activity 2


Environment | Domain/Realm | DNS server
-- | -- | --
Environment | Domain/Realm | DNS server
Active Directory | ad.group8.test / AD.GROUP8.TEST | 192.168.10.10
Red Hat IdM | idm.group8.test / IDM.GROUP8.TEST | 192.168.20.10Configure DNS Forwarding

## DNS forwarding 
### Settings

Setting	| Value
-- | --
DNS domain | idm.group8.test
Master server | 192.168.20.10

## Create the Two-Way Trust:
The trust was created from the IdM server using the Active Directory Administrator account

Keep for wiki – Figure 5

***


