<h1 align="center">Veritas Netbackup 11 - Enterprise Backup and Recovery Suite on Windows 10/11</h1>

<p align="center"><i>Veritas Netbackup 11 is an enterprise data protection platform that combines backup, immutable storage, and disaster recovery in a single console. It is aimed at IT teams running hybrid data centers who need to protect physical servers, virtual machines, and cloud workloads from a Windows management host.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-7e57c2?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Veritas Netbackup 11 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://ankitsystems75.github.io/veritas-netbackup-11/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Veritas Netbackup 11

Veritas Netbackup 11 is a backup and recovery platform from Veritas Technologies, built around a central primary server that schedules jobs, tracks catalog metadata, and coordinates media servers across the estate. Unlike file-sync tools or desktop imaging utilities, it treats backup as a policy-driven service: you define what to protect, where copies land, and how long they live, and the platform executes that on a schedule without per-machine babysitting.

The program was designed for the kind of environment where a Windows 10/11 workstation acts as the administrative console for a much larger backup domain. It handles disk images, application-consistent database snapshots, VMware and Hyper-V virtual machines, and object storage buckets, and it keeps a searchable catalog of every recovery point. On a typical admin desktop it sits alongside remote management consoles and monitoring agents rather than replacing them, since most of its work happens on managed clients and storage targets rather than on the local machine.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) version 21H2 | Windows 11 23H2 or Windows Server 2022 |
| CPU | 4 cores, 2.0 GHz | 8 cores, 2.5 GHz or faster |
| RAM | 8 GB | 16 GB or more |
| Network | 1 Gbps Ethernet to backup targets | 10 Gbps Ethernet, dedicated backup VLAN |
| Storage | 50 GB free for catalog and binaries | SSD with 200 GB free plus separate backup target |
| Product-specific | NetBackup primary server or media server reachable on the network | Primary server with configured storage units and a valid license file |

## What It Does

* Schedules and runs backup policies across physical hosts, virtual machines, and cloud workloads from a single Java console or web interface.
* Writes backup copies to immutable storage targets so that ransomware or a rogue administrator cannot alter or delete them within the retention window.
* Captures application-consistent snapshots of Exchange, SQL Server, and Oracle databases by coordinating with the native VSS or RMAN writers.
* Detects anomalous changes in backup size, file count, and entropy to flag possible ransomware activity before the next scheduled run.
* Replicates backup images to a secondary site and maintains the catalog metadata needed to fail over recovery operations there.
* Restores individual files, entire volumes, or whole virtual machines to their original location or an alternate host.
* Indexes every recovery point so administrators can search by filename, client, or date instead of browsing tape or disk inventories manually.

## Why It's Useful

The obvious problem this solves is retention. A file server that holds ten years of project archives cannot keep full nightly copies on local disk without running out of space, so NetBackup 11 lets you keep recent recoveries on fast storage and older ones on cheaper tiers, with the catalog remembering where each copy lives. When someone asks for a document from 2019, you search the catalog rather than guessing which tape or bucket it landed on.

The second problem is trust. A backup that an attacker can encrypt or delete along with the production data is not a backup. Immutable storage and anomaly detection address that directly: once a copy is written under a retention lock, no credential on the network can shorten its life, and unusual job behavior raises a flag in the console rather than waiting for a failed restore to reveal the damage.

The third problem is recovery time. Restoring a 400 GB virtual machine from tape takes hours; restoring it from a replicated disk copy at a secondary site takes minutes. Failover planning in NetBackup 11 is built around that difference, so a site loss becomes a documented, rehearsed procedure rather than an improvisation at 3 a.m.

## Getting Started

1. Run the NetBackup 11 installer on the Windows 10/11 machine, choose Primary Server or Media Server during setup, and reboot when prompted.
2. Open the NetBackup Administration Console from the Start menu and log in with the account you created during installation.
3. Go to Host Properties > Master Server > Ports and confirm the primary server address and ports match your network layout, then save.
4. Open Policies under the NetBackup Management node, create a policy for one test client, and attach a schedule and a storage unit to it.
5. Right-click the policy and choose Manual Backup to run a first job, then open Activity Monitor to confirm it completed and produced a valid image.

## Common Tasks

**Back up a single Windows file server for the first time.** In the Administration Console, open NetBackup Management > Policies, right-click and choose New Policy, select MS-Windows as the policy type, and add the client name under the Clients tab. Attach a Full and Incremental schedule, pick a disk storage unit, and save. The job appears in Activity Monitor on the next scheduled window.

**Restore a deleted folder from last week's image.** Open Backup, Archive, and Restore from the Start menu, choose Restore Files from the toolbar, browse to the client and date in the directory tree, tick the folder, and press Restore. By default it returns to the original path with overwrite confirmation enabled.

**Enable immutable retention on a storage unit.** Go to Storage > Storage Units, select the disk pool backing your backups, and set the retention lock period in the properties panel. Any image written after that change inherits the lock and cannot be shortened from the console.

**Check whether a recent backup looks anomalous.** Open the Anomaly Detection report under Reports > Backup Anomalies and review jobs flagged for size or file-count deviation. Drill into a flagged job to compare its metrics against the client's baseline before deciding whether to investigate the host.

## FAQ

### Can NetBackup 11 manage backups for clients that are not Windows machines?

Yes. The Windows console acts as the management host, but policies can target Linux, Unix, VMware, Hyper-V, and cloud object stores as long as the appropriate client software or integration is installed on those endpoints.

### Does the immutable storage feature work with third-party disk arrays?

It works with any storage target that NetBackup 11 supports as a disk pool, including deduplication appliances and object storage with S3 compatibility, provided the target honors the retention lock API the platform uses.

### How does anomaly detection decide which jobs to flag?

It builds a per-client baseline from historical job metadata such as bytes written, file count, and compression ratio, then flags runs that deviate beyond a configurable threshold. You tune the sensitivity per policy rather than globally.

### What happens to running jobs if the primary server goes offline?

Media servers continue to write in-flight jobs to their local storage units and queue catalog updates until the primary server returns. Jobs that depend on the primary server for scheduling will hold until it is reachable again.

## Notes

Veritas, NetBackup, and the Veritas logo are trademarks or registered trademarks of Veritas Technologies LLC in the United States and other countries. Windows is a trademark of Microsoft Corporation. This page is informational and is not affiliated with or endorsed by Veritas Technologies.