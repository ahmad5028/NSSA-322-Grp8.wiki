# NSSA 322 — Lab 5: Email Services

Course: NSSA 322 — Systems Administration II  

Group: 8  

Lab dates: November 17–19, 2026  

Members: Yousuf Majwal, Ahmad Nabil Ahmadi, [add any other group members]  

Lab environment: RIT Remote Laboratory Emulation System (RLES)

## 1. Introduction

In this lab, we set up an email server using iRedMail on Rocky Linux. We created two mailboxes, sent messages through Roundcube and Thunderbird, configured DNS records, and tested secure SMTP and IMAP connections. We also checked anti-spam services and monitored the mail server using Zabbix.

The goal was to understand how an email system works, from sending a message to delivering it to another mailbox.

## 2. Network and Server Information

Component

Hostname / Address

Purpose

Mail server

mail.group8.test / 192.168.20.102

iRedMail, Postfix, Dovecot, Roundcube

DNS server

192.168.10.10

A, MX, SPF, and DKIM records

Zabbix server

RockyLinux-4205 / 192.168.20.100

Network monitoring

Mail server VM

RockyLinux-4387

Dedicated Rocky Linux mail host

Linux client

[confirm exact VM]

Thunderbird mail client

Windows client

Win11-4463

Thunderbird mail client

Mail domain

group8.test

Local email domain

Test mailboxes: yousuf@group8.test and ahmad@group8.test.

Port

Protocol / Service

Purpose

25

SMTP

Mail-server delivery

587

SMTP submission + STARTTLS

Authenticated client sending

993

IMAPS

Encrypted mailbox access

443

HTTPS

Roundcube and iRedAdmin

## 3. Updated Network Architecture

```mermaid
flowchart TB
    DNS["Windows DNS\n192.168.10.10\nA / MX / SPF / DKIM"]
    Linux["Linux Thunderbird"]
    Windows["Windows Thunderbird"]
    Web["Browser / Roundcube\nHTTPS 443"]
    Postfix["Postfix\nSMTP 25 / Submission 587"]
    Filter["Amavis + SpamAssassin\nClamAV integration"]
    Mailbox["Dovecot / Mailboxes\nIMAPS 993"]
    Zabbix["Zabbix\n192.168.20.100"]
    Linux -->|"SMTP 587 STARTTLS"| Postfix
    Windows -->|"SMTP 587 STARTTLS"| Postfix
    Postfix --> Filter
    Filter --> Mailbox
    Mailbox -->|"IMAPS 993"| Linux
    Mailbox -->|"IMAPS 993"| Windows
    Web <--> Mailbox
    DNS -.->|"Resolves mail.group8.test"| Postfix
    Zabbix -.->|"TCP checks: 25, 587, 993"| Postfix
```

Message flow: Thunderbird sends a message using authenticated SMTP on port 587. Postfix handles the message and passes it through the configured mail-filtering path before local delivery. Dovecot provides access to the recipient mailbox through IMAPS on port 993. Roundcube gives users browser-based access to their mail.

## 4. Activity 0 — Clean Host, Hostname, and DNS

We used a dedicated Rocky Linux server for the mail system and configured its fully qualified domain name as mail.group8.test. The DNS server resolves that hostname to 192.168.20.102. The MX record for group8.test directs mail delivery to mail.group8.test.

Useful verification commands:

```bash
hostname -f
date
dig @192.168.10.10 mail.group8.test A
dig @192.168.10.10 group8.test MX
```

### Figure 1
<img width="1566" height="864" alt="image" src="https://github.com/user-attachments/assets/8655052d-fb68-4612-91bd-53bec0036660" />

Figure 1. Mail hostname, date, and DNS A/MX lookup results for Group 8. Insert the actual terminal/DNS screenshot.

## 5. Activity 1 — iRedMail Installation

We configured iRedMail on the Rocky Linux mail server using the components required for this lab. Postfix handles SMTP, Dovecot provides mailbox access, Nginx serves the web interface, MariaDB supports the mail setup, and Roundcube allows email access through a browser. We also accessed the iRedAdmin interface to manage accounts.

We checked the mail services and verified that the mail ports were listening.

```bash
hostname -f
date
sudo systemctl is-active postfix dovecot nginx mariadb amavisd
sudo ss -lntp | grep -E ':(25|587|993|80|443)\b'
```

### Figure 2 — iRedMail Services

<img width="1344" height="402" alt="image" src="https://github.com/user-attachments/assets/d814d50b-7b60-435f-a2ee-0a97cd13f1d3" />

Figure 2. Mail services and listening ports on `mail.group8.test`.

### Figure 3 — iRedAdmin Login

<img width="1000" height="770" alt="Screenshot 2026-11-17 at 5 25 59 PM" src="https://github.com/user-attachments/assets/61c44a18-1e6e-4721-bc00-b96d59e304e1" />

Figure 3. iRedAdmin web interface accessible on the Group 8 mail server. Passwords are hidden.

## 6. Activity 2 — Mailboxes and Roundcube

We created two mailboxes, yousuf@group8.test and ahmad@group8.test, and used Roundcube to test local email delivery. We sent a message between the accounts and checked the sent and received messages. This was used to verify local mail delivery before configuring both desktop clients.

### Figure 4 — Roundcube Round-Trip

<img width="1496" height="1554" alt="image" src="https://github.com/user-attachments/assets/157ed8d9-7be6-4628-81ee-93fa1e8574b3" />

<img width="1500" height="1550" alt="image" src="https://github.com/user-attachments/assets/08b7b62b-ee91-4377-8864-1d032c2746ff" />


Figure 4. Roundcube test message and reply between Group 8 mailboxes. Include both directions of the exchange in the uploaded evidence.

## 7. Activity 3 — Linux and Windows Clients and TLS

We configured Thunderbird on Linux and Windows using the mail server mail.group8.test. The incoming server uses IMAP with SSL/TLS on port 993, and the outgoing server uses SMTP submission with STARTTLS on port 587. Both accounts use the full email address as the username.

Setting

Incoming

Outgoing

Server

mail.group8.test

mail.group8.test

Protocol

IMAP

SMTP

Port

993

587

Connection security

SSL/TLS

STARTTLS

Authentication

Normal password

Normal password

Username

Full email address

Full email address

We sent test messages using Thunderbird. We also encountered a certificate trust warning because the lab mail server used a self-signed certificate, so we inspected the certificate and used a lab exception where appropriate.

### Figure 5 — Linux Client

<img width="1772" height="1548" alt="image" src="https://github.com/user-attachments/assets/b93d423d-a673-45c8-b78a-f9e17eade9d8" />

<img width="944" height="772" alt="Screenshot 2026-11-17 at 8 19 50 PM" src="https://github.com/user-attachments/assets/99cabaff-8aee-44a3-a79f-11a8afb735cc" />


Figure 5. Linux Thunderbird account settings and evidence of a sent or received message.


### TLS Verification

The expected secure connection tests are:

```bash
openssl s_client -starttls smtp -connect mail.group8.test:587 -servername mail.group8.test
openssl s_client -connect mail.group8.test:993 -servername mail.group8.test
```

These tests show the certificate and TLS negotiation for submission and IMAPS. The name in the certificate should match mail.group8.test. A self-signed certificate may cause a trust warning even when its hostname is correct.



## 8. Activity 4 — DNS Policy, Anti-Spam, and Observability

### 8.1 SPF

We published this SPF TXT record for group8.test:

```text
v=spf1 mx ip4:192.168.20.102 ~all
```

The record authorizes the domain's MX and the mail server IP as senders. We used ~all rather than -all because this is a lab environment and we had not fully verified every possible legitimate sender. Soft fail is safer while testing.

Verification:

```bash
dig @192.168.10.10 group8.test TXT +short
```

### 8.2 DKIM

We generated the DKIM public-key TXT record using:

```bash
sudo amavisd showkeys
```

The selector was dkim, and the record name was dkim._domainkey.group8.test. We initially had an incomplete DNS TXT value, so we transferred the complete public-key output and updated the DNS record. Our final check showed a 402-character DKIM value.

```bash
dig @192.168.10.10 dkim._domainkey.group8.test TXT +short
```

We included only the public DKIM record in DNS. We did not publish the private signing key.

### 8.3 Anti-Spam Services

We checked Amavis and ClamAV on the Rocky Linux mail server. Amavis initially encountered a permission error when trying to bind to TCP port 10026 while SELinux was enforcing. We checked the SELinux port labels and updated ports 10026 and 10027 for Amavis. After the correction, Amavis started with SELinux in Enforcing mode.

We also confirmed that ClamAV's clamd@amavisd service was running and that the Amavis configuration included SpamAssassin filtering thresholds. These service checks verify configuration and process availability; we did not record a GTUBE spam-detection test.


### 8.4 Zabbix Monitoring

We added Group8 Mail Server as a host in Zabbix and created TCP port checks. Initially, port 587 had an incorrect IP address in its item configuration, and port 993 returned 0 because the Zabbix server's SELinux policy blocked the connection.

We corrected the item configuration, tested connectivity from RockyLinux-4205, and reviewed SELinux audit logs. After enabling the appropriate Zabbix network permission and repeating the checks, all three TCP items reported 1.

Zabbix check

Latest verified result

SMTP Port 25

1

SMTP Port 587

1

IMAP Port 993

1

In these simple TCP checks, 1 means Zabbix could connect to the port. This confirms port reachability, not a complete authenticated mail transaction. The optional ICMP template had unsupported items, so we used the three successful TCP checks as the required evidence.

### Figure 9 — Observability Hook

<img width="3022" height="1656" alt="image" src="https://github.com/user-attachments/assets/b48c501a-3f9c-4f41-8fe3-fd42747f4b48" />

Figure 9. Zabbix Latest data for Group8 Mail Server showing successful TCP port checks for SMTP 25, submission 587, and IMAPS 993; each displays `1`.

## 9. Reflection Questions (Q1–Q5)

### Q1. Why must clients submit on 587 instead of 25? What goes wrong if you leave 25 open for unauthenticated users?

Port 587 is the standard port for authenticated mail submission by users. Port 25 is mainly for mail-server-to-mail-server delivery. We use authentication and STARTTLS on 587 to protect the user's login and message submission. If Postfix were configured as an open relay that lets unauthenticated users send mail to arbitrary destinations, it could be abused to send spam and get our server blacklisted. Port 25 can accept incoming mail from other servers, but relaying must be restricted.

### Q2. What is the difference between the A record for mail.yourdomain and the MX record on the mailbox domain?

An A record maps a hostname to an IPv4 address. Our A record maps mail.group8.test to 192.168.20.102. An MX record tells other mail servers which hostname receives email for group8.test. The MX record points to mail.group8.test, and DNS then resolves that hostname using the A record.

### Q3. Your installer certificate is probably self-signed. Which names must appear in the certificate for Roundcube, 587, and 993 to avoid a name-mismatch error?

The certificate must include the name that clients actually connect to, which is mail.group8.test for our submission and IMAP services. It should appear in the certificate's Subject Alternative Name (SAN). If users access Roundcube with a different hostname, that hostname must also be included. A self-signed certificate can still trigger an untrusted-certificate warning even if the hostname matches.

### Q4. Outbound port 25 is often blocked on campus networks. How did that (or did it not) affect your tests, and how would you relay mail off-site in production?

Our main tests used two mailboxes within group8.test, so the mail server handled local delivery without needing to send mail over the campus Internet uplink. We did not verify external email delivery through outbound port 25. For production, we could configure Postfix to use an approved authenticated SMTP relay (smarthost), usually through port 587, to deliver mail outside our network.

### Q5. Where would you look first if Roundcube can send but Thunderbird cannot — DNS, TLS, SASL, or the firewall? Justify with your architecture.

We would first check Thunderbird's outgoing server address, port 587, STARTTLS, and SMTP authentication (SASL). Roundcube can work through the mail server locally even when a remote Thunderbird client cannot reach or authenticate to the submission service. We would also check DNS resolution of mail.group8.test, verify the firewall allows port 587, and inspect the server logs. In our lab, we had to troubleshoot certificate warnings and client configuration.

## 10. Troubleshooting Journal

### Entry 1 — Thunderbird Mail Client Setup (November 17)

Problem: Thunderbird required manual mail-server configuration, and the Windows client initially had difficulty connecting to the incoming server.

Investigation: We confirmed that mail.group8.test resolved to 192.168.20.102 on Windows. We then checked the incoming server hostname and selected IMAP, port 993, SSL/TLS, and normal-password authentication. We also reviewed the self-signed certificate warning.

Resolution: After checking the server details and accepting the lab certificate exception, Thunderbird connected. We verified the test mail in its folders.

Lesson: Correct DNS does not automatically mean that the client authentication and TLS settings are correct.

### Entry 2 — DKIM TXT Record Transfer (November 18)

Problem: The first DKIM TXT record copied to Windows DNS was incomplete.

Investigation: The DKIM public key was split across several quoted lines in the amavisd showkeys output. We transferred the output as a file and attempted to combine the public-key sections in PowerShell. Some commands initially failed due to shell syntax and quoting mistakes.

Resolution: We corrected the string handling, copied the complete public key to the TXT record, and checked the DNS response. The final DKIM value contained 402 characters.

Lesson: DKIM must include the full public key, and long TXT strings require careful handling.

### Entry 3 — Amavis and SELinux (November 18)

Problem: Amavis initially became stuck at activating under SELinux Enforcing.

Investigation: The Amavis logs reported a permission error when binding port 10026. The SELinux port listing showed that ports 10026 and 10027 were assigned to spamd_port_t.

Resolution: We changed the relevant local SELinux port mappings to amavisd_recv_port_t, verified the assignments, and checked service startup. Amavis later reported active under SELinux Enforcing, and the ClamAV daemon was also running.

Lesson: SELinux port labels can prevent a service from binding even when its configuration and firewall settings appear correct.

### Entry 4 — Zabbix Checks (November 18–19)

Problem: Zabbix initially reported values of 0 for ports 587 and 993, even though the mail server was listening on them.

Investigation: We verified the mail ports with ss, checked firewall-cmd, and connected successfully from the Zabbix VM with nc. We found an incorrect address in the port 587 item and SELinux AVC denials for Zabbix connections to port 993 (pop_port_t).

Resolution: We corrected port 587's Zabbix item and enabled the zabbix_can_network SELinux boolean. We then rechecked the monitoring items. The final Zabbix screenshot showed all three ports — 25, 587, and 993 — reporting 1.

Lesson: When a port works from a terminal but fails from a monitoring application, check the application's configuration and SELinux context rather than changing the mail server immediately.

## 11. Individual Contributions

> Verify this section with your group before submission. The names are known, but the exact division of work has not been independently confirmed.

Member

Work completed

Yousuf Majwal

[Confirm personal work and evidence collected]

Ahmad Nabil Ahmadi

[Confirm DNS, mailbox, installation, or other actual contributions]

[Third member, if any]

[Confirm tasks completed]

We cooperated on testing, troubleshooting, and documenting the email environment. Each member should review the final page and confirm their own contribution.

## 12. Conclusion

In Lab 5, we configured an internal email system for Group 8 using iRedMail on Rocky Linux. We created mailboxes, tested Roundcube and Thunderbird, published SPF and DKIM DNS records, verified encrypted mail connections, and checked the anti-spam services. We also resolved SELinux and Zabbix configuration issues and finished with successful monitoring results for SMTP port 25, submission port 587, and IMAPS port 993.

The lab helped us understand how DNS, SMTP, IMAP, TLS, mail filtering, and monitoring work together in a mail system.

