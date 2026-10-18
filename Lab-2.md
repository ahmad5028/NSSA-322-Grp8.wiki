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