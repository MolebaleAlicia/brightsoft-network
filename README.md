# BrightSoft Solutions - Multi-Floor Enterprise Network

`Cisco Packet Tracer 9.0` `RIPv2` `OSPF` `VLANs` `Extended ACLs` `NAT` `Syslog`

A three-floor corporate network with a central server room, built and verified in Cisco Packet Tracer. It joins a legacy RIPv2 domain and a modern OSPF domain through route redistribution, isolates departments with extended ACLs, forwards web traffic to a staging server with NAT, keeps a backup path alive with floating static routes, and sends router events to a central Syslog server.

## Network Topology

Floor 1 and the Central Room run RIPv2. Floor 2 and Floor 3 run OSPF Area 0 on `Shared-Router`. `Dev-Router` is the mutual redistribution point, and the dashed `Dev-Router` to `BA-Router` link is the backup path.

![Network Topology](Images/topology.png) 
## Proof & Verification

### Route Redistribution
`Dev-Router` runs both RIP and OSPF, holding `R` and `O` routes side by side, while `Shared-Router` receives RIP networks as `O E2` routes (`192.168.0.0/24`, `192.168.1.0/24`, and `192.168.2.0/24`).

![Route Redistribution](Images/routing-table.png)

### ACL Verification
`TE-PC1` (VLAN 10, `192.168.10.10`) cannot reach `UI-PC1` (VLAN 20, `192.168.20.10`) due to `VLAN-ISOLATION`, but can reach the shared file server (`192.168.30.11`).

![ACL Ping Test](Images/acl-ping.png)

### NAT & Port Forwarding
Static port forwarding on `Shared-Router` maps `203.0.113.1:80` and `203.0.113.1:443` to `192.168.3.10`.

![NAT Translations](Images/nat-translations.png)

### Centralised Syslog
Timestamped link and OSPF neighbor messages collected from `Dev-Router`, `BA-Router`, and `Shared-Router`.

![Syslog Server](Images/syslog-server.png)

## Network Design & Addressing Plan

### Routing Domains

| Domain | Covers | Routers |
| :--- | :--- | :--- |
| Legacy - RIPv2 | Floor 1 (Developers, Business Analysts) and the Central Room | `Dev-Router`, `BA-Router` |
| Modern - OSPF Area 0 | Floor 2 (VLANs 10, 20, 30) and Floor 3 (staging) | `Shared-Router` |

### Addressing Plan

| Segment | Network | Purpose |
| :--- | :--- | :--- |
| Floor 1 - Developers | `192.168.1.0/24` | Dev PCs, Dev-DHCP (`192.168.1.2`) |
| Floor 1 - Business Analysts | `192.168.2.0/24` | BA PCs, BA-DHCP (`192.168.2.2`) |
| Central Room | `192.168.0.0/24` | DNS (`.13`), Production Web (`.14`), Syslog (`.15`), gateway `192.168.0.1` |
| Floor 2 - VLAN 10 | `192.168.10.0/24` | Test Engineers (DHCP from Shared-Router) |
| Floor 2 - VLAN 20 | `192.168.20.0/24` | UI Designers (DHCP from Shared-Router) |
| Floor 2 - VLAN 30 | `192.168.30.0/24` | Shared printer (`.10`) and file server (`.11`) |
| Floor 3 - Staging | `192.168.3.0/24` | Staging web server (`.10`) |
| Public (simulated) | `203.0.113.0/30` | Edge link toward the ISP (documentation address range) |

### Router Links

| Link | Network | Ports |
| :--- | :--- | :--- |
| Dev-Router to Shared-Router | `10.0.0.0/30` | `Serial0/0/0` to `Serial0/0/1` |
| BA-Router to Shared-Router | `10.0.1.0/30` | `Serial0/0/0` to `Serial0/0/0` |
| Dev-Router to BA-Router (backup) | `10.0.2.0/30` | `GigabitEthernet0/2` to `GigabitEthernet0/2` |
| Central Room LAN | `192.168.0.0/24` | Dev-Router `Gi0/1` (`.1`), BA-Router `Gi0/1` (`.2`) |
| Shared-Router to ISP | `203.0.113.0/30` | `Serial0/2/0` (`203.0.113.1`) |

## Security Policy & Key Configuration Excerpts

| Control | Where | Rule |
| :--- | :--- | :--- |
| `VLAN-ISOLATION` (extended ACL) | Shared-Router, VLAN 10 and VLAN 20 sub-interfaces, inbound | Blocks VLAN 10 and VLAN 20 from each other; allows shared printer, file server, and DNS |
| `STAGING-POLICY` (extended ACL) | Shared-Router `Gi0/0` (Floor 3), outbound | Denies BA, Test Engineers, and UI Designers first; permits Developer HTTP and external HTTP/HTTPS via NAT |
| Static port forwarding | Shared-Router edge | `203.0.113.1:80` and `:443` forward to `192.168.3.10` |

```cisco
! Route redistribution (Dev-Router)
router rip
 version 2
 no auto-summary
 network 10.0.0.0
 network 192.168.0.0
 network 192.168.1.0
 redistribute ospf 1 metric 5
!
router ospf 1
 router-id 1.1.1.1
 network 10.0.0.0 0.0.0.3 area 0
 redistribute rip subnets

 ! Floating static routes (AD 150)
! Dev-Router
ip route 192.168.3.0 255.255.255.0 10.0.2.2 150
ip route 192.168.10.0 255.255.255.0 10.0.2.2 150
ip route 192.168.20.0 255.255.255.0 10.0.2.2 150
ip route 192.168.30.0 255.255.255.0 10.0.2.2 150
! Shared-Router
ip route 192.168.0.0 255.255.255.0 10.0.1.1 150
ip route 192.168.1.0 255.255.255.0 10.0.1.1 150
ip route 192.168.2.0 255.255.255.0 10.0.1.1 150

! Staging access policy and port forwarding (Shared-Router)
ip access-list extended STAGING-POLICY
 deny ip 192.168.2.0 0.0.0.255 host 192.168.3.10
 deny ip 192.168.10.0 0.0.0.255 host 192.168.3.10
 deny ip 192.168.20.0 0.0.0.255 host 192.168.3.10
 permit tcp 192.168.1.0 0.0.0.255 host 192.168.3.10 eq 80
 permit tcp any host 192.168.3.10 eq 80
 permit tcp any host 192.168.3.10 eq 443
 permit ip any any
!
interface GigabitEthernet0/0
 ip nat inside
 ip access-group STAGING-POLICY out
!
interface Serial0/2/0
 ip address 203.0.113.1 255.255.255.252
 ip nat outside
 ip nat inside source static tcp 192.168.3.10 80 203.0.113.1 80
 ip nat inside source static tcp 192.168.3.10 443 203.0.113.1 443

 ! Centralised logging (all routers)
logging host 192.168.0.15
service timestamps log datetime msec
```

## Verification Checklist, Limitations & Skills Demonstrated

| # | Test | Result | Status |
| :--- | :--- | :--- | :--- |
| 1 | Dev PCs get addresses by DHCP | Dev-PC1 received `192.168.1.11`, gateway `192.168.1.1` | Done |
| 2 | BA PCs get addresses by DHCP | BA-PC1 received `192.168.2.12`, gateway `192.168.2.1` | Done |
| 3 | `nslookup staging.brightsoft.local` from Dev-PC1 | Resolves to `192.168.3.10` | Done |
| 4 | TE-PC1 pings UI-PC1 | Blocked by `VLAN-ISOLATION` | Done |
| 5 | TE-PC1 pings the file server (`192.168.30.11`) | Replies | Done |
| 6 | BA-PC1 opens `http://192.168.3.10` | Times out (blocked by `STAGING-POLICY`) | Done |
| 7 | Dev-PC1 opens `http://192.168.3.10` | Staging page loads | Done |
| 8 | `show ip nat translations` | TCP 80 and 443 forwards present | Done |
| 9 | External client opens `http://203.0.113.1` | Not tested: link to ISP cloud is down | Pending |
| 10 | `show ip route` on Dev-Router and Shared-Router | `R` and `O` routes, plus `O E2` on Shared-Router | Done |
| 11 | Syslog server receives router logs | Timestamped entries from three routers | Done |
| 12 | Primary link shut down (`Shared-Router Serial0/0/1`) | Path changes from 3 hops to 4 hops via BA-Router, ping succeeds, restored afterwards | Done |
| 13 | `show ip ospf neighbor` on Shared-Router | Neighbors `1.1.1.1` and `2.2.2.2` in state `FULL` | Done |

### Known Limitations
- **No external client test:** Port forwarding is configured, but the link to the ISP cloud is down.
- **One redistribution point:** Redistribution runs on `Dev-Router` only, with backup failover relying on floating static routes.
- **Lab addressing:** `203.0.113.0/30` is a documentation range used to simulate public addresses.

### Skills Demonstrated
- **Routing:** RIPv2 and OSPF, mutual route redistribution, and floating static route backup paths.
- **Switching:** VLANs, 802.1Q trunking, and router-on-a-stick inter-VLAN routing.
- **Security:** Named extended ACLs for department isolation and least-privilege staging access.
- **Services:** DHCP, internal DNS, and centralised Syslog.
- **NAT:** Static NAT with port forwarding for a staging web server.
- **Troubleshooting:** Diagnosed and resolved an incorrect default gateway, misordered ACL rules, and missing redistribution.

## Repository Structure

```text
brightsoft-network/
├── README.md
├── BrightSoft_Network.pkt
├── Images/
│   ├── 01-topology.png
│   ├── 02-routing-table.png
│   ├── 03-acl-ping-test.png
│   ├── 04-nat-translations.png
│   └── 05-syslog-server.png
└── Configs/
    ├── Dev-Router.txt
    ├── BA-Router.txt
    └── Shared-Router.txt
```

# How to Run It
1 - Install Cisco Packet Tracer (built and tested with version 9.0.0.0810).

2 - Open BrightSoft_Network.pkt.

3 - Open any router's CLI tab and run verification commands such as show ip route.
