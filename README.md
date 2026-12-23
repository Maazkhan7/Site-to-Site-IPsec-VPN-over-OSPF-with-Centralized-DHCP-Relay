# 🔐Site-to-Site IPsec VPN over OSPF with Centralized DHCP Relay

[![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-blue?logo=cisco)](https://www.netacad.com/)
[![VPN](https://img.shields.io/badge/VPN-IPsec%20IKEv1-red)]()
[![Routing](https://img.shields.io/badge/Routing-OSPF-orange)]()
[![Encryption](https://img.shields.io/badge/Encryption-AES--256-brightgreen)]()
[![Status](https://img.shields.io/badge/Status-Verified%20%E2%9C%94-success)]()

> A two-site enterprise network secured with a **Site-to-Site IPsec VPN (IKEv1)**, routed over **OSPF**, with **centralized DHCP relay** feeding four VLANs across HQ and a remote branch — verified with live crypto session tables, encrypted packet counters, and cross-site ping tests.

---

## 📌 Table of Contents
- [Overview](#-overview)
- [Topology Diagram](#-topology-diagram)
- [IP Addressing Table](#-ip-addressing-table)
- [Design Highlights](#-design-highlights)
- [Configuration](#-configuration)
- [Verification](#-verification)
- [Results & Outcomes](#-results--outcomes)
- [Key Learnings](#-key-learnings)
- [Tools Used](#-tools-used)
- [Author](#-author)

---

## 🧭 Overview

This project simulates a real-world **HQ-to-Branch VPN deployment**. HQ (**R1 / Router5**) hosts a centralized DHCP server and two VLANs; the remote branch (**R2 / Router4**) hosts two more VLANs. The two sites are connected over a serial WAN link running **OSPF**, which handles all underlay reachability (the WAN subnet + each site's LAN prefixes).

On top of that routed WAN, a **Site-to-Site IPsec VPN tunnel (IKEv1)** is configured so that *any* traffic between the four VLAN subnets is automatically encrypted — end users on either site never need to know a VPN exists; it's fully transparent at Layer 3. DHCP for HQ's VLANs is handled by a relay (`ip helper-address`) pointing to a single centralized DHCP server, avoiding the need for a DHCP server on every VLAN.

---

## 🗺️ Topology Diagram

![Network topology](images/topology.png)

```
        HQ SITE (R1 / Router5)                              BRANCH SITE (R2 / Router4)

  [Server-PT]                                                                          
  DHCP-SERVER                                                                           
  10.1.1.2/24                                                                          
       |                                                                                
       | Gi0/1                     🔒 Site-to-Site IPsec VPN 🔒                         
  +-----------+   Serial0/2/0        (IKEv1 + AES-256)         Serial0/2/0   +-----------+
  |    R1     |============================================================|    R2     |
  | (Router5) |   1.1.1.1/24                                  1.1.1.2/24    | (Router4) |
  +-----------+                     <-- OSPF underlay -->                   +-----------+
       |                                                                          |
    Switch0                                                                   Switch1
  (Trunk 802.1Q)                                                            (Trunk 802.1Q)
    /       \                                                                 /       \
 VLAN10    VLAN20                                                        VLAN30    VLAN40
 PC-PT     PC-PT                                                          PC-PT     PC-PT
192.168.1.0/24  192.168.2.0/24                                     192.168.3.0/24  192.168.4.0/24

     ⬆ ip helper-address 10.1.1.2 (DHCP relay to HQ server) ⬆
```

**Encrypted traffic (via ACL 101 / crypto map):**
```
VLAN10 (192.168.1.0/24) ⇄ VLAN30 (192.168.3.0/24)
VLAN10 (192.168.1.0/24) ⇄ VLAN40 (192.168.4.0/24)
VLAN20 (192.168.2.0/24) ⇄ VLAN30 (192.168.3.0/24)
VLAN20 (192.168.2.0/24) ⇄ VLAN40 (192.168.4.0/24)
```

---

## 📋 IP Addressing Table

| Site | Segment | Network | Interface | Gateway / Address |
|------|----------|--------------------|---------------------------|--------------------|
| HQ | Server LAN | `10.1.1.0/24` | Gi0/1 (R1) | `10.1.1.1` |
| HQ | DHCP Server | `10.1.1.0/24` | Server-PT | `10.1.1.2` |
| HQ | VLAN 10 | `192.168.1.0/24` | Gi0/0.10 (dot1Q 10) | `192.168.1.1` |
| HQ | VLAN 20 | `192.168.2.0/24` | Gi0/0.20 (dot1Q 20) | `192.168.2.1` |
| WAN | Serial Link | `1.1.1.0/24` | R1 Serial0/2/0 | `1.1.1.1` |
| WAN | Serial Link | `1.1.1.0/24` | R2 Serial0/2/0 | `1.1.1.2` |
| Branch | VLAN 30 | `192.168.3.0/24` | Fa0/0.30 (dot1Q 30) | `192.168.3.1` |
| Branch | VLAN 40 | `192.168.4.0/24` | Fa0/0.40 (dot1Q 40) | `192.168.4.1` |

**VPN Peers:** R1 (`1.1.1.1`) ⇄ R2 (`1.1.1.2`) | **Routing:** OSPF (WAN + LAN prefixes)

---

## ✨ Design Highlights

- 🔹 **IKEv1 Phase 1 (ISAKMP)** — AES-256 encryption, pre-shared key authentication, DH Group 2
- 🔹 **IKEv1 Phase 2 (IPsec)** — transform-set `esp-aes + esp-sha-hmac`, Tunnel mode
- 🔹 **Crypto ACL (101)** — defines exactly which subnet pairs get encrypted (4 explicit permit statements)
- 🔹 **Crypto map** bound to the WAN interface, tying peer, transform-set, and ACL together in one policy
- 🔹 **OSPF underlay** — carries the WAN /24 and both sites' LAN prefixes so IPsec peers can reach each other and route encrypted packets
- 🔹 **Router-on-a-stick** — 2 VLANs per site trunked over a single physical link with 802.1Q sub-interfaces
- 🔹 **Centralized DHCP with relay** — `ip helper-address 10.1.1.2` on every HQ VLAN sub-interface forwards broadcast DHCP requests to one central server

---

## ⚙️ Configuration

### R1 (HQ / Router5) — Interfaces + DHCP Relay
```cisco
interface GigabitEthernet0/1
 ip address 10.1.1.1 255.255.255.0
 no shutdown

interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.1.1 255.255.255.0
 ip helper-address 10.1.1.2

interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.2.1 255.255.255.0
 ip helper-address 10.1.1.2

interface Serial0/2/0
 clock rate 64000
 ip address 1.1.1.1 255.255.255.0
 no shutdown
 crypto map vpnmap
```

### R1 — IKEv1 Phase 1 (ISAKMP)
```cisco
crypto isakmp policy 10
 encryption aes 256
 authentication pre-share
 group 2

crypto isakmp key cisco123 address 1.1.1.2
```

### R1 — IKEv1 Phase 2 (IPsec) + Crypto ACL + Crypto Map
```cisco
crypto ipsec transform-set MYSET esp-aes esp-sha-hmac

access-list 101 permit ip 192.168.1.0 0.0.0.255 192.168.3.0 0.0.0.255
access-list 101 permit ip 192.168.1.0 0.0.0.255 192.168.4.0 0.0.0.255
access-list 101 permit ip 192.168.2.0 0.0.0.255 192.168.3.0 0.0.0.255
access-list 101 permit ip 192.168.2.0 0.0.0.255 192.168.4.0 0.0.0.255

crypto map vpnmap 10 ipsec-isakmp
 set peer 1.1.1.2
 set transform-set MYSET
 match address 101
```

> R2 (Branch / Router4) mirrors this configuration with the peer set to `1.1.1.1` and the same ACL/transform-set, applied to its own Serial0/2/0.

---

## ✅ Verification

### 1️⃣ Crypto map status (R1)
```
R1#show crypto map
Crypto Map vpnmap 10 ipsec-isakmp
    Peer = 1.1.1.2
    Extended IP access list 101
        permit ip 192.168.1.0 0.0.0.255 192.168.3.0 0.0.0.255
        permit ip 192.168.1.0 0.0.0.255 192.168.4.0 0.0.0.255
        permit ip 192.168.2.0 0.0.0.255 192.168.3.0 0.0.0.255
        permit ip 192.168.2.0 0.0.0.255 192.168.4.0 0.0.0.255
    Transform sets={ MYSET, }
    Interfaces using crypto map vpnmap: Serial0/2/0
```

### 2️⃣ ISAKMP Phase 1 SA — Tunnel negotiated successfully
```
R1#show crypto isakmp sa
IPv4 Crypto ISAKMP SA
dst           src            state       conn-id slot status
1.1.1.2       1.1.1.1        QM_IDLE     1053    0   ACTIVE
```
`QM_IDLE` + `ACTIVE` confirms Phase 1 completed and the tunnel is stable, idle, and ready to carry traffic.

### 3️⃣ IPsec Phase 2 SAs — one per VLAN subnet pair, all encrypting real traffic
```
R1#show crypto ipsec sa

local ident: 192.168.1.0/255.255.255.0   remote ident: 192.168.3.0/255.255.255.0
  #pkts encaps: 3, #pkts encrypt: 3   |   #pkts decaps: 5, #pkts decrypt: 5

local ident: 192.168.1.0/255.255.255.0   remote ident: 192.168.4.0/255.255.255.0
  #pkts encaps: 4, #pkts encrypt: 4   |   #pkts decaps: 0, #pkts decrypt: 0

local ident: 192.168.2.0/255.255.255.0   remote ident: 192.168.3.0/255.255.255.0
  #pkts encaps: 0, #pkts encrypt: 0   |   #pkts decaps: 0, #pkts decrypt: 0
```
Four distinct SA pairs confirm the crypto ACL is correctly matching each VLAN combination, and non-zero encaps/decaps counters prove actual encrypted user traffic — not just a negotiated-but-idle tunnel.

### 4️⃣ OSPF underlay routing (R2 / Branch — Router4)
```
R2#show ip route
O    10.1.1.0/24    [110/65] via 1.1.1.1, Serial0/2/0
O    192.168.1.0/24 [110/65] via 1.1.1.1, Serial0/2/0
O    192.168.2.0/24 [110/65] via 1.1.1.1, Serial0/2/0
C    192.168.3.0/24    directly connected, FastEthernet0/0.30
C    192.168.4.0/24    directly connected, FastEthernet0/0.40
```
Confirms OSPF is successfully advertising all HQ-side prefixes to the branch, which is what makes the VPN peers (and encrypted traffic) routable in the first place.

### 5️⃣ Cross-site connectivity (PC0 → Branch VLANs)
```
C:\>ping 192.168.2.2      →  3/4 received (tunnel/ARP settling on first packet)
C:\>ping 192.168.3.2      →  2/4 received, then stable replies (TTL=126)
C:\>ping 192.168.4.2      →  3/4 received (TTL=126)
```
Initial packet loss on each new destination is expected — it's the time needed for IKE/IPsec SA negotiation on first contact. Once the SA is established, subsequent replies come back cleanly with consistent latency.

---

## 🎯 Results & Outcomes

| Test | Expected | Result |
|------|-----------|--------|
| ISAKMP Phase 1 negotiation | SA state `QM_IDLE`, status `ACTIVE` | ✅ Passed |
| IPsec Phase 2 SA per subnet pair | 4 SAs (VLAN10/20 ↔ VLAN30/40) | ✅ Passed |
| Encrypted traffic counters | Non-zero `#pkts encaps/decaps` | ✅ Passed |
| OSPF route propagation | All HQ + WAN prefixes visible at Branch | ✅ Passed |
| Cross-site ping (VPN-protected subnets) | Reachable after initial IKE negotiation | ✅ Passed |
| DHCP relay to centralized server | Clients on VLAN10/20 obtain IP via 10.1.1.2 | ✅ Passed |

**Bottom line:** A fully encrypted, OSPF-routed Site-to-Site VPN connecting two multi-VLAN sites, with centralized DHCP — traffic between all four VLANs is automatically protected in transit, with zero configuration needed on end devices.

---

## 📚 Key Learnings

- **IPsec has two distinct phases** — ISAKMP (Phase 1, tunnel-to-tunnel authentication) and IPsec (Phase 2, per-subnet-pair data encryption) — and both must be verified separately
- A single crypto map can generate **multiple IPsec SAs** — one for every unique source/destination pair permitted by the crypto ACL, not just one SA per tunnel
- **Routing must exist before crypto works** — IPsec doesn't provide reachability, it only encrypts traffic that's already routable; OSPF (or static routes) must get packets to the WAN interface first
- `ip helper-address` converts DHCP broadcast requests into unicast, letting a single centralized server serve multiple remote VLANs without per-site DHCP infrastructure
- The crypto ACL is the single most important configuration piece — traffic not matched by it is either dropped or sent in the clear, depending on other policy, so ACL accuracy is critical
- First-packet loss on a fresh IPsec destination is normal and expected — it reflects real-world IKE negotiation delay, not a fault

---

## 🛠️ Tools Used

- Cisco Packet Tracer
- IPsec VPN (IKEv1 — ISAKMP + Transform Sets + Crypto Maps)
- OSPF (Underlay Routing)
- DHCP Relay (`ip helper-address`)
- 802.1Q VLAN Trunking (Router-on-a-Stick)
- Cisco IOS CLI

---

## 📸 Screenshots

**Ping**

![Ping](images/01-ping.png)

**R1 access lists isakmp SA**

![R1 access lists isakmp SA](images/02-r1-access-lists-isakmp-sa.png)

**R1 IPsec SA**

![R1 IPsec SA](images/03-r1-ipsec-sa.png)

**IPsec SA subnet1**

![IPsec SA subnet1](images/04-ipsec-sa-subnet1.png)

**IPsec SA subnet2**

![IPsec SA subnet2](images/05-ipsec-sa-subnet2.png)

**IPsec SA continued**

![IPsec SA continued](images/06-ipsec-sa-continued.png)

**R2 IP route**

![R2 IP route](images/07-r2-ip-route.png)

---

## 👤 Author

**Maaz Khan**
CCNA-Certified Network & NOC Engineer | Cisco ID: **CSCO15140445**

🔗 [LinkedIn](https://linkedin.com/in/maazkhanms)
📁 More labs in this series on GitHub

---

⭐ If you found this lab useful, consider starring the repo!
