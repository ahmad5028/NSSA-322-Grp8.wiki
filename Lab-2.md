# Lab 2: Observability, Monitoring & Centralized Logging

**Group 8 | NSSA322 – Systems Administration II**

<img width="940" height="662" alt="Screenshot 2026-10-21 at 10 16 41 PM" src="https://github.com/user-attachments/assets/c3af03a8-280e-4500-9d79-6fe41cf524dc" />
   
 
---

# Activity 0: Infrastructure Review & VM Provisioning
 
## Overview

Lab 2 extended the Group 8 hybrid infrastructure from Lab 1 by adding **Zabbix** for system monitoring and **Graylog** for centralized logging. These services provide visibility into Linux resource usage, Windows security events, and operational problems across the environment.

The existing Windows and Linux networks remained separated by pfSense, as documented in [Lab 1](https://github.com/ahmad5028/NSSA-322-Grp8/wiki/Lab-1).

## Virtual Machine Inventory

| Virtual machine | Role | IP address |
| --- | --- | --- |
| `RockyLinux-4205` | Zabbix monitoring server | `192.168.20.100` |
| `RockyLinux-4227` | Remote Linux monitoring host | `192.168.20.10` |
| `RockyLinux-4247` | Graylog logging server | `192.168.20.103` |
| `WinServ2025-0065` | Windows Event Log source | `192.168.10.10` |
| `RHEL9-0162` | Additional monitored Linux host | IP not recorded |

## Design Decisions

Zabbix and Graylog were deployed on separate Rocky Linux VMs to isolate resource-intensive monitoring and logging workloads. This also allows each service to be managed and troubleshot independently.

The Linux monitoring environment operates on the `192.168.20.0/24` network, while the Windows log source is on `192.168.10.0/24`. The existing pfSense routing infrastructure connects these networks.

## Result

The existing hybrid infrastructure was extended with dedicated monitoring and logging servers, providing a foundation for the remaining activities.

---

# Activity 1: Zabbix Server Deployment

## Overview

Zabbix was deployed on `RockyLinux-4205` to monitor host availability and resource usage across the lab environment.

| Setting | Configuration |
| --- | --- |
| Server | `RockyLinux-4205` |
| IP address | `192.168.20.100` |
| Zabbix version | `7.0.31` |
| Web interface observed | `http://localhost/zabbix` |

## Server and Frontend Verification

The Zabbix frontend was accessible through Firefox and displayed monitored hosts and performance data. The following commands are useful for verifying the server installation and service state:

```bash
zabbix_server --version
systemctl status zabbix-server
```

The web frontend was operational. The command outputs above should be retained as verification evidence if available.

### Screenshot 1 — Zabbix Server Dashboard

<img width="1434" height="929" alt="image" src="https://github.com/user-attachments/assets/d7727fec-356b-4773-87b4-5a8fe41fd1d9" />

*Figure 1. Zabbix 7.0.31 Global View confirming that the Zabbix server is running and the monitoring frontend is accessible.*

## Design Decisions

A dedicated monitoring server keeps Zabbix collection and dashboard workloads separate from the monitored machines. The frontend provides one place to inspect multiple systems without logging into each host.

## Result

The Zabbix web interface was operational and ready to display metrics from local and remote Linux systems.

---

# Activity 2: Zabbix Agents, Monitoring & Dashboard

## Overview

Zabbix monitoring was configured for the Zabbix server and remote Linux hosts. The Zabbix interface showed the following enabled and available hosts:

- `RockyLinux-4227`
- `RHEL9-0162`
- Zabbix server

## Local Server Monitoring Dashboard

A dashboard named **Local Server Monitoring** was created to display key performance metrics for `RockyLinux-4227`.

| Metric | Observed value | Operational purpose |
| --- | ---: | --- |
| CPU utilization | 0.48% | Detect processor saturation |
| Memory utilization | 17.66% | Identify memory pressure |
| Root filesystem utilization | 14.96% | Detect storage capacity problems |

These values were observed during normal operation; they are not fixed thresholds.

### Agent Test

The agent was tested with:

```bash
zabbix_agent2 -t 'system.cpu.load[all,avg1]'
```

Observed output:

```text
system.cpu.load[all,avg1] [s|0.000000]
```

This confirmed that the local agent could return CPU load information.

## Design Decisions

CPU, memory, and disk usage were selected because they help administrators detect the most common causes of degraded host performance. Monitoring these metrics centrally makes it easier to identify abnormal resource consumption.

## Result

The dashboard displayed live resource data for the monitored Rocky Linux host, and the agent test successfully returned a CPU load value.

---

# Activity 3: Graylog Centralized Logging

## Overview

Graylog was deployed on `RockyLinux-4247` to collect logs from both Linux and Windows systems.

| Setting | Configuration |
| --- | --- |
| Server | `RockyLinux-4247` |
| IP address | `192.168.20.103` |
| Graylog version | `7.0.14` |
| Web interface | `http://192.168.20.103:9000` |
| Linux Syslog input | UDP `1514` |
| Windows Beats input | TCP `5044` |

## Linux Syslog Forwarding

A Syslog UDP input was configured in Graylog on port `1514`. The Linux client used `rsyslog` to forward its messages to the Graylog server.

```text
*.* action(type="omfwd"
           target="192.168.20.103" port="1514" protocol="udp")
```

The rsyslog configuration was validated and the service restarted:

```bash
sudo rsyslogd -N1
sudo systemctl restart rsyslog
```

A test log entry was generated:

```bash
logger -p user.info -t Group8-Linux-Test "Group 8 Linux log forwarding successful"
```

Graylog received a Linux test message, **Group 8 Linux monitoring test successful**, from source `sentinel.idm.group8.test`, as shown in the provided screenshot. This confirmed that Linux syslog forwarding was working.

### Screenshot 2 — Graylog Linux Log Verification

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2ab2ede2-fcde-47d7-aba4-022994c767d8" />

*Figure 2. Graylog search results showing a successfully received Linux test message from `sentinel.idm.group8.test`.*

## Windows Event Log Forwarding

Winlogbeat `9.5.5` was configured on `WinServ2025-0065` to forward Windows Event Logs to Graylog over TCP port `5044`.

The output destination in `winlogbeat.yml` was:

```yaml
output.logstash:
  hosts: ["192.168.20.103:5044"]
```

The configuration and connectivity were checked in PowerShell:

```powershell
.\winlogbeat.exe test config -c .\winlogbeat.yml
.\winlogbeat.exe test output -c .\winlogbeat.yml
Start-Service -Name winlogbeat
Get-Service -Name winlogbeat
```

The configuration test returned `Config OK`, the output test connected successfully, and the service was running.

### Windows Log Verification

Graylog displayed Windows Security events from `G8-WINSERV`, including successful logons, logoffs, and special privileges assigned during logon. One 15-minute search returned **219 Windows messages**.

## Design Decisions

Centralizing logs avoids the need to sign in to each server individually when investigating incidents. Linux Syslog and Windows Winlogbeat were used to collect messages from both operating systems into the same search interface.

## Result

Graylog successfully received searchable Linux syslog messages and Windows Security events.

---

# Activity 4: Alerting, Validation & Operational Reflection

## Overview

A Zabbix alert was created and tested by deliberately generating high CPU usage on the monitored Linux host. A Graylog dashboard was also created to highlight critical and error-level messages.

## Zabbix High CPU Alert

| Setting | Value |
| --- | --- |
| Trigger name | `Group8 - High CPU Utilization` |
| Host | `RockyLinux-4227` |
| Severity | High |
| Threshold | Average CPU utilization above 80% |
| Evaluation window | 5 minutes |
| Status | Enabled |

Trigger expression:

```text
avg(/RockyLinux-4227/system.cpu.util,5m)>80
```

### CPU Stress Test

The `stress-ng` utility was installed and used to simulate sustained high CPU utilization on the two-core VM.

```bash
sudo dnf install -y stress-ng
stress-ng --cpu 2 --cpu-load 95 --timeout 7m --metrics-brief
```

The recorded run completed after approximately 5 minutes and 56 seconds, with two successful workers and zero failed workers.

### Alert Verification

Zabbix displayed the following problem:

| Field | Observed result |
| --- | --- |
| Host | `RockyLinux-4227` |
| Problem | `Group8 - High CPU Utilization` |
| Severity | High |
| Status | `PROBLEM` |
| Trigger time | October 17, 2026, 7:00:25 PM |

This confirmed that the configured trigger detected the sustained high CPU condition.

### Screenshot 3 — Zabbix High CPU Problem

<img width="1314" height="800" alt="image" src="https://github.com/user-attachments/assets/626a3796-aecc-43d8-9e30-138c1cdc1dbc" />

*Figure 3. Zabbix reports the high-severity `Group8 - High CPU Utilization` problem on `RockyLinux-4227` during CPU stress testing.*

## Graylog Critical and Error Log Dashboard

A saved search and dashboard were created with the name **Group8 - Critical and Error Logs**.

Search query:

```text
level:[0 TO 3]
```

This query selects Syslog severity levels 0 through 3: emergency, alert, critical, and error.

| Setting | Value |
| --- | --- |
| Dashboard | `Group8 - Critical and Error Logs` |
| Widget | `Group8 - Critical and Error Log Count` |
| Widget type | Single Number |
| Time range | 24 hours |
| Observed matching messages | 11,892 |

The dashboard was saved and refreshed successfully. The count represents the messages matching the search in the selected time window.

### Screenshot 4 — Graylog Critical and Error Dashboard

<img width="632" height="362" alt="image" src="https://github.com/user-attachments/assets/ebed6b68-664b-4a7d-b98c-750e04be8d76" />

*Figure 4. Saved Group 8 Graylog dashboard displaying 11,892 matching messages in the critical and error log count widget over the previous 24 hours.*

## Troubleshooting Summary

### Incorrect Graylog Destination Address

Winlogbeat initially failed its output connectivity test because the destination address had been entered as `192.169.20.103`. After correcting it to `192.168.20.103`, the connectivity test succeeded on TCP port `5044`.

### Windows Forwarding Verification

PowerShell configuration and output tests were used to verify Winlogbeat. After the service was started and checked, Windows Security events appeared in Graylog.

### Missing CPU Stress Utility

`stress-ng` was initially unavailable. Its package availability was checked, and it was installed through `dnf`:

```bash
command -v stress-ng
sudo dnf list --available stress-ng
sudo dnf install -y stress-ng
stress-ng --version
```

The subsequent CPU stress test successfully triggered the Zabbix alert.

## Operational Reflection

Zabbix and Graylog provided complementary visibility into the Group 8 infrastructure. Zabbix made it possible to observe CPU, memory, disk, and host availability metrics without individually connecting to each machine. Graylog made Linux and Windows logs searchable from one location, simplifying troubleshooting and security-event investigation.

The CPU stress test demonstrated that Zabbix could detect a sustained performance problem and display a high-severity alert. The Linux and Windows forwarding tests showed that Graylog could collect events across both operating systems.

In a production environment, this setup could be extended with automated alert notifications, additional monitored devices, encrypted log forwarding, role-based access controls, longer-term log retention, and dashboards for specific operational teams.

## Activity 4 Result

The Zabbix high CPU alert triggered successfully, and the Graylog dashboard displayed critical and error-level log counts.

---

# Screenshot Evidence

The four figures embedded in Activities 1, 3, and 4 document the operational Zabbix server, Linux log ingestion, the triggered CPU alert, and the saved Graylog dashboard. Additional screenshots may be required if the lab grading rubric specifies six to eight images.

---

# Conclusion

Lab 2 extended the Group 8 hybrid network with centralized monitoring and logging. Zabbix collected resource metrics from Linux hosts and detected a simulated high CPU condition. Graylog received and indexed Linux syslog messages and Windows Security events and provided a dashboard for important log severities.

Together, these services establish a foundation for infrastructure troubleshooting, performance analysis, and incident detection in later labs.

---

# Access Accounts and Credentials

The following table records service access details without exposing passwords in the GitHub Wiki. Replace unverified usernames only after checking the actual account configuration. Store passwords in an approved private password manager or other instructor-approved secure location.

| System | Access URL / Host | Username | Password |
| --- | --- | --- | --- |
| Zabbix web interface | `http://192.168.20.100/zabbix` | Not verified | Stored securely — not published |
| Graylog web interface | `http://192.168.20.103:9000` | Not verified | Stored securely — not published |
| Zabbix Linux server | `RockyLinux-4205` | Not verified | Stored securely — not published |
| Graylog Linux server | `RockyLinux-4247` | Not verified | Stored securely — not published |
| Monitored Linux client | `RockyLinux-4227` | Not verified | Stored securely — not published |
| Windows Event Log source | `WinServ2025-0065` | Not verified | Stored securely — not published |

**Credential handling:** Do not commit real passwords, tokens, or recovery codes to this wiki. Share access privately with authorized group members.

---

# References

- [Zabbix](https://www.zabbix.com/)
- [Zabbix Documentation](https://www.zabbix.com/documentation/current/en/manual)
- [Graylog](https://graylog.org/)
- [Graylog Documentation](https://go2docs.graylog.org/)
- [Winlogbeat Documentation](https://www.elastic.co/docs/reference/beats/winlogbeat)
- [rsyslog Documentation](https://www.rsyslog.com/doc/)
