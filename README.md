# 🔴 Cisco Lab: OSPF Multi-Area Enterprise Network 

> **Tools:** Cisco Packet Tracer · OSPF Multi-Area (Area 0 + Area 1 + Area 2) · ABR (Area Border Router) · Router-on-a-Stick · 8 VLANs · DHCP Server (8.8.8.8 DNS) · Inter-Area Routes (O IA)

---

## 📌 Project Overview

**Project** is the most architecturally advanced OSPF lab in this series — implementing **OSPF Multi-Area** routing with three distinct areas: **Area 0 (Backbone)**, **Area 1 (BRANCH-A side)**, and **Area 2 (BRANCH-B side)**. Two routers act as **ABRs (Area Border Routers)** — one connecting Area 0 to Area 1, and another connecting Area 0 to Area 2 — redistributing inter-area summary LSAs between areas.

The ISP sits entirely in Area 0. BRANCH-A1 and BRANCH-A2 routers connect Areas 1 and 0 respectively (ABR). BRANCH-B1 and BRANCH-B2 routers connect Areas 0 and 2 (ABR). All 8 VLANs receive DHCP addresses from a centralized server with Google DNS (8.8.8.8), and inter-area routes appear as `O IA` in every router's routing table.

---

## 🗺️ Network Topology — 3-Area OSPF Design

![Network topology](screenshots/topology-3area.png)

```
                         ┌──────────────────────────────────────┐
                         │         ISP (Router0)                │
                         │         OSPF AREA 0 (Backbone)       │
                         │    10.1.1.0/24 ← DHCP-SERVER        │
                         └────────┬──────────────────┬──────────┘
                            Serial2/0           Serial3/0
                           2.1.1.0/24           3.1.1.0/24
                           Area 0               Area 0
                                │                    │
               ┌────────────────┴────┐     ┌─────────┴──────────────┐
               │   BRANCH-1B        │     │   BRANCH-2A            │
               │   (Router2)        │     │   (Router2 right side) │
               │   ABR: Area 0+1    │     │   ABR: Area 0+2        │
               └───────┬────────────┘     └───────────┬────────────┘
                  1.1.1.0/24                      4.1.1.0/24
                  Area 1                          Area 2
                       │                               │
          ┌────────────┴──────┐           ┌────────────┴──────┐
          │    BRANCH-1A      │           │    BRANCH-2B      │
          │    (Router4)      │           │    (Router3)      │
          │    OSPF Area 1    │           │    OSPF Area 2    │
          └───────┬───────────┘           └─────────┬─────────┘
                  │                                 │
            Switch3 (sw-1)                    Switch2+Switch4
           /    |    \                       /    |    \    \
        Fa0/1 Fa0/2 ...                  Fa0/1 Fa0/2 Fa0/1 Fa0/2
         PC4   PC5                        PC2   PC3   PC6   PC7

AREA 0 (Backbone):   ISP — 10.1.1.0/24, 2.1.1.0/24, 3.1.1.0/24, 4.1.1.0/24
AREA 1 (BRANCH-A):   VLAN 10 (192.168.1.0/24) · VLAN 20 (192.168.2.0/24)
                     VLAN 30 (192.168.3.0/24) · VLAN 40 (192.168.4.0/24)
AREA 2 (BRANCH-B):   VLAN 50 (192.168.5.0/24) · VLAN 60 (192.168.6.0/24)
                     VLAN 70 (192.168.7.0/24) · VLAN 80 (192.168.8.0/24)
```

### Router Roles in Multi-Area OSPF

| Router | Hostname | Areas | Role |
|---|---|---|---|
| Router0 | ISP | Area 0 only | Internal Router (backbone) |
| Router2 (left) | BRANCH-1B | Area 0 + Area 1 | **ABR** — connects backbone to Area 1 |
| Router4 | BRANCH-1A | Area 1 only | Internal Router (Area 1) |
| Router1 (right) | BRANCH-2A | Area 0 + Area 2 | **ABR** — connects backbone to Area 2 |
| Router3 | BRANCH-2B | Area 2 only | Internal Router (Area 2) |

---

## 🔴 OSPF Multi-Area Deep Dive

### Why Multi-Area OSPF?

Single-area OSPF works for small networks, but as the network grows, problems emerge:

| Problem (Single Area) | Solution (Multi-Area) |
|---|---|
| Every router runs SPF for entire topology | SPF runs only within each area |
| Full LSDB on every router — high memory | Each area has its own smaller LSDB |
| Topology change anywhere = SPF everywhere | Change in Area 1 only triggers SPF in Area 1 |
| No route summarization possible | ABRs can summarize inter-area routes |
| Slow convergence on large networks | Faster — isolated SPF per area |

**Rule:** Area 0 (Backbone) is mandatory. All other areas must connect to Area 0 through an ABR.

---

### OSPF Area Types

| Area Type | LSA Types | Description |
|---|---|---|
| **Backbone (Area 0)** | 1, 2, 3, 4, 5 | Mandatory central area — all inter-area traffic transits through it |
| **Standard Area** | 1, 2, 3, 4, 5 | Normal area — this lab uses Area 1 and Area 2 as standard areas |
| Stub Area | 1, 2, 3 | Blocks Type 4/5 LSAs — uses default route instead |
| Totally Stubby | 1, 2 | Blocks Type 3/4/5 — Cisco proprietary |
| NSSA | 1, 2, 3, 7 | Allows external routes in stub-like area |

**In this lab:** Area 0 (Backbone) + Area 1 (standard) + Area 2 (standard).

---

### OSPF LSA Types in Multi-Area

| LSA Type | Name | Generated By | Scope | In This Lab |
|---|---|---|---|---|
| **Type 1** | Router LSA | Every router | Within area only | All 5 routers |
| **Type 2** | Network LSA | DR (broadcast segments) | Within area only | Not applicable (P2P serial links) |
| **Type 3** | Summary LSA | **ABR** | Flooded into other areas | BRANCH-1B and BRANCH-2A generate these |
| Type 4 | ASBR Summary LSA | ABR | Points to ASBR | Not in this lab |
| Type 5 | External LSA | ASBR | Entire OSPF domain | Not in this lab |

**Key:** Type 3 Summary LSAs are what create `O IA` routes in the routing table. The ABR takes intra-area routes from Area 1 and advertises them as Type 3 summaries into Area 0 — and vice versa.

---

### OSPF Router ID Selection

```
Priority:
1. Manually configured: router-id x.x.x.x
2. Highest IP on loopback interface
3. Highest IP on any active physical interface
```

**In this lab (from `show ip ospf`):**
- ISP Router ID = **10.1.1.1** (highest FastEthernet IP)
- BRANCH-1A Router ID = **192.168.2.1** (highest subinterface IP)
- BRANCH-1B Router ID = **192.168.4.1** (ABR — highest IP)
- BRANCH-2A Router ID = **192.168.6.1** (ABR — highest IP)

---

## ⚙️ Full OSPF Configuration

### ISP Router (Router0) — Area 0 Only

```cisco
ISP(config)#router ospf 1
ISP(config-router)#network 10.1.1.0 0.0.0.255 area 0
ISP(config-router)#network 3.1.1.0 0.0.0.255 area 0
ISP(config-router)#network 4.1.1.0 0.0.0.255 area 0
ISP(config-router)#network 2.1.1.0 0.0.0.255 area 0
```

ISP is a pure Area 0 internal router — it only sees the backbone. All branch VLAN routes arrive as `O IA` (inter-area).

### BRANCH-1B (Router2 left) — ABR: Area 0 + Area 1

```cisco
BRANCH-1B(config)#router ospf 1
BRANCH-1B(config-router)#network 192.168.3.0 0.0.0.255 area 1
BRANCH-1B(config-router)#network 192.168.4.0 0.0.0.255 area 1
BRANCH-1B(config-router)#network 1.1.1.0 0.0.0.255 area 1
BRANCH-1B(config-router)#network 2.1.1.0 0.0.0.255 area 0
```

This router has interfaces in **both Area 1 and Area 0** — making it an ABR. It generates **Type 3 Summary LSAs** advertising Area 1 prefixes into Area 0, and Area 0 prefixes into Area 1.

### BRANCH-1A (Router4) — Area 1 Only

```cisco
BRANCH-1A(config)#router ospf 1
BRANCH-1A(config-router)#network 192.168.1.0 0.0.0.255 area 1
BRANCH-1A(config-router)#network 192.168.2.0 0.0.0.255 area 1
BRANCH-1A(config-router)#network 1.1.1.0 0.0.0.255 area 1
```

BRANCH-1A is an internal Area 1 router. It never touches Area 0 directly — it learns about Area 0 and Area 2 prefixes via Type 3 Summary LSAs from the ABR (BRANCH-1B).

### BRANCH-2A (Router2 right) — ABR: Area 0 + Area 2

```cisco
BRANCH-2A(config)#router ospf 2
BRANCH-2A(config-router)#network 3.1.1.0 0.0.0.255 area 0
BRANCH-2A(config-router)#network 4.1.1.0 0.0.0.255 area 2
BRANCH-2A(config-router)#network 192.168.5.0 0.0.0.255 area 2
BRANCH-2A(config-router)#network 192.168.6.0 0.0.0.255 area 2
```

Second ABR — connects Area 0 to Area 2. Generates Type 3 summaries for Area 2 prefixes into Area 0.

### BRANCH-2B (Router3) — Area 2 Only

```cisco
BRANCH-2B(config)#router ospf 2
BRANCH-2B(config-router)#network 192.168.7.0 0.0.0.255 area 2
BRANCH-2B(config-router)#network 192.168.8.0 0.0.0.255 area 2
BRANCH-2B(config-router)#network 4.1.1.0 0.0.0.255 area 2
```

---

## 📊 OSPF Verification — Deep Analysis

### ISP `show ip route` — Inter-Area Routes

```
C    2.1.1.0  directly connected, Serial2/0
C    3.1.1.0  directly connected, Serial3/0
C    10.1.1.0 directly connected, FastEthernet0/0

O IA  1.1.1.0  [110/65] via 2.1.1.1, Serial2/0    ← Area 1 WAN link
O IA  4.1.1.0  [110/65] via 3.1.1.1, Serial3/0    ← Area 2 WAN link

O IA  192.168.1.0/24 [110/66] via 2.1.1.1, Serial2/0  ← Area 1 VLAN 10
O IA  192.168.2.0/24 [110/66] via 2.1.1.1, Serial2/0  ← Area 1 VLAN 20
O IA  192.168.3.0/24 [110/65] via 2.1.1.1, Serial2/0  ← Area 1 VLAN 30
O IA  192.168.4.0/24 [110/65] via 2.1.1.1, Serial2/0  ← Area 1 VLAN 40

O IA  192.168.5.0/24 [110/65] via 3.1.1.1, Serial3/0  ← Area 2 VLAN 50
O IA  192.168.6.0/24 [110/65] via 3.1.1.1, Serial3/0  ← Area 2 VLAN 60
O IA  192.168.7.0/24 [110/66] via 3.1.1.1, Serial3/0  ← Area 2 VLAN 70
O IA  192.168.8.0/24 [110/66] via 3.1.1.1, Serial3/0  ← Area 2 VLAN 80
```

> **O IA** = OSPF Inter-Area route — learned via Type 3 Summary LSA from ABR
> **[110/65]** = AD 110, Cost 65 (one serial hop from ISP)
> **[110/66]** = AD 110, Cost 66 (serial hop + FastEthernet subinterface)

### ISP `show ip ospf neighbor`

```
ISP#show ip ospf neighbor

Neighbor ID     Pri  State      Dead Time  Address    Interface
192.168.6.1      0   FULL/ -    00:00:36   3.1.1.1    Serial3/0  ← BRANCH-2A ABR
192.168.4.1      0   FULL/ -    00:00:39   2.1.1.1    Serial2/0  ← BRANCH-1B ABR
```

Both neighbors **FULL** — LSDBs synchronized with both ABRs. ✅
Priority 0 = no DR/BDR election (point-to-point serial links).

### ISP `show ip ospf 1` — Process Detail

```
Routing Process "ospf 1" with ID 10.1.1.1
Number of areas in this router is 1. 1 normal 0 stub 0 nssa
Area BACKBONE(0):
  Number of interfaces in this area is 3
  SPF algorithm executed 14 times
  Number of LSA 13. Checksum Sum 0x04f22d
```

ISP runs in 1 area (Backbone only). SPF executed 14 times — each topology change triggered re-computation. 13 LSAs in LSDB — includes Type 1 from all routers + Type 3 summaries from both ABRs. ✅

### ISP `show ip ospf border-routers` — ABR Discovery

```
ISP#show ip ospf border-routers
OSPF Process 1 internal Routing Table

Codes: i - Intra-area route, I - Inter-area route

i  192.168.6.1 [64] via 3.1.1.1, Serial3/0, ABR, Area 0, SPF 64
i  192.168.4.1 [64] via 2.1.1.1, Serial2/0, ABR, Area 0, SPF 64
```

ISP knows exactly which routers are ABRs and their router IDs (192.168.4.1 and 192.168.6.1). ✅

### ISP `show ip ospf database` — LSDB Detail

```
OSPF Router with ID (10.1.1.1) (Process ID 1)

Router Link States (Area 0):        ← Type 1 LSAs
Link ID       ADV Router    Age   Seq#        Link count
10.1.1.1      10.1.1.1      580   0x80000006  5    ← ISP's own LSA
192.168.4.1   192.168.4.1   606   0x80000003  2    ← BRANCH-1B ABR
192.168.6.1   192.168.6.1   580   0x80000004  2    ← BRANCH-2A ABR

Summary Net Link States (Area 0):   ← Type 3 LSAs from ABRs
Link ID        ADV Router    Age   Seq#
1.1.1.0        192.168.4.1  643   0x80000006   ← Area 1 WAN (from BRANCH-1B)
192.168.3.0    192.168.4.1  642   0x80000007   ← Area 1 VLAN 30
192.168.4.0    192.168.4.1  642   0x80000008   ← Area 1 VLAN 40
192.168.1.0    192.168.4.1  642   0x80000009   ← Area 1 VLAN 10
192.168.2.0    192.168.4.1  642   0x8000000a   ← Area 1 VLAN 20
4.1.1.0        192.168.6.1  577   0x80000006   ← Area 2 WAN (from BRANCH-2A)
192.168.5.0    192.168.6.1  564   0x80000007   ← Area 2 VLAN 50
192.168.6.0    192.168.6.1  554   0x80000008   ← Area 2 VLAN 60
192.168.7.0    192.168.6.1  473   0x80000009   ← Area 2 VLAN 70
192.168.8.0    192.168.6.1  473   0x8000000a   ← Area 2 VLAN 80
```

**Reading the LSDB:**
- Type 1 LSAs (Router LSA): Only 3 routers in Area 0 (ISP, BRANCH-1B ABR, BRANCH-2A ABR)
- Type 3 LSAs (Summary): BRANCH-1B advertises 5 Area 1 prefixes; BRANCH-2A advertises 5 Area 2 prefixes
- Area 1 and Area 2 routers are NOT in Area 0's Type 1 database — they are hidden behind ABR summaries

### BRANCH-1A `show ip ospf` — Area 1 Internal

```
BRANCH-1A#show ip ospf
Routing Process "ospf 1" with ID 192.168.2.1
Number of areas in this router is 1. 1 normal 0 stub 0 nssa
Area 1:
  Number of interfaces in this area is 3
  SPF algorithm executed 18 times
  Number of LSA 11. Checksum Sum 0x04152c
```

BRANCH-1A is in Area 1 only. 11 LSAs in its database — its own Area 1 Type 1s + Type 3 summaries from ABR for Area 0 and Area 2 prefixes. SPF executed 18 times (more activity as it processed summaries).

### BRANCH-1A `show arp` — Layer 2 Verification

```
BRANCH-1A#show arp
Protocol  Address        Age(min)  Hardware Addr    Type  Interface
Internet  1.1.1.1           -      00D0.BC51.384E   ARPA  FastEthernet1/0
Internet  1.1.1.2          42      00D0.BA47.4D34   ARPA  FastEthernet1/0
Internet  192.168.1.2       5      0001.636C.7B6C   ARPA  FastEthernet0/0.10
Internet  192.168.2.2       5      0060.5CDD.62CC   ARPA  FastEthernet0/0.20
```

ARP table shows resolved MACs for both the WAN link neighbor (1.1.1.1) and local VLAN PCs. OSPF neighbor reachable at L2. ✅

---

## 🌐 DHCP Server — 8 VLANs, All Areas

Centralized DHCP server at `10.1.1.x` in ISP's Area 0 segment, serving all 8 VLANs across Area 1 and Area 2 via `ip helper-address` relay on every subinterface. DNS set to Google public DNS **8.8.8.8**.

| Pool Name | Default Gateway | DNS Server | Start IP    | Subnet Mask   | Area |
|-----------|-----------------|------------|-------------|---------------|------|
| VLAN 10   | 192.168.1.1     | 8.8.8.8    | 192.168.1.1 | 255.255.255.0 | Area 1 |
| VLAN 20   | 192.168.2.1     | 8.8.8.8    | 192.168.2.1 | 255.255.255.0 | Area 1 |
| VLAN 30   | 192.168.3.1     | 8.8.8.8    | 192.168.3.1 | 255.255.255.0 | Area 1 |
| VLAN 40   | 192.168.4.1     | 8.8.8.8    | 192.168.4.1 | 255.255.255.0 | Area 1 |
| VLAN 50   | 192.168.5.1     | 8.8.8.8    | 192.168.5.1 | 255.255.255.0 | Area 2 |
| VLAN 60   | 192.168.6.1     | 8.8.8.8    | 192.168.6.1 | 255.255.255.0 | Area 2 |
| VLAN 70   | 192.168.7.1     | 8.8.8.8    | 192.168.7.1 | 255.255.255.0 | Area 2 |
| VLAN 80   | 192.168.8.1     | 8.8.8.8    | 192.168.8.1 | 255.255.255.0 | Area 2 |

DHCP requests cross OSPF area boundaries via inter-area routes — BRANCH-1A relays to 10.1.1.2 which is in ISP's Area 0 segment, reached via `O IA` route.

---

## ✅ End-to-End Verification

### Cross-Area Pings — from PC4 (VLAN 10, Area 1)

```
C:\>ping 192.168.2.2   → PC5 VLAN 20 (same Area 1)   — 25% loss (ARP) ✅
C:\>ping 192.168.4.2   → PC1 VLAN 40 (same Area 1)   — 25% loss (ARP) ✅
C:\>ping 192.168.7.2   → PC6 VLAN 70 (Area 2!)        — 25% loss (ARP) ✅
```

Area 1 PC successfully reached Area 2 PC — traffic path:
```
PC4 → Switch3 → BRANCH-1A → 1.1.1.0 → BRANCH-1B (ABR) → 2.1.1.0 → ISP → 3.1.1.0 → BRANCH-2A (ABR) → 4.1.1.0 → BRANCH-2B → PC6
```
5 router hops across 3 OSPF areas. ✅

---

## 🧠 Key Concepts Summary

| Feature | Detail |
|---|---|
| Multi-Area OSPF | Area 0 (backbone) + Area 1 (BRANCH-A) + Area 2 (BRANCH-B) |
| ABR Role | BRANCH-1B (Area 0+1) and BRANCH-2A (Area 0+2) — both generate Type 3 Summary LSAs |
| O IA Routes | Inter-area routes in ISP table — all 8 branch VLANs learned via Type 3 |
| OSPF Router ID | ISP=10.1.1.1, BRANCH-1A=192.168.2.1, BRANCH-1B=192.168.4.1, BRANCH-2A=192.168.6.1 |
| LSDB (Area 0) | 3 Type 1 Router LSAs + 10 Type 3 Summary LSAs = 13 total |
| SPF Isolation | SPF in Area 1 does NOT trigger SPF in Area 2 — contained per area |
| `show ip ospf border-routers` | ISP can see both ABRs by router ID — 192.168.4.1 and 192.168.6.1 |
| DHCP | 8 pools, all DNS 8.8.8.8 — requests relay across area boundaries |
| Cost Metrics | [110/65] = 1 serial hop, [110/66] = serial + FastEthernet subinterface |
| FULL neighbors | ISP neighbors both ABRs in FULL state — no DR/BDR (P2P serial) |
| SPF runs | ISP=14 times, BRANCH-1A=18 times — topology changes triggered recomputation |

---

## 🔍 OSPF Multi-Area Verification Commands

```cisco
show ip route                      ! Full table — O=intra, O IA=inter-area
show ip route ospf                 ! OSPF routes only
show ip ospf neighbor              ! Neighbor states — FULL = converged
show ip ospf                       ! Process detail — areas, interfaces, SPF count, LSA count
show ip ospf database              ! LSDB — Type 1 Router LSAs + Type 3 Summary LSAs
show ip ospf border-routers        ! Which routers are ABRs and their IDs
show ip ospf interface             ! Per-interface OSPF detail
show ip ospf interface brief       ! Summary of all OSPF-enabled interfaces
show arp                           ! Layer 2 resolved neighbors
```

---

## 📁 Repository Structure

```
📦 Project-121-OSPF-MultiArea/
├── 📄 README.md
├── 📁 screenshots/
│   ├── topology-3area.png
│   ├── branch1a-show-ip-ospf.png
│   ├── cross-area-ping.png
│   ├── dhcp-server-8vlans.png
│   ├── isp-ospf-database.png
│   ├── isp-ospf-neighbor-full.png
│   └── isp-show-ip-route-oia.png
└── 📄 Project121.pkt
```

---

## 📸 Screenshots

**Branch1a show IP OSPF**

![Branch1a show IP OSPF](screenshots/branch1a-show-ip-ospf.png)

**Cross area ping**

![Cross area ping](screenshots/cross-area-ping.png)

**DHCP server 8vlans**

![DHCP server 8vlans](screenshots/dhcp-server-8vlans.png)

**ISP OSPF database**

![ISP OSPF database](screenshots/isp-ospf-database.png)

**ISP OSPF neighbor full**

![ISP OSPF neighbor full](screenshots/isp-ospf-neighbor-full.png)

**ISP show IP route oia**

![ISP show IP route oia](screenshots/isp-show-ip-route-oia.png)

---

## 👤 Author

**Maaz Khan**
CCNA Certified · Network Engineer · NOC Engineer
📍 Lower Dir, KPK, Pakistan
🔗 [LinkedIn](https://linkedin.com/in/maazkhanms) 

---

> *"Multi-area OSPF: one protocol, multiple domains, infinite scalability."*
