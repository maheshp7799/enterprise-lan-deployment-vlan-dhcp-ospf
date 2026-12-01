# IP Addressing Plan

## Department VLANs

| Floor | Dept | VLAN | Network | HSRP VIP (gateway) | MLSW1 SVI | MLSW2 SVI |
|:----:|------|:----:|---------|---------|---------|---------|
| 10 | HR | 100 | 192.168.100.0/24 | 192.168.100.1 | 192.168.100.3 | 192.168.100.2 |
| 9 | ICT | 90 | 192.168.90.0/24 | 192.168.90.1 | 192.168.90.3 | 192.168.90.2 |
| 8 | FIN | 80 | 192.168.80.0/24 | 192.168.80.1 | 192.168.80.3 | 192.168.80.2 |
| 7 | ADM | 70 | 192.168.70.0/24 | 192.168.70.1 | 192.168.70.3 | 192.168.70.2 |
| 6 | MGMT | 60 | 192.168.60.0/24 | 192.168.60.1 | 192.168.60.3 | 192.168.60.2 |
| 5 | SLS | 50 | 192.168.50.0/24 | 192.168.50.1 | 192.168.50.3 | 192.168.50.2 |
| 4 | MK | 40 | 192.168.40.0/24 | 192.168.40.1 | 192.168.40.3 | 192.168.40.2 |
| 3 | OPS | 30 | 192.168.30.0/24 | 192.168.30.1 | 192.168.30.3 | 192.168.30.2 |
| 2 | RCPT | 20 | 192.168.20.0/24 | 192.168.20.1 | 192.168.20.3 | 192.168.20.2 |
| 1 | GUEST | 10 | 172.16.1.0/24 | 172.16.1.1 | 172.16.1.3 | 172.16.1.2 |
| – | BLACKHOLE | 199 | unused ports (shutdown) | – | – | – |
| – | NATIVE | 999 | native VLAN on all trunks (no hosts) | – | – | – |

## Switch management IPs

| Switch | Management IP | Default gateway |
|--------|---------------|-----------------|
| Floor access switch, Wing A | 192.168.X.250 (Vlan X) | 192.168.X.1 |
| Floor access switch, Wing B | 192.168.X.251 (Vlan X) | 192.168.X.1 |
| GUEST-SW-A / GUEST-SW-B | none (console only) | – |
| DMZ-SW | 10.11.11.2 (Vlan1) | 10.11.11.1 |

X = department VLAN (20, 30 … 100). Keep the DHCP pools below `.250` (for example `.10`–`.209`) so these addresses never conflict.

## DMZ — 10.11.11.0/27

| Device | IP address |
|--------|-----------|
| MLSW1 Gi1/0/20 (DMZ gateway) | 10.11.11.1 |
| DMZ-SW management | 10.11.11.2 |
| FTP server | 10.11.11.10 |
| Web server | 10.11.11.11 |
| Email server | 10.11.11.12 |
| Application server | 10.11.11.13 |
| DHCP / Syslog server | 10.11.11.14 |
| DNS server | 10.11.11.15 |

## Point-to-point links (/30)

| Link | Network | Side A | Side B |
|------|---------|--------|--------|
| INTERNET ↔ MAIN-ROUTER (Se0/3/0) | 105.100.50.0/30 | INTERNET 105.100.50.2 | MAIN 105.100.50.1 |
| INTERNET ↔ BKUP-ROUTER (Se0/3/1) | 197.200.100.0/30 | INTERNET 197.200.100.2 | BKUP 197.200.100.1 |
| MAIN-ROUTER Gi0/0 ↔ MLSW1 Gi1/0/1 | 10.2.2.0/30 | MAIN 10.2.2.2 | MLSW1 10.2.2.1 |
| BKUP-ROUTER Gi0/0 ↔ MLSW1 Gi1/0/2 | 10.2.2.4/30 | BKUP 10.2.2.6 | MLSW1 10.2.2.5 |
| MAIN-ROUTER Gi0/1 ↔ MLSW2 Gi1/0/1 | 10.2.2.8/30 | MAIN 10.2.2.10 | MLSW2 10.2.2.9 |
| BKUP-ROUTER Gi0/1 ↔ MLSW2 Gi1/0/2 | 10.2.2.12/30 | BKUP 10.2.2.14 | MLSW2 10.2.2.13 |

## OSPF router IDs (process 15, area 0)

| Device | Router ID |
|--------|-----------|
| MLSW1 | 1.1.1.1 |
| MLSW2 | 2.2.2.2 |
| MAIN-ROUTER | 3.3.3.3 |
| BKUP-ROUTER | 4.4.4.4 |
| INTERNET | 5.5.5.5 |
