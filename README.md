# iBGP Lab Documentation
**AS 65000 — Route Reflector Design**  
GNS3 / VMware · Cisco IOS 15.2

---

## Overview

Single autonomous system (AS 65000) spanning 3 sites connected via iBGP with route reflectors at HQ. OSPF serves as the IGP underlay to provide loopback reachability for BGP session establishment. LAN subnets are advertised exclusively via BGP.

---

## Sites

| Site | Role | Routers |
|------|------|---------|
| HQ | Route Reflectors | R1, R2 |
| Branch 1 | RR Clients | R3, R4 |
| Branch 2 | RR Clients | R5, R6 |

---

## Addressing

### Loopbacks (Router IDs)

| Router | Loopback |
|--------|----------|
| R1 | 1.1.1.1 /32 |
| R2 | 2.2.2.2 /32 |
| R3 | 3.3.3.3 /32 |
| R4 | 4.4.4.4 /32 |
| R5 | 5.5.5.5 /32 |
| R6 | 6.6.6.6 /32 |

### WAN Point-to-Point Links (/30)

| Link | Subnet | R1 end | R2 end |
|------|--------|--------|--------|
| R1 ↔ R2 | 10.1.1.0 /30 | .1 (Gi0/0) | .2 (Gi0/0) |
| R1 ↔ R3 | 10.2.2.0 /30 | .1 (Gi1/0) | .2 (Gi1/0) |
| R1 ↔ R5 | 10.4.4.0 /30 | .1 (Gi2/0) | .2 (Gi1/0) |
| R2 ↔ R4 | 10.5.5.0 /30 | .1 (Gi1/0) | .2 (Gi1/0) |
| R2 ↔ R6 | 10.3.3.0 /30 | .1 (Gi2/0) | .2 (Gi1/0) |
| R3 ↔ R4 | 10.6.6.0 /30 | .1 (Gi0/0) | .2 (Gi0/0) |
| R5 ↔ R6 | 10.7.7.0 /30 | .1 (Gi0/0) | .2 (Gi0/0) |

### LAN Subnets (BGP advertised, DHCP served)

| Router | LAN Interface | Subnet | Gateway | DHCP Pool |
|--------|--------------|--------|---------|-----------|
| R1 | E6/0 | 192.168.10.0 /24 | .1 | .2 – .254 |
| R2 | E6/0 | 192.168.11.0 /24 | .1 | .2 – .254 |
| R3 | E6/0 | 192.168.12.0 /24 | .1 | .2 – .254 |
| R4 | E6/0 | 192.168.13.0 /24 | .1 | .2 – .254 |
| R5 | E6/0 | 192.168.14.0 /24 | .1 | .2 – .254 |
| R6 | E6/0 | 192.168.15.0 /24 | .1 | .2 – .254 |

---

## OSPF

**Process:** 1  
**Area:** 0 (backbone)  
**Router IDs:** match loopback address of each router

Each router advertises:
- Its loopback (/32)
- All WAN point-to-point links it is connected to

LAN interfaces (E6/0) are configured as `passive-interface` on all routers — OSPF hellos are suppressed toward hosts, but the subnet is not advertised into OSPF (LAN goes into BGP only).

```
router ospf 1
passive-interface e6/0 ! LAN interface
```

| Router | OSPF Networks |
|--------|--------------|
| R1 | 1.1.1.1/32 · 10.1.1.0/30 · 10.2.2.0/30 · 10.4.4.0/30 |
| R2 | 2.2.2.2/32 · 10.1.1.0/30 · 10.3.3.0/30 · 10.5.5.0/30 |
| R3 | 3.3.3.3/32 · 10.2.2.0/30 · 10.6.6.0/30 |
| R4 | 4.4.4.4/32 · 10.5.5.0/30 · 10.6.6.0/30 |
| R5 | 5.5.5.5/32 · 10.4.4.0/30 · 10.7.7.0/30 |
| R6 | 6.6.6.6/32 · 10.3.3.0/30 · 10.7.7.0/30 |

---

## BGP

**AS:** 65000 (single AS, all iBGP)  
**Cluster ID:** 1.1.1.1  
**Peering:** via loopbacks (`update-source Loopback0`)  
**`no bgp default ipv4-unicast`** enabled on all routers

### Route Reflector Design

R1 and R2 are both route reflectors and peer with each other as normal iBGP peers. R3–R6 are clients and only peer with R1 and R2. Clients have no direct BGP sessions with each other — routes are reflected by R1/R2.

| Router | BGP Role | Neighbors |
|--------|----------|-----------|
| R1 | Route Reflector | 2.2.2.2 (peer) · 3.3.3.3 · 4.4.4.4 · 5.5.5.5 · 6.6.6.6 (clients) |
| R2 | Route Reflector | 1.1.1.1 (peer) · 3.3.3.3 · 4.4.4.4 · 5.5.5.5 · 6.6.6.6 (clients) |
| R3 | RR Client | 1.1.1.1 · 2.2.2.2 |
| R4 | RR Client | 1.1.1.1 · 2.2.2.2 |
| R5 | RR Client | 1.1.1.1 · 2.2.2.2 |
| R6 | RR Client | 1.1.1.1 · 2.2.2.2 |

### BGP Advertised Networks

| Router | Network |
|--------|---------|
| R1 | 192.168.10.0 /24 |
| R2 | 192.168.11.0 /24 |
| R3 | 192.168.12.0 /24 |
| R4 | 192.168.13.0 /24 |
| R5 | 192.168.14.0 /24 |
| R6 | 192.168.15.0 /24 |

---

## GNS3 / VMware Integration

- Each router's E6/0 connects to a GNS3 cloud node
- Each cloud is bound to a separate VMware LAN segment
- VMs on each segment receive IPs via DHCP from the connected router
- VMs use the router's E6/0 IP as default gateway
- VMs have no BGP or OSPF awareness

| Site | VMware LAN Segment | VM Hosts |
|------|--------------------|----------|
| HQ R1 | LAN segment (Port 5) | 192.168.10.0/24 |
| HQ R2 | LAN segment (Port 6) | 192.168.11.0/24 |
| Branch 1 R3 | LAN segment (Port 1) | 192.168.12.0/24 |
| Branch 1 R4 | LAN segment (Port 2) | 192.168.13.0/24 |
| Branch 2 R5 | LAN segment (Port 3) | 192.168.14.0/24 |
| Branch 2 R6 | LAN segment (Port 4) | 192.168.15.0/24 |

---

## Verification Commands

```
! OSPF
show ip ospf neighbor
show ip route ospf
ping <loopback>          ! ping all 6 loopbacks before touching BGP

! BGP
show bgp summary         ! all neighbors should show Established
show bgp                 ! all 6 LAN prefixes should be visible
show ip route bgp        ! LAN routes marked B in routing table

! End-to-end
ping <vm-ip>             ! from router, ping a VM on another site
```

---

## Known Issues / Notes

- **R3 loopback mask** was configured as /24 instead of /32 during lab — correct value is `255.255.255.255`
- **R1 passive-interface** on E6/0 was missing initially — should be added to match R2–R6
- **R2 and R4 DHCP** `default-router` line had an extra subnet mask — invalid syntax, correct form is `default-router <ip>` only
- BGP `network` statements require the exact subnet to exist in the routing table — if the LAN interface is down, the prefix will not be advertised

---

## Future Labs

- **ACLs** — filter inter-site traffic between LAN subnets using extended ACLs applied inbound/outbound on WAN interfaces
- **Route filtering** — BGP prefix lists and route maps to control what each site advertises or receives
- **Linux Route Reflector** — replace R1/R2 with Ubuntu + FRRouting using `route-reflector-client` equivalent config via `vtysh`
- **VLAN configuration with switches + ROAS config on Routers** — Advertise sub interfaces to simulate real world scenarios where each site has many vlans
- **Inter-vlan routing controlled by L3 switches** — Inter-vlan routing controlled by L3 switch for each site. inter-vlan ACLs on L3 switches for local VLAN traffic.
- **HSRP** — virtual gateway redundancy on the LAN side, pairs well with the dual-router per site design
- **NAT/PAT** — simulate internet access from branch sites through HQ, NAT overload on R1/R2
- **STP + Port Security** — spanning tree and MAC address limits once switches are added
- **DHCP Snooping + DAI** — prevent rogue DHCP servers and ARP spoofing on LAN segments
- **SSH Hardening** — secure vty lines with SSH, local auth, access-class ACLs
- **OSPF Cost Tuning** — manipulate path preference across WAN links for traffic engineering
- **IPv6 + OSPFv3** — dual stack on existing interfaces, OSPFv3 as IPv6 IGP, BGP IPv6 address family
- **QoS** — mark and queue traffic on WAN links, prioritise certain VLANs over others