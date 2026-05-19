# Proxmox Mini Infrastructure & Network Lab

A mini infrastructure and network lab built using Proxmox VE as the main virtualization platform. This project is designed to simulate a small-scale server environment with separated services, reverse proxy routing, monitoring, private cloud storage, network simulation, and backup/restore testing.

This project was developed as part of a practical infrastructure and networking learning environment.

---

## Project Overview

The main goal of this project is to build a small but realistic infrastructure lab using Proxmox VE. Each service is separated into its own virtual machine to improve manageability, service isolation, and scalability.

The infrastructure includes:

- Proxmox VE as the virtualization host
- Ubuntu Server virtual machines
- Nginx Proxy Manager as a reverse proxy
- Web server for portfolio/internal web service
- Monitoring server
- Nextcloud private cloud storage
- PNETLab network simulation server
- VM backup and restore testing

---

## Objectives

The objectives of this project are:

- Build a Proxmox-based virtualization environment
- Deploy multiple Ubuntu Server VMs with separated roles
- Configure local domain-based access using a reverse proxy
- Provide private cloud storage for lab members
- Deploy a network simulation platform for practicum activities
- Monitor internal services and server availability
- Perform VM backup and restore testing
- Document the infrastructure for portfolio and learning purposes

---

## Architecture

```text
Client / Browser
      |
Local Domain / Hosts File
      |
      v
Proxy Server
Nginx Proxy Manager
      |
      |-- Web Server
      |-- Monitoring Server
      |-- Nextcloud Server
      |-- PNETLab Server
      |-- Other Internal Services
