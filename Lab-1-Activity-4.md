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