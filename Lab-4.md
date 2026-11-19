# NSSA 322 — Lab 4
## Group 8 | System Monitoring, Alerting, and Log Analysis

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/e1d8c0ae-886d-49e5-b45f-fa1df1010498" />

**Lab:** 4  
**Group:** 8  
**Tools:** Zabbix, Graylog, BookStack  

---

# 1. Introduction

## 1.1 Lab Overview

The purpose of Lab 4 was to gain practical experience with system monitoring, alert configuration, centralized log collection, and troubleshooting in a virtualized network environment.

Our group used **Zabbix** to monitor Linux system performance and configure a CPU utilization alert. We also used **Graylog** to examine collected log messages, perform searches, and create a dashboard for monitoring critical and error-level events.

The lab demonstrated how monitoring and logging systems work together to help administrators identify potential problems, investigate system behavior, and maintain evidence of important events.

## 1.2 Lab Objectives

The main objectives were to:

1. Access and verify the Zabbix monitoring environment.
2. Configure a high CPU utilization trigger.
3. Test the trigger and verify the recorded alert.
4. Access Graylog and review collected log messages.
5. Perform log searches using appropriate queries and time ranges.
6. Save a Graylog search for future investigation.
7. Create a Graylog dashboard for critical and error-level logs.
8. Document the configuration, testing process, and results.

---

# 2. Lab Environment

The lab was completed using virtual machines accessed through the Remote Laboratory Emulation System (RLES).

| Component | Description |
|---|---|
| RockyLinux-4227 | Linux host monitored through Zabbix |
| RockyLinux-4348 | Virtual machine used to access monitoring applications |
| Zabbix | Infrastructure monitoring and alerting |
| Graylog | Centralized log collection, searching, and visualization |
| BookStack | Technical documentation platform |
| GitHub Wiki | Group lab documentation and evidence |

### Application Addresses

| Application | Address |
|---|---|
| Zabbix | `http://192.168.20.100/zabbix/` |
| Graylog | `http://192.168.20.103:9000/` |

---

# 3. Zabbix — CPU Monitoring and Alerting

## 3.1 CPU Utilization Trigger

We accessed the Zabbix web interface and navigated to the trigger configuration for the monitored Linux host.

A custom CPU utilization trigger was configured with the following details:

| Setting | Configuration |
|---|---|
| Host | RockyLinux-4227 |
| Trigger name | `Group8 - High CPU Utilization` |
| Severity | High |
| Monitored metric | CPU utilization |
| Purpose | Detect periods of elevated CPU usage |

The trigger was intended to notify administrators when CPU utilization reached the configured alert condition.

### Screenshot 1 — Zabbix Trigger Configuration

<img width="434" height="227" alt="image" src="https://github.com/user-attachments/assets/213dd8a0-96d4-460c-90f0-48e6fc74d7e6" />

*Figure 1. Zabbix trigger configuration showing the Group 8 CPU utilization alert and its severity.*

## 3.2 CPU Utilization Test

To evaluate CPU monitoring, we used the `stress-ng` utility to generate CPU activity.

The Linux system reported two available CPU processors using:

```bash
nproc
```

We confirmed that `stress-ng` was installed and available at `/usr/bin/stress-ng`.

The CPU stress test was started with:

```bash
stress-ng --cpu 2 --cpu-load 100 --timeout 10m --metrics-brief
```

This command starts two CPU stressors with a target load of 100%, for a maximum duration of 10 minutes.

The test was interrupted using `Ctrl+C` after approximately seven minutes.

The utility reported that both CPU stressors passed and that no failures occurred.

### Screenshot 2 — CPU Stress Test

<img width="518" height="259" alt="image" src="https://github.com/user-attachments/assets/cfb7972c-a2c8-4845-a8ee-12bdbb87d373" />

*Figure 2. Terminal output showing the stress-ng CPU test, execution statistics, and successful completion.*

## 3.3 Zabbix Alert Verification

After the CPU monitoring test, we examined the Zabbix **Monitoring → Problems** interface.

The problem history contained an event associated with our custom CPU utilization trigger.

### Observed Event Details

| Field | Result |
|---|---|
| Host | RockyLinux-4227 |
| Problem | Group8 - High CPU Utilization |
| Severity | High |
| Event time | October 17, 2026, 7:00:25 PM |
| Recovery time | October 17, 2026, 7:03:25 PM |
| Duration | Approximately 3 minutes |
| Status | RESOLVED |

The event history confirmed that Zabbix had recorded a high CPU utilization problem and its subsequent recovery.

A **RESOLVED** status means that the trigger condition was no longer active when the history was reviewed.

### Screenshot 3 — Zabbix Problem History

<img width="680" height="350" alt="image" src="https://github.com/user-attachments/assets/dfe91805-e6fb-48b2-a8b9-c2ad6685024d" />

*Figure 3. Zabbix problem history displaying the Group8 - High CPU Utilization event, High severity, and RESOLVED status.*

## 3.4 Zabbix Results

The Zabbix activity demonstrated how a monitoring system can detect resource utilization problems and maintain historical records.

The recorded event provides evidence of the alert's operation, even after the monitored condition has returned to normal.

---

# 4. Graylog — Centralized Log Analysis

## 4.1 Accessing Graylog

We accessed the Graylog web interface and navigated to the **Search** section.

Graylog displayed collected log messages with timestamps, source information, and a message-count visualization.

The available messages included entries from systems such as `sentinel` and `zabbix`.

This demonstrated that Graylog was receiving and storing messages from multiple sources within the lab environment.

### Screenshot 4 — Graylog Search Interface

<img width="566" height="256" alt="image" src="https://github.com/user-attachments/assets/14fddb4e-d7dd-4d7a-909f-200b66bae970" />

*Figure 4. Graylog Search interface showing collected messages, timestamps, source fields, and the message-count chart.*

## 4.2 Configuring the Search Time Range

To investigate a larger collection of messages, we adjusted the relative search time range.

**Selected time range:** From 1 day ago until Now

This allowed us to search messages collected during the previous 24 hours instead of only the most recent five minutes.

The message-count chart showed how log activity was distributed across the selected period.

## 4.3 Searching for HTTP Messages

We performed a field-based search to identify log messages containing HTTP protocol information.

### Search Query

```text
message:"HTTP/1.1"
```

The search returned **9 matching messages** during the observed 24-hour period.

Some of the matching entries included HTTP request information associated with local services.

This demonstrated how Graylog can be used to narrow a large collection of messages to a specific type of activity.

### Screenshot 5 — HTTP Log Search Results

<img width="555" height="255" alt="image" src="https://github.com/user-attachments/assets/a6e0a63c-bc19-45af-b5db-e8bde72c527f" />

*Figure 5. Graylog search results for `message:"HTTP/1.1"`, showing nine matching messages.*

## 4.4 Saving the Search

After verifying the search results, we saved the search for later use.

Saved searches allow administrators to return to frequently used investigations without manually entering the same query and search settings each time.

### Screenshot 6 — Saved Graylog Search

<img width="565" height="254" alt="image" src="https://github.com/user-attachments/assets/96f03dca-64cf-4c03-bfd2-c352781c6277" />

*Figure 6. Evidence of the saved Graylog search, showing that the search can be accessed again.*

---

# 5. Graylog — Critical and Error Log Dashboard

## 5.1 Creating the Dashboard

We created a Graylog dashboard to summarize higher-severity log messages.

### Dashboard Details

| Setting | Value |
|---|---|
| Dashboard name | `Group8 - Critical and Error Logs` |
| Purpose | Monitor critical and error-level log messages |
| Visualization | Single Number |
| Time range | Previous 24 hours |

The dashboard was designed to give administrators a quick overview of potentially important log events.

## 5.2 Configuring the Message Count Widget

We added a predefined **Message Count** aggregation to the dashboard.

The widget was configured with the following name:

`Group8 - Critical and Error Log Count`

### Severity Filter

```text
level:[0 TO 3]
```

For messages using standard syslog severity values, this query includes the following levels:

| Level | Severity |
|---|---|
| 0 | Emergency |
| 1 | Alert |
| 2 | Critical |
| 3 | Error |

The filter therefore includes error-level events and messages with higher severity.

### Widget Settings

| Setting | Value |
|---|---|
| Widget name | `Group8 - Critical and Error Log Count` |
| Query | `level:[0 TO 3]` |
| Time range | Last 24 hours |
| Visualization type | Single Number |

### Screenshot 7 — Widget Configuration

<img width="531" height="334" alt="image" src="https://github.com/user-attachments/assets/7f64e284-0c5c-41c0-8c8d-b2d546921fb7" />

*Figure 7. Graylog widget configuration showing the severity filter, time range, and Single Number visualization.*

## 5.3 Dashboard Results

After adding the widget, we saved the dashboard and reopened it to verify that the configuration was retained.

The completed dashboard displayed a count of:

### 34,529 Matching Messages

This represented the number of log messages matching the configured widget at the time the screenshot was taken.

Because the dashboard uses a moving 24-hour time window, the displayed count can change as new messages arrive or older messages fall outside the selected period.

### Screenshot 8 — Completed Graylog Dashboard

<img width="556" height="247" alt="image" src="https://github.com/user-attachments/assets/3f02b0a1-22be-4995-acec-f50eaae81122" />

*Figure 8. Saved Group8 - Critical and Error Logs dashboard showing 34,529 matching messages.*

## 5.4 Dashboard Verification

We confirmed that the saved dashboard could be reopened and that the custom widget remained visible.

This verified that the dashboard configuration was preserved and could be reused for future log analysis.

---

# 6. Documentation and Evidence

## 6.1 Importance of Documentation

Technical documentation is an important part of infrastructure management.

It provides a record of system configurations, test procedures, monitoring results, and troubleshooting observations.

For this lab, our documentation includes:

- Zabbix CPU trigger configuration.
- CPU stress testing.
- Zabbix alert history.
- Graylog log collection and search results.
- Saved Graylog searches.
- Critical and error log dashboard.
- Supporting screenshots.

## 6.2 BookStack Documentation

BookStack is used as a documentation platform in the lab environment.

The relevant lab information and supporting screenshots should also be recorded in the appropriate Group 8 BookStack documentation page.

### Screenshot 9 — BookStack Documentation

<img width="564" height="253" alt="image" src="https://github.com/user-attachments/assets/ccb04063-5776-4f58-a99c-7b4e0654cf9f" />

*Figure 9. Group 8 BookStack page showing the completed Lab 4 documentation and evidence.*

> **Note:** Add Screenshot 9 after completing and saving the BookStack page.

---

# 7. Troubleshooting and Observations

## 7.1 CPU Stress Testing

During CPU testing, the `stress` command initially failed because the installed utility was named `stress-ng`.

We corrected the command and successfully started the CPU stress test.

**Observation:** Linux commands must match the names of the utilities installed on the system.

## 7.2 Zabbix Alert Recovery

The CPU utilization event appeared as RESOLVED when its history was reviewed.

This indicated that the alert had previously occurred but was no longer active.

**Observation:** Historical monitoring records are useful because they preserve information about problems even after recovery.

## 7.3 Graylog Search Time Range

The Graylog search initially used a short time window.

We changed the relative time range to the previous 24 hours to investigate a larger collection of logs.

**Observation:** Choosing the correct time range is essential when searching for historical events.

## 7.4 Graylog Search Errors

During the investigation, some search attempts produced temporary errors or unexpected results.

We continued by verifying the query syntax and confirming that the search returned matching messages.

**Observation:** Search queries should be validated using both the returned result count and the actual message contents.

## 7.5 Changing Dashboard Counts

The Graylog dashboard count changed as new log messages became available.

**Observation:** Dashboard statistics can change over time, especially when they use relative time ranges.

---

# 8. Results Summary

| Task | Status |
|---|---|
| Access Zabbix | Completed |
| Configure CPU utilization trigger | Completed |
| Perform CPU testing | Completed |
| Review Zabbix alert history | Completed |
| Access Graylog | Completed |
| Review collected log messages | Completed |
| Search HTTP-related messages | Completed |
| Save Graylog search | Completed |
| Create critical/error dashboard | Completed |
| Configure message-count widget | Completed |
| Save and verify dashboard | Completed |
| Complete BookStack documentation | Pending final verification |

## Key Results

**Zabbix:** Recorded a High-severity CPU utilization event for RockyLinux-4227, followed by recovery.

**Graylog Search:** Returned nine messages matching the HTTP-related search query.

**Graylog Dashboard:** Displayed 34,529 matching messages in the critical/error log count widget.

**Documentation:** Screenshots and configuration details are organized in this report for review.

---

# 9. Conclusion

Lab 4 provided hands-on experience with system monitoring, alerting, centralized log collection, and technical documentation.

Using **Zabbix**, Group 8 configured a CPU utilization trigger and reviewed an alert event recorded for the monitored Linux host. The event history demonstrated how Zabbix records both problems and their recovery.

Using **Graylog**, we examined collected system logs, performed an HTTP-related search, saved the search, and created a dashboard for monitoring critical and error-level messages.

The completed Graylog dashboard displayed **34,529 matching messages** during the recorded observation.

Overall, the lab demonstrated how monitoring and logging tools complement one another. Zabbix helps identify system performance problems, while Graylog provides searchable evidence for investigating events and understanding system activity.

The lab also reinforced the importance of documenting configurations, test procedures, results, and troubleshooting steps.

---

# 10. References

1. [Zabbix Official Documentation](https://www.zabbix.com/documentation/current/en/manual)
2. [Graylog Documentation](https://go2docs.graylog.org/)
3. [BookStack Documentation](https://www.bookstackapp.com/docs/)
4. NSSA 322 — Lab 4 Guide (course-provided instructions)

---

**End of Lab 4 Report — Group 8**

