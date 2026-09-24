<img width="2076" height="700" alt="image" src="https://github.com/user-attachments/assets/109dff33-3b5a-4c59-a6ee-dfd6a5b23c32" />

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
DHCP relay allowed the Rocky Linux client to obtain a lease from the Windows DHCP server across a different subnet.

The internal networks were:


Network | Address | Gateway
-- | -- | --
Windows network | 192.168.10.0/24 | 192.168.10.1
Linux network | 192.168.20.0/24 | 192.168.20.1

## pfSense Configuration


Interface | Adapter | Address | Purpose
-- | -- | -- | --
WAN | vmx0 | DHCP from RLES | External connectivity
LAN | vmx1 | 192.168.10.1/24 | Windows gateway
LINUX/OPT1 | vmx2 | 192.168.20.1/24 | Linux gateway

The WAN interface received an address from the RLES network. During configuration, the observed address was 192.168.204.114/20, although this address may change because it is assigned through DHCP.


### Screenshot 1: pfSense interface summary

<img width="1559" height="646" alt="image" src="https://github.com/user-attachments/assets/b6e1ae30-dd99-4708-b748-96502af40e55" />


> <i>Figure 1. pfSense interface configuration showing the external WAN interface and the separate Windows and Linux gateway addresses.</i>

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

Secure dynamic DNS updates were configured so the Windows DHCP server could automatically register client records in `ad.group8.test`. The dedicated account `GROUP8AD\svc_dhcpdns` was used for these updates. After the Windows client renewed its DHCP lease, its DNS record appeared successfully in the zone.

## DHCP Configuration

Windows Server was authorized in Active Directory as the DHCP server.

Two active IPv4 scopes were created.

### Windows scope

Option | Purpose | Value
-- | -- | --
003 | Default router | 192.168.10.1
006 | DNS server | 192.168.10.10
015 | DNS suffix | ad.group8.test

## Linux scope

Option | Purpose | Final Value
-- | -- | --
003 | Default router | 192.168.20.1
006 | DNS server | 192.168.20.10
015 | DNS suffix | idm.group8.test

The main servers used static addresses outside the DHCP pools:

> Windows Server: 192.168.10.10

> IdM Server:     192.168.20.10

### Screenshot 2: DHCP scopes and options

<img width="1600" height="799" alt="image" src="https://github.com/user-attachments/assets/a0ff0bb2-e02a-47e8-a69f-178c44ac014a" />

> <i>Figure 2. Authorized Windows DHCP server showing the active Windows and Linux scopes and their router, DNS server and domain-name options.</i>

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

## Server Preparation

The server was assigned a static address because DNS and identity services must remain reachable at a consistent location. Its hostname and DNS resolution were verified before installing IdM.

hostnamectl
ip address
ip route

The required IdM packages were installed from the configured RHEL repositories. The server remained in SELinux enforcing mode, and the required firewall services were enabled.

getenforce 
sudo firewall-cmd --list-all

***

## IdM Installation

IdM was installed with integrated DNS:

sudo ipa-server-install

The installation used the following settings:

Settings:
> Hostname: idm1.idm.group8.test

> Domain: idm.group8.test

> Realm: IDM.GROUP8.TEST

> Integrated DNS: enabled

> Reverse DNS zone: 20.168.192.in-addr.arpa

> DNS forwarders: 8.8.8.8 and 8.8.4.4

Integrated DNS was selected so that IdM could automatically maintain the DNS and service records required by Kerberos, LDAP, and Linux clients.

***

## Validation

After installation, the IdM services were checked:

sudo ipactl status
ipa server-show idm1.idm.group8.test
ipa dnszone-show idm.group8.test

The results confirmed that the Directory Server, Kerberos, DNS, HTTP, certificate, and other IdM services were running. The forward DNS zone was active, and idm1.idm.group8.test was listed as the authoritative name server.

The web interface was also tested by opening:

https://idm1.idm.group8.test

A Kerberos ticket was obtained to confirm that the IdM administrator account was working:

kinit admin
klist

Keep for wiki – Figure 4: Insert Screenshot 10 showing ipactl status, ipa server-show, and ipa dnszone-show.
Caption: Red Hat IdM services running successfully with the idm.group8.test integrated DNS zone.

***

## Design Decisions
- A static IP address was used because DNS and identity services require a stable address.
- A separate namespace, idm.group8.test, was used to keep the Linux identity environment separate from the Windows domain.
- The uppercase realm IDM.GROUP8.TEST follows Kerberos naming conventions.
- Integrated DNS was enabled so IdM could automatically create its required LDAP and Kerberos service records.
- SELinux remained enforcing to meet the lab’s security requirements.
- Public DNS forwarders allowed external names to be resolved without making IdM authoritative for public domains.

***

## Result

The RHEL server was successfully configured as an operational IdM server with integrated DNS, Kerberos, LDAP, certificate services, firewall protection, and SELinux enforcement. It was ready to establish DNS forwarding and a trust relationship with the Windows Active Directory domain.

***

# Activity 2


## Overview

A two-way trust was created between the Windows Active Directory domain and the Red Hat IdM domain. This allows users from either identity environment to be recognized across both domains.


Environment | Domain/Realm | DNS server
-- | -- | --
Environment | Domain/Realm | DNS server
Active Directory | ad.group8.test / AD.GROUP8.TEST | 192.168.10.10
Red Hat IdM | idm.group8.test / IDM.GROUP8.TEST | 192.168.20.10Configure DNS Forwarding

## Configure DNS Forwarding

DNS forwarding was required so that each domain could resolve names and service records from the other domain.

On the Windows DNS server, a conditional forwarder was created:
### Settings

Setting	| Value
-- | --
DNS domain | idm.group8.test
Master server | 192.168.20.10

On the IdM server, a DNS forward zone was created for Active Directory:

kinit admin

ipa dnsforwardzone-add ad.group8.test \
  --forwarder=192.168.10.10 \
  --forward-policy=first

DNS resolution was verified using the LDAP and Kerberos service records:

dig +short SRV _ldap._tcp.dc._msdcs.ad.group8.test.
dig +short SRV _kerberos._tcp.dc._msdcs.ad.group8.test.
dig +short SRV _ldap._tcp.idm.group8.test.
dig +short SRV _kerberos._udp.idm.group8.test.

The returned records identified the correct AD and IdM servers.

***

## Prepare IdM for the Trust

Trust support was installed and configured on the IdM server:

sudo dnf install -y ipa-server-trust-ad
sudo ipa-adtrust-install

Trusted-domain support in slapi-nis was enabled during setup. The required Samba, Kerberos, LDAP, DNS, and RPC services were then checked.

***
 
## Create the Two-Way Trust:
The trust was created from the IdM server using the Active Directory Administrator account

kinit admin

ipa trust-add \
  --type=ad ad.group8.test \
  --admin Administrator \
  --password \
  --range-type=ipa-ad-trust \
  --two-way=true

The Active Directory Administrator password was entered when requested.

Activity 2 – Establish the AD–IdM Trust
Overview

A two-way trust was created between the Windows Active Directory domain and the Red Hat IdM domain. This allows users from either identity environment to be recognized across both domains.

Environment	Domain/Realm	DNS server
Active Directory	ad.group8.test / AD.GROUP8.TEST	192.168.10.10
Red Hat IdM	idm.group8.test / IDM.GROUP8.TEST	192.168.20.10
Configure DNS Forwarding

DNS forwarding was required so that each domain could resolve names and service records from the other domain.

On the Windows DNS server, a conditional forwarder was created:

Setting	Value
DNS domain	idm.group8.test
Master server	192.168.20.10

On the IdM server, a DNS forward zone was created for Active Directory:

kinit admin

ipa dnsforwardzone-add ad.group8.test \
  --forwarder=192.168.10.10 \
  --forward-policy=first

DNS resolution was verified using the LDAP and Kerberos service records:

dig +short SRV _ldap._tcp.dc._msdcs.ad.group8.test.
dig +short SRV _kerberos._tcp.dc._msdcs.ad.group8.test.
dig +short SRV _ldap._tcp.idm.group8.test.
dig +short SRV _kerberos._udp.idm.group8.test.

The returned records identified the correct AD and IdM servers.

Prepare IdM for the Trust

Trust support was installed and configured on the IdM server:

sudo dnf install -y ipa-server-trust-ad
sudo ipa-adtrust-install

Trusted-domain support in slapi-nis was enabled during setup. The required Samba, Kerberos, LDAP, DNS, and RPC services were then checked.

Create the Two-Way Trust

The trust was created from the IdM server using the Active Directory Administrator account:

kinit admin

ipa trust-add \
  --type=ad ad.group8.test \
  --admin Administrator \
  --password \
  --range-type=ipa-ad-trust \
  --two-way=true

The Active Directory Administrator password was entered when requested.

## Validate the Trust

The trust and trusted domain were verified with:

ipa trust-show ad.group8.test
ipa trustdomain-find ad.group8.test
ipa idrange-find

The trusted-domain information was then refreshed:

ipa trust-fetch-domains ad.group8.test

The successful result was:

List of trust domains successfully refreshed.
Number of entries returned 0

Zero additional entries was expected because ad.group8.test did not contain any child domains.

Keep for wiki – Figure 5

***

## Design Decisions

-A two-way trust was used because the lab required identities to be recognized across both environments.
-Conditional DNS forwarding allowed each DNS server to remain authoritative for its own domain.
-The ipa-ad-trust range type automatically maps Active Directory security identifiers to Linux user and group IDs.
-The existing AD and IdM domains remained separate instead of migrating accounts between platforms.

***

## Result

The two-way trust between IDM.GROUP8.TEST and AD.GROUP8.TEST was successfully established. DNS records resolved across both networks, the trust was enabled, and the IdM server could retrieve information from the Active Directory domain.

***

## Activity 3 – Enroll and Validate the Linux Client
### Overview

A Rocky Linux system was enrolled as an IdM client. SSSD was used to retrieve identities from the native IdM domain and the trusted Active Directory domain.

Setting | Configuration
-- | --
Client hostname | g8-linux1.idm.group8.test
Network | 192.168.20.0/24
Addressing | DHCP 
DNS server | 192.168.20.10 
IdM server | idm1.idm.group8.test
IdM domain | idm.group8.test
IdM realm | IDM.GROUP8.TEST

## Prepare the Rocky Linux Client

The client hostname was configured and its DNS settings were verified:

> hostnamectl

> ip address

> ip route

> cat /etc/resolv.conf

The client used the IdM server at 192.168.20.10 for DNS. Forward and reverse DNS resolution were checked before enrollment.

> getent hosts idm1.idm.group8.test
> dig +short idm1.idm.group8.test

## Install and Enroll the IdM Client

The IdM client package was installed:

The system was enrolled using:

sudo ipa-client-install \

  --hostname=g8-linux1.idm.group8.test \
  --domain=idm.group8.test \
  --realm=IDM.GROUP8.TEST \
  --server=idm1.idm.group8.test \
  --mkhomedir \
  --enable-dns-updates \
  --principal=admin

The configuration was accepted when prompted. Chrony configuration was also enabled so the client’s time would remain synchronized with the identity environment.

The --mkhomedir option was used so that home directories would be created automatically when directory users logged in for the first time.

### Verify Client Enrollment

The enrollment was confirmed using:

ipa-client-install --status
getent hosts g8-linux1.idm.group8.test

SSSD and SSH were restarted after enrollment:

sudo systemctl restart sssd
sudo systemctl restart sshd

###Verify IdM and AD Identities

The native IdM user was tested:

> id idmuser8
> getent passwd idmuser8

The trusted Active Directory user was also tested:

> id 'aduser8@ad.group8.test'
> getent passwd 'aduser8@ad.group8.test'

Both accounts returned valid user IDs, group IDs, group memberships, home-directory paths, and login shells. This confirmed that SSSD could retrieve identities from both directories.

### Test SSH Authentication

SSH access was tested using the native IdM account:

ssh -o IdentitiesOnly=yes \
  -l idmuser8 \
  g8-linux1.idm.group8.test

The trusted AD account was tested using:

ssh -o IdentitiesOnly=yes \
  -l 'aduser8@ad.group8.test' \
  g8-linux1.idm.group8.test

After successful authentication, the system created the users’ home directories automatically.

### Design Decisions

Rocky Linux was used as the Linux client because it is compatible with the RHEL-based IdM environment.

DHCP provided the client’s network configuration, while the hostname was registered through dynamic DNS.

SSSD provided centralized identity lookup and authentication without creating duplicate local accounts.

Fully qualified AD usernames were used to distinguish trusted AD accounts from native IdM accounts.

Automatic home-directory creation allowed directory users to log in without manually preparing local directories.

### Troubleshooting

The Active Directory account initially returned:

no such user

The trust-domain information was refreshed on the IdM server, and the SSSD cache was cleared on the client:

> sudo sss_cache -E
> sudo systemctl restart sssd

The username was also corrected to include the complete account name:

> aduser8@ad.group8.test

SSH initially reported too many authentication failures because the SSH client attempted several stored keys. The connection was repeated with:

> -o IdentitiesOnly=yes

This forced SSH to use the requested authentication method and prevented stored identities from interfering.

### Result

The Rocky Linux system was successfully enrolled in IdM. SSSD resolved both native IdM and trusted Active Directory users, SSH authentication worked, and user home directories were created automatically.
***








## Validate the Sudo Rule

The available sudo permissions were displayed using:

> sudo -l

The approved command was tested:

> sudo /usr/bin/systemctl status sshd

This command ran successfully and displayed the SSH service status.

The denied command was also tested:

> sudo /usr/bin/id

The system rejected the command because it was not permitted by the centralized sudo policy.

## Design Decisions

* User and host groups were used instead of assigning policies directly to individual objects. This makes the configuration easier to expand and maintain.

* HBAC limited where the group could access services instead of allowing unrestricted login to every enrolled host.

* The default allow_all rule was disabled only after the custom HBAC rule was tested successfully.

* The sudo policy followed the principle of least privilege by allowing only the command required for the task.

* /usr/bin/id was explicitly denied to demonstrate that centralized sudo rules could enforce command restrictions.

## Troubleshooting

When idmuser8 first ran:

> sudo -l

the system reported that the user could not run sudo on g8-linux1. The IdM rules were present, but the Rocky Linux client had not yet refreshed its cached policy.

The SSSD cache was cleared and the service was restarted:

> sudo sss_cache -E
> sudo systemctl restart sssd

After reconnecting as idmuser8, sudo -l displayed the centralized rules correctly. This confirmed that the problem was caused by cached SSSD policy data rather than an incorrect IdM rule.

## Result

The final access-control configuration successfully demonstrated centralized policy management. The IdM user could connect to the Rocky Linux client through SSH, the HBAC rule limited access to the approved host and services, and the sudo rule allowed only the required administrative command while denying unauthorized commands.

***

# Activity 4: Configure HBAC and Centralized Sudo

Host-Based Access Control and centralized sudo rules were configured in IdM. The policies allowed members of a specific group to access the Rocky Linux client and run only an approved administrative command.

Object | Configuration
-- | --
user group | linux-admins
group member | idmuser8
host group | production-servers
host member | g8-linux1.idm.group8.test
HBAC rule | production-access
permitted services | `sshd` + `sudo`
allowed sudo command | `/usr/bin/systemctl status sshd`
denied sudo command | `/usr/bin/id`

***

## Creating User and Host Groups

A user group was created for users who required limited administrative access:

`ipa group-add linux-admins`

`ipa group-add-member linux-admins --users=idmuser8`

A host group was created for the production Linux systems:

`ipa hostgroup-add production-servers`

`ipa hostgroup-add-member production-servers --hosts=g8-linux1.idm.group8.test`

The use of groups allows future users and systems to receive the same policies without creating separate rules for every account or host.

***

## Configure the HBAC rule

The `production-access` HBAC rule was created to connect the user group, host group, and permitted services.

`ipa hbacrule-add production-access`

`ipa hbacrule-add-user production-access --groups=linux-admins`

`ipa hbacrule-add-host production-access --hostgroups=production-servers`

`ipa hbacrule-add-service production-access --hbacsvcs=sshd --hbacsvcs=sudo`

The rule permits members of `linux-admins` to use SSH and sudo on systems in `production-servers`.

The rule was tested before disabling the default unrestricted HBAC rule:

`ipa hbactest --user=idmuser8 --host=g8-linux1.idm.group8.test --service=sshd`

After the test confirmed access, the default `allow_all` rule was disabled:

`ipa hbacrule-disable allow_all`

### Screenshot 7

> Keep for wiki – Figure 7: Insert a screenshot showing the completed production-access HBAC rule or a successful ipa hbactest result.
> Caption: The production-access HBAC rule permits members of linux-admins to use SSH and sudo on hosts in production-servers.

***

## Configure the Centralized Sudo Rule

A centralized sudo rule was created in IdM and assigned to:

> User group: `linux-admins`
> Host group: `production-servers`

The allowed command was:

> `/usr/bin/systemctl status sshd`

The explicitly denied command was:

> `/usr/bin/id`

This allowed `idmuser8` to check the SSH service status without receiving unrestricted root access.

***

## Refresh the Client Policy

The SSSD cache on the Rocky Linux client was cleared so that the new HBAC and sudo policies would be downloaded immediately:

> `sudo sss_cache -E`
> `sudo systemctl restart sssd`

The user then connected to the Rocky Linux client:

> `ssh -o IdentitiesOnly=yes -l idmuser8 g8-linux1.idm.group8.test`

## Validate the Sudo Rule

The available sudo permissions were displayed using:

> sudo -l

The approved command was tested:

> sudo /usr/bin/systemctl status sshd

This command ran successfully and displayed the SSH service status.

The denied command was also tested:

> sudo /usr/bin/id

The system rejected the command because it was not permitted by the centralized sudo policy.

## Design Decisions

* User and host groups were used instead of assigning policies directly to individual objects. This makes the configuration easier to expand and maintain.

* HBAC limited where the group could access services instead of allowing unrestricted login to every enrolled host.

* The default allow_all rule was disabled only after the custom HBAC rule was tested successfully.

* The sudo policy followed the principle of least privilege by allowing only the command required for the task.

* /usr/bin/id was explicitly denied to demonstrate that centralized sudo rules could enforce command restrictions.

## Troubleshooting

When idmuser8 first ran:

> sudo -l

the system reported that the user could not run sudo on g8-linux1. The IdM rules were present, but the Rocky Linux client had not yet refreshed its cached policy.

The SSSD cache was cleared and the service was restarted:

> sudo sss_cache -E
> sudo systemctl restart sssd

After reconnecting as idmuser8, sudo -l displayed the centralized rules correctly. This confirmed that the problem was caused by cached SSSD policy data rather than an incorrect IdM rule.

## Result

The final access-control configuration successfully demonstrated centralized policy management. The IdM user could connect to the Rocky Linux client through SSH, the HBAC rule limited access to the approved host and services, and the sudo rule allowed only the required administrative command while denying unauthorized commands.