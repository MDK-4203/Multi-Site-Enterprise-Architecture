# readme

# 🌐 Company Network Design & Implementation

> **CS-260 – Computer Networks | Air University**
> 
> 
> A scalable, secure, multi-site enterprise network designed and simulated in Cisco Packet Tracer, featuring hierarchical architecture, dynamic routing, VLAN segmentation, and layered security across Canadian office locations.
> 

---

## 📋 Project Overview

Modern multi-site organizations require resilient, secure, and centrally managed network infrastructures. This project designs and implements a production-grade enterprise network spanning **Toronto (HQ), Vancouver, Ottawa, and Montreal**. The solution follows Cisco’s three-tier hierarchical model (Core → Distribution → Access), integrates essential network services, and enforces defense-in-depth security controls.

---

## 🎯 Objectives

- ✅ Design a multi-site Canadian enterprise network with centralized services
- ✅ Implement dynamic routing (OSPF), VLAN segmentation, and redundant core switching
- ✅ Provide secure Internet access via NAT/PAT, ASA Firewall, and ACLs
- ✅ Deploy core network services: DHCP, DNS, HTTP, FTP, Email, and WPA2 wireless
- ✅ Establish secure inter-site communication using IPsec VPN tunnels
- ✅ Document addressing, VLANs, routing tables, and security policies professionally

---

## 🏗️ Architecture & Topology

| Layer | Function | Devices |
| --- | --- | --- |
| **Core** | High-speed backbone, inter-site & server farm connectivity | Dual Multilayer Switches (Redundant) |
| **Distribution** | Policy enforcement, inter-VLAN routing, branch aggregation | Layer 3 Switches, SVIs |
| **Access** | End-device connectivity | Switches, Wireless APs, IP Phones, PCs |
| **Perimeter** | Security boundary, Internet gateway | Cisco ASA Firewall, ISP Router |

📍 **Sites:** Toronto HQ | Vancouver Branch | Ottawa Branch | Montreal Branch

🖥️ **Server Farm:** Centralized DHCP, DNS, Web, FTP, Email servers + Azure VM component

---

## 🛠️ Technologies & Protocols

| Category | Implementation |
| --- | --- |
| **Routing** | OSPF (Area 0), Static default routes |
| **Switching** | VLANs, Trunking (802.1Q), SVI (Inter-VLAN Routing) |
| **Security** | Cisco ASA Firewall, NAT/PAT, Extended ACLs, IPsec VPN (AES-256) |
| **Services** | DHCP Scopes, DNS A-Records, HTTP/FTP/Email Servers |
| **Wireless** | WPA2-PSK secured Access Points |
| **VoIP** | Dedicated VLANs, SIP/SCCP-ready infrastructure |

---

## 🔐 Security Implementation

### 🛡️ Perimeter (ASA Firewall)

- **NAT/PAT:** `nat (inside,outside) dynamic interface` for outbound Internet access
- **ACLs:** Restrict inbound traffic, permit only authorized services (HTTPS, management)
- **Zones:** Strict `inside`/`outside` interface security levels
- Tunnels established between Toronto HQ and all branches
- AES-256 encryption + SHA integrity + Pre-Shared Keys

### 📡 Router & Switch Hardening

- Extended ACLs on branch routers to filter inter-VLAN & unauthorized traffic
- SVI routing with implicit deny policies
- Console/VTY password protection & login banners

---

## 🧪 Verification & Testing

| Test | Command / Method | Expected Result |
| --- | --- | --- |
| **DHCP Lease** | `ipconfig /renew` on client | Valid IP from correct pool |
| **DNS Resolution** | `nslookup ftpserver` | Resolves to `192.168.44.139` |
| **Inter-VLAN Routing** | `ping` across VLANs | Successful ICMP replies via SVIs |
| **OSPF Adjacency** | `show ip ospf neighbor` | `FULL` state with all peers |
| **IPsec Tunnels** | `show crypto ipsec sa` | Active SAs, packets encrypted/decrypted |
| **Firewall NAT** | `show xlate` on ASA | Internal → Public IP mappings visible |
| **Wireless Auth** | Connect with WPA2-PSK | Successful association & DHCP lease |

---

## 🚀 How to Run & Verify

1. Open `Enterprise_Network.pkt` in **Cisco Packet Tracer 8.2+**
2. Power on all devices (pre-configured via CLI)
3. Wait ~60–90 seconds for OSPF convergence & service initialization
4. Run verification commands:

```bash
# Check routing & neighbors
TOR-R1# show ip route ospf
TOR-R1# show ip ospf neighbor

# Verify VLANs & SVIs
TOR-SW1# show vlan brief
TOR-SW1# show ip interface brief

# Inspect firewall & NAT
ASA# show access-list
ASA# show xlate

# Validate VPN tunnels
VAN-R1# show crypto ipsec sa
```

---

## 👥 Team & Course Information

**Muhammad Huzaifa**

**Eman Sajid**

**Muhammad Abdullah**

**Daniyal Aftab Mirza**

---

## 📄 License

This project is developed for **academic and educational purposes** under the CS-260 curriculum. Configurations, topologies, and documentation may be reused for learning with proper attribution. Unauthorized deployment in production environments is not recommended without professional validation.