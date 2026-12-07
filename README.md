# Personal Home Lab Infrastructure

**Building, Managing, and Automating My Own Infrastructure.**

![Linux](https://img.shields.io/badge/Linux-Learning-0ea5e9?style=for-the-badge&logo=linux&logoColor=white)
![Proxmox VE](https://img.shields.io/badge/Proxmox_VE-Planned-06b6d4?style=for-the-badge&logo=proxmox&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Planned-0ea5e9?style=for-the-badge&logo=docker&logoColor=white)
![Ubuntu Server](https://img.shields.io/badge/Ubuntu_Server-Planned-06b6d4?style=for-the-badge&logo=ubuntu&logoColor=white)
![MikroTik](https://img.shields.io/badge/MikroTik_CHR-Planned-0ea5e9?style=for-the-badge)
![Zyxel](https://img.shields.io/badge/Zyxel_GS--105B_v3-In_Use-334155?style=for-the-badge)
![Self-Hosted](https://img.shields.io/badge/Self_Hosted-Planned-334155?style=for-the-badge)
![Home Lab](https://img.shields.io/badge/Home_Lab-Evolving-334155?style=for-the-badge)

*Self-hosted home server · Virtualization lab · DevOps learning environment · Network engineering lab · Containerization · Personal cloud and NAS*

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Project Goals](#project-goals)
3. [Current Project Status](#current-project-status)
4. [Hardware Infrastructure](#hardware-infrastructure)
5. [Hardware Image Gallery](#hardware-image-gallery)
6. [Network Architecture Diagram](#network-architecture-diagram)
7. [Virtualization Architecture](#virtualization-architecture)
8. [Software Stack](#software-stack)
9. [Planned Services](#planned-services)
10. [Network Design](#network-design)
11. [Repository Structure](#repository-structure)
12. [Deployment Roadmap](#deployment-roadmap)
13. [Security Considerations](#security-considerations)
14. [Learning Outcomes](#learning-outcomes)
15. [Future Improvements](#future-improvements)
16. [Documentation and References](#documentation-and-references)
17. [Author / Connect](#author--connect)

---

## Project Overview

This repository documents the design and gradual build-out of a personal home lab. The goal is a compact, low-power infrastructure platform for practising real-world skills in **Linux administration**, **virtualization**, **networking**, **containerization**, **self-hosting**, and **storage**.

The lab is designed around a single small-form-factor server running **Proxmox VE**. Isolated virtual machines will host different workloads: a Docker host for self-hosted applications, a MikroTik RouterOS (CHR) instance for networking practice, a general Linux services server, and a storage/personal-cloud server.

> **This is an evolving project.** The core hardware (Lenovo ThinkCentre M920q Tiny and Zyxel GS-105B v3) is in use. Software, virtual machines, and services are **planned** and are not presented as deployed until they have been built and documented. See [Current Project Status](#current-project-status).

---

## Project Goals

| # | Goal | Focus Area |
|---|------|------------|
| 1 | Build a reliable, low-power virtualization host | Proxmox VE, KVM/QEMU, LXC |
| 2 | Practise managed networking | VLANs, routing, firewalling, DHCP, DNS, NAT |
| 3 | Learn container-based deployment | Docker, Docker Compose, Portainer |
| 4 | Self-host useful services | Nextcloud, Nginx Proxy Manager, Uptime Kuma |
| 5 | Build storage and backup workflows | Samba, NFS, VM backups, restore testing |
| 6 | Apply sound security practices | SSH keys, firewalling, secure remote access |
| 7 | Document everything | Setup guides, diagrams, troubleshooting notes |

---

## Current Project Status

**Legend:** 🔵 Planned · 🟡 Under Evaluation · 🟠 Learning / In Progress · 🟢 In Use / Deployed

| Component | Status | Notes |
|-----------|--------|-------|
| Lenovo ThinkCentre M920q Tiny (16 GB RAM, 512 GB SSD) | 🟢 In Use | Primary server hardware. |
| Zyxel GS-105B v3 | 🟢 In Use | 5-port unmanaged Gigabit switch. No VLAN support. |
| Managed switch (VLAN-capable) | 🟡 Under Evaluation | Possible future upgrade for physical VLAN practice. |
| Proxmox VE | 🔵 Planned | Awaiting hardware. |
| Virtual machines (VM 100–103) | 🔵 Planned | Not deployed. |
| Docker, Portainer and self-hosted services | 🔵 Planned | Not deployed. |
| Samba / NFS / NAS storage | 🔵 Planned | Depends on additional storage. |
| Secure remote access | 🟡 Under Evaluation | Cloudflare Tunnel or VPS-based reverse proxy to be explored. |
| Documentation (this repository) | 🟠 In Progress | Architecture and roadmap defined. |

**Software and services deployed: none yet.** This table will be updated as each milestone is completed.

---

## Hardware Infrastructure

### Primary Server: Lenovo ThinkCentre M920q Tiny

> 🟢 **Status: In Use.** Operating system and virtualization software are planned.

| Specification | Detail |
|---------------|--------|
| Model | Lenovo ThinkCentre M920q Tiny |
| Processor | Intel Core i5-8500T |
| CPU Generation | 8th Generation Intel Core |
| Cores / Threads | 6 cores / 6 threads |
| Memory | 16 GB DDR4 |
| Storage | 512 GB SSD |
| Network | 1 × Gigabit Ethernet |
| Form Factor | Tiny mini PC |

### Network Switch: Zyxel GS-105B v3

> 🟢 **Status: In Use.**

| Specification | Detail |
|---------------|--------|
| Model | Zyxel GS-105B v3 |
| Ports | 5 × Gigabit Ethernet (10/100/1000 Mbps) |
| Type | Unmanaged switch |
| VLAN Support | None (no configurable VLANs) |
| Management | None (plug-and-play) |

**What this means for the lab:** the GS-105B v3 provides simple, reliable Gigabit connectivity between the ISP router, the server, and other devices. Because it is unmanaged, it cannot carry or enforce 802.1Q VLANs. VLAN and segmentation practice will initially happen **inside the Proxmox host** (virtual bridges and MikroTik CHR). Physical VLAN trunking will require a managed switch, listed below as a possible upgrade.

#### Managed Switch Upgrade (Under Evaluation)

| Option | Management | VLAN Support | Notes |
|--------|------------|--------------|-------|
| Zyxel GS1200-5 | Smart managed, web interface | Yes | 5 × Gigabit |
| TP-Link TL-SG105E | Easy Smart managed | 802.1Q VLAN | 5 × Gigabit, port mirroring |

These are options only and are not purchased.

### Future Expansion (Planned, Not Purchased)

| Item | Purpose | Status |
|------|---------|--------|
| Managed switch (VLAN-capable) | Physical VLAN trunking and segmentation | 🟡 Under Evaluation |
| External HDD | NAS / backup storage | 🔵 Planned |
| Additional Ethernet adapter or NIC | Separate management / WAN / LAN interfaces | 🔵 Planned |
| UPS | Power protection and clean shutdown | 🔵 Planned |
| RAM upgrade to 32 GB | More VM headroom | 🔵 Planned |
| Additional NVMe or SATA storage | VM and data capacity | 🔵 Planned |

---

## Hardware Image Gallery

Images are added only when they are genuine product photographs or real screenshots from this lab. No generated or unrelated stock images are used, and any manufacturer images will be credited.

| Lenovo ThinkCentre M920q Tiny | Zyxel GS-105B v3 |
|:---:|:---:|
| *Image pending* | *Image pending* |
| `assets/images/thinkcentre-m920q.jpg` | `assets/images/network-switch.jpg` |

| Proxmox VE Dashboard | Docker / Portainer Dashboard |
|:---:|:---:|
| *Screenshot pending (after deployment)* | *Screenshot pending (after deployment)* |
| `assets/images/proxmox-dashboard.png` | `assets/images/docker-dashboard.png` |

| Network Architecture |
|:---:|
| *See the [Mermaid diagram](#network-architecture-diagram) below. A rendered export may be added as `assets/images/home-lab-network.png`.* |

<!--
Once the files exist in assets/images/, replace each "Image pending" cell with
an <img> tag at a consistent width, for example:

<img src="assets/images/thinkcentre-m920q.jpg" alt="Lenovo ThinkCentre M920q Tiny mini PC" width="320">
<img src="assets/images/network-switch.jpg" alt="Zyxel GS-105B v3 5-port Gigabit switch" width="320">
<img src="assets/images/proxmox-dashboard.png" alt="Proxmox VE web interface dashboard" width="320">
<img src="assets/images/docker-dashboard.png" alt="Portainer dashboard showing Docker containers" width="320">
<img src="assets/images/home-lab-network.png" alt="Home lab network architecture diagram" width="640">

Add attribution below the table for any manufacturer-supplied images.
-->

---

## Network Architecture Diagram

> The diagram shows the **planned initial architecture**. The hardware is in use; the Proxmox VMs and services are planned.

```mermaid
flowchart TB
    INET(["Internet"])
    ISP["ISP Router<br/>CGNAT: no public inbound IPv4"]
    SW["Zyxel GS-105B v3<br/>5-port unmanaged Gigabit switch"]
    PC["Main Computer"]
    NAS["NAS / Storage<br/>future"]

    INET --> ISP --> SW
    SW --> PC
    SW -. future .-> NAS
    SW --> PVE

    subgraph HOST["Lenovo ThinkCentre M920q Tiny: 16 GB RAM, 512 GB SSD"]
        PVE["Proxmox VE<br/>KVM/QEMU + LXC"]

        subgraph VM100["VM 100: Ubuntu Server"]
            DOCKER["Docker + Docker Compose"]
            PORTAINER["Portainer"]
            NEXTCLOUD["Nextcloud"]
            DOCKER --> PORTAINER
            DOCKER --> NEXTCLOUD
        end

        subgraph VM101["VM 101: MikroTik CHR"]
            ROS["RouterOS<br/>networking lab"]
        end

        subgraph VM102["VM 102: Ubuntu Server"]
            LINUX["Linux and network services"]
        end

        PVE --> VM100
        PVE --> VM101
        PVE --> VM102
    end

    classDef planned fill:#0f172a,stroke:#0ea5e9,color:#e2e8f0;
    classDef future fill:#1e293b,stroke:#64748b,color:#94a3b8,stroke-dasharray: 4 4;
    class INET,ISP,SW,PC,PVE,DOCKER,PORTAINER,NEXTCLOUD,ROS,LINUX planned;
    class NAS future;
```

**Reading the diagram:** solid boxes are planned initial components, and the dashed box is a future addition. VM 103 (NAS and personal cloud) is omitted from this initial view and shown in the [virtualization architecture](#virtualization-architecture).

---

## Virtualization Architecture

**Proxmox VE** is planned as the hypervisor on the M920q. It provides:

- **Virtual machine management** via KVM/QEMU
- **LXC container management** for lightweight Linux workloads
- **Virtual networking** with Linux bridges
- **Resource allocation** (CPU, memory, disk) per workload
- **Storage management** across local and future additional storage
- **Snapshots and backups** for safe experimentation and recovery

### Planned Virtual Machines

> 🔵 These are planned configurations, not confirmed deployments.

| VM ID | Operating System | Purpose | Status |
|-------|------------------|---------|--------|
| VM 100 | Ubuntu Server | Docker and self-hosting | 🔵 Planned |
| VM 101 | MikroTik CHR | RouterOS and networking lab | 🔵 Planned |
| VM 102 | Ubuntu Server | Linux and network services | 🔵 Planned |
| VM 103 | Ubuntu Server | NAS and personal cloud | 🔵 Planned |

### Workload Isolation

Each role gets its own VM so that failures, experiments, and configuration changes stay contained:

- **Service isolation:** self-hosted apps (VM 100) are separated from networking experiments (VM 101), so a broken router lab does not take down applications.
- **Safe experimentation:** snapshots are taken before risky changes and can be rolled back.
- **Resource control:** CPU and memory are allocated per VM to fit within the 16 GB of RAM. The planned upgrade to 32 GB will add headroom.
- **Backup granularity:** each VM can be backed up and restored independently, and restore tests are part of the roadmap.

```mermaid
flowchart LR
    subgraph HW["Hardware: M920q (in use)"]
        CPU["CPU: i5-8500T"]
        RAM["RAM: 16 GB DDR4"]
        DISK["Storage: 512 GB SSD"]
        NIC["NIC: 1 x Gigabit"]
    end

    HW --> PVE["Proxmox VE"]
    PVE --> V100["VM 100<br/>Docker and self-hosting"]
    PVE --> V101["VM 101<br/>MikroTik CHR lab"]
    PVE --> V102["VM 102<br/>Linux and network services"]
    PVE --> V103["VM 103<br/>NAS and personal cloud"]

    classDef planned fill:#0f172a,stroke:#06b6d4,color:#e2e8f0;
    class CPU,RAM,DISK,NIC,PVE,V100,V101,V102,V103 planned;
```

---

## Software Stack

**Status key:** 🔵 Planned · 🟠 Learning · 🟢 Deployed. *No component is deployed yet.*

| Category | Technology | Status |
|----------|-----------|--------|
| **Virtualization** | Proxmox VE | 🔵 Planned |
| | KVM/QEMU | 🔵 Planned |
| | LXC Containers | 🔵 Planned |
| **Operating Systems** | Ubuntu Server | 🔵 Planned |
| | Linux (general administration) | 🟠 Learning |
| | MikroTik RouterOS (CHR) | 🔵 Planned |
| **Containerization** | Docker | 🔵 Planned |
| | Docker Compose | 🔵 Planned |
| | Portainer | 🔵 Planned |
| **Networking** | MikroTik CHR, VLAN, DHCP, DNS | 🔵 Planned |
| | NAT, Firewall, Subnetting | 🔵 Planned |
| | Static Routing, Inter-VLAN Routing | 🔵 Planned |
| | Reverse Proxy | 🔵 Planned |
| **Self-Hosting** | Nginx Proxy Manager | 🔵 Planned |
| | Nextcloud | 🔵 Planned |
| | Uptime Kuma | 🔵 Planned |
| | Personal website hosting | 🔵 Planned |
| **Storage** | Linux filesystem | 🟠 Learning |
| | Samba, NFS | 🔵 Planned |
| | Nextcloud storage | 🔵 Planned |
| | Future NAS expansion | 🔵 Planned |
| **Monitoring and Administration** | SSH | 🔵 Planned |
| | Cockpit (optional) | 🔵 Planned |
| | Resource monitoring, log management | 🔵 Planned |
| | Backup management | 🔵 Planned |

---

## Planned Services

| Service | Purpose | Target Host | Status |
|---------|---------|-------------|--------|
| **Portainer** | Web UI for managing Docker containers | VM 100 | 🔵 Planned |
| **Nginx Proxy Manager** | Reverse proxy with a management UI | VM 100 | 🔵 Planned |
| **Uptime Kuma** | Service uptime monitoring | VM 100 | 🔵 Planned |
| **Nextcloud** | Personal cloud: files, sync, sharing | VM 100 or VM 103 *(to be decided)* | 🔵 Planned |
| **Samba / NFS shares** | Network file sharing | VM 103 | 🔵 Planned |
| **Personal website** | Portfolio / project hosting | VM 100 | 🔵 Planned |
| **MikroTik CHR lab** | Routing, firewall, and VLAN practice | VM 101 | 🔵 Planned |
| **DHCP / DNS services** | Local network services | VM 101 or VM 102 *(to be decided)* | 🔵 Planned |

---

## Network Design

### Current Constraints

| Constraint | Implication |
|-----------|-------------|
| ISP uses **CGNAT** | Direct inbound public IPv4 hosting may not be available. Port forwarding is unlikely to work. |
| Single Gigabit NIC on the server | Management and VM traffic will share one physical link initially. A second NIC is a planned expansion. |
| Unmanaged switch (GS-105B v3) | No physical VLAN support. Segmentation starts virtually inside Proxmox until a managed switch is added. |
| Management interfaces must stay private | Proxmox must not be exposed to the public internet. |

### Design Principles

- **Start simple, stay expandable.** Begin with a flat physical network and practise segmentation with virtual bridges inside Proxmox.
- **Add a VLAN-capable managed switch later.** A trunk port to the Proxmox host would allow a VLAN-aware bridge and several VLANs over one cable.
- **Use MikroTik CHR as the practice router.** DHCP, DNS, NAT, firewall rules, static routing, and inter-VLAN routing are to be practised here.
- **Keep management separate.** Management access will be isolated from service traffic once VLANs are available.

### VLAN Plan

| Segment | Purpose | VLAN ID | Subnet |
|---------|---------|---------|--------|
| Management | Proxmox and switch administration | To be configured | To be configured |
| Servers / Services | Docker host and self-hosted apps | To be configured | To be configured |
| Lab / Testing | CHR and experiments | To be configured | To be configured |
| Trusted clients | Main computer and personal devices | To be configured | To be configured |

> VLAN IDs and subnets will be added after the design is finalised and tested. Physical enforcement requires a managed switch.

### Remote Access Options (Under Evaluation)

Because of CGNAT, these approaches will be explored:

| Option | Idea | Status |
|--------|------|--------|
| **Cloudflare Tunnel** | Outbound-only tunnel from the lab to Cloudflare, with no inbound ports required | 🟡 Under Evaluation |
| **VPS-based reverse proxy** | Small public VPS forwarding traffic to the lab over a secure tunnel | 🟡 Under Evaluation |
| **VPN for administration** | Private access to management interfaces instead of public exposure | 🟡 Under Evaluation |

```mermaid
flowchart LR
    USER(["Remote user"]) --> CF["Cloudflare Tunnel<br/>or VPS reverse proxy"]
    CF -. outbound tunnel .-> NPM["Nginx Proxy Manager<br/>planned"]
    NPM --> APPS["Self-hosted services<br/>planned"]

    PVE["Proxmox management<br/>never public"]
    USER -. blocked .-x PVE

    classDef planned fill:#0f172a,stroke:#0ea5e9,color:#e2e8f0;
    classDef private fill:#1e293b,stroke:#64748b,color:#94a3b8,stroke-dasharray: 4 4;
    class CF,NPM,APPS planned;
    class PVE private;
```

---

## Repository Structure

A proposed layout. Folders will be created only when they contain useful content.

```text
home-lab/
│
├── README.md
│
├── assets/
│   ├── images/
│   ├── diagrams/
│   └── screenshots/
│
├── proxmox/
│   ├── installation/
│   ├── virtual-machines/
│   └── storage/
│
├── networking/
│   ├── topology/
│   ├── mikrotik/
│   ├── vlan/
│   └── firewall/
│
├── docker/
│   ├── compose/
│   └── services/
│
├── linux/
│   ├── server-setup/
│   └── administration/
│
├── storage/
│   ├── nas/
│   └── backup/
│
└── documentation/
    ├── troubleshooting/
    └── setup-guides/
```

| Folder | Intended Content |
|--------|------------------|
| `assets/` | Images, diagrams, and screenshots used in the documentation |
| `proxmox/` | Installation notes, VM definitions, storage configuration |
| `networking/` | Topology, MikroTik configuration notes, VLAN and firewall designs |
| `docker/` | Compose files and per-service notes |
| `linux/` | Server setup and administration notes |
| `storage/` | NAS and backup strategy and procedures |
| `documentation/` | Setup guides and troubleshooting write-ups |

---

## Deployment Roadmap

Progress is tracked honestly: a box is ticked only when the task is done and documented.

### Phase 1: Hardware Setup

- [x] Acquire Lenovo ThinkCentre M920q
- [x] Install 16 GB RAM
- [x] Install 512 GB SSD
- [ ] Configure BIOS virtualization
- [ ] Connect Gigabit Ethernet

### Phase 2: Proxmox Deployment

- [ ] Install Proxmox VE
- [ ] Configure management IP
- [ ] Configure storage
- [ ] Create Ubuntu Server VM
- [ ] Create MikroTik CHR VM
- [ ] Configure virtual networking

### Phase 3: Networking

- [ ] Evaluate and add a managed switch (optional upgrade for physical VLANs)
- [ ] Design VLAN architecture
- [ ] Configure DHCP and DNS
- [ ] Practise routing and firewall rules
- [ ] Test network segmentation

### Phase 4: Docker and Self-Hosting

- [ ] Install Docker Engine
- [ ] Configure Docker Compose
- [ ] Deploy Portainer
- [ ] Deploy Nginx Proxy Manager
- [ ] Deploy Uptime Kuma
- [ ] Deploy Nextcloud

### Phase 5: Storage and Backup

- [ ] Configure additional storage
- [ ] Configure Samba/NFS
- [ ] Create backup strategy
- [ ] Test VM backup and restore
- [ ] Explore NAS expansion

### Phase 6: Security and Monitoring

- [ ] Configure SSH key authentication
- [ ] Configure firewall
- [ ] Implement secure remote access
- [ ] Monitor CPU, RAM, disk, and network
- [ ] Review logs and security updates

---

## Security Considerations

| Area | Planned Practice |
|------|------------------|
| **Management exposure** | Proxmox VE, the switch, and the router interfaces will never be exposed directly to the public internet. |
| **Remote access** | Outbound tunnels (e.g. Cloudflare Tunnel) or a VPN, rather than port forwarding, which CGNAT likely prevents anyway. |
| **SSH** | Key-based authentication. Password login disabled once keys are verified. |
| **Network segmentation** | Virtual segmentation inside Proxmox first. VLANs separate management, services, lab, and client traffic on the physical network once a managed switch is added. |
| **Firewalling** | Default-deny posture on MikroTik CHR and on hosts, opening only required services. |
| **Updates** | Regular OS, Proxmox, and container image updates, with snapshots taken beforehand. |
| **Backups** | Regular VM backups stored off the primary disk, with restore tests. |
| **Secrets** | Passwords, API keys, tokens, and private network details are never committed. Use `.env` files and add them to `.gitignore`. |
| **Authentication** | Strong unique passwords and two-factor authentication where supported. |

> **Repository rule:** this repository must not contain credentials, API keys, or private network secrets. Documentation will use placeholders instead of real values.

---

## Learning Outcomes

This project is designed to build hands-on, demonstrable skills in:

| Domain | Skills Practised |
|--------|------------------|
| **Linux administration** | Server installation, users and permissions, services, filesystems, package management, SSH |
| **Virtualization** | Hypervisor administration, VM and container lifecycle, snapshots, backups, resource planning |
| **Networking** | VLANs, subnetting, DHCP, DNS, NAT, firewall rules, static and inter-VLAN routing |
| **Containerization** | Docker, Docker Compose, container networking, persistent volumes, Portainer |
| **Self-hosting** | Reverse proxying, application deployment, uptime monitoring |
| **Storage** | Samba, NFS, backup strategy, restore testing |
| **Security** | Hardening, network segmentation, secure remote access under CGNAT |
| **Documentation** | Technical writing, architecture diagrams, runbooks, troubleshooting records |

---

## Future Improvements

- Upgrade RAM from 16 GB to 32 GB
- Replace the unmanaged switch with a VLAN-capable managed switch
- Add a UPS for power protection and clean shutdowns
- Add an external HDD or additional storage for NAS and backups
- Add a second NIC to separate management and service traffic
- Expand into a dedicated NAS build
- Explore infrastructure automation (e.g. Ansible, Infrastructure as Code)
- Add centralised monitoring and log management
- Explore an off-site backup copy
- Add a VPS-based or tunnel-based public access path for selected services

---

## Documentation and References

Setup guides and troubleshooting notes will be added under `documentation/` as each phase is completed.

**Official documentation**

- [Proxmox VE Documentation](https://pve.proxmox.com/pve-docs/)
- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Portainer Documentation](https://docs.portainer.io/)
- [Ubuntu Server Documentation](https://ubuntu.com/server/docs)
- [MikroTik RouterOS Documentation](https://help.mikrotik.com/docs/)
- [Nextcloud Documentation](https://docs.nextcloud.com/)
- [Nginx Proxy Manager](https://nginxproxymanager.com/guide/)
- [Uptime Kuma](https://github.com/louislam/uptime-kuma)
- [Cloudflare Tunnel Documentation](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)

**Image credits:** none yet. Attribution will be added here for any manufacturer-supplied images.

---

## Author / Connect

**[Nazmul Islam Tamim]**
Aspiring Linux System Administrator · DevOps Engineer · Network Engineer

- GitHub: [@nazmultamim](https://github.com/your-username)
##- LinkedIn: *To be added*
- Email: *nazmultamim921@gmail.com*

*This is a living project. Documentation grows as the lab does.*
