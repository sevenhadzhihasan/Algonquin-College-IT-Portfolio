# Enterprise Hybrid Cloud & High-Availability Data Center Lab (Virtualization, IAM, Zero Trust & DevSecOps)

## 1. Laptop Setup & Performance Rules (i5-1334U + 32 GB RAM)
* **Strict Resource Ceiling:** Keep active VMware VMs under 20 GB RAM and 1–2 vCPUs per VM (matching your 2 physical P-cores) so Windows never slows down or swaps to disk.
* **Host Settings:** Disable Windows Virtualization-based security (VBS / Memory Integrity) for native VT-x performance, enable nested virtualization (`vhv.enable`), allow Promiscuous Mode on `VMnet2`/`VMnet3` (for 802.1Q VLANs & RoCEv2), and use `vmxnet3` adapters on all VMs.

---

## 2. Core Infrastructure Summary
* **Enterprise Identity & Hybrid Cloud:** `DC01` (GUI) + `DC02` (Server Core) with dual active/passive Entra Cloud Sync HA agents, MFA, Conditional Access, and Intune MDM.
* **Virtualization & High Availability:** Two Proxmox VE nodes (`pve-01`, `pve-02`) installed headlessly via CLI with dedicated **ZFS storage pools (`local-zfs`)** capped at 256 MB ARC for instant snapshots and scheduled ZFS replication, paired with a tiny QDevice (15 MB) on your management VM for a 3-vote HA quorum without needing a third server.
* **Shared Storage (`VMnet3`):** A lightweight Debian 12 Storage VM (1.0 GB, ext4) serving NFS (HA VM storage & bulk files), a 5 GB iSCSI LUN (block storage), and 5 GB NVMe-oF over Soft-RoCEv2 (MTU 1500 with boot persistence so storage connects before HA starts).
* **Network Segmentation (`VMnet2`):** pfSense routing and firewalling five isolated VLANs (Management, Servers, HR/Finance, Guest Wi-Fi, DMZ), plus a Site-to-Site VPN (HQ ↔ Branch) and Client VPN.
* **Backups & DevSecOps (30% Custom Value):**
  * **Proxmox Backup Server (PBS):** Automated daily backups and live file/VM restores.
  * **Terraform, Ansible + Infisical:** Ansible pulls API keys securely from Infisical and deploys containers.
  * **Grafana + Wazuh SIEM/XDR:** Prometheus/Grafana tracks performance metrics while Wazuh (capped at 1.5 GB RAM) detects intrusions and automatically blocks brute-force attacks.

---

## 3. Virtual Machine Resource Plan

| VMware VM | vCPUs | RAM | Purpose |
| :--- | :---: | :---: | :--- |
| **pfSense-HQ** | 1 | 512 MB | Main firewall, VLAN routing, VLAN 30/40 DHCP, ACLs, DMZ NAT & VPNs |
| **pve-01** | 2 | 6.0 GB | Proxmox Node 1 (`DC01` AD/DNS, DMZ Web LXC, HA Test VM stored on NFS; `local-zfs`; iSCSI & NVMe-oF mounted) |
| **pve-02** | 2 | 6.0 GB | Proxmox Node 2 (`DC02` Core, App/DB, Grafana, Infisical, Guest-Test LXCs; `local-zfs`) |
| **Storage-Node** | 1 | 1.0 GB | Debian 12 (ext4) serving NFS, 5 GB iSCSI, and 5 GB NVMe-oF RoCEv2 |
| **Mgmt-PBS-SIEM** | 2 | 3.5 GB | Proxmox Backup Server, QDevice, Terraform, Ansible & Wazuh SIEM (1.5 GB cap + 2 GB swap) |
| **pfSense-Branch** | 1 | 512 MB | Branch site Site-to-Site VPN (Suspended when idle) |
| **Win11-Client** | 2 | 2.5 GB | AD domain join, Intune compliance & Client VPN (Suspended when idle; vTPM 2.0 + Secure Boot enabled) |
| **Active Total** | **11 vCPUs** | **20.00 GB** | **Leaves 12.00 GB free for Windows Host OS** |

### Nested Proxmox VM & Container RAM Budget (Keeps 1.44–2.00 GB Free per Node)
* **Inside `pve-01` (6.0 GB total − 3.75 GB guests − 0.25 GB ZFS ARC = 2.00 GB free):**
  * **DC01** (Windows Server GUI + Entra Cloud Sync): 3.25 GB *(Disable dynamic ballooning: set Minimum = Maximum)*
  * **DMZ Web LXC** (Nginx/Caddy reverse proxy): 256 MB
  * **HA Test VM** (Alpine Linux on NFS for fast 120s failover): 256 MB
* **Inside `pve-02` (6.0 GB total − 4.31 GB guests − 0.25 GB ZFS ARC = 1.44 GB free):**
  * **DC02** (Windows Server Core): 1.5 GB *(Disable dynamic ballooning)*
  * **Guest-Test LXC** (Alpine Linux on VLAN 40 for live isolation test): 64 MB
  * **Infisical LXC** (Node.js + PostgreSQL + Redis): 1.5 GB RAM + 512 MB swap
  * **Grafana + Prometheus LXC**: 768 MB
  * **Internal App/DB LXC**: 512 MB

---

## 4. Network & VLAN Table

| VLAN / Network | Name | VMware Switch | Subnet / CIDR | Gateway | Hosted VMs & Static IPs | Access Policy |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **WAN** | Internet / ISP | `VMnet0` (NAT/Bridged) | DHCP | Host Gateway | `pfSense-HQ` (WAN), `pfSense-Branch` (WAN) | Inbound only on `80`/`443` (DMZ) & `51820` (VPN) |
| **VLAN 10** | Management | `VMnet2` (Trunk) | `10.10.10.0/24` | `10.10.10.1` | `pve-01` (`.11`), `pve-02` (`.12`), `Mgmt-PBS-SIEM` (`.20`), `Infisical` (`.21`), `Grafana` (`.22`) | Full admin access to all VLANs & WAN |
| **VLAN 20** | Servers & AD | `VMnet2` (Trunk) | `10.10.20.0/24` | `10.10.20.1` | `DC01` (`.10`), `DC02` (`.11`), `HA Test VM` (`.50`), `Internal App/DB` (`.60`) | Allows AD/DNS, Wazuh logs (`.20`), Branch VPN & WAN; blocks other VLANs |
| **VLAN 30** | HR / Finance | `VMnet2` (Trunk) | `10.10.30.0/24` | `10.10.30.1` | `Win11-Client` (`.101` via pfSense DHCP; DNS = `.10`, `.11`) | Allows AD, Internal App (`.60`), Wazuh & WAN; blocks Mgmt & DMZ |
| **VLAN 40** | Guest Wi-Fi | `VMnet2` (Trunk) | `10.10.40.0/24` | `10.10.40.1` | `Guest-Test LXC` (`.50` via pfSense DHCP) | Internet (`80`/`443`) & `1.1.1.1` DNS only; blocks all internal subnets |
| **VLAN 50** | DMZ | `VMnet2` (Trunk) | `10.10.50.0/24` | `10.10.50.1` | `DMZ Web LXC` (`.10`) | Proxies to `10.10.20.60:8080` only; blocks all other internal VLANs |
| **Untagged** | SAN / Cluster | `VMnet3` (Isolated) | `172.16.99.0/24` | None | `Storage-Node` (`.10`), `pve-01` (`.11`), `pve-02` (`.12`), `Mgmt-PBS-SIEM` (`.20`) | Air-gapped NFS, iSCSI, NVMe-oF RoCEv2, PBS & Corosync traffic |
| **Untagged** | Branch LAN | `VMnet4` (Isolated) | `10.20.0.0/24` | `10.20.0.1` | `pfSense-Branch` (`.1` — VPN routing verified from `10.20.0.1`) | Routed to HQ VLANs 20 & 30 over Site-to-Site VPN |
| **Tunnel** | Client VPN | WireGuard (`pfSense-HQ`) | `10.10.90.0/24` | `10.10.90.1` | Remote `Win11-Client` (`.2`–`.50`) | Remote access to VLAN 30 & Internal App (`10.10.20.60`) |

---

## 5. Two-Tier Topology

### Tier 1: VMware Workstation Host (7 Virtual "Physical" Servers)
1. **pfSense-HQ** — Main router and firewall.
2. **Storage-Node** — SAN/NAS appliance (NFS for HA VMs, iSCSI for block storage, NVMe-oF Soft-RoCEv2 for RDMA demonstration).
3. **Mgmt-PBS-SIEM** — Backup, automation, QDevice, and Wazuh SIEM server.
4. **pve-01** — Proxmox Server 1 (`local-zfs` + shared storage mounts).
5. **pve-02** — Proxmox Server 2 (`local-zfs` + shared storage mounts).
6. **pfSense-Branch** — Branch router *(suspended until demo)*.
7. **Win11-Client** — Employee laptop *(suspended until demo; connects on VLAN 30 for AD/Intune and switches to `VMnet0`/WAN for external WireGuard VPN test)*.

### Tier 2: Inside Proxmox (`pve-01` and `pve-02` Only — 8 Nested Workloads)
* **Inside `pve-01`:**
  1. **DC01** — Windows Server GUI (Active Directory & Entra Cloud Sync).
  2. **DMZ Web LXC** — Reverse proxy container.
  3. **HA Test VM** — Tiny Alpine Linux VM on NFS shared storage that fails over to `pve-02` in ~120s during your demo.
* **Inside `pve-02`:**
  4. **DC02** — Windows Server Core (Backup Domain Controller).
  5. **Infisical LXC** — Secrets vault container.
  6. **Grafana + Prometheus LXC** — Monitoring container.
  7. **Internal App/DB LXC** — Company web app container.
  8. **Guest-Test LXC** — 64 MB Alpine container on VLAN 40.

---

## 6. Service Summary (15 Workloads / 21 Services)

* **Compute & Virtualization (3 services):**
  1. **Proxmox VE Cluster** (`pve-01` & `pve-02`)
  2. **High Availability (HA) + Corosync QDevice** (3-vote quorum)
  3. **Windows 11 Managed Endpoint** (`Win11-Client` for domain & compliance testing)
* **Networking & Perimeter Security (5 services):**
  4. **`pfSense-HQ` Firewall & Router** (5 isolated VLANs, ACLs, NAT)
  5. **`pfSense-Branch` Router** (Remote branch gateway)
  6. **DHCP Services** (VLAN 30 & VLAN 40)
  7. **Site-to-Site VPN** (HQ ↔ Branch tunnel)
  8. **WireGuard Client VPN** (Remote split-tunnel access)
* **Shared Storage & Backups (5 services):**
  9. **NFS File Storage** (Shared HA VM storage & bulk files)
  10. **iSCSI Block Storage** (5 GB LUN)
  11. **NVMe-oF over Soft-RoCEv2** (5 GB RDMA block target)
  12. **Proxmox Backup Server (PBS)** (Automated backups & live restores)
  13. **ZFS Local Storage & Replication** (256 MB ARC cap, snapshots & node-to-node replication)
* **Identity, Access & Cloud MDM (3 services):**
  14. **Active Directory Domain Services & DNS** (`DC01` primary + `DC02` core replica)
  15. **Microsoft Entra Cloud Sync** (Dual HA agents + MFA & Conditional Access)
  16. **Microsoft Intune** (MDM & device compliance enforcement)
* **DevSecOps, Monitoring & Workloads (5 services):**
  17. **Infisical Secrets Vault** (Node.js + PostgreSQL + Redis)
  18. **Terraform & Ansible** (Automated IaC & secrets-driven provisioning)
  19. **Grafana + Prometheus** (Metrics & observability stack)
  20. **Wazuh SIEM / XDR** (Log ingestion, intrusion detection & Active Response)
  21. **Web & Reverse Proxy Workloads** (DMZ Nginx/Caddy proxy, Internal App/DB, HA Alpine VM, Guest-Test LXC)
