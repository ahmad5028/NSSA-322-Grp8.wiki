# Lab 6 — Automation, Containers, and Resilience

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

## Activity 3 — Encrypted restic Backup and Recovery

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

