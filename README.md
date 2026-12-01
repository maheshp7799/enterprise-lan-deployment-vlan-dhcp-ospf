# Enterprise LAN Deployment with VLANs, DHCP, and OSPF

A segmented LAN for a 10-floor company building, built in Cisco Packet Tracer. It uses VLANs, 802.1Q trunking, inter-VLAN routing, DHCP and OSPF, plus HSRP, NAT, ACLs and port security.

<p align="center">
  <img src="images/topology.png" alt="Network topology" width="850">
</p>

## Overview

- Each floor (department) has its own VLAN and /24 subnet.
- Two Layer-3 core switches (MLSW1, MLSW2) route between the VLANs and share the default gateway with HSRP. An LACP EtherChannel joins them.
- Two edge routers connect to the ISP. MAIN-ROUTER is the primary exit, and BKUP-ROUTER takes over through floating static routes if it fails. Both do NAT.
- A DMZ (10.11.11.0/27) holds the shared servers: DHCP/Syslog, DNS, Web, FTP, Email and App.
- Each floor has two access switches (Wing A and Wing B) with wireless access points.

```
                   [ INTERNET (ISP) ]
              105.100.50.0/30    197.200.100.0/30
                  |                     |
           [ MAIN-ROUTER ]       [ BKUP-ROUTER ]
                  |    \             /    |
                  |     \           /     |
              [ MLSW1 ]===== LACP =====[ MLSW2 ]
                  |                        |
          DMZ 10.11.11.0/27        floor access switches
                                   (floors 1-10, Wing A + B)
```

## VLANs and addressing

| Floor | Department | VLAN | Network | Gateway |
|:-----:|------------|:----:|---------|---------|
| 10 | HR | 100 | 192.168.100.0/24 | 192.168.100.1 |
| 9 | ICT | 90 | 192.168.90.0/24 | 192.168.90.1 |
| 8 | Finance | 80 | 192.168.80.0/24 | 192.168.80.1 |
| 7 | Admin | 70 | 192.168.70.0/24 | 192.168.70.1 |
| 6 | Management | 60 | 192.168.60.0/24 | 192.168.60.1 |
| 5 | Sales | 50 | 192.168.50.0/24 | 192.168.50.1 |
| 4 | Marketing | 40 | 192.168.40.0/24 | 192.168.40.1 |
| 3 | Operations | 30 | 192.168.30.0/24 | 192.168.30.1 |
| 2 | Reception | 20 | 192.168.20.0/24 | 192.168.20.1 |
| 1 | Guest | 10 | 172.16.1.0/24 | 172.16.1.1 |

The gateway is the HSRP virtual IP shared by MLSW1 (.3) and MLSW2 (.2). Unused ports go in VLAN 199 (BLACKHOLE), and VLAN 999 is the native VLAN on trunks. The full plan, with the DMZ, router links and switch management IPs, is in [docs/ip-addressing.md](docs/ip-addressing.md).

## What's configured

**Switching**
- VLANs per department, 802.1Q trunks with native VLAN 999 and DTP turned off
- LACP EtherChannel between the core switches
- STP root on MLSW1 (backup MLSW2), so it matches the HSRP active switch

**Routing**
- Inter-VLAN routing on the core switch SVIs
- HSRP on every VLAN, with MLSW1 active (priority 110, preempt)
- OSPF process 15, area 0, on all routers and core switches
- Default routes to MAIN-ROUTER, with a floating backup (AD 130) to BKUP-ROUTER

**Services**
- One DHCP server in the DMZ (10.11.11.14), reached through `ip helper-address` on every VLAN
- Syslog to the same server from every device
- NAT overload (PAT) on both edge routers

**Security**
- SSH v2 only, with management limited to the ICT VLAN by an ACL
- Guest VLAN gets DHCP, DNS and internet only. An ACL blocks it from staff VLANs and the DMZ.
- Port security (sticky MAC, shutdown on violation) on access ports
- Unused ports shut and in the BLACKHOLE VLAN
- `enable secret`, encrypted passwords, banners, and exec and SSH timeouts

<table>
<tr>
<td align="center"><b>DHCP pools</b><br><img src="images/dhcp-server.png" width="380"></td>
<td align="center"><b>Syslog server</b><br><img src="images/syslog-server.png" width="380"></td>
</tr>
</table>

## Testing

| Test | Result |
|------|--------|
| Ping within a VLAN | Pass |
| Ping between VLANs (different floors) | Pass |
| Ping to the HSRP gateway | Pass |
| Ping to a DMZ server | Pass |
| Guest to staff, and staff to guest | Blocked, as intended |
| All departments to each other | Pass |
| `show vlan brief` / `show interfaces trunk` | VLANs and trunks correct |
| Shut down MAIN-ROUTER | Traffic moves to BKUP-ROUTER |
| SSH from ICT (allowed) and Finance (refused) | Pass |

Screenshots for every test are in [docs/testing.md](docs/testing.md).

<p align="center">
  <img src="images/testing/13-communication-test.png" width="750">
</p>

## Troubleshooting

Commands for finding and fixing VLAN, trunking, DHCP and IP problems in this network:

| Problem | Commands |
|---------|----------|
| Port in the wrong VLAN | `show vlan brief`, `show interfaces switchport` |
| Trunk not passing a VLAN | `show interfaces trunk`, `show etherchannel summary` |
| Gateway or routing issue | `show standby brief`, `show ip route`, `show ip ospf neighbor` |
| PC not getting an address | Check `ip helper-address` on the VLAN interface, then `ipconfig /renew` on the PC |
| IP conflict or wrong gateway | `show arp`, `show ip interface brief`, `ipconfig` on the PC |
| Port shut by port security | `show port-security interface fa0/X`, then `shutdown` / `no shutdown` |

## Files

```
packet-tracer/Enterprise_Network.pkt   Packet Tracer file
configs/routers/                       INTERNET, MAIN-ROUTER, BKUP-ROUTER
configs/l3-switches/                   MLSW1, MLSW2
configs/l2-switches/                   DMZ-SW and the Wing A / Wing B switch for each floor
docs/ip-addressing.md                  Full addressing plan
docs/testing.md                        Test results with screenshots
docs/FIXES.md                          Config changes and the commands to apply them
docs/Project_Report.pdf                Original project report
images/                                Topology and test screenshots
```

## How to use it

1. Install Cisco Packet Tracer 8.x from [Cisco Networking Academy](https://www.netacad.com/).
2. Open `packet-tracer/Enterprise_Network.pkt`.
3. The `.pkt` file and the PDF report show the first version of the network. The files in `configs/` are the updated versions. To bring the `.pkt` up to date, paste the commands from [docs/FIXES.md](docs/FIXES.md) into each device.

The passwords in this lab (`cisco`) are for practice only.

## Changes from the first version

- Fixed MLSW2's default route (it pointed to 10.2.2.8, the subnet address, instead of 10.2.2.10).
- Fixed the INTERNET router's backup routes, which pointed to its own IP.
- Fixed the DMZ switch ACL, which used a subnet mask instead of a wildcard mask.
- Gave the Guest VLAN DHCP and internet access, and blocked it from the DMZ.
- Added HSRP priority and preempt, STP root settings, and default routes on the edge routers.
- Added management IPs to the access switches and blackholed the leftover unused ports.
- Hardened trunks (native VLAN 999, no DTP) and logins (`enable secret`, SSH timeouts).

The full list with commands is in [docs/FIXES.md](docs/FIXES.md).

## Author

Created by [maheshp7799](https://github.com/maheshp7799).
Original design and report by Ebuka Matthew Igbokwe (BIT, Computer & Network Security, UNITAR International University).
