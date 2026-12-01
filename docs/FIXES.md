# Fixes Applied: Apply Them to the Packet Tracer File

The files in [`configs/`](../configs) are the **corrected, final** configurations.
A `.pkt` file can only be changed inside Cisco Packet Tracer, so open
`packet-tracer/Enterprise_Network.pkt` and paste the commands below into the CLI of each device.
Then save the file (**File → Save**) and replace the old `.pkt` in this repository.

> Tip: in Packet Tracer, click the device, open the **CLI** tab, press Enter, and paste one block at a time.

---

## Summary of fixes

| # | Device | Problem | Fix |
|---|--------|---------|-----|
| 1 | MLSW2 | Default route pointed to `10.2.2.8`, which is the network address of the /30 | Next hop is now `10.2.2.10` (MAIN-ROUTER Gi0/1) |
| 2 | INTERNET | Static route pointed to its own IP `197.200.100.2` with AD 1, overriding OSPF | Floating routes (AD 130) now point to the real neighbours `197.200.100.1` and `105.100.50.1` |
| 3 | DMZ-SW | VTY ACL used a subnet mask `255.255.255.0` instead of a wildcard `0.0.0.255` | ACL corrected. Hostname and management IP `10.11.11.2` added |
| 4 | MAIN / BKUP | Guest VLAN missing from the NAT ACL, so guests had no internet | `172.16.1.0/24` added to ACL 1 |
| 5 | MAIN / BKUP | No default route towards the ISP | `ip route 0.0.0.0 0.0.0.0 <ISP>` added |
| 6 | MAIN / BKUP | Remote access open to any source | VTY limited to the ICT VLAN with ACL 10 (ACL 1 is already used for NAT) |
| 7 | MLSW1 / MLSW2 | No `ip helper-address` on Vlan10, so guests could not get DHCP | Helper added. Guest DHCP pool added on the server |
| 8 | MLSW1 / MLSW2 | Guest ACL only blocked `192.168.0.0/16`, so guests could reach DMZ servers and router links | Guests may use DHCP and DNS only. All `10.0.0.0/8` and `192.168.0.0/16` traffic is blocked |
| 9 | MLSW1 / MLSW2 | HSRP active router depended on IP tie-break | MLSW1 has priority 110 with preempt, and MLSW2 has preempt |
| 10 | Floor switches (Wing B) | Gi0/1–2 were left active in VLAN 1 | Moved to BLACKHOLE VLAN 199 and shut down |
| 11 | Floor switches | No management IP, so SSH and syslog from the switch could not work | Wing A uses `.250`, Wing B uses `.251`, and `ip default-gateway .1` is set |
| 12 | All devices | `clock set` and `show ...` were typed in config mode, where they are rejected | `clock set` now runs in privileged EXEC mode. `show` commands moved to the verification list |
| 13 | All devices | `enable password` is stored in plain text | `enable secret` is used instead |
| 14 | GUEST switches | No hostname | `GUEST-SW-A` / `GUEST-SW-B` added |
| 15 | Report | Guest gateway listed as `172.16.1.10` | Correct gateway is the HSRP VIP `172.16.1.1` |
| 16 | All trunks | Native VLAN 1 and DTP auto-negotiation allowed VLAN-hopping attacks | Native VLAN moved to unused VLAN 999 (`NATIVE`) and `switchport nonegotiate` set |
| 17 | MLSW1 / MLSW2 | STP root was elected by MAC address, so the path could go through the HSRP standby | MLSW1 is `root primary` and MLSW2 is `root secondary` for all VLANs |
| 18 | All devices | `username ... password` used weak type-7 encryption | `username cisco secret cisco` |
| 19 | All devices | Idle SSH sessions never timed out and unlimited login retries were allowed | VTY `exec-timeout 5 0`, `ip ssh time-out 60`, `ip ssh authentication-retries 3` |
| 20 | All devices | 1024-bit RSA keys | 2048-bit keys in the final configs (optional step in the .pkt) |

---

## Commands to paste

### INTERNET
```
enable
configure terminal
no ip route 10.2.2.12 255.255.255.252 197.200.100.2
ip route 10.2.2.0 255.255.255.252 105.100.50.1 130
ip route 10.2.2.12 255.255.255.252 197.200.100.1 130
end
write memory
```

### MAIN-ROUTER
```
enable
configure terminal
enable secret cisco
no enable password
access-list 1 permit 172.16.1.0 0.0.0.255
ip route 0.0.0.0 0.0.0.0 105.100.50.2
access-list 10 permit 192.168.90.0 0.0.0.255
access-list 10 deny any
line vty 0 15
 access-class 10 in
 exit
end
write memory
```

### BKUP-ROUTER
```
enable
configure terminal
enable secret cisco
no enable password
access-list 1 permit 172.16.1.0 0.0.0.255
ip route 0.0.0.0 0.0.0.0 197.200.100.2
access-list 10 permit 192.168.90.0 0.0.0.255
access-list 10 deny any
line vty 0 15
 access-class 10 in
 exit
end
write memory
```

### MLSW1
```
enable
configure terminal
enable secret cisco
no enable password
interface Vlan10
 ip helper-address 10.11.11.14
 standby 10 priority 110
 standby 10 preempt
interface Vlan20
 standby 20 priority 110
 standby 20 preempt
interface Vlan30
 standby 30 priority 110
 standby 30 preempt
interface Vlan40
 standby 40 priority 110
 standby 40 preempt
interface Vlan50
 standby 50 priority 110
 standby 50 preempt
interface Vlan60
 standby 60 priority 110
 standby 60 preempt
interface Vlan70
 standby 70 priority 110
 standby 70 preempt
interface Vlan80
 standby 80 priority 110
 standby 80 preempt
interface Vlan90
 standby 90 priority 110
 standby 90 preempt
interface Vlan100
 standby 100 priority 110
 standby 100 preempt
 exit
interface Vlan10
 no ip access-group GUEST-ISOLATION in
 exit
no ip access-list extended GUEST-ISOLATION
ip access-list extended GUEST-ISOLATION
 permit udp any any eq bootps
 permit udp 172.16.1.0 0.0.0.255 host 10.11.11.15 eq domain
 deny ip 172.16.1.0 0.0.0.255 10.0.0.0 0.255.255.255
 deny ip 172.16.1.0 0.0.0.255 192.168.0.0 0.0.255.255
 permit ip any any
 exit
interface Vlan10
 ip access-group GUEST-ISOLATION in
 exit
end
write memory
```

### MLSW2
```
enable
configure terminal
enable secret cisco
no enable password
no ip route 0.0.0.0 0.0.0.0 10.2.2.8
ip route 0.0.0.0 0.0.0.0 10.2.2.10
interface Vlan10
 ip helper-address 10.11.11.14
 exit
interface Vlan10
 standby 10 preempt
interface Vlan20
 standby 20 preempt
interface Vlan30
 standby 30 preempt
interface Vlan40
 standby 40 preempt
interface Vlan50
 standby 50 preempt
interface Vlan60
 standby 60 preempt
interface Vlan70
 standby 70 preempt
interface Vlan80
 standby 80 preempt
interface Vlan90
 standby 90 preempt
interface Vlan100
 standby 100 preempt
 exit
interface Vlan10
 no ip access-group GUEST-ISOLATION in
 exit
no ip access-list extended GUEST-ISOLATION
ip access-list extended GUEST-ISOLATION
 permit udp any any eq bootps
 permit udp 172.16.1.0 0.0.0.255 host 10.11.11.15 eq domain
 deny ip 172.16.1.0 0.0.0.255 10.0.0.0 0.255.255.255
 deny ip 172.16.1.0 0.0.0.255 192.168.0.0 0.0.255.255
 permit ip any any
 exit
interface Vlan10
 ip access-group GUEST-ISOLATION in
 exit
end
write memory
```

### DMZ-SW
```
enable
configure terminal
hostname DMZ-SW
enable secret cisco
no enable password
line vty 0 15
 no access-class 2 in
 exit
no access-list 2
access-list 1 permit 192.168.90.0 0.0.0.255
access-list 1 deny any
line vty 0 15
 access-class 1 in
 exit
interface Vlan1
 ip address 10.11.11.2 255.255.255.224
 no shutdown
 exit
ip default-gateway 10.11.11.1
end
write memory
```

### Floor switches: Wing A (all departments except Guest)
Replace `X` with the VLAN/third octet: RCPT 20, OPS 30, MK 40, SLS 50, MGMT 60, ADM 70, FIN 80, ICT 90, HR 100.
```
enable
configure terminal
hostname <DEPT>-SW-A
enable secret cisco
no enable password
interface VlanX
 ip address 192.168.X.250 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.X.1
end
write memory
```
Example for Sales (Floor 5): `interface Vlan50` → `ip address 192.168.50.250 255.255.255.0` → `ip default-gateway 192.168.50.1`.

### Floor switches: Wing B (all departments except Guest)
```
enable
configure terminal
hostname <DEPT>-SW-B
enable secret cisco
no enable password
interface range GigabitEthernet0/1 - 2
 switchport mode access
 switchport access vlan 199
 shutdown
 exit
interface VlanX
 ip address 192.168.X.251 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.X.1
end
write memory
```

### Guest switches (Wing A and Wing B)
```
enable
configure terminal
hostname GUEST-SW-A
enable secret cisco
no enable password
end
write memory
```
On the Wing B guest switch, use `hostname GUEST-SW-B` and also run:
```
configure terminal
interface range GigabitEthernet0/1 - 2
 switchport mode access
 switchport access vlan 199
 shutdown
 end
write memory
```

### DHCP server (10.11.11.14): GUI
**Services → DHCP**, then add a new pool and click **Add**:

| Field | Value |
|-------|-------|
| Pool Name | VLAN10 |
| Default Gateway | 172.16.1.1 |
| DNS Server | 10.11.11.15 |
| Start IP Address | 172.16.1.10 |
| Subnet Mask | 255.255.255.0 |
| Maximum Number of Users | 200 |

Also check that no existing pool hands out `.250` or `.251`. A pool that starts at `.10` with 200 users ends at `.209`, which is safe.
Finally, set the guest laptops to **DHCP** on the Desktop → IP Configuration tab.

---

## Round 2: hardening (apply after the blocks above)

### MLSW1 and MLSW2
On MLSW2, change `root primary` to `root secondary`.
```
enable
configure terminal
vlan 999
 name NATIVE
 exit
interface range GigabitEthernet1/0/3 - 13
 switchport trunk native vlan 999
 switchport nonegotiate
 exit
interface range GigabitEthernet1/0/21 - 23
 switchport trunk native vlan 999
 switchport nonegotiate
 exit
interface Port-channel1
 switchport trunk native vlan 999
 switchport nonegotiate
 exit
spanning-tree vlan 10,20,30,40,50,60,70,80,90,100 root primary
end
write memory
```

### Every floor switch, Wing A (including Guest)
```
enable
configure terminal
vlan 999
 name NATIVE
 exit
interface range FastEthernet0/1 - 3
 switchport trunk native vlan 999
 switchport nonegotiate
 exit
end
write memory
```

### Every floor switch, Wing B (including Guest)
```
enable
configure terminal
vlan 999
 name NATIVE
 exit
interface FastEthernet0/3
 switchport trunk native vlan 999
 switchport nonegotiate
 exit
end
write memory
```

> While you work through the switches, Packet Tracer may show "native VLAN mismatch" messages. They stop once both ends of each trunk use VLAN 999.

### Every router and switch (except INTERNET)
Use ACL **10** on MAIN-ROUTER and BKUP-ROUTER, and ACL **1** on every switch.
```
enable
configure terminal
no username cisco
username cisco secret cisco
ip ssh time-out 60
ip ssh authentication-retries 3
line vty 0 15
 exec-timeout 5 0
 exit
end
write memory
```

### Optional: 2048-bit RSA keys
Packet Tracer asks whether to replace the existing keys. Answer `yes`.
```
configure terminal
crypto key generate rsa general-keys modulus 2048
end
write memory
```

---

## Verify after applying

```
show ip route                      ! MLSW1/MLSW2: S* 0.0.0.0/0 via 10.2.2.2 / 10.2.2.10
show standby brief                 ! MLSW1 = Active, MLSW2 = Standby for every VLAN
show ip nat translations           ! MAIN-ROUTER: entries appear when you ping 105.100.50.2
show access-lists                  ! GUEST-ISOLATION matches increase on guest traffic
show port-security                 ! floor switches
show vlan brief                    ! access ports in the right VLAN, unused ports in 199
show interfaces trunk              ! native VLAN 999 on every trunk
show spanning-tree vlan 20         ! MLSW1 is the root bridge
show ip interface brief            ! management SVI up
```
From a guest laptop: `ipconfig /renew` returns a `172.16.1.x` address, pings to `192.168.x.x` and `10.11.11.x` fail, and a ping to `105.100.50.2` succeeds.
From an ICT laptop: `ssh -l cisco 192.168.50.250` succeeds. From any other VLAN it is refused.
