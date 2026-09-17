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