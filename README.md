# Enterprise LAN Deployment with VLANs, DHCP, and OSPF

**Cisco Packet Tracer**

> Built a segmented LAN with VLANs, 802.1Q trunking, Inter-VLAN routing, DHCP, and OSPF; resolved VLAN, trunking, DHCP, and IP conflicts.

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?logo=cisco&logoColor=white)
![Routing](https://img.shields.io/badge/Routing-OSPF%20Area%200-blue)
![Redundancy](https://img.shields.io/badge/Redundancy-HSRP%20%7C%20LACP-green)
![Security](https://img.shields.io/badge/Security-ACL%20%7C%20SSH%20%7C%20Port%20Security-red)

A secure, redundant, multi-department enterprise network for a 10-floor building, designed, configured and tested in **Cisco Packet Tracer**. Each floor is its own VLAN, inter-VLAN routing runs on two Layer-3 core switches with HSRP, there are two edge routers with NAT and floating static routes, and a DMZ holds the shared servers (DHCP, Syslog, DNS, Web, FTP, Email, App).

<p align="center">
  <img src="images/topology.png" alt="Network topology" width="850">
</p>

---

## Table of contents
- [Features](#features)
- [Repository structure](#repository-structure)
- [Network architecture](#network-architecture)
- [IP addressing](#ip-addressing)
- [Services](#services)
- [Security](#security)
- [Testing & validation](#testing--validation)
- [Troubleshooting toolkit](#troubleshooting-toolkit)
- [How to open the project](#how-to-open-the-project)
- [Fixes & improvements](#fixes--improvements)
- [Author](#author)

---

## Features

| Area | Technology |
|------|-----------|
| Segmentation | 10 department VLANs + blackhole VLAN 199 for unused ports |
| Inter-VLAN routing | SVIs on Layer-3 switches MLSW1 & MLSW2 |
| Gateway redundancy | HSRP per VLAN (VIP `.1`); MLSW1 active (priority 110, preempt) |
| Core link | LACP EtherChannel (Port-channel 1, trunk) between MLSW1 & MLSW2 |
| Trunk security | 802.1Q trunks with native VLAN 999 and DTP disabled (`nonegotiate`) |
| Spanning tree | MLSW1 root primary and MLSW2 root secondary, aligned with HSRP |
| Dynamic routing | OSPF process 15, single area 0 |
| WAN failover | Main + Backup routers, floating static routes (AD 130) |
| Internet access | NAT overload (PAT) on both edge routers |
| Addressing | Centralised DHCP in the DMZ via `ip helper-address` (all 10 VLANs incl. Guest) |
| Monitoring | Centralised Syslog server, timestamped logs |
| Management | SSH v2 only, VTY access limited to ICT VLAN by ACL |
| Access security | Port security (sticky MAC, shutdown), PortFast + BPDU Guard |
| Guest isolation | Extended ACL: guests get DHCP, DNS and internet only |
| Wireless | Access points per floor (Wing A / Wing B) |

---

## Repository structure

```
.
├── README.md
├── packet-tracer/
│   └── Enterprise_Network.pkt      # Packet Tracer project file
├── configs/
│   ├── routers/                    # INTERNET, MAIN-ROUTER, BKUP-ROUTER
│   ├── l3-switches/                # MLSW1, MLSW2 (core)
│   └── l2-switches/                # DMZ-SW + Wing A / Wing B switch per floor
├── docs/
│   ├── Project_Report.pdf          # Original project report (configs/ holds the corrected versions)
│   ├── FIXES.md                    # Fixes applied + exact commands for the .pkt
│   ├── ip-addressing.md            # Full addressing plan
│   └── testing.md                  # Test cases with screenshots
└── images/                         # Topology, server and test screenshots
```

---

## Network architecture

```
                         [ INTERNET (ISP) ]
                     105.100.50.0/30   197.200.100.0/30
                         │                    │
                  [ MAIN-ROUTER ]      [ BKUP-ROUTER ]
                    NAT, OSPF             NAT, OSPF
                     │      ╲            ╱      │
          10.2.2.0/30│  10.2.2.8/30  10.2.2.4/30│10.2.2.12/30
                     │         ╲    ╱           │
                  [ MLSW1 ]═══LACP Po1═══[ MLSW2 ]
                 HSRP / SVIs            HSRP / SVIs
                 │       │ trunks Gi1/0/3-13 │
         DMZ 10.11.11.0/27   └──── L2 access switches ────┘
     (DHCP/Syslog, DNS, Web,     Floors 1-10 (Wing A + Wing B)
      FTP, Email, App)
```

- **Edge:** `INTERNET` simulates the ISP. `MAIN-ROUTER` is the primary exit and `BKUP-ROUTER` takes over through floating static routes when the main path fails.
- **Core / distribution:** `MLSW1` and `MLSW2` route between VLANs, share gateway duties via HSRP, and are joined by an LACP EtherChannel.
- **Access:** two Layer-2 switches per floor (Wing A and Wing B) with trunks up to both core switches.

---

## IP addressing

| Floor | Department | VLAN | Network | Gateway (HSRP VIP) |
|:----:|------------|:----:|---------|---------|
| 10 | HR | 100 | 192.168.100.0/24 | 192.168.100.1 |
| 9 | ICT | 90 | 192.168.90.0/24 | 192.168.90.1 |
| 8 | Finance (FIN) | 80 | 192.168.80.0/24 | 192.168.80.1 |
| 7 | Admin (ADM) | 70 | 192.168.70.0/24 | 192.168.70.1 |
| 6 | Management (MGMT) | 60 | 192.168.60.0/24 | 192.168.60.1 |
| 5 | Sales (SLS) | 50 | 192.168.50.0/24 | 192.168.50.1 |
| 4 | Marketing (MK) | 40 | 192.168.40.0/24 | 192.168.40.1 |
| 3 | Operations (OPS) | 30 | 192.168.30.0/24 | 192.168.30.1 |
| 2 | Reception (RCPT) | 20 | 192.168.20.0/24 | 192.168.20.1 |
| 1 | Guest | 10 | 172.16.1.0/24 | 172.16.1.1 |
| – | Unused ports | 199 | BLACKHOLE (shut down) | – |

DMZ servers, router links and SVI addresses are in **[docs/ip-addressing.md](docs/ip-addressing.md)**.

---

## Services

<table>
<tr>
<td align="center"><b>DHCP server (pools per VLAN)</b><br><img src="images/dhcp-server.png" width="380"></td>
<td align="center"><b>Syslog server (real-time logs)</b><br><img src="images/syslog-server.png" width="380"></td>
</tr>
</table>

- **DHCP:** one server at `10.11.11.14` with a pool per VLAN. Each SVI relays requests with `ip helper-address 10.11.11.14`.
- **Syslog:** every router and switch sends logs to `10.11.11.14` with `service timestamps log datetime msec`.
- **OSPF:** process 15, area 0. Router IDs: MLSW1 `1.1.1.1`, MLSW2 `2.2.2.2`, MAIN `3.3.3.3`, BKUP `4.4.4.4`, INTERNET `5.5.5.5`.
- **NAT:** PAT on the serial uplink of both edge routers for all internal VLANs, including Guest. Each edge router has a default route to the ISP.

---

## Security

- **SSH v2 only.** Telnet is disabled with `transport input ssh` and logins use local accounts.
- **Management ACL.** `access-class` on the VTY lines allows only the ICT VLAN (`192.168.90.0/24`).
- **Guest isolation.** The `GUEST-ISOLATION` ACL on `Vlan10` allows DHCP and DNS and blocks guests from `192.168.0.0/16` and `10.0.0.0/8`. Guests still reach the internet.
- **Port security.** Sticky MAC learning, a maximum of 1–3 MACs per port, and shutdown on violation.
- **Blackhole VLAN 199.** All unused ports sit in it and are administratively shut down.
- **Trunk hardening.** Native VLAN 999 and `switchport nonegotiate` on every trunk.
- **PortFast + BPDU Guard** on DMZ access ports.
- **Hardening basics.** `enable secret`, `username ... secret`, SSH timeout and retry limits, console password, `service password-encryption`, MOTD banner and exec timeout.
- **Management IPs.** Every access switch has a management SVI (`.250` Wing A, `.251` Wing B) so SSH and syslog work end to end.

---

## Testing & validation

All tests passed. Full details and screenshots are in **[docs/testing.md](docs/testing.md)**.

| Test | Result |
|------|:------:|
| Intra-VLAN ping (same floor) | Pass |
| Inter-VLAN ping (different floors) | Pass |
| Default gateway (HSRP VIP) reachability | Pass |
| DMZ server reachability | Pass |
| Guest ↔ Employee isolation (should fail) | Blocked |
| Department-to-department communication | Pass |
| VLAN & trunk verification (`show vlan brief`, `show interfaces trunk`) | Pass |
| Failover: main router shut down | Traffic moves to backup |
| SSH from ICT (allowed) / Finance (refused) | Pass |

<p align="center">
  <img src="images/testing/13-communication-test.png" width="750"><br>
  <i>Communication test: all departments reach each other, and Guest is blocked.</i>
</p>

---

## Troubleshooting toolkit

These are the IOS commands for finding and fixing VLAN, trunking, DHCP and IP problems in this network:

| Problem area | What to check | Commands |
|---|---|---|
| VLANs | VLAN exists, has the right name, and the port is in the right VLAN | `show vlan brief`, `show interfaces switchport` |
| 802.1Q trunking | Port is trunking, VLAN is allowed and not pruned, native VLAN matches | `show interfaces trunk`, `show etherchannel summary` |
| Inter-VLAN routing / HSRP | SVI is up, VIP is active, OSPF routes are present | `show ip interface brief`, `show standby brief`, `show ip route`, `show ip ospf neighbor` |
| DHCP | Relay points to the server, pool matches the subnet and gateway | `show run interface vlan X` (helper-address), `ipconfig /renew` on the PC |
| IP conflicts | Duplicate addresses, wrong mask or wrong gateway | `show arp`, `show ip interface brief`, `ipconfig` on the host |
| Port security | Port in err-disabled state after a MAC violation | `show port-security interface fa0/X`, `shutdown` / `no shutdown` |

---

## How to open the project

1. Install **Cisco Packet Tracer** (8.x recommended) from [Cisco Networking Academy](https://www.netacad.com/).
2. Clone the repository:
   ```bash
   git clone https://github.com/maheshp7799/enterprise-lan-deployment-vlan-dhcp-ospf.git
   ```
3. Open `packet-tracer/Enterprise_Network.pkt`.
4. The corrected configuration of every device is in `configs/`. Each file can be pasted into a blank device CLI.

> Lab credentials (`cisco`/`cisco`) are for the simulation only. Never use them on real equipment.

---

## Fixes & improvements

The configurations were reviewed and corrected. All 20 fixes, with the exact commands, are in **[docs/FIXES.md](docs/FIXES.md)**. The main ones:

- MLSW2 default route now points to `10.2.2.10` instead of the subnet address `10.2.2.8`.
- INTERNET router floating routes now use the correct neighbour next hops with AD 130.
- The DMZ-SW VTY ACL uses a proper wildcard mask (`0.0.0.255`).
- The Guest VLAN gets DHCP (helper and pool), internet through NAT, and stricter isolation from the DMZ.
- HSRP roles are deterministic (priority and preempt), and edge routers have default routes.
- Unused Gi ports on the Wing B switches are blackholed, and access switches have management IPs.
- `clock set` and `show` commands run in the correct CLI mode, and `enable secret` replaces `enable password`.
- Trunks use native VLAN 999 with DTP disabled, STP root is aligned with HSRP, and SSH has timeouts, retry limits and 2048-bit keys.

**Possible future work:** put an ASA firewall in front of the DMZ, add a second DMZ uplink to MLSW2, and centralise authentication with AAA/RADIUS.

---

## Author

**Created by:** [maheshp7799](https://github.com/maheshp7799). Repository, configuration review and fixes (see [docs/FIXES.md](docs/FIXES.md)).

**Original design & report:** Ebuka Matthew Igbokwe, BIT – Computer & Network Security, UNITAR International University.
