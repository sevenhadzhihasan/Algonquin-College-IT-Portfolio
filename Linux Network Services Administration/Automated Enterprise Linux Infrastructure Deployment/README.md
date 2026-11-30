# Automated Enterprise Linux Infrastructure Deployment (CedarPeak Technologies)

![Platform](https://shields.io)
![Automation](https://shields.io)
![Security](https://shields.io)

## 1. Executive Summary
Designed and implemented a **zero-touch, idempotent Infrastructure-as-Code (IaC) deployment suite** on Red Hat Enterprise Linux 8 (RHEL 8) to provision a multi-service corporate server (`srv.cedarpeak.local`) and an automated client validation node.

The solution orchestrates **10 modular Bash provisioning scripts** alongside automated audit and rollback tooling—eliminating manual configuration drift, enforcing defense-in-depth access controls, and validating all network, identity, web, mail, and file-sharing services end to end.

---

## 2. Network Architecture & IP Addressing Matrix
The infrastructure segments administrative, client, and isolated HTTPS services across dedicated RFC 1918 subnets (`172.16.30.0/24`, `172.16.31.0/24`, and `172.16.32.0/24`) with persistent static routing and dual-homed interface configuration.

| Node Role | Hostname | Interface | IPv4 Address / Subnet | Purpose & Traffic Scope |
| :--- | :--- | :--- | :--- | :--- |
| **Enterprise Server (Primary)** | `srv.cedarpeak.local` | `ens224` | `172.16.30.130/24` | Internal DNS, HTTP/Portal, Postfix SMTP, Samba, NFS, SSH |
| **Enterprise Server (HTTPS Isolated)** | `secure.summitridge.local` | `ens224:1` | `172.16.32.130/24` | Dedicated TLS/HTTPS virtual host (Port 443 only; all other ports dropped) |
| **Enterprise Server (WAN)** | `srv.cedarpeak.local` | `ens160` | DHCP | External package repository resolution during initial build |
| **Validation Client Node** | `client.summitridge.local` | `ens224` | `172.16.31.130/24` | Automated service verification, CIFS/NFS mounting, and security policy testing |

---

## 3. Core Services & Engineering Implementation

### A. Modular Automation & Lifecycle Orchestration
* **Centralized Configuration Registry:** All IP addresses, domain zones, paths, logging functions, and timestamped pre-change backup routines are abstracted into a single configuration layer (`config.sh`), preventing hardcoded values across modules.
* **Idempotent Execution:** Every provisioning module checks existing system state (installed RPMs, existing UIDs/GIDs, active firewall chains, and configuration markers) before applying changes—allowing safe re-execution without duplicate rules or account collisions.
* **Automated Audit & Rollback:** Includes a 24-point server health-check suite (`verify.sh`), a client-side end-to-end validation suite (`test_all.sh`), and a clean teardown/restore orchestrator (`rollback.sh`).

### B. Authoritative Dual-Zone DNS (BIND9)
* Configured authoritative forward lookup zones for internal corporate infrastructure (`cedarpeak.local`) and customer-facing web services (`summitridge.local`), plus reverse DNS (`16.172.in-addr.arpa`).
* Enforced query and recursion ACLs restricted strictly to localhost and trusted internal subnets (`172.16.30.0/24`, `172.16.31.0/24`), validated automatically via `named-checkconf` and `named-checkzone`.

| FQDN | Record Type | Target IP | Role |
| :--- | :--- | :--- | :--- |
| `ns1.cedarpeak.local` | `A` / `NS` / `PTR` | `172.16.30.130` | Authoritative Nameserver |
| `srv.cedarpeak.local` | `A` / `PTR` | `172.16.30.130` | Primary Infrastructure Host |
| `mail.cedarpeak.local` | `A` / `MX 10` / `PTR` | `172.16.30.130` | Corporate SMTP Mail Server |
| `files.cedarpeak.local` | `A` / `PTR` | `172.16.30.130` | Enterprise File Services |
| `www.summitridge.local` | `A` / `PTR` | `172.16.30.130` | Public Corporate Website (HTTP) |
| `portal.summitridge.local` | `A` / `PTR` | `172.16.30.130` | Authenticated Internal Portal (HTTP Basic Auth) |
| `secure.summitridge.local` | `A` / `PTR` | `172.16.32.130` | Isolated TLS/HTTPS Virtual Host |

### C. Identity, RBAC & OpenSSH Hardening
* **Role-Based Access Control:** Provisioned 7 functional groups (`geeks`, `linux-admins`, `network`, `security`, `helpdesk`, `management`, `qa`) and 8 employee accounts with SGID (`2770`) departmental directories to enforce group inheritance.
* **Zero-Hardcoded-Credential Design:** Initial account passwords are generated cryptographically at runtime via OpenSSL (`openssl rand`) and written exclusively to a root-only file (`chmod 600`), keeping source repositories and logs completely free of secrets.
* **Granular SSH Policy (`Match User`):**
  * Disabled direct `root` SSH login (`PermitRootLogin no`) and X11 forwarding.
  * Enforced **Ed25519 public-key-only authentication** (`AuthenticationMethods publickey`) for privileged administrative users (`daniel`, `priya`, `ethan`).
  * Restricted password-based SSH authentication solely to designated support/engineering accounts (`lucas`, `sofia`) while blocking all unauthorized users (`olivia`, `grace`, `noah`).

### D. Multi-VHost Apache HTTP/HTTPS Web Services
* **Public Website (`www.summitridge.local`):** Served over HTTP on `172.16.30.130:80`.
* **Protected Portal (`portal.summitridge.local`):** Enforced HTTP Basic Authentication (`401 Unauthorized` without valid `.htpasswd` credentials).
* **Isolated TLS Portal (`secure.summitridge.local`):** Bound exclusively to secondary IP `172.16.32.130:443` using a 2048-bit X.509 certificate and `mod_ssl`.

### E. Internal Mail Routing (Postfix)
* Configured Postfix with `Maildir/` local storage and departmental distribution aliases (`geeks`, `linux-admins`, `network`, `helpdesk`, `security`, `management`, `qa`), enabling single-address team notifications verified across multi-recipient Maildirs.

### F. Cross-Platform File Sharing (Samba & NFSv4)
* **Samba (`smb` / `nmb`):** Bound exclusively to `172.16.30.130` with user-level security (`tdbsam`) and SELinux `samba_share_t` contexts:
  * `/shares/public` (`1777` sticky bit) — authenticated employee collaboration.
  * `/shares/projects` (`2770`) — restricted strictly to `@geeks`.
  * `/shares/management` (`2770`) — restricted strictly to `@management`.
* **NFS (`nfs-server`):** Exported `/exports/projects` (`rw,sync,no_root_squash`) to the client subnet (`172.16.31.0/24`) and `/exports/packages` (`ro,sync`) to `172.16.30.0/24`, with persistent `/etc/fstab` (`_netdev`) mounts on the client node.

### G. Perimeter Firewall & SELinux Enforcement
* Replaced `firewalld` with persistent default-deny `iptables` rules (`INPUT DROP`, `FORWARD DROP`, `OUTPUT ACCEPT`):
  * **Secondary IP (`172.16.32.130`):** Permits **TCP 443 (HTTPS) only** and explicitly drops all other protocols (including ICMP and SSH).
  * **Primary IP (`172.16.30.130`):** Permits only required service ports (`22, 25, 53, 80, 111, 137-139, 443, 445, 2049, 20048`) and ICMP from trusted internal subnets.
* Maintained SELinux in **Enforcing** mode across all services (`restorecon` and booleans applied programmatically—zero `setenforce 0` workarounds).

---

## 4. Verification & Audit Summary

| Audit Category | Validation Method | Outcome |
| :--- | :--- | :--- |
| **Server Health Audit** | Automated 24-point check (`verify.sh`) across daemons, DNS, HTTP/HTTPS, permissions, aliases, SSH, and `iptables` | **24 PASSED \| 0 FAILED** |
| **Network & Firewall Isolation** | `nc` port scans & `ping` from `172.16.31.130` against primary (`30.130`) and secondary (`32.130`) IPs | **Verified** (443-only isolation confirmed on `32.130`) |
| **DNS Resolution** | Forward (`A`, `MX`) and reverse (`PTR`) lookups via `dig` and `host` across both zones | **Verified** |
| **SSH Access Matrix** | Key-only login (`daniel`), password rejection on key-only accounts, password login (`lucas`), and denial of `root`/`olivia` | **Verified** |
| **Web & TLS Security** | `curl` validation against `www`, `portal` (`401` challenge + authenticated `200`), and `secure` (HTTPS) | **Verified** |
| **Mail Group Routing** | SMTP delivery to `geeks@cedarpeak.local` & `linux-admins@cedarpeak.local` verified in recipient `Maildir/new/` | **Verified** |
| **Storage & RBAC** | Persistent CIFS & NFS mounts in `/etc/fstab`; cross-group write/mount denial verified between `@geeks` and `@management` | **Verified** |

---

## 5. Repository Structure (Overview)
```text
├── config.sh                 # Centralized environment variables, logging & backup helpers
├── deploy.sh                 # Master non-interactive deployment orchestrator
├── verify.sh                 # 24-check server health & security compliance audit
├── rollback.sh               # Clean environment teardown & backup restoration
└── modules/
    ├── package.sh            # RPM dependency verification & installation
    ├── groups_dirs.sh        # RBAC group creation & SGID directory provisioning
    ├── users.sh              # Programmatic Linux & Samba user provisioning
    ├── ssh.sh                # OpenSSH hardening & authorized_keys deployment
    ├── dns.sh                # BIND9 dual-zone forward & reverse DNS setup
    ├── apache.sh             # Multi-VHost HTTP, Basic Auth & TLS/HTTPS setup
    ├── postfix.sh            # Postfix SMTP & departmental mail alias configuration
    ├── samba.sh              # Samba share configuration & SELinux labeling
    ├── nfs.sh                # NFSv4 export configuration & daemon activation
    └── firewall.sh           # Default-deny iptables perimeter enforcement
```

> *Note: Source scripts, private keys, and runtime credential logs are intentionally omitted from this public portfolio repository in accordance with security best practices.*
