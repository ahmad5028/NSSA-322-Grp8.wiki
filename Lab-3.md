# Lab 3 – Enterprise Storage & Automation

1. Infrastructure Overview and Architecture

## Activity 0 — TrueNAS Provisioning and Network Verification

A dedicated TrueNAS SCALE 25.10 virtual machine was provisioned in RLES for enterprise storage services.

**TrueNAS IP Address:** 192.168.20.104  
**TrueNAS VM:** NSSA-322-Gr1716  
**Hostname/FQDN:** [Enter verified hostname]  
**DNS Servers:** [Enter verified DNS addresses]  
**Default Gateway:** [Enter verified gateway]  
**Boot Disk:** [Enter verified size]  
**Data Disks:** [Enter verified disk sizes]

The storage appliance was deployed separately from the Zabbix, Graylog, and identity management servers to maintain service isolation.

The additional disks are designated for a redundant ZFS mirror, while the operating system remains on a separate boot disk.

**Figure 1 — New Hosts and Disks**

[Insert TrueNAS disk inventory screenshot here.]

The network configuration and disk inventory were reviewed before creating the ZFS storage pool.

3. Activity 1 – ZFS Pool and Datasets
4. Activity 2 – Active Directory, SMB and NFS
5. Activity 3 – Snapshots, Replication and Recovery
6. Activity 4 – Cronicle Automation
7. Troubleshooting Journal
8. Operational Reflections (Q1–Q5)
9. Individual Contributions
10. References