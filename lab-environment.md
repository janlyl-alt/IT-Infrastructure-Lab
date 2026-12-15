# Lab Environment & Network Topology

This document defines the hardware, virtualization layer, network segmentation, IP addressing plan, and baseline routing behavior of the **IT-Infrastructure-Lab**. All configurations listed below reflect the current verified state of the environment.

---

## 1. Host & Hypervisor Specifications

The entire lab runs locally on a single physical workstation using **VMware Workstation Pro**:

* **Host Hardware:** Gigabyte Gaming A16 (Intel Core i7-13620H, 16 GB DDR5 RAM)
* **Host OS:** Windows 11 Home Single Language
* **Hypervisor:** VMware Workstation Pro
* **Virtual Switches:**
  * **`VMnet0` (Bridged):** Bridged directly to the host's physical wireless adapter (`Intel Wi-Fi 6E AX211`) to provide upstream internet connectivity to the pfSense WAN interface.
  * **`VMnet3` (Host-Only):** Isolated Layer 2 virtual switch (`192.168.2.0/24`) with VMware's built-in local DHCP service **disabled** so all IP assignment and routing remain explicitly controlled inside the lab.

---

## 2. Network Topology

The lab separates internal virtual machines from the physical home LAN (`192.168.254.0/24`) behind a **pfSense** perimeter router/firewall. All server VMs reside strictly on `VMnet3` and must traverse `192.168.2.1` for external access.

```mermaid
flowchart TB
    INET(("Internet")) --- ISP["Upstream Home Router<br/>LAN Gateway: 192.168.254.254/24"]

    subgraph PHYS["Physical Host Network (192.168.254.0/24)"]
        ISP --- HOST_WIFI["Host Physical Wi-Fi<br/>192.168.254.1/24"]
        ISP -.->|Bridged via VMnet0| PFS_WAN["pfSense WAN (em0)<br/>192.168.254.210/24"]
    end

    subgraph LAB["VMware Workstation Pro — Isolated Lab Switch (VMnet3: 192.168.2.0/24)"]
        PFS_WAN === PFS_LAN["pfSense LAN (em1)<br/>Gateway & DNS: 192.168.2.1/24"]
        PFS_LAN --- SW["VMnet3 Virtual Switch (Host-Only)"]
        SW --- HOST_VMNET["Host VMnet3 Adapter<br/>192.168.2.2/24 (No GW / No DNS)"]
        SW --- UBUNTU["Ubuntu Server<br/>192.168.2.10/24"]
        SW --- WINSVR["Windows Server<br/>192.168.2.20/24"]
    end
```

---

## 3. IP Address Management (IPAM)

| Node / Host | OS / Appliance | VMware Network | Interface | IPv4 Address | Subnet Mask | Default Gateway | DNS Server | Current Role & Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Home Router** | Physical ISP ONT | Physical Wi-Fi | LAN | `192.168.254.254` | `255.255.255.0` | ISP Upstream | ISP DNS | Upstream internet gateway |
| **Host (Wi-Fi)** | Windows 11 Home | Physical Wi-Fi | `Wi-Fi` | `192.168.254.1` | `255.255.255.0` | `192.168.254.254` | ISP / Upstream | Host primary internet interface |
| **Host (Lab NIC)** | Windows 11 Home | Host-Only (`VMnet3`) | `VMnet3` | `192.168.2.2` | `255.255.255.0` | *(Blank)* | *(Blank)* | Host-to-lab management interface |
| **pfSense (WAN)** | pfSense 2.8.1-RELEASE | Bridged (`VMnet0`) | `em0` | `192.168.254.210` | `255.255.255.0` | `192.168.254.254` | Upstream | Perimeter WAN interface (Static) |
| **pfSense (LAN)** | pfSense 2.8.1-RELEASE | Host-Only (`VMnet3`) | `em1` | `192.168.2.1` | `255.255.255.0` | — | Local Resolver | Internal router, NAT & DNS resolver |
| **Ubuntu Server** | Ubuntu Server LTS | Host-Only (`VMnet3`) | `ens33` | `192.168.2.10` | `255.255.255.0` | `192.168.2.1` | `192.168.2.1` | Linux administration & CLI node |
| **Windows Server** | Windows Server | Host-Only (`VMnet3`) | `Ethernet0` | `192.168.2.20` | `255.255.255.0` | `192.168.2.1` | `192.168.2.1` | Windows Server (AD DS role installed; promotion pending) |

---

## 4. Key Network Design Decisions

1. **Static Upstream IP for pfSense WAN (`192.168.254.210`):**
   The upstream home router's DHCP scope is bounded to `192.168.254.100–.125`. Assigning `192.168.254.210` statically to `em0` prevents IP collisions with physical household devices and keeps NAT/firewall documentation deterministic across reboots.
2. **Omitted Gateway and DNS on Host `VMnet3` (`192.168.2.2`):**
   Because the Windows 11 host already receives its primary internet default route (`0.0.0.0/0`) via `192.168.254.254` on Wi-Fi, leaving the Default Gateway and DNS fields blank on the `VMnet3` host adapter avoids dual-gateway routing ambiguity. Windows relies on its automatic on-link route for `192.168.2.0/24` to reach lab VMs directly.
3. **Double-NAT Outbound Traffic Path:**
   Outbound internet requests from lab VMs follow a predictable two-hop translation path:
   `VM (192.168.2.x)` $\rightarrow$ `pfSense LAN (192.168.2.1)` $\rightarrow$ *NAT to `192.168.254.210`* $\rightarrow$ `Home Gateway (192.168.254.254)` $\rightarrow$ `Internet`.
4. **pfSense Private WAN Rule Adjustment:**
   Because pfSense's WAN sits on an RFC 1918 private subnet (`192.168.254.0/24`), *"Block private networks and loopback addresses"* is disabled on `em0` so upstream gateway traffic is not dropped.

---

## 5. Baseline Verification Commands

The following commands are the baseline verification checks for this environment. Run these to confirm Layer 2/Layer 3 reachability and DNS resolution, and re-run after any configuration change.

### Ubuntu Server (`192.168.2.10`)
```bash
# Verify static IP assignment and default route via pfSense LAN
ip -4 addr show ens33
ip route

# Verify internal gateway reachability, cross-VM connectivity, and outbound NAT
ping -c 3 192.168.2.1
ping -c 3 192.168.2.20
traceroute -n 8.8.8.8

# Verify DNS resolution through pfSense
nslookup google.com 192.168.2.1
```

### Windows Server (`192.168.2.20`)
```powershell
# Verify IPv4 configuration, gateway, and DNS server
ipconfig /all

# Verify gateway and Linux peer reachability
ping -n 3 192.168.2.1
ping -n 3 192.168.2.10
```

---

## 6. Planned Architecture Progression (Not Yet Applied)

* **Domain & Infrastructure Services Migration:** Promote Windows Server (`192.168.2.20`) to an Active Directory Domain Controller (AD DS), configure Windows DNS with `192.168.2.1` as its upstream forwarder, and migrate DHCP scope management from pfSense to Windows Server.
* **Host-to-Lab ICMP Diagnostics:** Complete root-cause documentation for Windows Defender Firewall inbound ICMPv4 filtering on the `VMnet3` host interface (`192.168.2.2`).
* **Multi-Segment Firewalling:** Introduce a secondary virtual switch (`VMnet4`) on pfSense to isolate server workloads behind explicit inter-VLAN/inter-interface firewall rules.
