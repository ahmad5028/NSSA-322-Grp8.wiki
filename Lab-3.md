# NSSA322 Lab 3 — Enterprise Storage & Automation

## Overview

For this lab, we deployed TrueNAS SCALE 25.10 for shared storage and Cronicle for automated storage checks. We configured a redundant ZFS mirror, joined TrueNAS to Active Directory, tested SMB and NFS access, created snapshots and replication, recovered a deleted file, and connected the NAS to Zabbix.

## Architecture

[Insert updated Lab 3 architecture diagram here.]

Our environment connects the Windows AD domain to TrueNAS for authentication. Windows clients use SMB, Linux clients use NFS, snapshots protect the departmental dataset, and local replication copies snapshots to the backup dataset. Zabbix monitors NAS availability, while Cronicle checks NFS access.

## Activity 0: TrueNAS Provisioning and Network Verification

A dedicated TrueNAS SCALE 25.10 virtual machine was provisioned in RLES for enterprise storage services.

Configuration | Value
-- | --
**TrueNAS IP Address:** | `192.168.20.20`
**Hostname/FQDN:** | `nas.idm.group8.test` 
**DNS Servers:** | `192.168.10.10`  
**Default Gateway:** | `192.168.20.1`

The storage appliance was deployed separately from the Zabbix, Graylog, and identity management servers to maintain service isolation.

The additional disks are designated for a redundant ZFS mirror, while the operating system remains on a separate boot disk.

### Screenshot 1 — New Hosts and Disks

<img width="1917" height="864" alt="1-1" src="https://github.com/user-attachments/assets/0cd0c8c0-b22d-4f6d-984c-e87897eebf3b" />

> <i>Figure 1: TrueNAS disk inventory showing the dedicated boot disk and separate data disks before pool creation.</i>

The network configuration and disk inventory were reviewed before creating the ZFS storage pool.

## Activity 1 — ZFS Pool and Datasets

We created `minitrue` using a two-disk mirror. The pool reported `**ONLINE**`, with no known data errors.

Our datasets were:

- `minitrue/dept` — SMB storage
- `minitrue/linux` — NFS storage
- `minitrue/backup` — Local replication destination

We chose a mirror because it protects against one disk failure. We used separate child datasets to manage permissions, sharing, and data protection independently. We did not share the pool root.

### Screenshot 2 — Pool Topology and Datasets

<img width="937" height="549" alt="2-1" src="https://github.com/user-attachments/assets/d655b34d-740e-4bc2-bb1b-1c38bc13f5ac" />

<img width="1165" height="695" alt="2-2" src="https://github.com/user-attachments/assets/5e9b4e6a-826f-4174-82c4-1fad6b8c58b4" />

> <i>Figure 2: ZFS pool `minitrue` is ONLINE with a mirrored data VDEV and separate departmental, Linux, and backup datasets.</i>

## Activity 2 — Active Directory, SMB, and NFS

### Active Directory

We joined TrueNAS to `ad.group8.test`. Initially, DNS and Kerberos discovery failed because TrueNAS was using the wrong DNS resolver. We changed its DNS configuration to use the AD server at `192.168.10.10`.

After correcting DNS, Directory Services showed **HEALTHY**. We also verified the machine trust using `sudo wbinfo -t` and `sudo net ads testjoin`.

### Screenshot 3 — Directory Services Healthy

<img width="1509" height="768" alt="3-1" src="https://github.com/user-attachments/assets/b0e00768-8240-4c2d-8598-7727c6348865" />

> <i>Figure 3: TrueNAS successfully joined the Active Directory domain with a Healthy directory-service status.</i>

### SMB sharing

We created an SMB share at `\\nas.ad.group8.test\dept`, backed by `minitrue/dept`.

We configured separate access levels for domain writers and readers.

User | Security Group | Role
-- | -- | --
`scribbler@ad.group8.test` | `scribe` | Writer
`viewer@ad.group8.test` | `reader` | Reader

The writer successfully accessed and read the test file. The reader could read the file but received **Access is denied** when attempting to create another file.

### Screenshot 4 — SMB Writer and Reader

<img width="986" height="522" alt="Figure4A-SMB-Writer-Success" src="https://github.com/user-attachments/assets/7e87b959-8a21-48f0-98a6-4cdd19c9ac0c" />

<img width="983" height="514" alt="Figure4B-SMB-Reader-Denied" src="https://github.com/user-attachments/assets/eb65ce72-f630-4a78-81da-f0f79ad705f2" />

> <i>Figure 4: The writer accessed the departmental share successfully, while the reader could read existing content but was denied write access.</i>

### NFS sharing

We exported `minitrue/linux` using NFS and restricted access to our authorized lab network. We mounted the export from Linux and verified it using `findmnt` and `df -hT`.

We also configured a persistent mount through `/etc/fstab` using `_netdev`.

An initial write test returned `Permission denied` because the dataset was root-owned. We addressed this through NFS dataset ownership and permissions.

### Screenshot 5 — NFS Client Mount 

<img width="682" height="463" alt="Figure5-NFS-Client-Mount" src="https://github.com/user-attachments/assets/c6348600-a15f-458d-b648-5bc8005da6e7" />

> <i>Figure 5: Linux NFS mount showing the TrueNAS export, filesystem type, persistent fstab entry, and a readable test file.</i>

## Activity 3 — Snapshots, Replication, Recovery, and Monitoring

### Snapshots

We configured an hourly snapshot task for `minitrue/dept` and created a manual snapshot called `pre-recovery`.

This provides point-in-time protection against accidental file deletion or modification.

### Screenshot 6 — Snapshot Task and Snapshot List

<img width="810" height="221" alt="Figure6A-Snapshot-Task" src="https://github.com/user-attachments/assets/42fc17fc-5489-4f4c-adb7-50c178b6adfd" />

<img width="739" height="402" alt="Figure6B-Snapshot-List" src="https://github.com/user-attachments/assets/fd35e086-25a4-49f1-b147-9f9396cf7bbd" />

> <i>Figure 6: Hourly snapshot configuration and the manually created `pre-recovery` snapshot.</i>

### Local replication

We configured a local replication task named `dept local replication` from `minitrue/dept` to `minitrue/backup/dept`.

The task reported `**SUCCESS**`, and the destination contained replicated snapshots.

### Screenshot 7 — Replication Task Status

<img width="624" height="175" alt="Figure7A-Replication-Success" src="https://github.com/user-attachments/assets/ce537f99-5a73-43b1-bcdd-21a7b6882b52" />

<img width="1262" height="331" alt="Figure7B-Replicated-Snapshot" src="https://github.com/user-attachments/assets/64a2e8be-0623-4800-9721-8a0405ec8425" />

> <i>Figure 7: Successful local replication and corresponding snapshots on the backup dataset.</i>

### File recovery

We created `recovery-test.txt` containing `file for snapshot`, deleted it from the live SMB share, and confirmed it was missing.

We then recovered the file from the ZFS snapshot and verified that its original contents were restored.

### Screenshot 8 — File Recovery

<img width="979" height="516" alt="Figure8AA-Before-Deletion" src="https://github.com/user-attachments/assets/cc39f55c-411d-4168-b4ad-a1e395129fcf" />

<img width="976" height="515" alt="Figure8B-Deleted-File" src="https://github.com/user-attachments/assets/b5693c0d-f5f4-4eeb-88c9-e8b6ea0a232b" />

<img width="978" height="511" alt="Figure8C-Recovered-File" src="https://github.com/user-attachments/assets/ae0d9436-2d28-4598-bc11-80ed888d04dc" />

> <i>Figure 8: Test file before deletion, confirmed deletion, and successful restoration from a snapshot.</i>

### Zabbix monitoring

We added TrueNAS (`192.168.20.20`) to our existing Zabbix environment as an enabled host using basic ICMP monitoring.

This provides network-availability monitoring without installing a separate Zabbix agent on TrueNAS.

### Screenshot 9 — Observability Hook

<img width="1320" height="195" alt="Figure9B-TrueNAS-ICMP-Data" src="https://github.com/user-attachments/assets/2915cbdf-dea0-40e0-8c2f-58c70fec37e8" />

> <i>Figure 9: TrueNAS registered as an enabled Zabbix host with ICMP monitoring items.</i>

## Activity 4 — Cronicle Automation

We deployed Cronicle on the dedicated Rocky Linux host `cronicle`, using Node.js 22.

We created an event called **NFS Storage Health Check** using the Shell Script plugin, scheduled for every 15 minutes.

The script checks whether the TrueNAS NFS export is mounted and whether the canary file `/mnt/minitrue-linux/nfs-test.txt` contains the expected text.

After troubleshooting the initial installation and job failures, the job ran successfully on **October 29, 2026, at 3:37 PM EDT**. The log confirmed:

`PASS: NFS share mounted, and canary file found.`

### Screenshot 10 — Cronicle Job

<img width="771" height="756" alt="10A1" src="https://github.com/user-attachments/assets/e5b9cca2-4ec9-44fd-9730-4b81ee879dcc" />

<img width="794" height="197" alt="10A2" src="https://github.com/user-attachments/assets/5d59e463-5e8c-4ee9-bfe8-95cc35b83443" />

<img width="1704" height="714" alt="10B" src="https://github.com/user-attachments/assets/55319a4f-4ba8-4c77-b7a5-b1b628bfe17f" />

> <i>Figure 10: Enabled Cronicle Shell Script event, 15-minute schedule, and successful storage-validation job.</i>

## Troubleshooting Journal

###Issue 1 — DNS IP Mismatch and AD Join

TrueNAS would not let us configure Active Directory credentials because the nas hostname was pointing to an incorrect IP address in Windows DNS. We found conflicting or outdated DNS entries.

Checked the DNS records on Windows Server and noticed that the records did not correctly point to the TrueNAS address.

Fix: 

> Updated the nas DNS record to `192.168.20.20` and removed the extra DNS servers from TrueNAS, leaving only the AD DNS server (`192.168.10.10`).

TrueNAS could resolve the AD domain and successfully join it. Directory Services showed HEALTHY.

### Issue 2 — Missing Reverse Lookup Zone

The reverse lookup zone for the Linux subnet had not been created, so reverse DNS records were missing.

Checked Windows DNS Manager and found that the required reverse lookup zone was not configured.

Fix: 

> Created the reverse lookup zone for the Linux subnet and added a PTR record for the TrueNAS host.

Reverse DNS was configured for the NAS, improving hostname and IP address resolution.

Issue 3 — NTP Synchronization Failure

TrueNAS SCALE 25.10 reported:

> `NTP health check failed — No Active NTP peers`

Checked NTP using:

> `chronyc tracking`
> `chronyc sources -v`

We also checked the Windows AD server using:

> `w32tm /query /status`
> `w32tm /query /source`

We discovered that the Windows server was using its Free-running System Clock, while TrueNAS had no selectable NTP peers.

Fix: 

> Added working NTP sources to TrueNAS and configured external NTP peers on the Windows AD server.

TrueNAS successfully synchronized to a working NTP source. chronyc tracking reported Leap Status: Normal and a very small clock offset. Because Kerberos authentication depends on accurate time synchronization. Large time differences can prevent Active Directory users from authenticating.

## Reflection Questions

**Q1. Why does the mirror have about one disk's worth of usable capacity?**

The mirror stores the same data on two disks, so the capacity is not combined. This protects against one disk failing, but not accidental deletion, damage to the whole pool, or loss of the NAS.

**Q2. Why did we create child datasets?**

We wanted separate permissions, sharing methods, and data-protection settings for SMB, NFS, and replication. Sharing the pool root would make management harder.

**Q3. What happens if DNS or time is incorrect during the AD join?**

TrueNAS may fail to locate the domain controller or Kerberos services. Incorrect time can also cause Kerberos authentication to fail. We encountered DNS discovery problems during our setup.

**Q4. Why are snapshots not backups?**

Snapshots preserve previous versions of data but remain dependent on the same storage pool. Local replication gives us another dataset-level copy, but both copies are still on the same NAS. A production 3-2-1 strategy would need additional copies on separate storage, including an off-site copy.

**Q5. Which jobs belong in TrueNAS versus Cronicle?**

TrueNAS should handle ZFS snapshots and replication because those are native storage functions. Cronicle should handle external operational checks, like verifying that an NFS share is mounted and a test file is accessible. We used hourly snapshots and a 15-minute Cronicle health check.

## Conclusion

We built a working enterprise storage environment using TrueNAS, Active Directory, SMB, NFS, ZFS snapshots, replication, Zabbix, and Cronicle. We also tested file permissions, recovered deleted data, and verified automated storage health checks.

## Group Contributions

- **Abdulrahman:** Activity 0 + 3 + 4
- **Ahmad:** Activity 0 + 2 + 4
- **Yousuf:** Activity 0 + 1 + 4

## References

- TrueNAS 25.10 Documentation: https://www.truenas.com/docs/scale/25.10
- TrueNAS SMB Documentation: https://www.truenas.com/docs/scale/25.10/scaletutorials/shares/smb/
- Cronicle GitHub: https://github.com/jhuckaby/Cronicle
- Cronicle Setup: https://github.com/jhuckaby/Cronicle/blob/master/docs/Setup.md