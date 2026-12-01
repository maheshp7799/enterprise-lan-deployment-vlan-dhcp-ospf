# Testing & Validation

Every test below was run in Cisco Packet Tracer. Screenshots are in [`images/`](../images).

## 1. Ping tests

### Intra-VLAN (same floor)
HR-LT(2) `192.168.100.46` → HR-LT(3) `192.168.100.47`. **Result:** 4/4 replies ✅

<img src="../images/testing/01-intra-vlan-ping.png" width="600">

### Inter-VLAN (different floors)
SLS-LT(2) `192.168.50.36` (Floor 5) → HR-LT(2) `192.168.100.46` (Floor 10). **Result:** 4/4 replies ✅

<img src="../images/testing/02-inter-vlan-ping.png" width="600">

### Default gateway
Reception PC (Floor 2) → HSRP virtual gateway `192.168.20.1`. **Result:** 4/4 replies ✅

<img src="../images/testing/03-gateway-ping.png" width="600">

### DMZ server
ICT-LT(1) (Floor 9) → DNS server `10.11.11.15`. **Result:** 3/4 replies. The first packet timed out during ARP resolution, which is normal. ✅

<img src="../images/testing/04-dmz-server-ping.png" width="600">

### Guest isolation
| Test | Expected | Result |
|------|----------|--------|
| Employee `192.168.20.16` → Guest `172.16.1.21` | Fail | Request timed out ✅ |
| Guest `172.16.1.21` → Employee `192.168.20.16` | Fail | Destination host unreachable (ACL) ✅ |

<img src="../images/testing/05-employee-to-guest.png" width="420"> <img src="../images/testing/06-guest-to-employee.png" width="420">

### Department to department
| Test | Result |
|------|--------|
| FIN `192.168.80.11` → OPS `192.168.30.15` | 4/4 replies ✅ |
| OPS `192.168.30.15` → FIN `192.168.80.11` | Replies received ✅ |

<img src="../images/testing/07-fin-to-ops.png" width="420"> <img src="../images/testing/08-ops-to-fin.png" width="420">

## 2. VLAN verification

| Output | Purpose |
|--------|---------|
| `show vlan brief` on MLSW1 | All 10 VLANs (10–100) exist with the correct names |
| `show interfaces trunk` on MLSW1 | Gi1/0/3–12 and Po1 trunk all VLANs to the access layer |
| `show vlan brief` on SLS-SW | Only VLAN 50 is active on the AP ports; unused ports are in VLAN 199 |

<img src="../images/testing/09-mlsw1-show-vlan-brief.png" width="600">
<img src="../images/testing/10-mlsw1-show-interfaces-trunk.png" width="420"> <img src="../images/testing/11-mlsw1-trunk-forwarding.png" width="420">
<img src="../images/testing/12-sls-sw-show-vlan-brief.png" width="600">

## 3. Failover test

**Before:** with both routers up, MLSW1 uses MAIN-ROUTER `10.2.2.2` as its gateway of last resort.

<img src="../images/failover/before-main-router-shutdown.png" width="600">

**After MAIN-ROUTER shutdown:** the routing table converges and every internal subnet and VLAN stays reachable through BKUP-ROUTER. ✅

<img src="../images/failover/after-main-router-shutdown.png" width="800">

## 4. Communication test (all departments)

Every department pinged the next one, and all pings succeeded. The only failure was RCPT → GUEST, which is expected because of guest isolation. ✅

<img src="../images/testing/13-communication-test.png" width="800">

## 5. SSH access control

| Source | Command | Result |
|--------|---------|--------|
| FIN-LT(1) `192.168.80.15` | `ssh -l cisco 10.2.2.1` | `% Connection refused by remote host`, blocked by the VTY ACL ✅ |
| ICT-LT(3) `192.168.90.22` | `ssh -l cisco 10.2.2.1` | Login succeeds and enable mode is reached on MLSW1 ✅ |

<img src="../images/ssh/fin-ssh-refused.png" width="420"> <img src="../images/ssh/ict-ssh-success.png" width="420">
