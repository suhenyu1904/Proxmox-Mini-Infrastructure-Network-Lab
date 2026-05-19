# 🖥️ Proxmox Mini Infrastructure & Network Lab

A small-scale server infrastructure project built on **Proxmox VE**, designed to simulate a real server environment. This lab covers virtualization, reverse proxy, monitoring, private cloud storage, network simulation, and backup/recovery.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Hardware Specification](#hardware-specification)
- [Architecture](#architecture)
- [VM List & IP Allocation](#vm-list--ip-allocation)
- [Services](#services)
  - [Proxy Server — Nginx Proxy Manager](#proxy-server--nginx-proxy-manager)
  - [Web Server — Nginx](#web-server--nginx)
  - [Monitor Server — Uptime Kuma](#monitor-server--uptime-kuma)
  - [Nextcloud — Private Cloud Storage](#nextcloud--private-cloud-storage)
  - [PNETLab — Network Simulation](#pnetlab--network-simulation)
- [Domain Routing](#domain-routing)
- [Backup & Restore (Disaster Recovery)](#backup--restore-disaster-recovery)
- [Resource Management](#resource-management)
- [Ubuntu Server Template](#ubuntu-server-template)
- [Skills Demonstrated](#skills-demonstrated)

---

## Overview

**Proxmox Mini Infrastructure & Network Lab** is a virtualization-based infrastructure built on top of a physical server running **Proxmox VE** as the hypervisor. It simulates a production-like server environment with separated service roles, domain-based access via reverse proxy, real-time monitoring, private cloud storage, and a network simulation platform for learning purposes.

The main goals of this project:
- Build a clean, role-separated server infrastructure
- Implement domain-based access management via reverse proxy
- Monitor service availability in real time
- Provide internal cloud storage and network simulation
- Simulate basic disaster recovery via backup and restore

---

## Hardware Specification

| Component | Specification |
|-----------|--------------|
| **CPU** | Intel Core i7-10700F (8 Core / 16 Thread) |
| **RAM** | 32 GB |
| **Storage 1** | SSD SATA 1 TB |
| **Storage 2** | NVMe 1 TB |
| **GPU** | NVIDIA GeForce RTX 3080 |
| **Network** | `nic0` (primary, bridged as `vmbr0`), `nic1` (available for VLAN/lab network) |

> All storage drives passed **SMART health checks**. The server has sufficient CPU and RAM to run multiple VMs concurrently.

---

## Architecture

```
Internet / Local Network
          │
          ▼
   ┌─────────────┐
   │ Proxmox VE  │  (Host: 10.4.89.49)
   │  vmbr0      │
   └──────┬──────┘
          │
   ┌──────┴───────────────────────────────┐
   │                                      │
   ▼                                      ▼
┌──────────────┐                ┌──────────────────┐
│ proxy-server │                │   PNETLab Server │
│ 10.4.89.220  │                │  (Network Lab)   │
│  Nginx PM    │                └──────────────────┘
└──────┬───────┘
       │  Reverse Proxy Routing
  ┌────┴──────────────────────┐
  │                           │
  ▼                           ▼
┌──────────────┐     ┌──────────────────┐
│  web-server  │     │  monitor-server  │
│ 10.4.89.221  │     │  10.4.89.222     │
│    Nginx     │     │  Uptime Kuma     │
└──────────────┘     └──────────────────┘

         + Nextcloud (Private Cloud Storage)
```

---

## VM List & IP Allocation

| VM Name | IP Address | Role | Service |
|---------|-----------|------|---------|
| **Proxmox Host** | `10.4.89.49` | Hypervisor | Proxmox VE |
| **proxy-server** | `10.4.89.220` | Reverse Proxy | Nginx Proxy Manager |
| **web-server** | `10.4.89.221` | Web Server | Nginx |
| **monitor-server** | `10.4.89.222` | Monitoring | Uptime Kuma (Docker) |

> All VMs use **static IP** for stable management and consistent routing.

---

## Services

### Proxy Server — Nginx Proxy Manager

**VM:** `proxy-server` | **IP:** `10.4.89.220`

Nginx Proxy Manager acts as the **main entry point** for all internal services. All domain traffic is first directed to this server, which then forwards requests to the appropriate backend service.

**Key concepts applied:**
- All domains resolve to `proxy-server` IP, not directly to backend servers
- NPM handles SSL termination and request forwarding
- Backend server IPs are hidden behind the reverse proxy

---

### Web Server — Nginx

**VM:** `web-server` | **IP:** `10.4.89.221`

A dedicated VM running **Nginx** to serve a portfolio page or internal web content. Access is always routed through the reverse proxy — users never interact directly with this server's IP.

---

### Monitor Server — Uptime Kuma

**VM:** `monitor-server` | **IP:** `10.4.89.222`

Deployed using **Docker**, Uptime Kuma provides a visual dashboard for monitoring service availability.

**Monitored targets:**
- `proxy-server` (10.4.89.220)
- `web-server` (10.4.89.221)
- `monitor-server` (10.4.89.222)
- Domain: `portfolio.b300miot.my.id`
- Domain: `monitor.b300miot.my.id`

**Test performed:** Service was manually stopped → monitoring detected *down* status → service restarted → status returned to *up*. ✅

---

### Nextcloud — Private Cloud Storage

A **private cloud storage** system for internal lab members. Each member has their own account to store and manage files centrally. This extends the lab from a pure virtualization environment into a genuinely useful internal service for collaboration.

---

### PNETLab — Network Simulation

**PNETLab** is deployed on top of Proxmox to support **network engineering practice**. It enables simulation of:
- Static routing & dynamic routing
- VLAN configuration
- Switching & routing topologies
- Network device configuration (virtual)

This makes the server not just an infrastructure lab, but also a **network learning environment** directly relevant to network engineering coursework.

---

## Domain Routing

| Domain | Points To | Forwarded To | Port |
|--------|----------|--------------|------|
| `portfolio.b300miot.my.id` | `proxy-server` (10.4.89.220) | `web-server` (10.4.89.221) | `80` |
| `monitor.b300miot.my.id` | `proxy-server` (10.4.89.220) | `monitor-server` (10.4.89.222) | `3001` |

> **Note:** All domains point to the `proxy-server` IP. Nginx Proxy Manager handles routing to the correct backend based on the domain name.

---

## Backup & Restore (Disaster Recovery)

A backup/restore simulation was conducted to validate the disaster recovery mechanism:

1. ✅ **Backup** of `web-server` VM was created via Proxmox
2. ✅ **Restore** performed — must be done via **Storage → Backup menu**, not from the active VM menu (to avoid restoring over the running VM)
3. ✅ **Simulation:**
   - Original `web-server` VM shut down → website goes **offline**
   - Restored VM started → website comes back **online**
4. ✅ Backup validated as functional and usable for service recovery

> **Key learning:** Restoring to a *new* VM must be initiated from the storage backup menu, not from the original VM's restore option.

---

## Resource Management

Understanding how Proxmox allocates resources across VMs:

| Resource | Behavior |
|----------|----------|
| **CPU** | Flexible, can be overcommitted. Shared across VMs as long as total workload doesn't peak simultaneously |
| **RAM** | Allocated when VM runs, released back to host when VM is shut down |
| **Disk** | Remains consumed as long as VM data exists, even when VM is powered off |
| **Thin Provisioning** | `local-lvm` uses thin provisioning — virtual disk size can be larger than actual physical usage, which scales with real stored data |

> These concepts are fundamental for **capacity planning** and avoiding storage exhaustion.

---

## Ubuntu Server Template

A reusable Ubuntu Server template was created to speed up VM deployment:

**Template setup steps:**
1. Installed minimal Ubuntu Server (no GUI)
2. Configured SSH access
3. Installed QEMU Guest Agent
4. Installed base tools: `curl`, `wget`, `nano`, `htop`, `net-tools`
5. Cleared `machine-id` to make it safe for cloning

**Benefits:**
- No need to reinstall Ubuntu from scratch for each new VM
- Ensures consistent baseline configuration
- Faster, repeatable, and clean VM deployment

---

## Skills Demonstrated

This project covers the following practical skills relevant to **Network Engineer**, **System Administrator**, and **Infrastructure Engineer** roles:

- ✅ Physical server management & hardware auditing
- ✅ Proxmox VE setup & virtual machine management
- ✅ Ubuntu Server administration
- ✅ Static IP configuration & bridge networking (`vmbr0`)
- ✅ VM template creation & cloning
- ✅ Reverse proxy setup with Nginx Proxy Manager
- ✅ Web server deployment with Nginx
- ✅ Service monitoring with Uptime Kuma (Docker)
- ✅ Private cloud storage with Nextcloud
- ✅ Network simulation with PNETLab
- ✅ Backup & restore / disaster recovery simulation
- ✅ Resource management & thin provisioning concepts
- ✅ Domain-based routing & service segmentation

---

## Tech Stack

| Technology | Role |
|-----------|------|
| Proxmox VE | Hypervisor / Virtualization Platform |
| Ubuntu Server | VM Operating System |
| Nginx Proxy Manager | Reverse Proxy |
| Nginx | Web Server |
| Uptime Kuma | Service Monitoring |
| Docker | Container Runtime (for Uptime Kuma) |
| Nextcloud | Private Cloud Storage |
| PNETLab | Network Simulation Platform |

---

> *This project serves as a mini data center implementation for learning and internal lab services. Although lab-scale, the concepts applied reflect real-world infrastructure practices: service separation, domain-based access management, service monitoring, server virtualization, and disaster recovery testing.*
