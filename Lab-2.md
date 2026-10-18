NSSA322 – LAB 2: OBSERVABILITY, MONITORING & CENTRALIZED LOGGING

Group: Group 8
Course: NSSA322 – Systems Administration II
Date: October 17, 2026

========================================
1. INTRODUCTION AND OBJECTIVES
========================================

The purpose of Lab 2 was to implement centralized monitoring and logging within our hybrid network infrastructure using Zabbix and Graylog.

Zabbix provides visibility into system performance, including CPU utilization, memory consumption, disk usage, and host availability. Graylog provides centralized collection and searching of Linux system logs and Windows Event Logs.

Together, these tools allow administrators to identify performance problems, investigate system errors, and respond to incidents more effectively.

The main objectives were to:

- Deploy a Zabbix monitoring server.
- Configure local and remote monitored hosts.
- Create a dashboard displaying system metrics.
- Deploy Graylog for centralized logging.
- Forward Linux and Windows logs to Graylog.
- Configure and test a Zabbix alert.
- Create a Graylog dashboard for critical and error logs.

========================================
2. ACTIVITY 0 – INFRASTRUCTURE REVIEW
========================================

Our monitoring environment consists of the following virtual machines:

RockyLinux-4205
Role: Zabbix Server
IP Address: 192.168.20.100

RockyLinux-4227
Role: Remote Zabbix-monitored Linux host
IP Address: 192.168.20.10

RockyLinux-4247
Role: Graylog Server
IP Address: 192.168.20.103

WinServ2025-0065
Role: Windows Event Log Source
IP Address: 192.168.10.10

RHEL9-0162
Role: Additional Zabbix-monitored host
IP Address: [Confirm IP]

DESIGN DECISIONS

We used separate Linux virtual machines for Zabbix and Graylog to separate performance monitoring from centralized log collection.

This allows both services to operate independently and reduces competition for system resources.

The environment includes Linux and Windows systems, allowing administrators to monitor performance and investigate logs across different operating systems.

[Add VM specifications and architecture diagram here.]

========================================
3. ACTIVITY 1 – ZABBIX SERVER DEPLOYMENT
========================================

Zabbix was deployed on RockyLinux-4205 to monitor our infrastructure.

Zabbix Server IP:
192.168.20.100

Zabbix Web Interface:
http://localhost/zabbix

Zabbix Version:
7.0.31

The Zabbix web interface was successfully accessed through Firefox.

The monitoring environment displayed multiple monitored hosts and collected system performance information.

VERIFICATION

The Zabbix frontend was operational and displayed monitoring information.

Remote monitored hosts appeared as enabled and available.

Additional verification commands:

zabbix_server --version

systemctl status zabbix-server

[Add actual command output when verified.]

SCREENSHOT 1:
Zabbix web interface showing successful access.

========================================
4. ACTIVITY 2 – ZABBIX AGENTS AND DASHBOARD
========================================

Zabbix monitoring was configured for multiple Linux hosts.

The monitored hosts included:

- RHEL9-0162
- RockyLinux-4227
- Zabbix server

All three hosts appeared as enabled and available in the Zabbix interface.

DASHBOARD CONFIGURATION

A dashboard titled "Local Server Monitoring" was created.

The dashboard displayed three metrics for RockyLinux-4227:

CPU Utilization: 0.48%

Memory Utilization: 17.66%

Root Filesystem Utilization: 14.96%

These were observed values during normal operation.

METRIC EXPLANATIONS

CPU utilization helps identify excessive processor usage that may affect system performance.

Memory utilization helps administrators identify memory pressure and possible resource shortages.

Filesystem utilization helps prevent storage exhaustion and service interruptions.

AGENT VERIFICATION

The following command was used:

zabbix_agent2 -t 'system.cpu.load[all,avg1]'

Output:

system.cpu.load[all,avg1] [s|0.000000]

This confirmed that the Zabbix agent could retrieve CPU load information locally.

SCREENSHOT 2:
Local Server Monitoring dashboard showing CPU, memory, and filesystem utilization.

[Add screenshot of agent test output.]

========================================
5. ACTIVITY 3 – GRAYLOG CENTRALIZED LOGGING
========================================

Graylog was deployed on RockyLinux-4247 to collect Linux system logs and Windows Event Logs.

Graylog Server IP:
192.168.20.103

Graylog Web Interface:
http://192.168.20.103:9000

Graylog Version:
7.0.14

LINUX LOG FORWARDING

A Syslog UDP input was configured in Graylog.

Protocol: UDP
Port: 1514

The Linux client was configured to forward logs using rsyslog.

Configuration:

*.* action(type="omfwd"
           target="192.168.20.103" port="1514" protocol="udp")

The configuration was validated using:

sudo rsyslogd -N1

The validation completed successfully.

The rsyslog service was restarted:

sudo systemctl restart rsyslog

LINUX LOG TESTING

A test message was generated using:

logger -p user.info -t Group8-Linux-Test "Group 8 Linux log forwarding successful"

The message appeared in Graylog.

Message:
Group 8 Linux log forwarding successful

Source:
sentinel

Result:
Successfully received and searchable.

SCREENSHOT 3:
Graylog showing the Linux test message.

----------------------------------------
WINDOWS EVENT LOG FORWARDING
----------------------------------------

Winlogbeat 9.5.5 was configured on the Windows Server to forward event logs to Graylog.

Windows Server:
WinServ2025-0065

Graylog Destination:
192.168.20.103

Protocol:
TCP

Port:
5044

Winlogbeat configuration:

output.logstash:
  hosts: ["192.168.20.103:5044"]

CONFIGURATION VERIFICATION

The following PowerShell commands were used:

.\winlogbeat.exe test config -c .\winlogbeat.yml

.\winlogbeat.exe test output -c .\winlogbeat.yml

The configuration test returned:

Config OK

The output connectivity test succeeded.

The Winlogbeat service was started using:

Start-Service -Name winlogbeat

The service status was verified as Running.

WINDOWS LOG VERIFICATION

Graylog successfully displayed Windows Security events originating from G8-WINSERV.

Examples included:

- Successful account logon events.
- Account logoff events.
- Special privileges assigned during logon.

A Graylog search returned 219 Windows log messages within a 15-minute window.

This confirmed that Windows Event Logs were being received successfully.

SCREENSHOT 4:
Graylog showing Windows Security events.

========================================
6. ACTIVITY 4 – ALERTING AND VALIDATION
========================================

ZABBIX CPU ALERT

A custom CPU utilization trigger was created for RockyLinux-4227.

Trigger Name:
Group8 - High CPU Utilization

Host:
RockyLinux-4227

Severity:
High

Threshold:
CPU utilization above 80%

Monitoring Period:
5 minutes

Trigger Status:
Enabled

Trigger Expression:

avg(/RockyLinux-4227/system.cpu.util,5m)>80

This trigger detects when average CPU utilization exceeds 80% over a five-minute period.

CPU STRESS TEST

The stress-ng utility was installed on RockyLinux-4227.

The virtual machine had two CPU cores.

The following command was used to simulate high CPU usage:

stress-ng --cpu 2 --cpu-load 95 --timeout 7m --metrics-brief

This command generated approximately 95% CPU load using two workers.

The recorded test completed after approximately 5 minutes and 56 seconds.

Test Results:

CPU Workers: 2
Successful Workers: 2
Failed Workers: 0

ZABBIX ALERT RESULTS

During the test, Zabbix successfully detected the high CPU condition.

The Monitoring > Problems page displayed:

Host:
RockyLinux-4227

Problem:
Group8 - High CPU Utilization

Severity:
High

Status:
PROBLEM

Trigger Time:
October 17, 2026 at 7:00:25 PM

This confirmed that Zabbix could detect sustained high CPU utilization.

SCREENSHOT 5:
Zabbix trigger configuration showing the High CPU alert.

SCREENSHOT 6:
Zabbix Problems page showing the triggered CPU alert.

========================================
7. GRAYLOG CRITICAL LOG DASHBOARD
========================================

A saved Graylog search was created with the title:

Group8 - Critical and Error Logs

Search Expression:

level:[0 TO 3]

This filter selects log messages with severity levels 0 through 3.

These levels commonly represent emergency, alert, critical, and error conditions in Syslog.

A Graylog dashboard was created with the following name:

Group8 - Critical and Error Logs

A widget was added with the title:

Group8 - Critical and Error Log Count

Widget Type:
Single Number

Time Range:
24 Hours

During final verification, the dashboard displayed:

11,892 matching messages

The dashboard was saved and refreshed successfully.

The widget remained visible and continued displaying matching log information.

SCREENSHOT 7:
Graylog search showing critical and error logs.

SCREENSHOT 8:
Graylog dashboard showing the Critical and Error Log Count widget.

========================================
8. TROUBLESHOOTING JOURNAL
========================================

ISSUE 1: INCORRECT GRAYLOG IP ADDRESS

Problem:

Winlogbeat initially failed its output connectivity test.

Cause:

The Graylog destination address was incorrectly entered as:

192.169.20.103

The correct address was:

192.168.20.103

Resolution:

The destination address was corrected in winlogbeat.yml.

The connectivity test was repeated.

Result:

Winlogbeat successfully connected to Graylog on TCP port 5044.

----------------------------------------

ISSUE 2: WINDOWS LOG FORWARDING VERIFICATION

Problem:

The Windows-to-Graylog connection required additional verification.

Troubleshooting:

PowerShell commands were used to verify TCP connectivity, validate the Winlogbeat configuration, and inspect the Windows service.

Resolution:

The Winlogbeat service was started and its status was verified.

Result:

Windows Security events successfully appeared in Graylog.

----------------------------------------

ISSUE 3: STRESS-NG NOT INSTALLED

Problem:

The stress-ng utility was not initially available on RockyLinux-4227.

Troubleshooting:

The following command was used:

command -v stress-ng

No executable path was returned.

An attempted package installation using an invalid dnf option failed.

Resolution:

Package availability was checked using:

sudo dnf list --available stress-ng

The package was installed using:

sudo dnf install -y stress-ng

Installation was verified using:

stress-ng --version

Result:

The CPU stress test completed successfully and Zabbix generated the High CPU alert.

========================================
9. OPERATIONAL REFLECTION
========================================

Implementing Zabbix and Graylog provided centralized visibility into the performance, availability, and security-related events of our hybrid infrastructure.

Without these tools, administrators would need to connect to individual systems to inspect resource utilization and system logs.

Zabbix allowed us to monitor CPU, memory, and filesystem utilization across multiple Linux hosts. It also allowed us to detect sustained high CPU utilization automatically.

Graylog provided a centralized location for collecting and searching Linux and Windows logs. This made troubleshooting and event investigation more efficient.

During the lab, we successfully simulated high CPU utilization and confirmed that Zabbix generated an alert.

We also verified successful Linux and Windows log forwarding into Graylog.

In a production environment, we would expand the monitoring system by adding more hosts, configuring automated notifications, enabling encrypted log forwarding, creating additional dashboards, and implementing log retention policies.

========================================
10. NETWORK ARCHITECTURE
========================================

ZABBIX MONITORING

Zabbix Server:
RockyLinux-4205
192.168.20.100

Monitored Linux Client:
RockyLinux-4227
192.168.20.10

Additional Monitored Host:
RHEL9-0162

The Zabbix server collects CPU, memory, filesystem, and host availability metrics.

GRAYLOG CENTRALIZED LOGGING

Graylog Server:
RockyLinux-4247
192.168.20.103

Linux Log Source:
Syslog UDP port 1514

Windows Log Source:
WinServ2025-0065
192.168.10.10

Windows logs are forwarded through Winlogbeat using TCP port 5044.

Administrators access Graylog through its web interface on port 9000.

[Insert updated network architecture diagram here.]

========================================
11. OFFICIAL DOCUMENTATION
========================================

Zabbix:
https://www.zabbix.com/

Zabbix Documentation:
https://www.zabbix.com/documentation/current/en/manual

Graylog:
https://graylog.org/

Graylog Documentation:
https://go2docs.graylog.org/

Winlogbeat Documentation:
https://www.elastic.co/docs/reference/beats/winlogbeat

Rsyslog Documentation:
https://www.rsyslog.com/doc/

========================================
12. INDIVIDUAL CONTRIBUTIONS
========================================

Member A:
[Enter name]

Responsibilities:
[Enter actual Zabbix server deployment and monitoring contributions.]

Member B:
[Enter name]

Responsibilities:
[Enter actual Zabbix agent, dashboard, and alert contributions.]

Member C:
[Enter name]

Responsibilities:
[Enter actual Graylog deployment, log forwarding, testing, and documentation contributions.]

========================================
13. CONCLUSION
========================================

Lab 2 demonstrated the benefits of combining performance monitoring with centralized log management.

Zabbix successfully collected monitoring data from Linux systems and detected a simulated high CPU condition.

Graylog successfully received Linux and Windows logs and provided a dashboard for monitoring critical and error messages.

The completed environment provides a foundation for advanced infrastructure monitoring, incident detection, and troubleshooting in future labs.

========================================
ADDITIONAL ITEMS TO VERIFY
========================================

- Updated network architecture diagram.
- VM CPU, RAM, and storage specifications.
- Zabbix server service status and DNS verification.
- Additional host or SNMP monitoring evidence.
- Actual individual team member contributions.
- Eight captioned screenshots.