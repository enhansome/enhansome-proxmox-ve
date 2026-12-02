# Awesome Proxmox VE with stars

<div align="center">

![Proxmox VE Banner](https://www.proxmox.com/images/proxmox/Proxmox-logo-800.png)

  <h3>The Ultimate Collection of Proxmox VE Resources</h3>

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg?style=flat-square)](http://creativecommons.org/publicdomain/zero/1.0/)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat-square\&logo=github)](https://github.com/Corsinvest/awesome-proxmox-ve/issues)
[![Stars](https://img.shields.io/github/stars/Corsinvest/awesome-proxmox-ve?style=flat-square\&logo=github)](https://github.com/Corsinvest/awesome-proxmox-ve)
[![Forks](https://img.shields.io/github/forks/Corsinvest/awesome-proxmox-ve?style=flat-square\&logo=github)](https://github.com/Corsinvest/awesome-proxmox-ve/fork)

  <p><em>A comprehensive collection of <strong>excellent</strong> <a href="https://pve.proxmox.com">Proxmox VE</a> resources including documentation, tools, tutorials, and community contributions.</em></p>
</div>

***

## Contents

* [Proxmox VE](#proxmox-ve)
* [Management](#management)
* [CV4PVE Suite](#cv4pve-suite)
* [VPS Control Panels](#vps-control-panels)
* [VDI](#vdi)
* [Monitoring](#monitoring)
* [Backup Tools](#backup-tools)
* [Storage](#storage)
* [Networking](#networking)
* [Inventory](#inventory)
* [AI](#ai)
* [API & SDKs](#api--sdks)
* [Infrastructure as Code](#infrastructure-as-code)
* [Kubernetes](#kubernetes)
* [Cluster & Autoscaling](#cluster--autoscaling)
* [Other Tools](#other-tools)
* [Migration](#migration)
* [Tutorials, Blogs & Video](#tutorials-blogs--video)
* [Training](#training)
* [Templates & Marketplace](#templates--marketplace)
* [Security Tools & Best Practices](#security-tools--best-practices)
* [Community, Forum & Social](#community-forum--social)
* [Utilities & Scripts](#utilities--scripts)
* [Benchmark & Comparisons](#benchmark--comparisons)
* [YouTube Channels](#youtube-channels)
* [Mobile Apps](#mobile-apps)
* [Desktop Apps](#desktop-apps)
* [Smart Home](#smart-home)
* [Documentation](#documentation)
* [Contributing](#contributing)
* [License](#license)

***

## Proxmox VE

* [PXvirt](https://github.com/jiangcuo/pxvirt) ⭐ 1,801 | 🐛 44 | 🌐 Shell | 📅 2026-11-10 - Fork of Proxmox VE for ARM and LoongArch architectures.
* [Proxmox on NixOS](https://github.com/SaumonNet/proxmox-nixos) ⭐ 1,436 | 🐛 35 | 🌐 Nix | 📅 2026-11-30 - Unofficial port of the Proxmox VE hypervisor to NixOS.
* [Proxmox Virtual Environment](https://proxmox.com/en/products/proxmox-virtual-environment/overview)\
  Complete, open-source server management platform for enterprise virtualization.\
  \[[Download ISO](https://proxmox.com/en/downloads/proxmox-virtual-environment/iso)] • \[[Install Docs](https://pve.proxmox.com/pve-docs/chapter-pve-installation.html)] • \[[Forum](https://forum.proxmox.com/)]

***

## Management

* [CV4PVE-ADMIN (Web UI)](https://corsinvest.it/en/cv4pve/admin/)
  Powerful and easy-to-use web administration interface for monitoring/manage multiple Proxmox VE clusters from a single portal.
  [GitHub](https://github.com/Corsinvest/cv4pve-admin) ⭐ 414 | 🐛 3 | 🌐 C# | 📅 2026-12-02
* [PVMSS](https://github.com/julienhmmt/pvmss) ⭐ 73 | 🐛 0 | 🌐 Go | 📅 2026-11-29 - Lightweight self-service web portal that lets users create and manage VMs without access to the Proxmox VE web UI.
* [Nodvard Deck](https://github.com/nodvard/deck) ⭐ 21 | 🐛 7 | 🌐 Python | 📅 2026-11-29 - Self-hosted dashboard for servers, Proxmox VE guests, Docker stacks and Proxmox backups over SSH and the Proxmox API; source viewable (PolyForm Noncommercial), free for personal use, interface in German.
* [ferrum](https://github.com/anand34577/ferrum) ⭐ 15 | 🐛 1 | 🌐 TypeScript | 📅 2026-10-13 - Fleet dashboard for Proxmox VE clusters and standalone nodes with live inventory, backups, HA, firewall and alerting.
* [P3Portal](https://github.com/P3Portal-org/p3portal) ⭐ 7 | 🐛 0 | 🌐 JavaScript | 📅 2026-07-22
  Web portal to manage Proxmox VE: cluster dashboard, Ansible/Packer automation, networking/SDN/firewall, VM/LXC lifecycle and fine-grained RBAC. Core is AGPLv3; an optional Plus edition adds declarative Stacks (OpenTofu), pools & quotas, 4-eyes approval and visual editors.
* [Proxion](https://github.com/C2Tech-sys/proxion) ⭐ 4 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-23 - Open-source web console for managing Proxmox VE nodes, VMs and containers.
* [Hosbah](https://github.com/fadymondy/hosbah) ⭐ 1 | 🐛 11 | 🌐 Go | 📅 2026-11-27 - Open-source (AGPL-3.0) server management and app hosting that can create VMs and LXC containers on Proxmox VE, install an agent on them and deploy apps with zero downtime.
* [MultiPortal](https://multiportal.io/)
* [Convoy](https://convoypanel.com/)
* [PegaProx](https://pegaprox.com/) - Datacenter management UI with unified multi-cluster control, intelligent load balancing and seamless cross-cluster migrations.
* [ProxCenter](https://www.proxcenter.io/) - Modern web interface for multi-cluster management, cross-hypervisor migration and workload balancing from a single pane of glass.
* [Proxmox Datacenter Manager](https://www.proxmox.com/en/downloads/proxmox-datacenter-manager)
* [AtlasPVE](https://atlaspve.com) - Safe operations layer that runs on the Proxmox VE host and works offline: live map of VMs and storage, updates sorted by impact, snapshot before every change and one-click rollback. Free Update Plan and live demo available.
* [Tainer](https://tainer.sh) - Management platform for Proxmox VE.

***

## CV4PVE Suite

**Advanced official Corsinvest tools for integrated multi-platform Proxmox VE management.**

* [**CV4PVE-AUTOSNAP**](https://github.com/Corsinvest/cv4pve-autosnap) ⭐ 570 | 🐛 4 | 🌐 C# | 📅 2026-11-14
  Automatic snapshot tool for Proxmox VE VMs and containers with retention policies.
* [**CV4PVE-ADMIN**](https://github.com/Corsinvest/cv4pve-admin) ⭐ 414 | 🐛 3 | 🌐 C# | 📅 2026-12-02
  Web management platform for Proxmox VE clusters: like vCenter but for Proxmox.
* [**CV4PVE-PEPPER**](https://github.com/Corsinvest/cv4pve-pepper) ⭐ 152 | 🐛 2 | 🌐 C# | 📅 2026-11-14
  Open a Proxmox VE SPICE or VNC console from the command line.
* [**CV4PVE-VDI**](https://github.com/Corsinvest/cv4pve-vdi) ⭐ 137 | 🐛 4 | 🌐 C# | 📅 2026-12-02
  Desktop VDI client for Proxmox VE: SPICE, VNC, RDP and SSH console launchers.
* [**CV4PVE-BOTGRAM**](https://github.com/Corsinvest/cv4pve-botgram) ⭐ 96 | 🐛 1 | 🌐 C# | 📅 2026-11-14
  Telegram bot to manage and monitor Proxmox VE from your mobile.
* [**CV4PVE-API-POWERSHELL**](https://github.com/Corsinvest/cv4pve-api-powershell) ⭐ 95 | 🐛 1 | 🌐 PowerShell | 📅 2026-11-14\
  Official PowerShell module and CmdLets for managing Proxmox VE from Windows, Azure DevOps, etc.
* [**CV4PVE-CLI**](https://github.com/Corsinvest/cv4pve-cli) ⭐ 88 | 🐛 1 | 🌐 C# | 📅 2026-11-14
  kubectl-style remote CLI for Proxmox VE with multi-cluster support and shell completion.
* [**CV4PVE-BARC**](https://github.com/Corsinvest/cv4pve-barc) ⭐ 88 | 🐛 24 | 🌐 Shell | 📅 2023-08-04
  Incremental backup and restore for Ceph RBD images on Proxmox VE.
* [**CV4PVE-API**](https://github.com/Corsinvest/cv4pve-api-dotnet) ⭐ 85 | 🐛 1 | 🌐 C# | 📅 2026-12-02\
  Official Corsinvest API client to integrate, develop and customize Proxmox in .NET/C# ([NuGet](https://www.nuget.org/packages/Corsinvest.ProxmoxVE.Api/)).
* [**CV4PVE-API-PHP**](https://github.com/Corsinvest/cv4pve-api-php) ⭐ 84 | 🐛 2 | 🌐 PHP | 📅 2026-11-14\
  Official PHP API client and library for automating Proxmox in PHP/Composer environments.
* [**CV4PVE-API-JAVA**](https://github.com/Corsinvest/cv4pve-api-java) ⭐ 81 | 🐛 1 | 🌐 Java | 📅 2026-11-14\
  Official Java API client.
* [**CV4PVE-METRICS-GRAFANA**](https://github.com/Corsinvest/cv4pve-metrics-grafana) ⭐ 70 | 🐛 1 | 🌐 HTML | 📅 2021-12-06
  Grafana + InfluxDB + Telegraf monitoring stack for Proxmox VE.
* [**CV4PVE-REPORT**](https://github.com/Corsinvest/cv4pve-report) ⭐ 68 | 🐛 2 | 🌐 C# | 📅 2026-11-14
  Export Proxmox VE infrastructure to a navigable Excel, HTML or JSON report: like RVTools for Proxmox.
* [**CV4PVE-DIAG**](https://github.com/Corsinvest/cv4pve-diag) ⭐ 57 | 🐛 2 | 🌐 C# | 📅 2026-12-02
  Diagnostic and health-check tool for Proxmox VE clusters.
* [**CV4PVE-API-JAVASCRIPT**](https://github.com/Corsinvest/cv4pve-api-javascript) ⭐ 49 | 🐛 1 | 🌐 JavaScript | 📅 2026-11-14\
  Official JavaScript client for Node.js and frontend (automation, webapps).
* [**CV4PVE-METRICS-EXPORTER**](https://github.com/Corsinvest/cv4pve-metrics-exporter) ⭐ 31 | 🐛 1 | 🌐 C# | 📅 2026-11-14
  Prometheus metrics exporter for Proxmox VE nodes, VMs, containers and storage.
* [**CV4PVE-NODE-PROTECT**](https://github.com/Corsinvest/cv4pve-node-protect) ⭐ 20 | 🐛 1 | 🌐 C# | 📅 2026-11-14
  Backup and restore Proxmox VE node configuration files via SSH.

**Related online suite:**

* [corsinvest.it/en/cv4pve](https://corsinvest.it/en/cv4pve/)\
  Official Corsinvest page of the cv4pve suite.

***

## VPS Control Panels

* [Proxmox VE VPS For WHMCS](https://www.modulesgarden.com/products/whmcs/proxmox-ve-vps)
* [SolusVM](https://solusvm.com/)
* [Virtualizor](https://www.virtualizor.com/) \[[Docs](https://www.virtualizor.com/docs/)]
* [NodeRings](https://noderings.com) - SaaS control plane and VPS marketplace for providers running Proxmox VE (also VirtFusion and SolusVM 2).

***

## VDI

* [PVE-VDIClient](https://github.com/joshpatten/PVE-VDIClient) ⭐ 1,104 | 🐛 44 | 🌐 Python | 📅 2026-04-10 - Lightweight VDI kiosk client for launching Proxmox VE VM consoles.
* [OpenUDS](https://github.com/VirtualCable/openuds) ⭐ 225 | 🐛 1 | 📅 2026-12-01 - Open-source multiplatform VDI connection broker with Proxmox VE support.
* [CV4PVE-VDI](https://github.com/Corsinvest/cv4pve-vdi) ⭐ 137 | 🐛 4 | 🌐 C# | 📅 2026-12-02 - Official Corsinvest desktop VDI client for Proxmox VE with SPICE, VNC, RDP and SSH console launchers.
* [Kasm Workspaces](https://www.kasmweb.com/) - Streaming containerized desktops and apps with Proxmox VE as an autoscale provider.

***

## Monitoring

* [Pulse](https://github.com/rcourtman/Pulse) ⭐ 7,273 | 🐛 113 | 🌐 Go | 📅 2026-12-02 - Real-time monitoring for Proxmox VE and PBS with guest, storage and backup visibility, alerting, and a multi-client mode for providers.
* [Prometheus Proxmox VE Exporter](https://github.com/prometheus-pve/prometheus-pve-exporter) ⭐ 1,496 | 🐛 33 | 🌐 Python | 📅 2026-12-02
* [PVE-UPS](https://github.com/ffind-dev/pve-ups) ⭐ 387 | 🐛 11 | 🌐 Python | 📅 2026-11-03 - UPS shutdown appliance for Proxmox VE with a web wizard, an alternative to NUT.
* [check\_pve](https://github.com/nbuchwitz/check_pve) ⭐ 137 | 🐛 11 | 🌐 Python | 📅 2026-11-11 - Icinga/Nagios plugin to monitor Proxmox VE nodes, VMs, storage and cluster health.
* [pbs-exporter](https://github.com/natrontech/pbs-exporter) ⭐ 71 | 🐛 10 | 🌐 Go | 📅 2026-12-01 - Prometheus exporter for Proxmox Backup Server.
* [cv4pve-metrics-exporter](https://github.com/Corsinvest/cv4pve-metrics-exporter) ⭐ 31 | 🐛 1 | 🌐 C# | 📅 2026-11-14 - Prometheus metrics exporter for Proxmox VE nodes, VMs, containers and storage.
* [Proxmox Atlas](https://github.com/Losstarot85/proxmox-atlas) ⭐ 18 | 🐛 1 | 🌐 JavaScript | 📅 2026-11-04 - Real-time multi-cluster monitoring dashboard for Proxmox VE infrastructure
* [pve-metrics-exporter](https://github.com/drumandbytes/pve-metrics-exporter) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-11-27 - Prometheus and Glance exporter for Proxmox VE: node, VM and LXC resource usage plus CPU/GPU/NVMe temperatures from lm-sensors.
* [CheckMK](https://checkmk.com/blog/proxmox-monitoring)
* [LPAR2RRD](https://lpar2rrd.com/Proxmox-monitoring.php)
* [Netdata](https://www.netdata.cloud/integrations/data-collection/containers-and-vms/proxmox-ve/)
* [PandoraFMS](https://pandorafms.com/blog/proxmox-ve-monitoring/)
* [VictoriaMetrics](https://victoriametrics.com/blog/proxmox-monitoring-with-dbaas/)
* [Zabbix](https://www.zabbix.com/de/integrations/proxmox)
* [Fivenines](https://fivenines.io/features/proxmox-monitoring) - Hosted monitoring for Proxmox VE clusters, QEMU VMs and LXC containers, with an open-source agent.
* [Datadog](https://docs.datadoghq.com/integrations/proxmox/) - Datadog integration for monitoring Proxmox VE.
* [Grafana: Proxmox via Prometheus](https://grafana.com/grafana/dashboards/10347-proxmox-via-prometheus/) - Grafana dashboard for the Prometheus Proxmox VE exporter.
* [ManageEngine OpManager](https://www.manageengine.com/network-monitoring/proxmox-monitoring.html) - Proxmox monitoring with the OpManager network and infrastructure monitoring platform.
* [XorMon](https://xormon.com/server/monitoring/Proxmox/Proxmox-monitoring.php) - Performance monitoring for Proxmox VE alongside servers, storage, databases and cloud.
* [SMSTunnel](https://smstunnel.io/integrations/proxmox/) - Text alerts for failed PVE and PBS backups from your own Android phone, through a hosted service.

***

## Backup Tools

* [ProxSave](https://github.com/tis24dev/proxsave) ⭐ 585 | 🐛 3 | 🌐 Go | 📅 2026-12-01 - Backup and restore of Proxmox PBS & PVE system files: save your entire environment and restore it at any time. \[[Site](https://proxsave.dev/)]
* [proxmox-backup-arm64](https://github.com/wofferl/proxmox-backup-arm64) ⭐ 438 | 🐛 0 | 🌐 Shell | 📅 2026-12-01 - Build scripts for Proxmox Backup Server on arm64.
* [Joulenap](https://github.com/Joulenap/joulenap) ⭐ 142 | 🐛 4 | 🌐 Python | 📅 2026-11-19 - Web UI and scheduler for backups to a Proxmox Backup Server that stays powered off: wakes it, runs the backups, prunes, garbage-collects and shuts it down. Any number of PVE hosts and PBS, PBS to PBS sync, notifications.
* [PBS\_Chunk\_Checker](https://github.com/VoltKraft/PBS_Chunk_Checker) ⭐ 46 | 🐛 0 | 🌐 Python | 📅 2026-11-26
* [BackupZit](https://github.com/Max-Zit/backupzit) ⭐ 35 | 🐛 5 | 🌐 HTML | 📅 2026-12-02 - Open-source (AGPLv3) backup server for Proxmox VE 7, 8 and 9 VMs and containers, also VMware, Hyper-V and physical machines: changed-block backups, instant recovery, boot tests and off-site copies. \[[Site](https://backupzit.com/)] \[[Guide](https://backupzit.com/guides/proxmox-vm-backup/)]
* [ProxSnap](https://github.com/gyptazy/ProxSnap) ⭐ 23 | 🐛 0 | 🌐 Rust | 📅 2026-01-22 - Lightweight CLI tool for auditing and cleaning up snapshots across Proxmox VE clusters.
* [pve-bindsnap](https://github.com/bitranox/pve-bindsnap) ⭐ 9 | 🐛 0 | 🌐 Perl | 📅 2026-11-28
  * Snapshot LXC containers that have bind/device mounts, which stock Proxmox greys out. Can also exclude specific volumes from a snapshot. Works with the GUI, API, pct and cv4pve-autosnap.
* [pbs-autobackup](https://github.com/ferr079/pbs-autobackup) ⭐ 0 | 🐛 0 | 🌐 Shell | 📅 2026-10-30 - Unattended backup cycle for a Proxmox Backup Server that stays powered off: Wake-on-LAN, enable the storage, vzdump every node, prune, garbage-collect, then shut the host back down.
* [BACKUP EAGLE](https://www.backup-eagle.com/product/proxmox)
* [Bacula Enterprise](https://www.baculasystems.com/corporate-data-backup-software-solutions/bacula-enterprise-data-backup-software/features/)
* [BDRSuite](https://www.bdrsuite.com/proxmox-backup/) \[[Docs](https://www.bdrsuite.com/technical-documents/)] \[[Download](https://www.bdrsuite.com/vembu-bdr-suite-download/)]
* [Catalogic DPX](https://www.catalogicsoftware.com/portfolio/proxmox/)
* [Commvault Backup\&Recovery](https://www.commvault.com/use-cases/backup-and-recovery) \[[Docs](https://documentation.commvault.com/v11/software/backups_for_proxmox_vms.html)]
* [NAKIVO Backup & Replication](https://www.nakivo.com/proxmox-backup/) \[[Trial](https://www.nakivo.com/resources/download/trial-download/)] \[[Docs](https://helpcenter.nakivo.com/User-Guide/Content/Home.htm)]
* [Proxmox Backup Server](https://proxmox.com/en/products/proxmox-backup-server/overview) \[[Download](https://proxmox.com/en/downloads/proxmox-backup-server)] \[[Docs](https://pbs.proxmox.com/docs/installation.html)]
* [SEP sesam](https://www.sep.de/solutions/proxmox-hypervisor/)
* [Storware Backup\&Recovery](https://storware.eu/solutions/virtual-machine-backup-and-recovery/proxmox-ve-backup-and-recovery/)
* [Veeam Backup for Proxmox](https://www.veeam.com/blog/veeam-backup-for-proxmox.html)
* [Vinchin Backup & Recovery](https://www.vinchin.com/proxmox-backup.html) \[[Trial](https://www.vinchin.com/vinchin-software-documentation-downloads.html)] \[[Docs](https://helpcenter.vinchin.com/)]
* [Cloud-PBS](https://cloud-pbs.com/) - Hosted Proxmox Backup Server in the cloud for Proxmox VE backups.
* [Proxmox Backup Client](https://pbs.proxmox.com/docs/backup-client.html) - Official command-line client for Proxmox Backup Server.
* [Rubrik](https://www.rubrik.com/solutions/proxmox-ve) - Data protection for Proxmox VE workloads.

***

## Storage

* [TrueNAS Proxmox VE Storage Plugin](https://github.com/truenas/truenas-proxmox-plugin) ⭐ 468 | 🐛 22 | 🌐 Perl | 📅 2026-12-02
* [ANAS](https://github.com/ccebelenski/anas) ⭐ 231 | 🐛 8 | 🌐 TypeScript | 📅 2026-11-17 - Storage management inside the Proxmox VE web UI: ZFS and hybrid RAID pools, SMB/NFS shares, iSCSI target, snapshots and replication.
* [Proxmox VE Plugin for Pure Storage as Multipath iSCSI Source](https://github.com/kolesa-team/pve-purestorage-plugin) ⭐ 44 | 🐛 11 | 🌐 Perl | 📅 2026-12-01
* [SharedLVM](https://github.com/delltech1/proxmox-sharedlvmthin) ⭐ 15 | 🐛 3 | 🌐 Python | 📅 2026-11-07 - Snapshot-capable shared FC/iSCSI SAN storage for Proxmox VE 9 clusters on top of an existing shared LVM volume group.
* [Proxmox VE Plugin for HPE Nimble Storage (iSCSI)](https://github.com/brngates98/pve-nimble-plugin) ⭐ 10 | 🐛 0 | 🌐 Perl | 📅 2026-11-26 - Integration of HPE Nimble Storage arrays with Proxmox VE over iSCSI, using the Nimble REST API to create and manage volumes.
* [Snapbridge](https://github.com/abdoufermat5/snapbridge) ⭐ 0 | 🐛 1 | 🌐 Rust | 📅 2026-04-16 - Rust CLI for managing Proxmox snapshots on NetApp ONTAP-backed storage (for both NAS and SAN).
* [Dell PowerStore: Deploying Proxmox Virtual Environment](https://infohub.delltechnologies.com/en-us/t/dell-powerstore-deploying-proxmox-virtual-environment-white-paper/)
* [Setting Up Highly Available Storage for Proxmox Using LINSTOR](https://linbit.com/blog/setting-up-highly-available-storage-for-proxmox-using-linstor-the-linbit-gui/)
* [Netapp: Proxmox VE with ONTAP](https://docs.netapp.com/us-en/netapp-solutions/proxmox/proxmox-ontap.html)
* [StorPool](https://storpool.com/proxmox-virtual-environment) - High-performance distributed storage platform with native Proxmox VE integration.
* [Everpure](https://support.everpuredata.com/access?dita:id=m_proxmox) - Storage technology integrations for Proxmox VE.

***

## Networking

* [tailmox](https://github.com/willjasen/tailmox) ⭐ 235 | 🐛 8 | 🌐 Shell | 📅 2026-12-02 - Cluster Proxmox VE nodes over Tailscale.
* [NSL.SH](https://github.com/Yundera/mesh-router-root) ⭐ 57 | 🐛 0 | 📅 2026-12-01 - Free, open-source domain routing that gives self-hosted services an HTTPS subdomain without port forwarding.
* [NetBird on Proxmox VE](https://docs.netbird.io/get-started/install/proxmox-ve) - Install guide for the NetBird open-source zero trust networking platform on Proxmox VE.
* [Tailscale](https://tailscale.com/docs/integrations/proxmox) - Guide to running Tailscale on Proxmox VE hosts.

***

## Inventory

* [netbox-proxbox](https://github.com/emersonfelipesp/netbox-proxbox) ⭐ 618 | 🐛 0 | 🌐 Python | 📅 2026-12-02 - NetBox plugin to sync and inventory Proxmox VE clusters, nodes and VMs.
* [Netbox-SSOT](https://github.com/bl4ko/netbox-ssot) ⭐ 79 | 🐛 24 | 🌐 Go | 📅 2026-12-01 - Microservice that syncs objects from multiple sources, Proxmox VE included, into NetBox.
* [Homedex](https://github.com/HarshShah0203/homedex) ⭐ 72 | 🐛 9 | 🌐 Go | 📅 2026-10-29 - Read-only homelab inventory that lists Proxmox VE nodes, VMs and LXC containers with a PVEAuditor token and links them to Docker services, reverse proxy routes and certificate expiry.
* [CV4PVE-REPORT](https://github.com/Corsinvest/cv4pve-report) ⭐ 68 | 🐛 2 | 🌐 C# | 📅 2026-11-14 - Export Proxmox VE infrastructure to a navigable Excel, HTML or JSON report: like RVTools for Proxmox.
* [Proxmox Report Generator](https://github.com/AungThuMyint/ProxmoxReportGenerator) ⭐ 12 | 🐛 0 | 🌐 Python | 📅 2026-06-11 - Generate infrastructure reports for Proxmox VE clusters.
* [iTop CMDB: Data collector for Proxmox](https://www.itophub.io/wiki/page?id=extensions%3Acombodo-proxmox-data-collector) - Combodo data collector to import Proxmox VE assets into the iTop CMDB.
* [netbox Enterprise Proxmox VE Integration](https://netboxlabs.com/docs/integrations/platform-integrations/proxmox-ve/) - Official NetBox Labs integration to inventory Proxmox VE infrastructure.
* [Proxmox Virtual Environment CMDB importer](https://versio.io/en/import-proxmox-cmdb-configuration-item.html) - Import Proxmox VE configuration items into the Versio.io CMDB.

***

## AI

* [ProxmoxMCP-Plus](https://github.com/RekklesNA/ProxmoxMCP-Plus) ⭐ 683 | 🐛 2 | 🌐 Python | 📅 2026-12-02 - Enhanced Proxmox MCP server with advanced virtualization management and full OpenAPI integration.
* [ProxmoxMCP](https://github.com/canvrno/ProxmoxMCP) ⭐ 299 | 🐛 17 | 🌐 Python | 📅 2025-02-19 - MCP server for Proxmox VE management, enabling AI assistants to control VMs, containers, and cluster resources.
* [Proximo](https://github.com/john-broadway/proximo) ⭐ 98 | 🐛 3 | 🌐 Python | 📅 2026-11-29 - AI-driven natural-language assistant for managing Proxmox VE.
* [mcp-proxmox](https://github.com/antonio-mello-ai/mcp-proxmox) ⭐ 19 | 🐛 6 | 🌐 Python | 📅 2026-11-12 - MCP server for managing Proxmox VE clusters through AI assistants.
* [Proxmox Controller](https://github.com/themechanic-dev/claude-proxmox-controller) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-12-02 - Desktop app for Windows and Linux with a built-in MCP server: Claude manages guests, backups, consoles and files through per-host permission switches and approval windows.

***

## API & SDKs

### Community Maintained

#### Python

* [Proxmoxia (Wrapper)](https://github.com/baseblack/Proxmoxia) ⭐ 76 | 🐛 1 | 🌐 Python | 📅 2013-06-02
* [proxmox-utils (Console Client)](https://github.com/sitrox/proxmox-utils) ⚠️ Archived
* [pmxc (Console Client)](https://github.com/jochumdev/pmxc) ⭐ 21 | 🐛 0 | 🌐 Python | 📅 2021-08-18
* [proxmox-sdk](https://github.com/emersonfelipesp/proxmox-sdk) ⭐ 9 | 🐛 1 | 🌐 Python | 📅 2026-11-27
* [proxmoxer](https://pypi.python.org/pypi/proxmoxer)

#### PowerShell

* [cv4pve-api-powershell](https://github.com/Corsinvest/cv4pve-api-powershell) ⭐ 95 | 🐛 1 | 🌐 PowerShell | 📅 2026-11-14

#### Ruby

* [nledez/proxmox](https://github.com/nledez/proxmox) ⭐ 38 | 🐛 8 | 🌐 Ruby | 📅 2019-03-21

#### NodeJS

* [cv4pve-api-javascript](https://github.com/Corsinvest/cv4pve-api-javascript) ⭐ 49 | 🐛 1 | 🌐 JavaScript | 📅 2026-11-14
* [npm:proxmox](https://www.npmjs.com/package/proxmox)

#### C\#

* [cv4pve-api-dotnet](https://github.com/Corsinvest/cv4pve-api-dotnet) ⭐ 85 | 🐛 1 | 🌐 C# | 📅 2026-12-02
* [ProxmoxSharp](https://github.com/ionelanton/ProxmoxSharp) ⭐ 11 | 🐛 0 | 🌐 C# | 📅 2016-12-16

#### PHP

* [ProxmoxVE](https://github.com/ZzAntares/ProxmoxVE) ⭐ 179 | 🐛 10 | 🌐 PHP | 📅 2023-02-02
* [pve2-api-php-client](https://github.com/CpuID/pve2-api-php-client) ⭐ 96 | 🐛 9 | 🌐 PHP | 📅 2024-06-24
* [cv4pve-api-php](https://github.com/Corsinvest/cv4pve-api-php) ⭐ 84 | 🐛 2 | 🌐 PHP | 📅 2026-11-14
* [MrKampf/proxmoxVE](https://github.com/MrKampf/proxmoxVE) ⭐ 60 | 🐛 7 | 🌐 PHP | 📅 2026-08-04
* [pve-cli-utils](https://github.com/aheahe/pve-cli-utils) ⭐ 10 | 🐛 0 | 🌐 PHP | 📅 2021-01-31

#### Java

* [cv4pve-api-java](https://github.com/Corsinvest/cv4pve-api-java) ⭐ 81 | 🐛 1 | 🌐 Java | 📅 2026-11-14
* [pve2-api-java](https://github.com/Elbandi/pve2-api-java) ⭐ 25 | 🐛 2 | 🌐 Java | 📅 2012-05-23

#### Perl

* [Net-Proxmox-VE (CPAN)](http://search.cpan.org/~djzort/Net-Proxmox-VE-0.006/)
* [pve-apiclient (official)](https://git.proxmox.com/?p=pve-apiclient.git;a=summary)

#### Go

* [proxmox-api-go](https://github.com/Telmate/proxmox-api-go) ⭐ 493 | 🐛 58 | 🌐 Go | 📅 2026-11-11
* [go-proxmox](https://github.com/luthermonson/go-proxmox) ⭐ 293 | 🐛 5 | 🌐 Go | 📅 2026-11-28

***

## Infrastructure as Code

* [terraform-provider-proxmox (Telmate)](https://github.com/Telmate/terraform-provider-proxmox) ⭐ 2,970 | 🐛 133 | 🌐 Go | 📅 2026-11-23
* [Terraform Provider for Proxmox](https://github.com/bpg/terraform-provider-proxmox) ⭐ 2,338 | 🐛 81 | 🌐 Go | 📅 2026-12-02
* [Ansible Role - Proxmox](https://github.com/lae/ansible-role-proxmox) ⭐ 698 | 🐛 22 | 🌐 Python | 📅 2026-07-13 - Ansible role that installs Proxmox VE on Debian hosts and builds the cluster.
* [Proxmox-GitOps](https://github.com/stevius10/Proxmox-GitOps) ⭐ 645 | 🐛 3 | 🌐 Ruby | 📅 2026-12-02 - GitOps workflow to manage Proxmox VE infrastructure declaratively.
* [Pulumi Proxmox VE](https://github.com/muhlba91/pulumi-proxmoxve) ⭐ 231 | 🐛 24 | 🌐 Go | 📅 2026-12-02 - Pulumi provider for creating and managing Proxmox VE resources.
* [Ansible Collection - community.proxmox](https://github.com/ansible-collections/community.proxmox) ⭐ 148 | 🐛 92 | 🌐 Python | 📅 2026-11-28
* [foreman\_fog\_proxmox](https://github.com/theforeman/foreman_fog_proxmox) ⭐ 115 | 🐛 64 | 🌐 Ruby | 📅 2026-11-30 - Foreman plugin that adds Proxmox VE as a compute resource.
* [Rackplinth Lite](https://github.com/nickolss/rackplinth-lite) ⭐ 0 | 🐛 0 | 🌐 HCL | 📅 2026-11-20 - Script that builds a checksum-verified Debian cloud-init template, plus a Terraform/OpenTofu module that creates VMs from a single map and writes an Ansible inventory.
* [Packer Plugin for Proxmox VE](https://developer.hashicorp.com/packer/integrations/hashicorp/proxmox)
* [OpenTofu Provider for Proxmox](https://search.opentofu.org/provider/bpg/proxmox/latest) - OpenTofu registry entry for the bpg Proxmox provider.

***

## Kubernetes

* [Proxmox CSI Plugin](https://github.com/sergelogvinov/proxmox-csi-plugin) ⭐ 888 | 🐛 22 | 🌐 Go | 📅 2026-12-01 - Kubernetes CSI driver that provisions persistent volumes on Proxmox VE storage.
* [TJ's Kubernetes Service](https://github.com/zimmertr/TJs-Kubernetes-Service) ⭐ 557 | 🐛 1 | 🌐 HCL | 📅 2026-12-02 - Provision highly available Kubernetes clusters on Proxmox VE with Talos and OpenTofu.
* [Cluster API Provider for Proxmox VE (CAPMOX)](https://github.com/ionos-cloud/cluster-api-provider-proxmox) ⭐ 501 | 🐛 173 | 🌐 Go | 📅 2026-11-23
* [Proxmox Cloud Controller Manager](https://github.com/sergelogvinov/proxmox-cloud-controller-manager) ⭐ 347 | 🐛 15 | 🌐 Go | 📅 2026-12-01 - Kubernetes cloud controller manager for Proxmox VE.
* [Proxmox Kubernetes Engine (PKE)](https://github.com/Caprox-eu/Proxmox-Kubernetes-Engine) ⭐ 248 | 🐛 3 | 📅 2026-11-22 - Deploy and manage highly available Kubernetes clusters directly on Proxmox VE.
* [cluster-api-provider-proxmox (k8s-proxmox)](https://github.com/k8s-proxmox/cluster-api-provider-proxmox) ⭐ 179 | 🐛 26 | 🌐 Go | 📅 2026-04-27 - Cluster API provider implementation for Proxmox VE.
* [Karpenter Provider for Proxmox](https://github.com/sergelogvinov/karpenter-provider-proxmox) ⭐ 139 | 🐛 13 | 🌐 Go | 📅 2026-12-01 - Karpenter node autoscaling provider for Proxmox VE.

***

## Cluster & Autoscaling

* [Proxmox VM Autoscale](https://github.com/fabriziosalmi/proxmox-vm-autoscale) ⭐ 310 | 🐛 1 | 🌐 Python | 📅 2026-11-24
* [LXC AutoScale](https://github.com/fabriziosalmi/proxmox-lxc-autoscale) ⭐ 264 | 🐛 15 | 🌐 Python | 📅 2026-12-01
* [ProxLB](https://github.com/credativ/ProxLB) ⭐ 178 | 🐛 15 | 🌐 Python | 📅 2026-11-17
* [ProxPatch](https://github.com/gyptazy/ProxPatch) ⭐ 125 | 🐛 9 | 🌐 Rust | 📅 2026-11-02 - Rolling patch orchestration for Proxmox VE clusters: migrates running VMs, then updates and reboots nodes one at a time.
* [ProxCLMC](https://github.com/credativ/ProxCLMC) ⭐ 38 | 🐛 1 | 🌐 Rust | 📅 2026-05-12 - Lightweight tool to determine the maximum CPU compatibility level supported across all nodes in a Proxmox VE cluster.

***

## Other Tools

* [Proxmox VE Helper-Scripts](https://github.com/community-scripts/ProxmoxVE) ⭐ 30,237 | 🐛 7 | 🌐 Shell | 📅 2026-12-02
* [OSX-PROXMOX](https://github.com/luchina-gabriel/OSX-PROXMOX) ⭐ 7,985 | 🐛 3 | 🌐 Shell | 📅 2026-10-20 - Script to install macOS on Proxmox VE 7 to 9.
* [ProxMenux](https://github.com/MacRimi/ProxMenux) ⭐ 3,368 | 🐛 38 | 🌐 Python | 📅 2026-12-02
* [PVE-mods](https://github.com/Meliox/PVE-mods) ⭐ 2,038 | 🐛 16 | 🌐 Shell | 📅 2026-12-02
* [Proxmox-Enhanced-Configuration-Utility (PECU)](https://github.com/Danilop95/Proxmox-Enhanced-Configuration-Utility) ⭐ 989 | 🐛 10 | 🌐 Shell | 📅 2026-05-17
* [OpenCore-ISO](https://github.com/LongQT-sea/OpenCore-ISO) ⭐ 895 | 🐛 2 | 🌐 C | 📅 2026-08-18 - Preconfigured OpenCore ISO image to run macOS on Proxmox VE and QEMU/KVM.
* [pvetui](https://github.com/devnullvoid/pvetui) ⭐ 770 | 🐛 6 | 🌐 Go | 📅 2026-11-30
* [intel-igpu-passthru](https://github.com/LongQT-sea/intel-igpu-passthru) ⭐ 579 | 🐛 1 | 🌐 Shell | 📅 2026-06-04 - Intel GVT-d iGPU passthrough for Proxmox VE, QEMU and KVM.
* [pve-microvm](https://github.com/rcarmo/pve-microvm) ⭐ 460 | 🐛 1 | 🌐 Shell | 📅 2026-12-02 - Run lightweight microVMs on Proxmox VE.
* [PVE Scripts Local](https://github.com/community-scripts/ProxmoxVE-Local) ⭐ 398 | 🐛 14 | 🌐 TypeScript | 📅 2026-10-05 - Local web UI to browse and run the Proxmox VE Helper-Scripts.
* [dockur/proxmox](https://github.com/dockur/proxmox) ⭐ 343 | 🐛 5 | 🌐 Shell | 📅 2026-11-26 - Proxmox VE node running inside a Docker container, for labs and CI.
* [osx-proxmox](https://github.com/lucid-fabrics/osx-proxmox-next) ⭐ 323 | 🐛 1 | 🌐 Python | 📅 2026-12-02 - One-command macOS VM automation for Proxmox 9 with TUI wizard, recovery auto-download, and AMD/Intel support.
* [pve-notebuddy](https://github.com/JangaJones/pve-notebuddy) ⭐ 212 | 🐛 8 | 🌐 JavaScript | 📅 2026-08-09 - Web UI to generate formatted Proxmox guest notes.
* [Proxmox Manager](https://github.com/TimInTech/proxmox-manager) ⭐ 98 | 🐛 1 | 🌐 Shell | 📅 2026-11-30 - CLI toolkit for common Proxmox VE administration tasks.
* [pvecontrol](https://github.com/enix/pvecontrol) ⭐ 82 | 🐛 5 | 🌐 Python | 📅 2026-12-01 - CLI to control and inspect Proxmox VE clusters.
* [lws](https://github.com/fabriziosalmi/lws) ⭐ 75 | 🐛 2 | 🌐 Python | 📅 2026-11-29 - Unified CLI for Proxmox, LXC, and Docker.
* [proxtagger](https://github.com/Reginleif86/proxtagger) ⭐ 51 | 🐛 1 | 🌐 Python | 📅 2026-05-12
* [valheim-proxmox](https://github.com/PawelSzymanski89/valheim-proxmox) ⭐ 16 | 🐛 0 | 🌐 Python | 📅 2026-11-29 - One-command Valheim dedicated server in an LXC, with a web panel for players, bans, worlds, backups and mods.
* [proxmox-guestos-customization](https://github.com/RobertLukan/proxmox-guestos-customization) ⭐ 3 | 🐛 10 | 🌐 Python | 📅 2026-11-15 - Clone and customize Windows templates on Proxmox VE (hostname, network, domain join) through the QEMU guest agent.
* [ProxDeploy](https://github.com/NordicsSys/proxdeploy) ⭐ 2 | 🐛 0 | 🌐 Python | 📅 2026-10-20 - Production-ready Python CLI to deploy, list, and destroy KVM guests from YAML templates, with cloud-init, SSH provisioning, dry-run, and API retry resilience.
* [proxmox-igpu-passthrough](https://github.com/ogabelopes/proxmox-igpu-passthrough) ⭐ 1 | 🐛 3 | 🌐 Shell | 📅 2026-11-18 - AMD Radeon 680M/780M (Ryzen 6000/7000) iGPU passthrough to Windows 11 on Proxmox VE, with a read-only setup checker.
* [Proxmox VM Capacity Planner](https://techfuelhq.com/tools/proxmox-capacity-planner/) - Browser calculator to size KVM VM and LXC counts from host RAM, CPU cores, vCPU overcommit, and ZFS ARC reserve.
* [MemoryLimit](https://memorylimit.dev/proxmox/) - Browser calculator that sets a VM's memory and ballooning minimum from the guest's observed usage, with the method and sources documented.

***

## Migration

* [proxmove](https://github.com/ossobv/proxmove) ⭐ 294 | 🐛 17 | 🌐 Python | 📅 2026-04-21 - Migrate VMs between different Proxmox VE clusters with minimal downtime.
* [machine-to-proxmox-lxc-ct-converter](https://github.com/my5t3ry/machine-to-proxmox-lxc-ct-converter) ⭐ 154 | 🐛 4 | 🌐 Shell | 📅 2025-06-05 - Convert any GNU/Linux machine into a Proxmox LXC container.
* [ProxMigrate](https://github.com/AthenaNetworks/ProxMigrate) ⭐ 57 | 🐛 0 | 🌐 Go | 📅 2026-08-16
* [Migrate to Proxmox VE](https://pve.proxmox.com/wiki/Migrate_to_Proxmox_VE) - Official wiki page on migrating VMs from other hypervisors, with the ESXi import wizard.
* [Move from VMware to Proxmox](https://ditchly.co/migrate/vmware-to-proxmox) - Step-by-step guide to import VMs from ESXi 6.5 to 8.0, with notes on vSAN, encrypted disks and Windows boot disks. Written by the Ditchly team.
* [EnvMap](https://envmap.tech/vmware-to-proxmox/) - Open-source, self-hosted control plane that moves VMs from VMware ESXi to Proxmox VE in one click, including running Linux VMs without shutting them down (preview, proven in a lab).

***

## Tutorials, Blogs & Video

* [ServeTheHome - Proxmox VE Tutorials](https://www.servethehome.com/tag/proxmox-ve/)
* [Techno Tim - Proxmox Guides (Blog & Video)](https://technotim.live/tags/proxmox/)
* [Nick Sherlock - macOS on Proxmox](https://www.nicksherlock.com/category/proxmox/)
* [VirtualizationHowTo - Proxmox](https://www.virtualizationhowto.com/tag/proxmox-ve/)
* [The Homelab Wiki - Proxmox Section](https://wiki.homelabos.com/other/proxmox/)
* [Peira Labs - Homelab & Proxmox Guides](https://peira.dev/tags/proxmox/)

***

## Training

* [Proxmox VE Training Courses](https://www.proxmox.com/en/services/training-courses/training) - Official training courses from Proxmox Server Solutions.
* [Corsinvest Training](https://corsinvest.it/en/training/proxmox-ve/) - Proxmox VE training courses by Corsinvest.
* [Croit Academy](https://www.croit.io/academy/topics/proxmox) - Proxmox VE trainings and workshops.
* [Fast Lane](https://www.flane.de/en/courses/proxmox) - Instructor-led Proxmox courses.

***

## Templates & Marketplace

* [TrueNAS SCALE Community Catalog](https://github.com/trueforge-org/truecharts) ⭐ 1,358 | 🐛 33 | 🌐 Go Template | 📅 2026-12-02
* [LinuxServer Container Templates](https://github.com/linuxserver/docker-templates) ⭐ 41 | 🐛 0 | 📅 2026-11-23
* [TurnKey Linux Proxmox LXC Templates](https://www.turnkeylinux.org/docs/proxmox-lxc)
* [TTECK Proxmox LXC Templates & Utilities](https://tteck.github.io/Proxmox/)
* [Open Image Cloud](https://openimages.cloud) - Signed, boot-tested qcow2 cloud images with cloud-init (Debian, Ubuntu, Rocky, AlmaLinux, Fedora, FreeBSD and more), and oic-sync to keep VM templates up to date on a node.

***

## Security Tools & Best Practices

* [Darkmoon](https://github.com/ASCIT31/Dark-Moon) ⭐ 1,336 | 🐛 6 | 🌐 Python | 📅 2026-11-22 - Open source (GPL-3.0) autonomous AI penetration testing platform covering web, API, Active Directory and Kubernetes.
* [proxmox-ftagent](https://github.com/Flowtriq/proxmox-ftagent) ⭐ 0 | 🐛 0 | 🌐 Shell | 📅 2026-06-29 - One-command LXC deployment of the Flowtriq DDoS detection agent on Proxmox VE, with automatic dependency and systemd service setup.
* [Proxmox Security Best Practices (official)](https://pve.proxmox.com/wiki/Security)
* [OpenSCAP - Security audit tool](https://www.open-scap.org/)
* [Falco Security - Runtime Linux Security](https://falco.org/)
* [Official Proxmox Firewall Guide](https://pve.proxmox.com/pve-docs/pve-firewall.8.html)
* [fail2ban for Proxmox (HowToForge)](https://www.howtoforge.com/tutorial/how-to-protect-proxmox-ve-with-fail2ban-and-ufw/)
* [Proxmox VE Security Advisories](https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/) - Official list of security advisories for Proxmox VE.
* [Proxmox VE Security Reporting](https://pve.proxmox.com/wiki/Security_Reporting) - Official procedure for reporting a vulnerability to Proxmox.

***

## Community, Forum & Social

* [Official Proxmox Forum](https://forum.proxmox.com/)
* [Reddit Proxmox VE](https://www.reddit.com/r/Proxmox/)
* [Telegram Proxmox Italy](https://t.me/ProxmoxVE_Italia)
* [Discord Proxmox Global (unofficial)](https://discord.gg/WvG4Yc0)
* [Discord Proxcord (unofficial)](https://discord.gg/w9Y5UPz4FG)
* [Facebook Proxmox Group](https://www.facebook.com/groups/proxmox/)

***

## Utilities & Scripts

* [pvetools](https://github.com/ivanhao/pvetools) ⭐ 5,244 | 🐛 56 | 🌐 Shell | 📅 2024-09-23 - Script for common Proxmox VE host setup: email, Samba, NFS, ZFS memory limit, nested virtualization and PCI passthrough.
* [Proxmox Dark Theme (User script)](https://github.com/Weilbyte/PVEDiscordDark) ⭐ 2,535 | 🐛 14 | 🌐 Sass | 📅 2023-03-04
* [PVE-Tools-9](https://github.com/PVE-Tools/PVE-Tools-9) ⭐ 2,302 | 🐛 1 | 🌐 Shell | 📅 2026-11-11 - One-click maintenance script for Proxmox VE 9: VM lifecycle, host networking and firewall, GPU/PCI passthrough and system maintenance (Chinese).
* [proxmox-stuff](https://github.com/DerDanilo/proxmox-stuff) ⭐ 1,349 | 🐛 2 | 🌐 Shell | 📅 2026-11-01 - Collection of scripts and tools written for Proxmox.
* [Proxmox Updater](https://github.com/BassT23/Proxmox) ⭐ 662 | 🐛 32 | 🌐 Shell | 📅 2026-12-02 - Updater script for Proxmox VE.
* [ProxMorph](https://github.com/IT-BAER/proxmorph) ⭐ 653 | 🐛 1 | 🌐 CSS | 📅 2026-11-16 - CSS themes for Proxmox VE, PBS and PDM that plug into the native color theme selector.
* [ProxmoxScripts (CCPVE)](https://github.com/coelacant1/ProxmoxScripts) ⭐ 645 | 🐛 37 | 🌐 Shell | 📅 2026-04-29 - Scripts for management and task automation in Proxmox VE.
* [zamba-lxc-toolbox](https://github.com/bashclub/zamba-lxc-toolbox) ⭐ 452 | 🐛 22 | 🌐 Shell | 📅 2026-11-26 - Script collection to set up LXC containers on Proxmox VE with ZFS, including a Samba file server that exposes ZFS snapshots as Previous Versions.
* [proxmox-hetzner](https://github.com/ariadata/proxmox-hetzner) ⭐ 337 | 🐛 2 | 🌐 Shell | 📅 2026-09-21 - Install Proxmox VE on a Hetzner dedicated server without a KVM console.
* [proxmox\_toolbox](https://github.com/Tontonjo/proxmox_toolbox) ⭐ 320 | 🐛 0 | 🌐 Shell | 📅 2026-09-20 - Toolbox for the first configuration of Proxmox VE and Proxmox Backup Server.
* [pve-disk-shrink](https://github.com/Garfieldttt/pve-disk-shrink) ⭐ 42 | 🐛 0 | 🌐 Shell | 📅 2026-10-29 - Dialog-based offline shrinking of Proxmox VE VM disks and LXC volumes (zvol/qcow2/LVM), no live ISO or manual partitioning needed.
* [Proxmox Wake on LAN](https://github.com/Aizen-Barbaros/Proxmox-WoL) ⭐ 19 | 🐛 0 | 🌐 Shell | 📅 2023-03-24
* [Proxmox VMID Updater](https://github.com/sannier3/proxmox-vmid-updater) ⭐ 16 | 🐛 0 | 🌐 Shell | 📅 2026-06-29 - Safely renames QEMU VM and LXC container VMIDs, including configurations, storage volumes, snapshots, backups, HA and firewall resources, with transactional rollback.
* [proxmox-healthcheck](https://github.com/rollopack/proxmox-healthcheck) ⭐ 1 | 🐛 0 | 🌐 Shell | 📅 2026-11-11 Lightweight health-check utility for Proxmox VE nodes, monitoring host resources, ZFS pools, storage, and guest states. (Author self-submission)
* [homelab-scripts](https://github.com/ferr079/homelab-scripts) ⭐ 0 | 🐛 0 | 🌐 Shell | 📅 2026-10-30 - Small shell toolbox for a Proxmox homelab: cluster and container status through the API, TLS expiry checks for services behind a reverse proxy, bulk HTTP availability checks, and a Loki query wrapper.
* [proxmox-ct-deploy](https://github.com/answ-kaz/proxmox-ct-deploy) ⭐ 0 | 🐛 0 | 🌐 Shell | 📅 2026-09-27 - Deploy a Docker Compose app to an LXC container from your laptop over LAN or Tailscale: `pct push` sync, migrations after the DB is healthy, generation-managed Postgres backups, and the Cloudflare Tunnel / webhook gotchas.
* [proxmox-homelab-scripts](https://github.com/danymexi/proxmox-homelab-scripts) ⭐ 0 | 🐛 0 | 🌐 Shell | 📅 2026-10-03 - Scripts for a single-node home lab: LXC provisioning, Cloudflare Tunnel setup, an Ollama + Open WebUI stack and scheduled backups.
* [bmh-infra-scripts](https://github.com/geetmangal/bmh-infra-scripts) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-12-01 - Snapshot rotation for Proxmox VE VMs and containers by VMID or tag (keep N, skips locked guests, `qm`/`pct` or REST API), with KVM cloud-init, BGP anycast and vCenter scripts.
* [pve-zsync (ZFS backup/snapshots)](https://pve.proxmox.com/wiki/PVE-zsync)
* [ProxMox Repo Manager/No-Subscription Script](https://tteck.github.io/Proxmox/)

***

## Benchmark & Comparisons

* [ServeTheHome Proxmox Benchmarks](https://www.servethehome.com/?s=proxmox+benchmark)
* [OpenBenchmarking Proxmox Results](https://openbenchmarking.org/testbed/2202159-NE-PROXMOXV55)
* [IdleWatt - Homelab Mini-PC Idle-Power & Passthrough Finder](https://idlewatt.vercel.app)
* [vhr-bench](https://github.com/vpshostreview/vhr-vps-benchmark) ⭐ 3 | 🐛 0 | 🌐 Shell | 📅 2026-12-01 - One-minute benchmark for a Linux VM or container: sysbench CPU and memory plus fio 4k random IOPS, for comparing guests and storage backends.
* [Mini PC Idle Power Table](https://sheley.org/mini-pc-idle-power/) - Measured idle and load watts for common Proxmox mini PCs, each linked to its source.
* [Starry Hope Mini PC Comparison Chart](https://www.starryhope.com/minipcs/minipc-comparison-chart/) - Sortable chart of about 390 mini PCs with CPU, PassMark CPU Mark, memory, storage, and ports.

***

## YouTube Channels

### International Channels

* [Proxmox Server Solutions (Official Channel)](https://www.youtube.com/@ProxmoxVe)\
  Webinars, releases, new Proxmox features.
* [ServeTheHome](https://www.youtube.com/c/ServeTheHomeVideo)\
  Proxmox guides, hardware, servers and storage.
* [Techno Tim](https://www.youtube.com/c/TechnoTimLive)\
  Cluster setup, installation, automated backups with Proxmox.
* [Lawrence Systems](https://www.youtube.com/@LAWRENCESYSTEMS/search?query=proxmox)\
  Enterprise deep-dives, security and tutorials.
* [Craft Computing](https://www.youtube.com/c/CraftComputing/search?query=proxmox)\
  Real homelab use cases, containers, storage.
* [The Digital Life](https://www.youtube.com/c/TheDigitalLife/search?query=proxmox)\
  Tutorials, LXC, scripting.
* [DB Tech](https://www.youtube.com/c/DBTechYT/search?query=proxmox)\
  Guides on containers and services.
* [apalrd's adventures](https://www.youtube.com/@apalrdsadventures/search?query=proxmox)\
  Proxmox, IPv6 and deep dives.
* [Jim's Garage](https://www.youtube.com/@Jims-Garage/search?query=proxmox)\
  k3s, Proxmox and self-hosting.

### Italian Channels

* [Stefano Droghetti](https://www.youtube.com/@stefanodroghetti/search?query=proxmox)\
  Italian tutorials on installation, containers and Proxmox use cases.
* [Maurizio Leo](https://www.youtube.com/@MaurizioLeo/search?query=proxmox)\
  Homelab and virtualization.
* [Francesco Mainardi](https://www.youtube.com/@francescomainardi/search?query=proxmox)

***

## Mobile Apps

### Android

* [Proxmox VE Android App](https://play.google.com/store/apps/details?id=com.proxmox.app.pve_flutter_frontend) - Official app to manage VMs, containers, hosts and clusters.
* [ProxMon](https://play.google.com/store/apps/details?id=dev.reimu.proxmon) - View nodes, storage pools, VMs and containers statuses.
* [ProxMan (Android)](https://play.google.com/store/apps/details?id=com.windium.proxman) - Manage Proxmox VE nodes, VMs and containers from Android.
* [Mobile SSH](https://mobile-ssh.github.io) - SSH, SFTP and terminal client for administering Proxmox nodes and guests from Android.
* [ProxMate Backup](https://play.google.com/store/apps/details?id=com.itss.proxmatebackup) - Overview of your Proxmox Backup Server from Android.

### iOS

* [ProxMan](https://proxman.app) - App for managing Proxmox VE and Proxmox Backup Server environments.
* [Proxmox VE Companion](https://apps.apple.com/de/app/proxmox-ve-companion/id6748314140) - Monitor and manage Proxmox VE environments from iOS.
* [ProxMate](https://apps.apple.com/de/app/proxmate/id6470526961) - Manage your Proxmox server from iOS.
* [ProxMate Backup](https://apps.apple.com/de/app/proxmate-backup/id6618157722) - Manage Proxmox Backup Servers.
* [ProxMobo](https://proxmobo.app/) - Monitoring and management app for Proxmox VE and Proxmox Backup Server.
* [Reeve](https://reeveapp.io) - Monitor and manage Proxmox VE nodes, VMs, and containers from iOS.
* [Mobile SSH](https://mobile-ssh.github.io) - SSH, SFTP and terminal client for administering Proxmox nodes and guests from iOS.
* [ALink Homelab](https://apps.apple.com/us/app/id6840498223) - iPhone and iPad client for monitoring Proxmox VE guests and backups over trusted HTTPS, with free single-server monitoring and paid management features subject to server permissions.

***

## Desktop Apps

### macOS

* [ProxmoxBar](https://github.com/ryzenixx/proxmoxbar-macos) ⭐ 193 | 🐛 0 | 🌐 Swift | 📅 2026-11-29 - Native macOS menu bar app for monitoring and controlling Proxmox VE resources.

### Windows & Linux

* [Nexus Terminal](https://github.com/evdanil/vscode-NexTerminal) ⭐ 20 | 🐛 1 | 🌐 TypeScript | 📅 2026-12-01 - VS Code and VSCodium extension that syncs Proxmox VMs and containers into SSH profiles and opens their web consoles.
* [VirtDeck](https://github.com/mcluremail/virtdeck) ⭐ 3 | 🐛 0 | 🌐 Python | 📅 2026-10-20 - Native desktop client for Proxmox VE: monitoring, VM/container management, backups and direct Proxmox Backup Server integration (PySide6, Windows and Linux).

***

## Smart Home

* [Proxmox VE Custom Integration for Home Assistant](https://github.com/dougiteixeira/proxmoxve) ⭐ 1,004 | 🐛 3 | 🌐 Python | 📅 2026-11-30 - Home Assistant integration to poll data and control a Proxmox VE instance.
* [Proxmox Extended Sensors](https://github.com/Javisen/proxmox_sensors) ⭐ 88 | 🐛 10 | 🌐 Python | 📅 2026-11-19 - Monitoring and control of Proxmox VE and Proxmox Backup Server in Home Assistant.

***

## Documentation

* [smallab-k8s-pve-guide](https://github.com/ehlesp/smallab-k8s-pve-guide) ⭐ 1,195 | 🐛 0 | 🌐 Shell | 📅 2026-07-06 - Guide to running a small Kubernetes cluster on a single Proxmox VE node.
* [Proxmox Hardening Guide](https://github.com/HomeSecExplorer/Proxmox-Hardening-Guide) ⭐ 593 | 🐛 1 | 📅 2026-02-09 - Actionable recommendations to secure Proxmox VE and Proxmox Backup Server.
* [Ubuntu-CloudInit-Docs](https://github.com/UntouchedWagons/Ubuntu-CloudInit-Docs) ⭐ 556 | 🐛 1 | 📅 2026-06-07 - Short guide to building an Ubuntu VM template with cloud-init.
* [10 Ways to Ruin Your Proxmox Setup](https://github.com/SwamiRama/10-ways-to-ruin-proxmox) ⭐ 167 | 🐛 1 | 📅 2026-01-05 - Common mistakes and how to avoid them.
* [free-pmx](https://free-pmx.pages.dev/)
* [Thomas Krenn Proxmox Wiki](https://www.thomas-krenn.com/de/wiki/Kategorie:Proxmox)
* [Proxmox VE Wiki](https://pve.proxmox.com/wiki/Main_Page)
* [Proxmox VE Documentation](https://pve.proxmox.com/pve-docs/)
* [Proxmox VE API Viewer](https://pve.proxmox.com/pve-docs/api-viewer/index.html) - Official interactive API reference.

***

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

The short version: **new entries are always appended at the end of their section**, one suggestion per pull request.

***

## License

This list is released into the public domain under the [Creative Commons Zero v1.0 Universal](LICENSE) license.

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-12-02._
