<h1>NSSA 322 — Lab 5: Email Services</h1><p><strong>Course:</strong> NSSA 322 — Systems Administration II<br><strong>Group:</strong> 8<br><strong>Lab dates:</strong> November 17–19, 2026<br><strong>Members:</strong> Yousuf Majwal, Ahmad Nabil Ahmadi, [add any other group members]<br><strong>Lab environment:</strong> RIT Remote Laboratory Emulation System (RLES)</p><h2>1. Introduction</h2><p>In this lab, we set up an email server using iRedMail on Rocky Linux. We created two mailboxes, sent messages through Roundcube and Thunderbird, configured DNS records, and tested secure SMTP and IMAP connections. We also checked anti-spam services and monitored the mail server using Zabbix.</p><p>The goal was to understand how an email system works, from sending a message to delivering it to another mailbox.</p><h2>2. Network and Server Information</h2><div><div><div>
Component | Hostname / Address | Purpose
-- | -- | --
Mail server | mail.group8.test / 192.168.20.102 | iRedMail, Postfix, Dovecot, Roundcube
DNS server | 192.168.10.10 | A, MX, SPF, and DKIM records
Zabbix server | RockyLinux-4205 / 192.168.20.100 | Network monitoring
Mail server VM | RockyLinux-4387 | Dedicated Rocky Linux mail host
Linux client | [confirm exact VM] | Thunderbird mail client
Windows client | Win11-4463 | Thunderbird mail client
Mail domain | group8.test | Local email domain

</div></div></div><p>We cooperated on testing, troubleshooting, and documenting the email environment. Each member should review the final page and confirm their own contribution.</p><h2>12. Conclusion</h2><p>In Lab 5, we configured an internal email system for Group 8 using iRedMail on Rocky Linux. We created mailboxes, tested Roundcube and Thunderbird, published SPF and DKIM DNS records, verified encrypted mail connections, and checked the anti-spam services. We also resolved SELinux and Zabbix configuration issues and finished with successful monitoring results for SMTP port 25, submission port 587, and IMAPS port 993.</p><p>The lab helped us understand how DNS, SMTP, IMAP, TLS, mail filtering, and monitoring work together in a mail system.</p>