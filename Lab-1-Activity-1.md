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
