# Lab 3 – Enterprise Storage & Automation

1. Infrastructure Overview and Architecture

## Activity 0 — TrueNAS Provisioning and Network Verification

A dedicated TrueNAS SCALE 25.10 virtual machine was provisioned in RLES for enterprise storage services.

**TrueNAS IP Address:** `192.168.20.20`  
**TrueNAS VM:** NSSA-322-Gr1716  
**Hostname/FQDN:** `nas.idm.group8.test`  
**DNS Servers:** `192.168.10.10`  
**Default Gateway:** `192.168.20.1`
**Boot Disk:** [Enter verified size]  
**Data Disks:** [Enter verified disk sizes]

The storage appliance was deployed separately from the Zabbix, Graylog, and identity management servers to maintain service isolation.

The additional disks are designated for a redundant ZFS mirror, while the operating system remains on a separate boot disk.

**Figure 1 — New Hosts and Disks**

[Insert TrueNAS disk inventory screenshot here.]

The network configuration and disk inventory were reviewed before creating the ZFS storage pool.

## Activity 1 — ZFS Pool and Dataset Configuration

We created a ZFS storage pool named `minitrue` on the dedicated TrueNAS SCALE 25.10 appliance.

**Storage configuration:**

- Pool name: `minitrue`
- VDEV layout: Two-disk mirror
- Data disks: Two 40 GiB virtual disks
- Pool status: ONLINE
- Compression: LZ4
- Encryption: Disabled for the lab

**Why we chose a mirror instead of RAIDZ1**

A two-disk mirror provides redundancy by storing the same data on both disks. If one data disk fails, the pool can continue operating using the surviving disk. A RAIDZ1 layout generally requires at least three disks, so a mirror was the suitable redundant configuration for the two data disks available in this lab.

The mirror provides approximately one disk's usable capacity instead of the combined capacity of both disks. This is a deliberate trade-off for fault tolerance. A mirror does not protect against accidental deletion, corruption replicated to both disks, or loss of the entire storage appliance.

**Dataset design**

We created three child datasets:

- `minitrue/dept` — Departmental storage for Windows SMB sharing.
- `minitrue/linux` — Storage for Linux NFS clients.
- `minitrue/backup` — Storage for local snapshot replication.

Separating the datasets allows us to manage access permissions, sharing protocols, snapshots, and retention policies independently.

We did not share the ZFS pool root dataset because doing so would complicate permissions and storage management.

**Figure 2 — Pool Topology and Datasets**

[Insert pool topology and dataset screenshots with caption here.]


4. Activity 2 – Active Directory, SMB and NFS
5. Activity 3 – Snapshots, Replication and Recovery
6. Activity 4 – Cronicle Automation
7. Troubleshooting Journal
8. Operational Reflections (Q1–Q5)
9. Individual Contributions
10. References