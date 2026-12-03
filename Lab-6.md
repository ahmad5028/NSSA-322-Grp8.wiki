# Automation, Containers, and Resilience

For Lab 6, we extended our existing infrastructure from Labs 1–5 by adding automated administration, containerized services, and a tested backup-and-recovery process.

We configured Ansible on our Cronicle VM to check services across multiple Linux machines. We deployed a lightweight HTTP application using Podman and systemd Quadlet on our existing web server, then published it through Nginx using HTTPS.

We also configured an encrypted restic repository on TrueNAS, performed a backup, deliberately deleted a test file, and restored it successfully. Finally, we automated backups with a systemd timer and connected backup-health monitoring to our existing Zabbix server.

The goal was to demonstrate that our infrastructure could be managed consistently, host a containerized workload, and recover data after accidental deletion

## Existing Infrastructure

We reused the systems established throughout the semester rather than building a separate environment.

System | Role | IP Address
-- | -- | --
pfSense | Firewall, routing, DHCP relay | 192.168.10.1 / 192.168.20.1
G8-WINSERV | Active Directory, DNS, DHCP | 192.168.10.10
G8-WIN11 | Windows domain client | DHCP
permissionTest | Windows SMB client | DHCP
idm1.idm.group8.test | Red Hat IdM / FreeIPA | 192.168.20.10
g8-linux1.idm.group8.test | Rocky Linux IdM client | DHCP
RockyLinux-4205 | Zabbix monitoring server | 192.168.20.100
RockyLinux-4227 | Zabbix-monitored Linux VM | Not confirmed
RockyLinux-4247 | Graylog logging server | Historical wiki: 192.168.20.103
sentinel.idm.group8.test | Linux rsyslog client | 192.168.20.103
nas.ad.group8.test | TrueNAS storage server | 192.168.20.20
cronicle | Cronicle scheduler and Ansible control node | 192.168.20.105
web.group8.test | Nginx, Apache, Podman, restic | 192.168.20.150
mail.group8.test | iRedMail server | 192.168.20.102

**Inventory note:** The historical wiki lists the Graylog VM at 192.168.20.103, while current SSH verification identifies sentinel.idm.group8.test at that address. The current Graylog IP should be verified before treating the table as a definitive live inventory.

Our environment uses separate Windows and Linux subnets connected through pfSense. Windows Server provides AD and DNS, Red Hat IdM manages Linux identities, TrueNAS provides storage, Zabbix provides monitoring, and Cronicle handles automated tasks.

# Activity 1 — Ansible Automation

## Ansible Control Node and Inventory

We used our existing cronicle Rocky Linux VM as the Ansible control node.

The inventory included three Linux servers.


Inventory Host | IP Address | Service Checked
-- | -- | --
zabbix | 192.168.20.100 | zabbix-server
iredmail | 192.168.20.102 | postfix
sentinel | 192.168.20.103 | rsyslog

We verified SSH access from Cronicle to each remote machine and configured Ansible to connect using the student account.

### Figure 1: Inventory Table

<img width="652" height="445" alt="Figure1-Lab6-Inventory-SSH" src="https://github.com/user-attachments/assets/5afc51af-943e-4bb5-bd03-793ce7db9536" />

Figure 1. Cronicle verifying SSH connectivity and remote hostnames for Zabbix, iRedMail, and Sentinel.

## Ansible Connectivity Test

We tested connectivity using:

`ansible all -i inventory.ini -m ping`

All three hosts returned SUCCESS with ping: pong.

This confirmed that Ansible could communicate with the managed Linux systems and execute commands remotely.

### Figure 2 — Ansible Ping

<img width="661" height="462" alt="Figure2-Ansible-Ping" src="https://github.com/user-attachments/assets/fea872d9-c6d4-4015-ab2b-0df1be3f33b1" />

Figure 2. Successful Ansible ping results from Zabbix, iRedMail, and Sentinel.

## Service Health-Check Playbook

We created `service_check.yml` to verify that the required systemd services were running on each managed host.

The playbook performed three tasks:

1. Check the service using systemctl is-active.
2. Display the reported service status.
3. Confirm that the service was active using an assertion.

The playbook used an inventory variable called service_to_check, allowing the same tasks to check different services.

We executed:

`ansible-playbook -i inventory.ini service_check.yml`

The results confirmed:

* zabbix-server was active on Zabbix.
* postfix was active on iRedMail.
* rsyslog was active on Sentinel.

The play recap showed three successful tasks per host, with zero unreachable hosts and zero failed tasks.

### Figure 3 — Playbook Run

<img width="763" height="474" alt="Figure3A-Ansible-Playbook" src="https://github.com/user-attachments/assets/05cda00b-a7fa-4311-9af9-d0e4f87b7264" />

Figure 3A. The service-check playbook, including the command, debug output, and service-status assertion.

<img width="949" height="659" alt="Figure3B-Playbook-Run" src="https://github.com/user-attachments/assets/d18c163d-d4c7-4acf-a2ca-e1cda5a6f35b" />

Figure 3B. Successful Ansible execution across all three managed hosts, with zero failed or unreachable tasks.

**Result:** Ansible allowed us to verify services on multiple Linux machines from a central control node.

# Activity 2 — Podman Container and Quadlet

## Container Deployment

We reused our Lab 4 web server, web.group8.test, rather than deploying another VM.

We installed Podman and deployed the traefik/whoami container image. The application responds to HTTP requests with information about the container and incoming request.

The container listens on port 80 internally and is published locally on:

`127.0.0.1:8088`

This keeps the container's application port inaccessible directly from external clients.

## Quadlet Configuration

We created a systemd Quadlet configuration at:

`/etc/containers/systemd/whoami.container`

The configuration specifies the image, container name, localhost port mapping, and automatic restart behavior.

After reloading systemd, we started the generated `whoami.service`.

The service reported:

`Active: active (running)`

We also verified the container using:

`sudo podman ps`

Podman showed the running container whoami-lab6, with port mapping 127.0.0.1:8088->80/tcp.

### Figure 4 — Quadlet Unit

<img width="716" height="489" alt="Figure4A-Quadlet-File" src="https://github.com/user-attachments/assets/98a55738-0fb4-42a6-80d5-457ebe1915ed" />

Figure 4A. Quadlet configuration showing the image, container name, restart behavior, and localhost port mapping.

<img width="1037" height="449" alt="Figure4B-Quadlet-Running" src="https://github.com/user-attachments/assets/5e13ff66-c1aa-4bdb-94ce-77022b3c19fb" />

Figure 4B. The generated whoami.service running successfully under systemd.

<img width="403" height="234" alt="Figure4BB-Quadlet-Running" src="https://github.com/user-attachments/assets/88d31feb-15cd-4db8-bfe3-617090f1600f" />

Figure 4C. Successful local HTTP response from the whoami container on port 8088.

## Publishing Through Nginx HTTPS

We configured our existing Nginx reverse proxy to forward requests for:

`https://whoami.group8.test`

to the container at:

`http://127.0.0.1:8088`

This allowed us to reuse the web server's existing HTTPS entry point.

We tested the application remotely from Cronicle using:

`curl -k -i https://whoami.group8.test`

The server returned:

`HTTP/1.1 200 OK`

The response included the whoami container's request information and forwarded HTTPS headers.

The -k flag was used for lab certificate testing and bypassed certificate trust verification.

### Figure 5 — Proxied Container

<img width="673" height="551" alt="Figure5-Proxied-Container" src="https://github.com/user-attachments/assets/6c2ce4a2-be0d-4043-a585-3eb672cfa751" />

Figure 5. Successful remote HTTPS connection to whoami.group8.test through Nginx, returning HTTP 200 and the Podman container's response.

Result: Podman managed the application through systemd, while Nginx provided access through the existing HTTPS reverse proxy.

# Activity 3 — Encrypted restic Backup and Recovery

## TrueNAS Backup Repository

We reused our TrueNAS SCALE server at `192.168.20.20`.

The encrypted restic repository was stored using an NFS export backed by the existing minitrue ZFS pool.

The web VM mounted the backup location at:

`/mnt/truenas_restic`

The NFS export originated from:

`192.168.20.20:/mnt/minitrue/backup/restic`

We verified the NFS mount using findmnt before running the backup. This ensured that restic was writing to TrueNAS rather than a local directory.

The repository was protected with a restic encryption password, which is intentionally excluded from this documentation.

## Initial Backup

We created a small backup dataset at:

`/home/student/l6-data`

The directory contained a canary test file and an additional text file.

We initialized the encrypted restic repository and ran:

`restic backup "$HOME/l6-data"`

We verified the available snapshots using:

`restic snapshots`

The repository displayed snapshots associated with web.group8.test, including:

* e4cbf372
* 4b025975

A backup run completed successfully and saved another snapshot.

### Figure 6 — restic Snapshot

<img width="836" height="460" alt="Figure6-Restic-Snapshot" src="https://github.com/user-attachments/assets/c8eb920a-bd9b-4710-9530-5210e9d15979" />

Figure 6. TrueNAS NFS mount, restic snapshot listing, and successful backup of the Lab 6 test dataset.

## Controlled Restore Drill

We performed a deliberate deletion-and-recovery exercise to prove that our backups could restore files.

Before deletion, the canary file contained:

`lab6 restic recovery test`

We confirmed the canary file existed and that restic snapshots were available.

We then deleted the live canary file from /home/student/l6-data.

The deletion check confirmed:

`original canary file deleted`

Next, we used restic to restore the backup into a separate temporary directory.

The restored file was located at:

`/tmp/restore-l6/home/student/l6-data/canary.txt`

We confirmed that it contained the original recovery-test text.

Finally, we copied the recovered canary back to its original location and verified the contents again.

### Figure 7 — Restore Drill

<img width="717" height="399" alt="Figure7A-Canary-Before-Deletion" src="https://github.com/user-attachments/assets/3ef8bac4-a54c-43cb-a4c3-a30adbf3abbe" />

Figure 7A. Existing restic snapshots and original canary file contents before deletion.

<img width="757" height="188" alt="Figure7B-Canary-Deleted" src="https://github.com/user-attachments/assets/5d1b6e0e-4169-4888-90aa-56f617131a89" />

Figure 7B. Confirmation that the original canary file was removed from the live dataset.

<img width="714" height="313" alt="Figure7C-Restic-Restored" src="https://github.com/user-attachments/assets/eff4617c-8dfd-4686-9a03-994eba4f07c6" />

Figure 7C. Successful restoration of the canary file from restic, with the recovered contents verified in the temporary directory and original location.

**Result:** We successfully recovered a deliberately deleted file from the encrypted restic repository stored on TrueNAS.

# Activity 4 — Scheduled Backup and Observability

## systemd Backup Timer

We automated our restic backups using a systemd service and timer on web.group8.test.

The service was named: `restic-backup.service`

The timer was named: `restic-backup.timer`

The timer was configured to run daily at 2:00 AM.

We verified the timer using: `systemctl list-timers --all | grep restic`

The timer reported:

`Active: active (waiting)`

We also manually triggered the backup service to verify that the scheduled command could execute.

The systemd journal showed that restic processed the test dataset, saved a new snapshot, and exited successfully.

### Figure 8 — Scheduled Backup

<img width="1071" height="449" alt="Figure8-Scheduled-Backup" src="https://github.com/user-attachments/assets/1e5e8b53-24d8-4405-9df7-4fe9af83c105" />

Figure 8. Active daily restic timer and successful systemd backup service execution, including a saved snapshot.

## Zabbix Backup Monitoring

We connected the backup system to our existing Zabbix monitoring server at 192.168.20.100.

The web VM runs Zabbix Agent 2 with a custom monitoring script.

The script checks:

* Whether the latest restic backup service completed successfully.
* Whether its exit code was zero.
* Whether its completion timestamp was within the last 26 hours.

The custom Zabbix item uses the key:

lab6.backup.ok

The monitoring result is interpreted as:

Value | Meaning
-- | --
1 | Backup successful and recent
0 | Backup failed, missing, or overdue

We configured the item as **Numeric (unsigned)** and verified its result through the Zabbix web interface.

Under **Monitoring → Latest data**, the item restic backup health for web.group8.test displayed:

Last value: 1

This verified that Zabbix was collecting actual backup-health data from the web VM.

The intended failure-alert condition is:

`last(/web.group8.test/lab6.backup.ok)=0`

The supplied evidence confirms healthy monitoring. The failure trigger should be verified as saved and enabled separately before claiming that alerting was fully tested.

### Figure 9 — Observability Hook

<img width="1596" height="749" alt="Figure9-Zabbix-Backup-Monitoring" src="https://github.com/user-attachments/assets/846c1358-efbf-48ed-8d0f-7d4f51099615" />

Figure 9. Zabbix Latest data displaying the restic backup-health item for web.group8.test, with the last collected value equal to 1.

**Result:** Our automated backup system can be monitored through Zabbix using a custom agent item.

# Semester Architecture

Our completed semester infrastructure combines networking, identity management, observability, storage, web services, email, automation, and backup recovery.

The architecture includes:

* pfSense firewall and routing between Windows and Linux networks.
* Windows Active Directory, DNS, and DHCP.
* Red Hat IdM for centralized Linux authentication.
* Zabbix monitoring and Graylog centralized logging.
* TrueNAS shared storage, snapshots, and backup datasets.
* Cronicle scheduling and Ansible administration.
* iRedMail for SMTP, IMAP, and webmail.
* Nginx and Apache web hosting.
* Podman and Quadlet container management.
* Encrypted restic backups and Zabbix backup-health monitoring.

### Figure 10 — Semester Architecture Diagram

<img width="1752" height="897" alt="sys arch" src="https://github.com/user-attachments/assets/5542910c-e506-431a-92e6-1be76bbb8f1d" />

Figure 10. Complete Group 8 semester architecture showing the network topology, infrastructure services, monitoring, automation, container deployment, and backup/recovery connections.

# Reflection Questions

## Q1. What RPO and RTO did you declare on Tuesday, and does tonight's restic timer actually meet them? If not, what is missing?

Declared RPO: [Insert actual target from Tuesday.]

Declared RTO: [Insert actual target from Tuesday.]

Our restic timer is scheduled to run once daily at 2:00 AM, giving a nominal backup interval of 24 hours.

A 24-hour backup interval can support a 24-hour RPO during normal operation, but failed or missed backup jobs can increase the time between successful recovery points.

Our restore drill proved that a canary file could be recovered from restic. However, we would need a recorded end-to-end restore duration to demonstrate compliance with a specific RTO.

If our declared RPO is shorter than 24 hours, we would need to increase backup frequency.

To improve recovery assurance, we would also test backup-failure alerts, verify that scheduled jobs execute successfully, and measure recovery duration.

## Q2. Why is a ZFS snapshot on TrueNAS not a substitute for restic on the web VM? When would you use each?

ZFS snapshots preserve point-in-time states of datasets stored on TrueNAS. They are useful for quickly recovering deleted or modified files already located on the NAS.

However, a ZFS snapshot on TrueNAS does not automatically protect files stored locally on another VM.

restic allows us to back up selected files from the web VM into an encrypted repository on TrueNAS.

We would use ZFS snapshots for fast recovery of TrueNAS datasets and restic for encrypted backups of data originating on other systems.

Both approaches complement each other. For stronger disaster recovery, we would also want a backup copy stored outside the same TrueNAS appliance.

## Q3. Why bind the container to 127.0.0.1 and publish it through Nginx instead of publishing :8088 to the world?

Binding the container to 127.0.0.1:8088 means the published application port only accepts connections from the local web VM.

External clients must connect through Nginx using HTTPS.

This reduces the exposed network surface and centralizes TLS handling, reverse proxy configuration, logging, and potential future security controls.

Nginx also allows us to serve the container through a dedicated hostname without exposing its application port directly.

## Q4. What would you add to the Ansible playbook before you trusted it in production (check mode, vault, tags, a second environment)?

Before using the playbook in production, we would add a dedicated staging environment and test changes there first.

We would use Ansible check mode for modules that support dry-run behavior, allowing us to review proposed configuration changes before applying them.

We would use Ansible Vault to protect credentials and sensitive variables instead of including them in plain-text inventory files.

We would also add task tags, stronger error handling, organized roles, and limited deployment groups so that changes could be applied safely.

Finally, we would test all playbook changes before using them against production hosts.

## Q5. Look at Figure 10. Name the single host whose loss would hurt the most, and one concrete mitigation you did not have time to build.

We identified pfSense as a critical single point of failure.

Our Windows and Linux networks depend on pfSense for routing between internal subnets and reaching the external network.

If pfSense failed, communication between many of our infrastructure services would be disrupted.

One concrete mitigation would be to deploy a second pfSense firewall in a high-availability configuration using CARP virtual IP addresses and state synchronization.

We did not implement firewall redundancy during the semester.

# Troubleshooting Journal

1 — Nginx HTTPS Connection Failed

Problem: Accessing https://whoami.group8.test from Cronicle initially returned a network connection error.

Investigation: We verified DNS resolution, ping connectivity, Nginx service status, and the HTTPS listener.

Cause: The HTTPS service was not permitted through firewalld on the web VM.

Fix: We added the HTTPS service to the firewall configuration and reloaded firewalld.

Verification: A remote curl -k -i request returned HTTP/1.1 200 OK and the expected whoami response.

Lesson learned: A web server can be running correctly while its application remains inaccessible because of host firewall rules.

2 - Backup Health Check Returned 0

Problem: The backup-health script returned 0 even though the restic backup service had succeeded.

Investigation: We checked the systemd result, exit code, and timestamp. The service showed Result=success and ExecMainStatus=0.

We traced the script using bash -x and found an incorrect --value argument that caused the command to return an unexpected result.

Fix: We corrected the systemctl command and verified that the script checked restic-backup.service.

Verification: The script returned 1, and Zabbix eventually collected and displayed the same value.

Lesson learned: Debugging a monitoring script requires checking the values returned by its commands, not only the service's overall status.

<h2><span>Configuration and Commands</span></h2><h3><span>10.1 Ansible Inventory</span></h3>
<pre><code><span>[monitoring]
zabbix ansible_host=192.168.20.100 ansible_user=student service_to_check=zabbix-server

[mail_servers]
iredmail ansible_host=192.168.20.102 ansible_user=student service_to_check=postfix

[logging_clients]
sentinel ansible_host=192.168.20.103 ansible_user=student service_to_check=rsyslog</span></code></pre><h3><span>Ansible Playbook</span></h3><pre><code><span>---
- name: Service Health Check
  hosts: all
  gather_facts: false

  tasks:
    - name: Check the required service
      ansible.builtin.command:
        argv:
          - systemctl
          - is-active
          - "{{ service_to_check }}"
      register: service_result
      changed_when: false
      failed_when: false

    - name: Display the service status
      ansible.builtin.debug:
        msg: "{{ inventory_hostname }} - {{ service_to_check }}: {{ service_result.stdout }}"

    - name: Confirm service is active
      ansible.builtin.assert:
        that:
          - service_result.stdout == "active"
        fail_msg: "{{ service_to_check }} is not active on {{ inventory_hostname }}"
        success_msg: "{{ service_to_check }} is active on {{ inventory_hostname }}"</span></code></pre>
<h3><span>Podman Quadlet Configuration</span></h3><p><span>File: </span><code><span>/etc/containers/systemd/whoami.container</span></code></p><pre><code><span>[Unit]
Description=L6 whoami container
Wants=network-online.target
After=network-online.target

[Container]
Image=docker.io/traefik/whoami:latest
ContainerName=whoami-lab6
PublishPort=127.0.0.1:8088:80

[Service]
Restart=always
TimeoutStartSec=180

[Install]
WantedBy=multi-user.target</span></code></pre><h3><span>restic Backup Commands</span></h3><pre><code><span>findmnt /mnt/truenas_restic
restic snapshots
restic backup "$HOME/l6-data"
restic check</span></code></pre><p><span>Repository encryption credentials are stored separately and are not included here.</span></p><h3><span>systemd Timer Verification</span></h3><pre><code><span>systemctl list-timers --all | grep restic
sudo systemctl status restic-backup.timer --no-pager
sudo journalctl -u restic-backup.service -n 20 --no-pager</span></code></pre><h3><span>Zabbix Custom Item</span></h3><pre><code><span>UserParameter=lab6.backup.ok,/usr/local/bin/backup-status</span></code></pre><p><span>The custom monitoring check returns </span><code><span>1</span></code><span> when the most recent backup is successful and recent, and </span><code><span>0</span></code><span> when it is failed or overdue.</span></p>