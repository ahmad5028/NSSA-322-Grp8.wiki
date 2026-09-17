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