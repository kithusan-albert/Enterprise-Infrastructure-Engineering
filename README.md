# Enterprise Infrastructure Engineering

## Infrastructure Overview

### Network Topology

The design, deployment and operation of enterprise IT infrastructure for business with 30 employees. The environment incorporates physical and virtual networking, centralised identity and access management, network segmentation, security hardening, hybrid cloud integration, infrastructure monitoring and disaster recovery.

The objective is to replicate a real-world business environment, following industry-standard engineering practices across the infrastructure lifecycle, from initial architecture and implementation through to ongoing administration, security and operational resilience.

The network architecture design:

![Network Topology](docs/architecture/network-topology.png)

### Network Infrastructure

| Component | Manufacturer | Model | Function |
|---|---|---|---|
| Edge Router | ASUS | RT-BE92U | ISPv-facing gateway connected to the fibre ONT. Provides household network services and upstream internet connectivity to the enterprise environment |
| Managed Switch | Ubiquiti | UniFi USW-24-POE | Layer 2 switching, VLAN segmentation and trunking |
| Wireless Access Point | Ubiquiti | UAP-PRO | Wireless connectivity |
| Administration / Recovery PC | HP | EliteBook | Infrastructure management and wired recovery access |

### Compute Infrastructure

| **Host 01 — ThinkStation** | **Configuration** | **Host 02 — Secondary** | **Configuration** |
|---|---|---|---|
| **Platform** | | **Platform** | |
| Hypervisor | Proxmox VE 9.2.2 | Hypervisor | Proxmox VE 9.2.2 |
| OS | Debian 13 | OS | Debian 13 |
| **Hardware** | | **Hardware** | |
| CPU | i7-12700K | CPU | i7-8700K |
| Cores / Threads | 12 / 20 | Cores / Threads | 6 / 12 |
| RAM | 64 GiB | RAM | 32 GiB |
| GPU | RTX A4000 | GPU | Radeon RX 6800 |
| NVMe | 2 TB | NVMe | 465.8 GB |
| SATA | — | SATA | 111.8 GB + 931.5 GB |
| **Networking** | | **Networking** | |
| Physical NIC | `nic0` | Physical NIC | `nic0` |
| Virtual Switch (Linux Bridge) | `vmbr0` | Virtual Switch (Linux Bridge) | `vmbr0` |
| VLAN Awareness | Enabled | VLAN Awareness | Enabled |
| Switch Port | Port 2 | Switch Port | Port 3 |
| Uplink Mode | VLAN Trunk (Planned) | Uplink Mode | VLAN Trunk (Planned) |
| Current Management IP | `192.168.50.250/24` | Current Management IP | `192.168.50.146/24` |
| Current Default Gateway | `192.168.50.1` | Current Default Gateway | `192.168.50.1` |

## Engineering Journal

Engineering process, technical decisions, implementation and validation throughout the infrastructure lifecycle.

[Engineering Journal](engineering-journal.md)