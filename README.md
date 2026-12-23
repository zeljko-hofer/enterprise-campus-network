# Enterprise Campus Network – Design and Configuration in Cisco Packet Tracer

A CCNA lab that puts everything together: one enterprise network (HQ + branch) designed, built and secured from scratch in Cisco Packet Tracer, and documented with the reasons behind every decision.

**Author:** Željko Hofer · [LinkedIn](https://www.linkedin.com/in/zeljko-hofer)
**Status:** ✅ Complete – design (phase 0) and four build phases: L2 campus, routing, IP services, security – see [Project phases](#project-phases)

## About this project

I am a second-year cybersecurity student at Algebra Bernays University in Zagreb. Before IT I spent more than ten years in physical and corporate security, and my goal is to work as a network or systems engineer. I passed the CCNA 200-301 in 2026, and this lab is what I built afterwards.

The CCNA courses and labs teach each topic on its own – VLANs in one lab, OSPF in another, ACLs in a third. In a real network they all depend on each other: an ACL on an SVI can break HSRP, a DHCP relay needs routing, a RADIUS server sees requests from addresses that depend on ECMP. I wanted one network where all the CCNA topics have to work **together**, and I wanted to look at it the way a defender would.

**Goals**

- **Cover CCNA 200-301 domains 1.0–5.0 in one design** – addressing, switching, routing, IP services and security.
- **Design first, then build** – an addressing plan, a VLAN plan and a security policy written down before the first command.
- **Defender's view** – the network has to be observable (central Syslog, NTP in UTC, AAA, SNMP, configuration backups) and segmented by least privilege, so that every segment can open only the connections it needs.
- **Prove it** – every phase ends with verification output, and the security controls are tested with attacks (rogue DHCP server, unauthorized device, access from the wrong VLAN) – with the protection on and off.
- **Document honestly** – each phase lists the mistakes I made and how I found them, and every place where Packet Tracer behaves differently from real IOS.

**How to read it**

- [Design](#topology) – topology, addressing, VLANs, NAT and the ACL policy (phase 0).
- Each [phase](#project-phases) has the same structure: **configuration summary**, **design notes** (why it is done this way and what the alternatives were), **verification** (real output from the lab) and **issues found** (what went wrong and how it was fixed).
- [Final audit](#final-audit) – every running configuration compared with this README, and the whole network tested again.
- [Lessons learned](#lessons-learned) – what I take away from the project.

**Lab, not production.** Packet Tracer is a simulator: some commands are missing (`log` on ACLs, `ntp source`, SNMPv3, `no ip unreachables`), DAI is accepted but not enforced, and `ip access-group` on VLAN interfaces and the HSRP timers are not saved with the file. Where that happens the README shows the intended configuration for real IOS and what was done in the lab instead. Passwords, keys and the SNMP community are not published.

**Opening the lab.** After opening `enterprise-campus-network.pkt`, paste [`configs/apply-after-opening.txt`](configs/apply-after-opening.txt) into DSW1, DSW2 and R-EDGE-HQ – Packet Tracer does not save ACLs bound to VLAN interfaces or the HSRP timers (see [Final audit](#final-audit)). Without it the campus has no segmentation and HSRP runs on the default 3 s / 10 s.

**Use of AI.** I used Claude (Anthropic) as a tutor and writing assistant. While I designed and configured the network, it asked questions and explained the concepts, and for repetitive work (the same block on seven devices, long ACLs) it also prepared command templates that I reviewed and applied. It helped me write and structure this README, and in the final audit it compared the running configurations with the README line by line. All configuration, troubleshooting and testing were done by me in Packet Tracer, and every output shown comes from my lab.

---

## Topology

![Enterprise campus network topology](docs/topology.svg)

### Physical cabling

![Physical cabling with interfaces](docs/physical-topology.svg)

### Packet Tracer

![Topology built in Packet Tracer](docs/topology-pt.png)

## Design decisions

| Decision | Reason |
|---|---|
| **Gigabit distribution switches (3650 instead of 3560)** | The 3560-24PS has only two GigabitEthernet ports; the rest are FastEthernet. Access-switch Gigabit uplinks would have run at 100 Mb/s, making every uplink a bottleneck. The 3650-24PS has all ports at 1 Gb/s, so uplinks and the EtherChannel run at full speed. Both DSWs use the same port layout so their configurations mirror each other. |
| **Access-port speed (Packet Tracer limitation)** | The 2960-24TT has 100 Mb/s FastEthernet ports for end devices, so PCs and servers run at 100 Mb/s. In a production network the access layer would be Gigabit (e.g. Catalyst 9200); the design is otherwise the same. |
| **Collapsed core** (core + distribution combined on DSW1/DSW2) | A single-building campus with a few access switches does not justify a separate core layer. Combining core and distribution lowers equipment cost, removes a hop and keeps the design simpler, while redundancy is kept with two L3 switches, EtherChannel and HSRP. A dedicated core becomes worthwhile when several distribution blocks (e.g. multiple buildings) need to be interconnected. |
| **Third octet = VLAN ID** (VLAN 20 → 192.168.20.0) | Any IP address immediately identifies its VLAN, which simplifies troubleshooting and ACLs |
| **Right-sized subnets (VLSM)** | Each subnet uses the smallest mask that fits its host requirement |
| **Unused native VLAN 999** | Mitigates **VLAN hopping by double tagging**: untagged native-VLAN frames on a trunk let an attacker in the native VLAN inject a second 802.1Q tag and reach another VLAN. VLAN 999 has no hosts, so there is no source for such frames. VLAN 1 is avoided entirely: by default every port and all control traffic (CDP, DTP, VTP, STP) sit in it. |
| **Serial links for the private WAN** | The HQ–Branch WAN is built with two serial links. They stand in for a private WAN from a provider (leased line or MPLS) that does not cross the Internet. Serial links also cover CCNA topics (DCE/DTE roles, `clock rate`, HDLC/PPP encapsulation), and R-EDGE-HQ's three onboard GigabitEthernet ports are already in use. Physical serial lines are rare today – Ethernet WAN, MPLS and SD-WAN replaced them – but the design logic (a primary and a backup private link between sites, with automatic failover) is the same. |
| **Central Internet breakout** | Branch users reach the Internet through HQ, not through the branch's own ISP link. All Internet traffic passes the same NAT, ACLs and logging at R-EDGE-HQ, and the branch has no Internet-facing interface to protect. |
| **DMZ for public-facing servers** | Servers reachable from the Internet (web, mail) sit in a separate DMZ segment on R-EDGE-HQ, isolated from the campus by ACLs. If a DMZ server is compromised, the attacker is still outside the internal network. Internal servers (DNS, NTP, Syslog, AAA, TFTP) deliberately stay in VLAN 30 – they hold logs and credentials and must never be exposed. |
| **Isolated visitor network (VLAN 40 GUEST)** | Wired visitor ports – meeting rooms, contractors, auditors, a reception kiosk – for devices the company does not manage. Visitors get Internet access only: public DNS, web on TCP 80/443, and an ACL that blocks every internal network. Untrusted devices never share a segment with company users. In the lab, LAPTOP-GUEST on ASW1 Fa0/3 is a visitor's laptop. |
| **Dedicated management VLAN 99** | Isolates device management from users: users cannot reach SSH/SNMP on network devices (access only through the MGMT-IN, IT-IN and VTY-MGMT ACLs), management traffic is separated from user traffic, and devices stay reachable even when a user VLAN has a problem such as a broadcast storm. |

## Devices and physical connections

| Device | Packet Tracer model | Notes |
|---|---|---|
| R-EDGE-HQ | Cisco 2911 + HWIC-4ESW (slot 2) + HWIC-2T (slot 3) | 3× GigabitEthernet, 2 serial ports, 4-port switch module for the DMZ |
| R-BRANCH | Cisco 2911 + HWIC-2T (slot 3) | 3× GigabitEthernet + 2 serial ports |
| ISP | Cisco 2911 | Simulated provider (link to HQ, public DNS, test Internet server) |
| DSW1, DSW2 | Catalyst 3650-24PS + AC power supply | Multilayer (L3) switch, all 24 ports GigabitEthernet |
| ASW1, ASW2, SW-BRANCH | Catalyst 2960-24TT | L2 access switch |
| PCs / laptops / servers | PC-PT / Laptop-PT / Server-PT | Server-PT provides DNS, NTP, Syslog, AAA (RADIUS), TFTP and the SNMP manager |
| PUBLIC-DNS | Server-PT | Simulated public DNS server on the Internet side, used by guests |

| Local device | Interface | Remote device | Interface | Purpose |
|---|---|---|---|---|
| R-EDGE-HQ | Gi0/0 | ISP | Gi0/0 | Internet uplink |
| R-EDGE-HQ | Gi0/1 | DSW1 | Gi1/0/1 | Routed link |
| R-EDGE-HQ | Gi0/2 | DSW2 | Gi1/0/1 | Routed link |
| R-EDGE-HQ | S0/3/0 (DCE) | R-BRANCH | S0/3/0 | Primary WAN |
| R-EDGE-HQ | S0/3/1 (DCE) | R-BRANCH | S0/3/1 | Backup WAN |
| DSW1 | Gi1/0/3–4 | DSW2 | Gi1/0/3–4 | EtherChannel (LACP) |
| DSW1 | Gi1/0/5 | ASW1 | Gi0/1 | Trunk |
| DSW1 | Gi1/0/6 | ASW2 | Gi0/1 | Trunk |
| DSW2 | Gi1/0/5 | ASW1 | Gi0/2 | Trunk |
| DSW2 | Gi1/0/6 | ASW2 | Gi0/2 | Trunk |
| R-BRANCH | Gi0/0 | SW-BRANCH | Gi0/1 | Trunk – router-on-a-stick (VLAN 50, 199, native 999) |
| ISP | Gi0/2 | PUBLIC-DNS | Fa0 | Simulated public DNS (198.51.100.48/29) |
| ASW1 | Fa0/1 | PC-OFFICE1 | Fa0 | VLAN 10 |
| ASW1 | Fa0/2 | PC-IT1 | Fa0 | VLAN 20 |
| ASW1 | Fa0/3 | LAPTOP-GUEST | Fa0 | VLAN 40 (visitor port) |
| ASW2 | Fa0/1 | PC-IT2 | Fa0 | VLAN 20 |
| ASW2 | Fa0/2–6 | SRV-DNS, SRV-NTP, SRV-SYSLOG, SRV-AAA, SRV-TFTP | Fa0 | VLAN 30 |
| ASW2 | Fa0/7 | SRV-SNMP | Fa0 | VLAN 30 |
| SW-BRANCH | Fa0/1 | PC-BRANCH1 | Fa0 | VLAN 50 |
| R-EDGE-HQ | Fa0/2/0 | SRV-WEB | Fa0 | DMZ (VLAN 100) |
| R-EDGE-HQ | Fa0/2/1 | SRV-MAIL | Fa0 | DMZ (VLAN 100) |

Serial links: R-EDGE-HQ is the DCE side and sets the `clock rate`.

**Cabling verified** with `show cdp neighbors` on DSW1, DSW2, ASW1 and ASW2 – every switch-to-switch link matches the table above. Router links are verified with CDP once their interfaces are enabled.

**DMZ interface:** the three onboard GigabitEthernet ports are used (ISP, DSW1, DSW2), so the DMZ uses an **HWIC-4ESW** module – a 4-port switch inside the router. Its ports are L2 switchports in VLAN 100; the routed DMZ gateway is the router's `interface Vlan100` (192.168.100.1), where the DMZ-IN ACL is applied. A separate DMZ switch is not needed for two servers.

## IP addressing plan

### HQ VLANs

| VLAN | Name | Hosts required | Network | Subnet mask | Gateway (HSRP VIP) | DSW1 / DSW2 | Usable range | Broadcast |
|---|---|---|---|---|---|---|---|---|
| 10 | OFFICE | 50 | 192.168.10.0/26 | 255.255.255.192 | 192.168.10.1 | .2 / .3 | .1 – .62 | .63 |
| 20 | IT | 25 | 192.168.20.0/27 | 255.255.255.224 | 192.168.20.1 | .2 / .3 | .1 – .30 | .31 |
| 30 | SERVERS | 10 | 192.168.30.0/28 | 255.255.255.240 | 192.168.30.1 | .2 / .3 | .1 – .14 | .15 |
| 40 | GUEST | 50 | 192.168.40.0/26 | 255.255.255.192 | 192.168.40.1 | .2 / .3 | .1 – .62 | .63 |
| 99 | MANAGEMENT-HQ | 10 | 192.168.99.0/28 | 255.255.255.240 | 192.168.99.1 | .2 / .3 | .1 – .14 | .15 |
| 800 | UNUSED | 0 | — | — | — | — | — | — |
| 999 | NATIVE | 0 | — | — | — | — | — | — |

### DMZ

| Segment | Hosts required | Network | Subnet mask | Gateway | Usable range | Broadcast |
|---|---|---|---|---|---|---|
| DMZ | 10 | 192.168.100.0/28 | 255.255.255.240 | 192.168.100.1 (R-EDGE-HQ) | .1 – .14 | .15 |

| Server | IP address | Services | Published to the Internet as |
|---|---|---|---|
| SRV-WEB | 192.168.100.4 | HTTP, HTTPS | 203.0.113.2 TCP 80, 443 (static PAT) |
| SRV-MAIL | 192.168.100.5 | SMTP, POP3 | 203.0.113.2 TCP 25 (static PAT); POP3 only from inside |

### VLANs per switch

A VLAN exists only where it has ports or must be carried toward its gateway (manual pruning). VTP is not used: it would push every VLAN to every switch, and a switch with a higher revision number could overwrite the whole VLAN database. All switches run `vtp mode transparent` (on newer IOS, `vtp mode off`); in transparent mode VLANs are also saved in the running configuration, so they are included in configuration backups.

| Switch | VLANs |
|---|---|
| DSW1, DSW2 | 10, 20, 30, 40, 99, 800, 999 |
| ASW1 | 10, 20, 40, 99, 800, 999 |
| ASW2 | 20, 30, 99, 800, 999 |
| SW-BRANCH | 50, 199, 800, 999 |
| R-EDGE-HQ (HWIC-4ESW) | 100 |

**Port hardening against VLAN hopping:**

- Every user port is set explicitly with `switchport mode access`, which disables DTP. A port left in the default *dynamic auto* mode would become a trunk if an attacker's device asked for one (switch spoofing) and expose every VLAN.
- Trunks use `switchport nonegotiate`, so they send no DTP frames.
- The native VLAN (999) has no hosts, which blocks double tagging.
- Unused ports are access ports in **VLAN 800 UNUSED** and shut down. VLAN 800 has no SVI and is not allowed on any trunk, so a port enabled by mistake leads nowhere. Unused ports never go into the native VLAN – that would give an attacker the starting point for double tagging.

### Load sharing between DSW1 and DSW2

Both distribution switches carry traffic. Each VLAN has one primary switch, which is both the **STP root bridge** and the **HSRP active gateway**, and the other switch is its backup. Root and active gateway are kept on the same switch for every VLAN; otherwise traffic would go from the access switch to the root and then across the EtherChannel to the gateway.

| VLAN | Primary (STP root, HSRP active) | Secondary (STP secondary root, HSRP standby) | Reason |
|---|---|---|---|
| 10 OFFICE | DSW1 | DSW2 | |
| 40 GUEST | DSW1 | DSW2 | |
| 99 MANAGEMENT-HQ | DSW1 | DSW2 | |
| 20 IT | DSW2 | DSW1 | |
| 30 SERVERS | DSW2 | DSW1 | |

HSRP uses priority 110 on the primary and the default 100 on the secondary, with `preempt` on both, so the primary takes the gateway back after it recovers.

### Management addresses (VLAN 99 MANAGEMENT-HQ)

| Device | IP address |
|---|---|
| Gateway (HSRP) | 192.168.99.1 |
| DSW1 / DSW2 | 192.168.99.2 / .3 |
| ASW1 / ASW2 | 192.168.99.4 / .5 |

### Branch

| VLAN | Name | Hosts required | Network | Subnet mask | Gateway | Usable range | Broadcast |
|---|---|---|---|---|---|---|---|
| 50 | BRANCH | 20 | 192.168.50.0/27 | 255.255.255.224 | 192.168.50.1 (R-BRANCH) | .1 – .30 | .31 |
| 199 | MANAGEMENT-BRANCH | 2 (+4 spare) | 192.168.199.0/29 | 255.255.255.248 | 192.168.199.1 (R-BRANCH) | .1 – .6 (SW-BRANCH .2) | .7 |
| 999 | NATIVE | 0 | — | — | — | — | — |

/27 gives 30 usable hosts for 20 required, leaving room for growth. The branch has a single router, so no FHRP is needed.

The branch has its **own management VLAN 199**: VLAN 99 is an HQ subnet and cannot stretch across the routed WAN, and managing SW-BRANCH from the user VLAN would let every branch PC reach the switch directly. R-BRANCH Gi0/0 is an 802.1Q trunk to SW-BRANCH (router-on-a-stick) with subinterfaces for VLAN 50 and 199, and VLAN 999 as native. /29 rather than /30: a management VLAN is a LAN segment that can grow, while /30 fits only point-to-point links.

### WAN links

WAN links use **/30 (255.255.255.252)**: 4 addresses per block, 2 usable – one per router.

> **Alternative:** a **/31 (255.255.255.254)** mask ([RFC 3021](https://www.rfc-editor.org/rfc/rfc3021)) can be used on point-to-point links. It has no network or broadcast address, so both addresses in the block are usable and half the address space is saved. /30 was chosen here as the standard, universally supported option.

| Link | Network | Subnet mask | Side A | Side B | Broadcast |
|---|---|---|---|---|---|
| R-EDGE-HQ ↔ R-BRANCH (primary) | 10.0.0.0/30 | 255.255.255.252 | R-EDGE-HQ: 10.0.0.1 | R-BRANCH: 10.0.0.2 | 10.0.0.3 |
| R-EDGE-HQ ↔ R-BRANCH (backup) | 10.0.0.4/30 | 255.255.255.252 | R-EDGE-HQ: 10.0.0.5 | R-BRANCH: 10.0.0.6 | 10.0.0.7 |
| R-EDGE-HQ ↔ ISP | 203.0.113.0/30 | 255.255.255.252 | ISP: 203.0.113.1 | R-EDGE-HQ: 203.0.113.2 | 203.0.113.3 |
| R-EDGE-HQ ↔ DSW1 | 10.0.0.8/30 | 255.255.255.252 | R-EDGE-HQ: 10.0.0.9 | DSW1: 10.0.0.10 | 10.0.0.11 |
| R-EDGE-HQ ↔ DSW2 | 10.0.0.12/30 | 255.255.255.252 | R-EDGE-HQ: 10.0.0.13 | DSW2: 10.0.0.14 | 10.0.0.15 |

The ISP link uses **203.0.113.0/24** (TEST-NET-3, [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737)), a range reserved for documentation, to simulate a public address on the outside of the NAT boundary.

### NAT/PAT

| Item | Value |
|---|---|
| Type | PAT (NAT overload) on R-EDGE-HQ |
| Inside interfaces | Toward HQ campus and R-BRANCH |
| Outside interface | Toward ISP |
| Inside interfaces (exact) | Gi0/1, Gi0/2 (campus), S0/3/0, S0/3/1 (branch, primary and backup), Vlan100 (DMZ); Loopback10 has no NAT role |
| Outside interface (exact) | Gi0/0 |
| Inside local addresses | 192.168.10.0/26, 192.168.20.0/27, 192.168.40.0/26, 192.168.50.0/27, hosts 192.168.30.4 (DNS), 192.168.30.5 (NTP), 192.168.100.5 (MAIL) – matched by ACL NAT-INSIDE |
| Inside global address | R-EDGE-HQ outside interface IP |
| Excluded | VLAN 99 and VLAN 199 (management), SRV-SYSLOG, SRV-AAA, SRV-TFTP, SRV-WEB – they have no need to open connections to the Internet (least privilege) |
| Static PAT (port forwarding) | 203.0.113.2:80/443 → SRV-WEB 192.168.100.4; 203.0.113.2:25 → SRV-MAIL 192.168.100.5 |

Configuration and verification (`show ip nat translations`, `show ip nat statistics`) are in [Phase 3](#phase-3--ip-services).

### Access control lists (ACLs)

The policy follows **least privilege**: every segment may open only the connections it needs for its function; everything else is denied (and, on real IOS, logged with `deny ... log` – Packet Tracer does not accept `log`).

**Allowed traffic matrix** (who may *open* a connection to whom):

| Source | Allowed destinations and services |
|---|---|
| VLAN 10 OFFICE | DHCP; SRV-DNS (UDP/TCP 53); SRV-WEB (TCP 80, 443); SRV-MAIL (TCP 25, 110); Internet |
| VLAN 20 IT | as OFFICE, plus SSH (TCP 22) to network devices, and SSH/RDP (TCP 22, 3389) to servers in VLAN 30 and the DMZ |
| VLAN 40 GUEST | DHCP; PUBLIC-DNS (UDP 53); Internet on TCP 80, 443 only; nothing internal |
| VLAN 50 BRANCH | DHCP; SRV-DNS; SRV-WEB; SRV-MAIL; Internet |
| VLAN 99 / 199 (network devices) | SRV-NTP (UDP 123), SRV-SYSLOG (UDP 514), SRV-AAA (UDP 1645/1646 – see AAA below), SRV-TFTP (UDP 69); no Internet |
| VLAN 30 SERVERS | SRV-DNS → Internet UDP/TCP 53 (forwarder); SRV-NTP → Internet UDP 123; SRV-SNMP → network devices UDP 161 (the only SNMP source); SRV-SYSLOG, SRV-AAA, SRV-TFTP open nothing |
| DMZ | both servers → SRV-SYSLOG (UDP 514), SRV-NTP (UDP 123); SRV-MAIL → Internet TCP 25 and PUBLIC-DNS UDP 53; SRV-WEB opens nothing |
| Internet | SRV-WEB TCP 80, 443; SRV-MAIL TCP 25 |

Everything not in the matrix is denied – in particular user VLANs never reach each other, VLAN 99/199 or AAA/Syslog/TFTP, and the DMZ never opens connections into the campus.

| ACL name | Type | Applied on | Direction |
|---|---|---|---|
| NAT-INSIDE | Standard | `ip nat inside source list` on R-EDGE-HQ | — |
| VTY-MGMT | Standard – SSH only from VLAN 20 IT | `line vty` on all devices (`transport input ssh`) | in |
| OFFICE-IN | Extended | DSW1 and DSW2 `interface vlan 10` | in |
| IT-IN | Extended | DSW1 and DSW2 `interface vlan 20` | in |
| SERVERS-IN | Extended | DSW1 and DSW2 `interface vlan 30` | in |
| GUEST-IN | Extended | DSW1 and DSW2 `interface vlan 40` | in |
| MGMT-IN | Extended | DSW1 and DSW2 `interface vlan 99` | in |
| BRANCH-IN | Extended | R-BRANCH Gi0/0.50 | in |
| BRANCH-MGMT-IN | Extended | R-BRANCH Gi0/0.199 | in |
| DMZ-IN | Extended | R-EDGE-HQ `interface Vlan100` | in |
| OUTSIDE-IN | Extended | R-EDGE-HQ Gi0/0 | in |

**Design rules**

- **One inbound ACL per segment, on its gateway** – extended ACLs close to the source. Each ACL answers one question: what may this segment start? Adding a VLAN means adding one ACL, not editing all of them.
- **Least privilege per host, not per VLAN.** Only SRV-DNS and SRV-NTP may reach the Internet; Syslog, AAA and TFTP hold logs, credentials and configurations and never get an outbound path. Only SRV-MAIL in the DMZ gets NAT, because it must deliver mail (TCP 25) and resolve MX records.
- **POP3 (TCP 110) is not published to the Internet.** It is unencrypted; users read mail from inside. Inbound SMTP (25) stays published so other mail servers can deliver.
- **Guests: web only.** DNS to PUBLIC-DNS and TCP 80/443; no other ports, no internal networks.
- **SSH only from VLAN 20 IT.** Network devices in VLAN 99 have no reason to open SSH sessions to each other, so VLAN 99 is not a VTY source.
- **DMZ servers use PUBLIC-DNS** (198.51.100.53), not SRV-DNS – DMZ-IN never allows DNS into VLAN 30.
- **Stateless ACLs and return traffic.** IOS ACLs do not track sessions. Each segment's ACL also permits the replies of sessions other segments may open: TCP `established`, and the specific UDP replies (DNS from source port 53, NTP 123, RADIUS 1645/1646, TFTP data from SRV-TFTP). In production this would be a stateful firewall (zone-based firewall or a dedicated NGFW).
- **Control-plane exceptions.** An inbound ACL on an SVI also filters traffic the switch itself receives: DHCP DISCOVER (0.0.0.0 → 255.255.255.255, UDP 68 → 67) and the HSRP hellos of the peer DSW (UDP 1985 to 224.0.0.102) must be permitted, otherwise clients get no address and both DSWs become HSRP active.
- **Fixed source addresses** (`logging source-interface`, `ntp source`, `ip radius source-interface`) would let the server-side rules name exactly one address per device. Packet Tracer has none of these commands, so devices use their egress addresses and the ACLs and the RADIUS client list cover all of them (see [NTP](#ntp)).

Configuration and verification (`show access-lists`, hit counters, test traffic) are in [Phase 4](#phase-4--security).

### Server addressing

Servers use **static IP addresses**, never DHCP:

- **Service reachability** – clients and network devices point to DNS, NTP and Syslog by IP; an address that changes breaks name resolution, time sync and logging.
- **Troubleshooting** – a known, fixed address for each service.
- **Security** – ACLs permit traffic to specific server addresses and ports; a changing address would break or weaken the policy.

| Server | IP address | Services |
|---|---|---|
| SRV-DNS | 192.168.30.4 | DNS |
| SRV-NTP | 192.168.30.5 | NTP |
| SRV-SYSLOG | 192.168.30.6 | Syslog |
| SRV-AAA | 192.168.30.7 | AAA (RADIUS) |
| SRV-TFTP | 192.168.30.8 | TFTP – configuration backups |
| SRV-SNMP | 192.168.30.9 | Network management station (SNMP manager, MIB Browser) |

Addresses .1–.3 are used by the gateway (HSRP) and DSW1/DSW2 in every HQ VLAN; DHCP pools exclude .1–.5 (see [Phase 3](#phase-3--ip-services)).

**Server hardening – one service per server.** Every Server-PT has only the service it exists for turned on; all other services (several are on by default in Packet Tracer, e.g. HTTP/HTTPS and FTP) are turned off. Each unused open service is attack surface. In particular, no server runs a DHCP service – a server answering DHCP in a user or server VLAN would be a rogue DHCP server able to hand out a false gateway or DNS (man-in-the-middle); DHCP snooping in phase 4 adds a second layer.

| Server | Service on |
|---|---|
| SRV-DNS | DNS |
| SRV-NTP | NTP |
| SRV-SYSLOG | Syslog |
| SRV-AAA | AAA |
| SRV-TFTP | TFTP |
| SRV-WEB | HTTP, HTTPS |
| SRV-MAIL | Email (SMTP, POP3) |
| SRV-SNMP | none – it is an SNMP client |
| PUBLIC-DNS | DNS |

## Visibility and monitoring

The network is built so that activity can be seen and investigated afterwards:

| Control | What it provides |
|---|---|
| **Syslog** (SRV-SYSLOG) | Central log of events from every device |
| **NTP** (SRV-NTP) | Synchronized time, so logs from different devices can be correlated |
| **AAA – RADIUS** (SRV-AAA) | Central authentication: who logged in to which device, and when |
| **ACL deny entries** | Denied traffic is dropped and counted (`show access-lists`); on real IOS `deny ... log` also sends it to Syslog – a basic detection signal |
| **DMZ logging** | DMZ servers log to SRV-SYSLOG through one narrow ACL rule; attempts from the DMZ toward the campus are denied |
| **SNMP** (SRV-SNMP) | Device health and interface counters |
| **TFTP backups** (SRV-TFTP) | Known-good configurations to restore and to compare against after a change |

## Project phases

| # | Phase | CCNA 200-301 domain | Status |
|---|---|---|---|
| 0 | Design: VLANs, IP addressing, topology | 1.0 Network Fundamentals | ✅ Done |
| 1 | L2 campus: VLANs, 802.1Q trunks, EtherChannel (LACP), Rapid PVST+, PortFast, BPDU Guard, Root Guard, CDP/LLDP | 2.0 Network Access | ✅ Done |
| 2 | Routing: inter-VLAN routing (SVI), HSRP, routed links, router-on-a-stick, OSPFv2 single area, static default route, floating static route | 3.0 IP Connectivity | ✅ Done |
| 3 | IP services: DHCP (server + relay), NAT/PAT, static PAT to the DMZ, NTP, DNS, Syslog, SNMP, TFTP configuration backup | 4.0 IP Services | ✅ Done |
| 4 | Security: SSH, AAA with RADIUS (local fallback), standard/extended ACLs (incl. DMZ and outside policy), port security, DHCP snooping, DAI | 5.0 Security Fundamentals | ✅ Done |

Phase 0 is the design part at the top of this README; each of the other phases has its own section below with the key configuration, verification output and notes.

---

## Phase 1 – L2 campus

I started with the switching layer because everything else sits on top of it: if a trunk or the spanning tree is wrong, routing and security problems later are impossible to read.

**Result:** VLANs exist only where they are needed, every trunk carries an explicit VLAN list with native VLAN 999 and no DTP, DSW1 and DSW2 are joined by a LACP EtherChannel, and Rapid PVST+ shares the load: DSW1 is root for VLAN 10, 40, 99 and 999, DSW2 for VLAN 20 and 30, so each access switch forwards on both uplinks.

### Configuration summary

| Area | Configuration | Devices |
|---|---|---|
| VTP | `vtp mode transparent` | all switches |
| VLANs | per the [VLANs per switch](#vlans-per-switch) table, names identical on every switch | all switches |
| Access ports | `switchport mode access`, access VLAN, `switchport nonegotiate` | ASW1, ASW2, SW-BRANCH |
| Unused ports | access VLAN 800 UNUSED, `switchport nonegotiate`, `shutdown` | all switches |
| EtherChannel | Gi1/0/3–4, `channel-group 1 mode active` (LACP) on both sides | DSW1, DSW2 |
| Trunks | `switchport mode trunk`, `native vlan 999`, explicit `allowed vlan` list, `switchport nonegotiate` – configured on Port-channel1, not on member ports | DSW, ASW, SW-BRANCH |
| STP mode | `spanning-tree mode rapid-pvst` | all switches |
| Root bridges | DSW1: `spanning-tree vlan 10,40,99,999 root primary`, `vlan 20,30 root secondary`; DSW2 the mirror image | DSW1, DSW2 |
| Edge ports | `spanning-tree portfast default`, `spanning-tree portfast bpduguard default`; on every used access port also `spanning-tree portfast` and `spanning-tree bpduguard enable` | all switches |
| Root Guard | `spanning-tree guard root` on downlinks to access switches (Gi1/0/5–6) | DSW1, DSW2 |
| Discovery | `lldp run`; CDP and LLDP disabled on all host-facing ports (`no cdp enable`, `no lldp transmit`, `no lldp receive`) | all switches |

**Trunk allowed lists**

| Trunk | Allowed VLANs | Native |
|---|---|---|
| DSW1 Po1 ↔ DSW2 Po1 | 10, 20, 30, 40, 99, 999 | 999 |
| DSW1/DSW2 Gi1/0/5 ↔ ASW1 Gi0/1–2 | 10, 20, 40, 99, 999 | 999 |
| DSW1/DSW2 Gi1/0/6 ↔ ASW2 Gi0/1–2 | 20, 30, 99, 999 | 999 |
| SW-BRANCH Gi0/1 ↔ R-BRANCH | 50, 199, 999 | 999 |

VLAN 800 is never allowed on a trunk, and VLAN 1 is not used anywhere.

**Design notes**

- **Root placement.** The VLANs are split between DSW1 (10, 40, 99) and DSW2 (20, 30) to balance load: every access switch has an uplink to both DSWs, so each uplink forwards some VLANs and stands by for the others.
- **Root macros.** `root primary` / `root secondary` set priority 24576 / 28672 once; the running configuration stores the number, not the macro. Priorities move in steps of 4096 because the lower 12 bits of the priority field carry the VLAN ID (extended system ID), e.g. 24576 + 20 = 24596 for VLAN 20.
- **PortFast with BPDU Guard.** PortFast alone is risky on a port where a switch could be connected; BPDU Guard puts such a port into err-disabled as soon as a BPDU arrives. The global defaults cover every access port, used or not, and never trunks.
- **Root Guard trade-off.** Downlinks to access switches must always stay designated, so a superior BPDU arriving from below puts the port into root-inconsistent state instead of moving the root. Trade-off: if Port-channel1 failed completely, root information for VLAN 20/30 would reach DSW1 only through the access switches and Root Guard would block those downlinks for these VLANs. Port-channel1 has two physical members, so both would have to fail.
- **CDP/LLDP.** Both protocols advertise hostname, platform, software version and management IP. They stay on between our own devices (troubleshooting, cabling checks) and are off toward hosts and, in phase 2, toward the ISP – a connected laptop could otherwise map the network without sending a single packet. LLDP is enabled alongside CDP because it is the vendor-neutral standard (IEEE 802.1AB).

### Verification

EtherChannel (DSW1):

```
DSW1#show etherchannel summary
Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------
1      Po1(SU)           LACP   Gig1/0/3(P) Gig1/0/4(P)
```

`SU` = Layer 2, in use; `(P)` = member bundled in the port-channel.

Trunks (DSW1):

```
DSW1#show interfaces trunk
Port        Mode         Encapsulation  Status        Native vlan
Po1         on           802.1q         trunking      999
Gig1/0/5    on           802.1q         trunking      999
Gig1/0/6    on           802.1q         trunking      999
Gig1/0/7    on           802.1q         trunking      999

Port        Vlans allowed on trunk
Po1         10,20,30,40,99,999
Gig1/0/5    10,20,99,999
Gig1/0/6    20,30,99,999
Gig1/0/7    40,99,999

Port        Vlans in spanning tree forwarding state and not pruned
Po1         10,20,30,40,99,999
Gig1/0/5    10,20,99,999
Gig1/0/6    20,30,99,999
Gig1/0/7    40,99,999
```

Root bridges and STP defaults:

```
DSW1#show spanning-tree summary
Switch is in rapid-pvst mode
Root bridge for: OFFICE GUEST MANAGEMENT-HQ NATIVE
Portfast Default             is enabled
PortFast BPDU Guard Default  is enabled

DSW2#show spanning-tree summary
Switch is in rapid-pvst mode
Root bridge for: IT SERVERS
Portfast Default             is enabled
PortFast BPDU Guard Default  is enabled

ASW1#show spanning-tree summary
Switch is in rapid-pvst mode
Root bridge for:
Portfast Default             is enabled
PortFast BPDU Guard Default  is enabled
```

An access switch is root for no VLAN – as intended.

Load sharing on ASW1 – the same switch forwards VLAN 10 on the uplink to DSW1 and VLAN 20 on the uplink to DSW2:

```
ASW1#show spanning-tree vlan 10
  Root ID    Priority    24586
             Address     000A.F375.319A        (DSW1)
Interface        Role Sts Cost      Prio.Nbr Type
Fa0/1            Desg FWD 19        128.1    P2p
Gi0/2            Altn BLK 4         128.26   P2p
Gi0/1            Root FWD 4         128.25   P2p

ASW1#show spanning-tree vlan 20
  Root ID    Priority    24596
             Address     0060.5C81.9019        (DSW2)
Interface        Role Sts Cost      Prio.Nbr Type
Fa0/2            Desg FWD 19        128.2    P2p
Gi0/2            Root FWD 4         128.26   P2p
Gi0/1            Altn BLK 4         128.25   P2p
```

Access ports and unused ports (ASW1):

```
ASW1#show vlan brief
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active
10   OFFICE                           active    Fa0/1
20   IT                               active    Fa0/2
40   GUEST                            active    Fa0/3
99   MANAGEMENT-HQ                    active
800  UNUSED                           active    Fa0/4, Fa0/5, Fa0/6, Fa0/7
                                                ... Fa0/24
999  NATIVE                           active
```

VLAN 1 holds no ports; trunk uplinks are not listed because they are no longer access ports.

Trunk and Root Guard on a distribution downlink, and the matching access-switch uplinks:

```
DSW1#show running-config
interface GigabitEthernet1/0/5
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,99,999
 switchport mode trunk
 switchport nonegotiate
 spanning-tree guard root

ASW1#show running-config
interface GigabitEthernet0/1
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,99,999
 switchport mode trunk
 switchport nonegotiate
interface GigabitEthernet0/2
 (identical)
```

LLDP sees only network devices – no hosts on access ports:

```
ASW1#show lldp neighbors
Device ID           Local Intf     Hold-time  Capability      Port ID
DSW2                Gig0/2         120        R               Gig1/0/5
DSW1                Gig0/1         120        R               Gig1/0/5
```

Branch switch – trunk to R-BRANCH configured; it stays down until the router subinterfaces are configured in phase 2:

```
SW-BRANCH#show interfaces gigabitEthernet 0/1 switchport
Administrative Mode: trunk
Operational Mode: down
Negotiation of Trunking: Off
Trunking Native Mode VLAN: 999 (NATIVE)
Trunking VLANs Enabled: 50,199,999

SW-BRANCH#show spanning-tree summary
Switch is in rapid-pvst mode
Root bridge for: BRANCH
Portfast Default             is enabled
PortFast BPDU Guard Default  is enabled
```

### Issues found during phase 1

| What was seen | Cause | Fix |
|---|---|---|
| `%CDP-4-NATIVE_VLAN_MISMATCH` and `%SPANTREE-2-BLOCK_PVID_LOCAL: Blocking Gi1/0/5 on VLAN0999` | The DSW end of a trunk was configured (native 999) while the ASW end still had native VLAN 1 | Configured the other end; STP unblocked the port by itself. Later trunks: both ends configured back to back |
| ASW2 was root bridge for VLAN 20, 30, 99 and 999; the EtherChannel between the DSWs was blocked for those VLANs | All switches had the default priority, so the lowest MAC address won – it belonged to an access switch | Root bridges set on DSW1/DSW2 per VLAN – the reason root placement is never left to chance |
| Uplinks to the access switches were up but not trunking | Both ends in DTP *dynamic auto* – neither side starts negotiation, so the link became an access link in VLAN 1 | Static trunks with `switchport nonegotiate` |
| DSW2 Gi1/0/6 stayed *Desg BLK* for VLAN 20 while ASW2 Gi0/2 on the other end was *Root FWD* | Stale STP state after several root changes in a row (both ends cannot hold those roles at once) | `shutdown` / `no shutdown` on the port |
| SW-BRANCH Gi0/1 was still *dynamic auto*, native VLAN 1, all VLANs allowed | Trunk configuration had been missed | Found by `show interfaces switchport`, before phase 2 – "configured" is not the same as "verified" |
| After VLAN 40 was added to the ASW1 uplinks (`switchport trunk allowed vlan add 40`), ASW1 forwarded VLAN 40 on **both** uplinks – a loop for guest traffic, and DHCP on the visitor port failed | Packet Tracer did not add the DSW downlinks to the running STP instance: `show spanning-tree vlan 40` on DSW1 and DSW2 listed only Po1, although `show interfaces trunk` showed VLAN 40 forwarding on Gi1/0/5. With no BPDUs for VLAN 40 on those links, ASW1 made Gi0/2 designated | `shutdown` / `no shutdown` on Gi1/0/5 of both DSWs – ASW1 Gi0/2 became *Altn BLK*. Since then, after a VLAN is added to a trunk, `show spanning-tree vlan` is checked on both ends |

Packet Tracer limits noted: no `show spanning-tree root`, `show spanning-tree inconsistentports` or `show running-config interface`; the counters in `show spanning-tree summary` are not reliable, so port states were always checked with `show spanning-tree vlan`.

## Phase 2 – Routing

In this phase the VLANs got their gateways and the two sites were connected. The main questions were redundancy – what happens when a switch or a WAN link fails – and how to keep the Internet exit in one place.

**Result:** every VLAN has a redundant HSRP gateway on DSW1/DSW2, the distribution switches, R-EDGE-HQ and R-BRANCH run OSPFv2 in area 0, R-EDGE-HQ sends all Internet traffic to the ISP and advertises the default route into OSPF, and the branch reaches HQ over the primary serial link with a floating static route over the backup link. A failover test lost one ping.

### Configuration summary

| Area | Configuration | Devices |
|---|---|---|
| Inter-VLAN routing | `ip routing`; SVI per VLAN (DSW1 .2, DSW2 .3) with `description GW-<VLAN name>` | DSW1, DSW2 |
| HSRP | `standby version 2`; group number = VLAN ID; virtual IP .1; `standby <grp> timers 1 3`; priority 110 on the primary, 100 on the secondary; `preempt` on both | DSW1, DSW2 |
| Routed links | `no switchport` on Gi1/0/1 – 10.0.0.10/30 (DSW1) and 10.0.0.14/30 (DSW2) to R-EDGE-HQ | DSW1, DSW2, R-EDGE-HQ |
| Private WAN | S0/3/0 primary 10.0.0.0/30, S0/3/1 backup 10.0.0.4/30; R-EDGE-HQ is DCE, `clock rate 64000`; HDLC (default) | R-EDGE-HQ, R-BRANCH |
| Router-on-a-stick | Gi0/0.50 (`encapsulation dot1Q 50`, 192.168.50.1/27), Gi0/0.199 (192.168.199.1/29), Gi0/0.999 (`encapsulation dot1Q 999 native`, no IP) | R-BRANCH |
| DMZ gateway | VLAN 100 created in `vlan database` (HWIC-4ESW), Fa0/2/0–1 access VLAN 100, `interface Vlan100` 192.168.100.1/28, unused Fa0/2/2–3 shut | R-EDGE-HQ |
| Switch management | SVI Vlan99 (ASW1 .4, ASW2 .5) / Vlan199 (SW-BRANCH .2) and `ip default-gateway` | ASW1, ASW2, SW-BRANCH |
| ISP | Gi0/0 203.0.113.1/30, Gi0/2 198.51.100.49/29 (PUBLIC-DNS), Loopback0 198.51.100.1/32 as a test "Internet server" (TEST-NET-2, RFC 5737) | ISP |
| Default route | `ip route 0.0.0.0 0.0.0.0 203.0.113.1` | R-EDGE-HQ |
| OSPFv2 | process 1, area 0; router IDs R-EDGE-HQ 1.1.1.1, R-BRANCH 2.2.2.2, DSW1 3.3.3.3, DSW2 4.4.4.4; exact `network` statements per subnet; `passive-interface default` + `no passive-interface` on transit links only; `ip ospf network point-to-point` on the Ethernet /30 links; `auto-cost reference-bandwidth 100000` on all four | DSW1, DSW2, R-EDGE-HQ, R-BRANCH |
| Default into OSPF | `default-information originate` | R-EDGE-HQ |
| Floating static routes | R-BRANCH: `ip route 0.0.0.0 0.0.0.0 10.0.0.5 115`; R-EDGE-HQ: `ip route 192.168.50.0 255.255.255.224 10.0.0.6 115`, `ip route 192.168.199.0 255.255.255.248 10.0.0.6 115` | R-EDGE-HQ, R-BRANCH |
| Discovery toward the ISP and DMZ | CDP and LLDP disabled on R-EDGE-HQ Gi0/0 and the DMZ ports | R-EDGE-HQ |

**Design notes**

- **HSRP version 2.** Version 1 supports only groups 0–255, and shares the all-routers multicast address 224.0.0.2. Version 2 uses its own address 224.0.0.102 and the virtual MAC 0000.0c9f.fXXX, where XXX is the group in hex (group 10 → 0000.0c9f.f00a). Both peers must run the same version, or both become active.
- **HSRP timers 1 s / 3 s.** The default 3 s / 10 s can leave hosts without a gateway for up to 10 s. Hold time is three times the hello, so one lost packet does not cause a failover. In production, `preempt delay` would also let a recovering switch wait for OSPF to converge before it takes the gateway back.
- **Routed ports to the edge router.** No STP on the link, a link failure takes the interface down immediately so OSPF reacts at once, and the L2 domain stays inside the campus.
- **No default route on R-BRANCH toward its ISP.** Central Internet breakout: the branch learns the default route from OSPF (`O*E2`), so NAT, ACLs and logging exist only at R-EDGE-HQ. `default-information originate` is used without `always`, so the default stops being advertised if R-EDGE-HQ loses its own route to the ISP.
- **Passive interfaces.** SVIs, the DMZ and branch subinterfaces are advertised but send no OSPF hellos – there is no neighbor there, and a host in a user VLAN cannot form a rogue OSPF adjacency. Links to the ISP and the backup serial link are not in OSPF at all.
- **Point-to-point OSPF on Ethernet /30 links.** The default broadcast network type runs a DR/BDR election (and waits ~40 s) on a link that only ever has two routers. Serial HDLC links are point-to-point by default.
- **Reference bandwidth 100000 Mb/s.** With the default 100 Mb/s, FastEthernet, GigabitEthernet and the 2 Gb/s EtherChannel all cost 1. With 100000: FastEthernet 1000, GigabitEthernet 100, EtherChannel 50, serial (1.544 Mb/s) 64766. The same value is set on every OSPF router.
- **Backup WAN as a floating static route.** Putting both serial links into OSPF with equal cost would load-balance (ECMP); the design wants primary and backup. The backup link stays out of OSPF and floating static routes with AD 115 (above OSPF's 110) appear only when the OSPF routes disappear. An OSPF cost on the backup link would be the other valid option. The next hop must be the router's address on the backup link (10.0.0.5 / 10.0.0.6) – a next hop on the primary link becomes unreachable when that link fails, and the route would never be installed. DSW1/DSW2 need no backup routes: they keep following the `O*E2` default to R-EDGE-HQ, which uses its floating routes.
- **Observation – return-path ECMP.** R-EDGE-HQ has two equal-cost OSPF routes to every HQ VLAN (via DSW1 and DSW2), while hosts send traffic to the HSRP active switch, so traffic can be asymmetric. It works because both DSWs have an SVI in every VLAN; a possible refinement is to align OSPF costs with the HSRP roles.

### Verification

HSRP – load shared between the two distribution switches:

```
DSW1#show standby brief
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Vl10        10   110 P Active   local           192.168.10.3    192.168.10.1
Vl20        20   100 P Standby  192.168.20.3    local           192.168.20.1
Vl30        30   100 P Standby  192.168.30.3    local           192.168.30.1
Vl40        40   110 P Active   local           192.168.40.3    192.168.40.1
Vl99        99   110 P Active   local           192.168.99.3    192.168.99.1

DSW2#show standby brief
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Vl10        10   100 P Standby  192.168.10.2    local           192.168.10.1
Vl20        20   110 P Active   local           192.168.20.2    192.168.20.1
Vl30        30   110 P Active   local           192.168.30.2    192.168.30.1
Vl40        40   100 P Standby  192.168.40.2    local           192.168.40.1
Vl99        99   100 P Standby  192.168.99.2    local           192.168.99.1
```

DSW2 took VLAN 20 and 30 over from DSW1 as soon as it was configured – preempt at work. Pinging the virtual IP of group 99 shows the same thing: from DSW1 (active, the VIP is local) `!!!!!`, from DSW2 (standby) `.!!!!` because of ARP.

OSPF neighbors – no DR/BDR on any link:

```
R-EDGE-HQ#show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
4.4.4.4           0   FULL/  -        00:00:32    10.0.0.14       GigabitEthernet0/2
2.2.2.2           0   FULL/  -        00:00:35    10.0.0.2        Serial0/3/0
3.3.3.3           0   FULL/  -        00:00:31    10.0.0.10       GigabitEthernet0/1
```

R-EDGE-HQ became an ASBR (`show ip protocols`: "It is an autonomous system boundary router") because it injects the default route.

Branch routing table – every HQ subnet and the default route learned over the primary WAN link; the backup subnet 10.0.0.4/30 is not in OSPF:

```
R-BRANCH#show ip route
Gateway of last resort is 10.0.0.1 to network 0.0.0.0
O       10.0.0.8/30 [110/64866] via 10.0.0.1, Serial0/3/0
O       10.0.0.12/30 [110/64866] via 10.0.0.1, Serial0/3/0
O       192.168.10.0/26 [110/65866] via 10.0.0.1, Serial0/3/0
O       192.168.20.0/27 [110/65866] via 10.0.0.1, Serial0/3/0
O       192.168.30.0/28 [110/65866] via 10.0.0.1, Serial0/3/0
O       192.168.40.0/26 [110/65866] via 10.0.0.1, Serial0/3/0
O       192.168.99.0/28 [110/65866] via 10.0.0.1, Serial0/3/0
O       192.168.100.0/28 [110/65766] via 10.0.0.1, Serial0/3/0
O*E2 0.0.0.0/0 [110/1] via 10.0.0.1, Serial0/3/0
```

Cost check with reference bandwidth 100000: serial 64766 + GigabitEthernet 100 = 64866; + SVI 1000 = 65866. (Packet Tracer gives an SVI a bandwidth of 100 Mb/s; a real 3650 uses 1 Gb/s.) The E2 default keeps metric 1 everywhere because E2 routes do not add the internal cost.

End to end – branch PC to the VLAN 10 gateway in HQ (TTL 253 = 255 minus R-EDGE-HQ and R-BRANCH):

```
C:\>ping 192.168.10.2
Reply from 192.168.10.2: bytes=32 time=18ms TTL=253
Reply from 192.168.10.2: bytes=32 time<1ms TTL=253
Reply from 192.168.10.2: bytes=32 time=15ms TTL=253
Reply from 192.168.10.2: bytes=32 time=9ms TTL=253
```

**Failover test** – continuous ping from PC-BRANCH1 to 192.168.10.2, then `shutdown` on R-EDGE-HQ S0/3/0:

```
Reply from 192.168.10.2: bytes=32 time=13ms TTL=253
Request timed out.
Reply from 192.168.10.2: bytes=32 time=6ms TTL=253
```

One packet lost. R-BRANCH log and routing table during the outage:

```
%LINK-3-UPDOWN: Interface Serial0/3/0, changed state to down
%LINEPROTO-5-UPDOWN: Line protocol on Interface Serial0/3/0, changed state to down
%OSPF-5-ADJCHG: Process 1, Nbr 1.1.1.1 on Serial0/3/0 from FULL to DOWN, Neighbor Down: Interface down or detached

R-BRANCH#show ip route
Gateway of last resort is 10.0.0.5 to network 0.0.0.0
S*   0.0.0.0/0 [115/0] via 10.0.0.5

R-EDGE-HQ#show ip route static
S       192.168.50.0 [115/0] via 10.0.0.6
S       192.168.199.0 [115/0] via 10.0.0.6
S*   0.0.0.0/0 [1/0] via 203.0.113.1
```

The neighbor went down at once ("Interface down or detached"), without waiting for the 40 s dead interval, which is why only one packet was lost. After `no shutdown` the OSPF routes returned over S0/3/0 and the floating routes left the table.

### Issues found during phase 2

| What was seen | Cause | Fix |
|---|---|---|
| `standby` command "not available" | Typed in global configuration mode | HSRP is configured on the SVI (`interface vlan X`) |
| `vlan 100` not accepted on R-EDGE-HQ | The HWIC-4ESW switch module uses the legacy VLAN database | `vlan database` in privileged EXEC mode; changes are applied on `exit` |
| First floating default route on R-BRANCH used next hop 10.0.0.1 | That address is on the primary link, unreachable exactly when the backup is needed | Next hop 10.0.0.5 (R-EDGE-HQ on the backup link) |
| Floating route to the branch LAN with mask /28 | Wrong mask (VLAN 50 is /27) – hosts .16–.30 would have no backup path, and it would only show during an outage | Corrected to 255.255.255.224; wrong routes removed with `no ip route` |
| Wildcard masks written as block size (0.0.0.64) | Wildcard = block size − 1 (= 255 − mask octet) | 0.0.0.63 / .31 / .15 / .7 / .3 |

## Phase 3 – IP services

Phase 3 added the services every network needs and a SOC depends on: addresses, name resolution, NAT, correct time, central logs, monitoring and backups.

**Result:** central DHCP with relay and a local branch pool, PAT for least-privilege sources, static PAT publishing the DMZ, split DNS, UTC time from one NTP source, central Syslog, read-only SNMP from one management station and TFTP backups of every device.

### DHCP

**Result:** HQ clients get their address from a central IOS DHCP server on R-EDGE-HQ through relays on both distribution switches; the branch has its own local pool on R-BRANCH.

| Area | Configuration | Devices |
|---|---|---|
| DHCP server address | `interface Loopback10` 10.10.10.10/32, advertised with `network 10.10.10.10 0.0.0.0 area 0` (stays passive) | R-EDGE-HQ |
| Excluded addresses | `ip dhcp excluded-address` (global mode, configured before the pools): .1–.5 in VLAN 10, 20, 40, 50 | R-EDGE-HQ, R-BRANCH |
| Pools | OFFICE-POOL, IT-POOL, GUEST-POOL (`network`, `default-router`, `dns-server`) | R-EDGE-HQ |
| Branch pool | BRANCH-POOL | R-BRANCH |
| Relay | `ip helper-address 10.10.10.10` on SVI 10, 20, 40 on **both** DSW1 and DSW2 (6 interfaces) | DSW1, DSW2 |

| Pool | Network | Excluded | Leased range | default-router | dns-server |
|---|---|---|---|---|---|
| OFFICE-POOL | 192.168.10.0/26 | .1–.5 | .6–.62 | 192.168.10.1 | 192.168.30.4 |
| IT-POOL | 192.168.20.0/27 | .1–.5 | .6–.30 | 192.168.20.1 | 192.168.30.4 |
| GUEST-POOL | 192.168.40.0/26 | .1–.5 | .6–.62 | 192.168.40.1 | 198.51.100.53 (PUBLIC-DNS) |
| BRANCH-POOL | 192.168.50.0/27 | .1–.5 | .6–.30 | 192.168.50.1 | 192.168.30.4 |

**Design notes**

- **Why relay is needed.** DHCPDISCOVER is sent from 0.0.0.0 to 255.255.255.255 / ffff.ffff.ffff. A broadcast does not cross an L3 interface, so the broadcast domain of VLAN 10 ends at its SVI. `ip helper-address` on the SVI – the first L3 interface the broadcast reaches – turns it into a unicast to the server. A helper is configured where clients are, never on the server.
- **One central server on R-EDGE-HQ, not pools on the DSWs.** Two DSWs with the same pool would both answer the same DISCOVER and lease addresses independently from the same range – duplicate IP addresses. One server is one source of truth.
- **Relay on both DSWs.** Both SVIs in a VLAN receive the client broadcast, independent of the HSRP state. With a helper only on DSW1, DHCP would stop when DSW1 fails. With both, the server receives two copies of each DISCOVER and sends two OFFERs from the same pool; the client takes the first and names the chosen server in its REQUEST. No timer tuning is needed.
- **Loopback as the helper target.** The physical addresses 10.0.0.9 and 10.0.0.13 go down with their links – when Gi0/1 fails, 10.0.0.9 disappears and is unreachable even through DSW2. Loopback10 stays up while the router runs and is reachable over either link via OSPF. The alternative (two helpers per SVI, one per link) works but ties the relay to the physical topology. 10.10.10.10 is private (RFC 1918) and outside the transit range; 1.1.1.1 was avoided because it is a real public address (Cloudflare DNS).
- **Exclusions.** .1 (HSRP VIP), .2/.3 (DSW1/DSW2) plus .4–.5 reserved for future static devices (printers, cameras).
- **Gateway = HSRP virtual IP .1.** If DSW1 fails, DSW2 takes over the VIP and its virtual MAC; the client's ARP entry and gateway stay valid. A client given .2 would lose its gateway with DSW1.
- **No DHCP in the management VLAN.** Network devices in VLAN 99 and 199 have static addresses, so there is no pool and no relay there. A device plugged into a management port gets no address automatically, and MGMT-IN needs no DHCP exception.
- **Guests use a public DNS server.** Giving guests the internal DNS (192.168.30.4) would need an exception in GUEST-IN (UDP 53 into the server VLAN) and expose internal names and the internal DNS server to untrusted devices. Guests get PUBLIC-DNS on the Internet side (198.51.100.53, record `www.isp.example` → 198.51.100.1, a reserved domain per RFC 6761), so GUEST-IN has no internal exceptions. It works only after NAT.
- **PUBLIC-DNS addressing.** 198.51.100.0/24 on ISP Gi0/2 would overlap with ISP Loopback0 198.51.100.1/32, so the smallest block containing .53 is used: 198.51.100.48/29 (ISP .49, server .53, broadcast .55). R-EDGE-HQ needs no new route – the default route covers it.
- **Local pool at the branch.** With both WAN links down, a central pool would leave new branch clients without an address. With a local pool the branch LAN keeps working. No helper is needed on R-BRANCH: the server is the router itself and Gi0/0.50 receives the broadcast directly.
- **Branch DNS in HQ.** The branch has no Internet breakout of its own; without the WAN it reaches nothing outside VLAN 50, so a local DNS server would have nothing to resolve. A local DNS would make sense only with a local Internet exit or local servers.

**Verification**

```
R-EDGE-HQ#show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.10.6     00D0.D3E3.CAA1           --                     Automatic
192.168.20.6     0090.2BBE.E22B           --                     Automatic
```

PC-OFFICE1 got 192.168.10.6/26 and PC-IT1 192.168.20.6/27 – the first free address after the exclusions, because IOS leases from the lowest free address.

```
DSW1#show ip interface vlan 10
Vlan10 is up, line protocol is up
  Internet address is 192.168.10.2/26
  Helper address is 10.10.10.10
```

Route to the DHCP server from DSW1 – cost 112 = GigabitEthernet 100 + loopback 12 (100000 / 8000 Mb/s = 12.5, truncated), and the relay's source (the SVI address) is reachable on the way back:

```
DSW1#show ip route ospf
O       10.10.10.10 [110/112] via 10.0.0.9, 00:01:57, GigabitEthernet1/0/1

DSW1#ping 10.10.10.10 source vlan 10
Packet sent with a source address of 192.168.10.2
!!!!!
```

Branch – local pool and the HQ DNS server reachable over the WAN (TTL 125 = 128 − 3 hops):

```
R-BRANCH#show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
192.168.50.6     00E0.8FCC.269A           --                     Automatic

C:\>ping 192.168.30.4
Reply from 192.168.30.4: bytes=32 time=1ms TTL=125
```

**Issues found during DHCP**

| What was seen | Cause | Fix |
|---|---|---|
| `show ip dhcp pool` shows "Excluded addresses: 1" for a range of 5 | Packet Tracer counts excluded-address entries, not addresses | Verified with `show running-config \| include excluded` |
| Pool first created as OFFICE_POOL | Naming inconsistent with the rest of the design (hyphens) | `no ip dhcp pool OFFICE_POOL`, recreated as OFFICE-POOL |
| `show ip dhcp binding` shows no lease expiration | Packet Tracer limitation; IOS default lease is 1 day | – |

### NAT/PAT

**Before NAT** – PC-OFFICE1 (192.168.10.6) → 198.51.100.1 timed out. The request reached the ISP, but the ISP has no route back to a private address:

```
ISP#debug ip icmp
ICMP: echo reply sent, src 198.51.100.1, dst 192.168.10.6

ISP#show ip route
Gateway of last resort is not set

     198.51.100.0/24 is variably subnetted, 3 subnets, 2 masks
C       198.51.100.1/32 is directly connected, Loopback0
C       198.51.100.48/29 is directly connected, GigabitEthernet0/2
L       198.51.100.49/32 is directly connected, GigabitEthernet0/2
     203.0.113.0/24 is variably subnetted, 2 subnets, 2 masks
C       203.0.113.0/30 is directly connected, GigabitEthernet0/0
L       203.0.113.1/32 is directly connected, GigabitEthernet0/0
```

(Routing table captured again in the final audit – the ISP knows only its own networks.)

Adding a route for 192.168.10.0 on the ISP is not a fix: RFC 1918 ranges are used by millions of networks and are filtered by real providers. The edge router must replace the private source address with its public one.

| Area | Configuration | Devices |
|---|---|---|
| NAT roles | `ip nat outside` on Gi0/0; `ip nat inside` on Gi0/1, Gi0/2, S0/3/0, S0/3/1, Vlan100 | R-EDGE-HQ |
| Source list | `ip access-list standard NAT-INSIDE`: 192.168.10.0 0.0.0.63, 192.168.20.0 0.0.0.31, 192.168.40.0 0.0.0.63, 192.168.50.0 0.0.0.31, host 192.168.30.4, host 192.168.30.5, host 192.168.100.5 | R-EDGE-HQ |
| PAT | `ip nat inside source list NAT-INSIDE interface g0/0 overload` | R-EDGE-HQ |

**Design notes**

- **Both serial links are inside.** Branch traffic reaches the Internet through HQ; in a failover it arrives on S0/3/1, which must also be inside or the branch loses the Internet while the WAN still works.
- **Vlan100 is inside** – the DMZ has private addresses and is published through static PAT. Loopback10 has no NAT role.
- **`interface g0/0` instead of a fixed address** – NAT always uses the interface's current address, so it keeps working if the provider assigns a new one.
- **`overload` (PAT)** – one public address for all hosts; each session gets a unique source port (ICMP: identifier). Without it, dynamic NAT would be 1:1 and only one host at a time could use the single public address.
- **NAT-INSIDE is never applied with `ip access-group`.** It only selects what is translated; applied to an interface it would filter everything else, OSPF included. Its implicit deny means "do not translate", so no `deny any log` is added – it would log every OSPF and management packet.

**Verification**

```
R-EDGE-HQ#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 203.0.113.2:13    192.168.10.6:13    198.51.100.1:13    198.51.100.1:13
icmp 203.0.113.2:14    192.168.10.6:14    198.51.100.1:14    198.51.100.1:14

R-EDGE-HQ#show ip nat statistics
Total translations: 8 (0 static, 8 dynamic, 8 extended)
Outside Interfaces: GigabitEthernet0/0
Inside Interfaces: GigabitEthernet0/1 , GigabitEthernet0/2 , Serial0/3/0 , Serial0/3/1 , Vlan100
Hits: 8  Misses: 8
```

PAT port reassignment – SRV-DNS and SRV-NTP sent ICMP with the same identifiers 1–4; the second host got new global identifiers from 1024:

```
icmp 203.0.113.2:1024  192.168.30.4:1     198.51.100.1:1     198.51.100.1:1024
icmp 203.0.113.2:1028  192.168.30.5:1     198.51.100.1:1     198.51.100.1:1028
```

Central breakout – the branch PC is translated at R-EDGE-HQ, not at R-BRANCH:

```
icmp 203.0.113.2:5     192.168.50.6:5     198.51.100.1:5     198.51.100.1:5
```

Least privilege – tests to 198.51.100.1:

| Source | In NAT-INSIDE | Result |
|---|---|---|
| PC-OFFICE1 (VLAN 10) | yes | ✅ reply |
| PC-BRANCH1 (VLAN 50) | yes | ✅ reply |
| SRV-DNS .4, SRV-NTP .5 | yes (host) | ✅ reply |
| SRV-SYSLOG .6 | no | ❌ timeout, no translation |
| DSW1 source VLAN 99 | no | ❌ timeout, no translation |

### Static PAT to the DMZ

| Public (inside global) | → | Server (inside local) |
|---|---|---|
| 203.0.113.2 TCP 80 | → | SRV-WEB 192.168.100.4 TCP 80 |
| 203.0.113.2 TCP 443 | → | SRV-WEB 192.168.100.4 TCP 443 |
| 203.0.113.2 TCP 25 | → | SRV-MAIL 192.168.100.5 TCP 25 |

Configured as `ip nat inside source static tcp 192.168.100.4 80 203.0.113.2 80` (order: inside local address and port, then inside global address and port). One entry per published port.

- **Why static.** Dynamic PAT entries exist only after an inside host opens a session. A new connection from the Internet to 203.0.113.2:80 has no entry, so the router treats it as traffic for itself. A static entry is a permanent rule that exists without any traffic, and it also translates the server's replies.
- **Inside and public port may differ** (e.g. internal 8080 published as 80); here both are standard.
- **Fixed address instead of `interface g0/0`.** Packet Tracer rejects the `interface` keyword in static NAT. Published services need a stable public address anyway, because DNS records point to it.
- SRV-WEB is not in NAT-INSIDE, so it cannot open connections to the Internet (a ping from it times out) – the static entries translate only replies on TCP 80/443.

**Verification** – PUBLIC-DNS on the Internet side acts as an outside client (web browser to `http://203.0.113.2` and `https://203.0.113.2`):

```
R-EDGE-HQ#debug ip nat
NAT: s=198.51.100.53, d=203.0.113.2->192.168.100.4 [32]
NAT*: s=192.168.100.4->203.0.113.2, d=198.51.100.53 [9]

R-EDGE-HQ#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
tcp 203.0.113.2:25     192.168.100.5:25   ---                ---
tcp 203.0.113.2:443    192.168.100.4:443  ---                ---
tcp 203.0.113.2:443    192.168.100.4:443  198.51.100.53:1028 198.51.100.53:1028
tcp 203.0.113.2:80     192.168.100.4:80   ---                ---
tcp 203.0.113.2:80     192.168.100.4:80   198.51.100.53:1027 198.51.100.53:1027
```

The static entries are present before any traffic (outside columns `---`); each connection adds a session line with the outside client's address.

Negative test – `http://203.0.113.2:110` (POP3 is not published): "server reset connection". There is no static entry for TCP 110, so the packet is for R-EDGE-HQ itself; the router has no service on that port and answers with a TCP RST. Nothing reaches SRV-MAIL. After OUTSIDE-IN is applied (phase 4) the packet is dropped silently, so the outside client gets no answer at all.

**Issues found during NAT**

| What was seen | Cause | Fix |
|---|---|---|
| `ip nat inside source static tcp ... interface g0/0 80` rejected (`^` under `interface`) | Packet Tracer does not support the `interface` option for static NAT | Public address 203.0.113.2 written directly |
| First browser test from PUBLIC-DNS timed out; `debug ip nat` then showed translations in both directions | First attempt in PT (ARP and TCP not yet established) | Repeated – page loaded |

### DNS

**Split DNS** – the same name resolves to a different address depending on who asks. Domain `enterprise.example` (reserved TLD, RFC 6761 – it never resolves on the real Internet).

| Name | SRV-DNS 192.168.30.4 (internal view) | PUBLIC-DNS 198.51.100.53 (external view) |
|---|---|---|
| www.enterprise.example | 192.168.100.4 | 203.0.113.2 |
| mail.enterprise.example | 192.168.100.5 | 203.0.113.2 |
| www.isp.example | – | 198.51.100.1 |

- **Internal clients get the DMZ address.** With the public address, the packet would enter R-EDGE-HQ on an inside interface addressed to the router itself; static NAT only translates traffic arriving from the outside, so the client would get a TCP reset. That would need hairpin NAT (NAT Virtual Interface), which Packet Tracer does not support. The internal address goes straight to the DMZ without NAT.
- **One public address, two servers** – both names point to 203.0.113.2 externally; static PAT separates them by port (80/443 → WEB, 25 → MAIL).
- **Known limitation – guests.** Guests use PUBLIC-DNS and receive 203.0.113.2, but they are inside as well, so the same hairpin problem applies: guests cannot open the company website through its public address. Giving them the internal DNS would break GUEST-IN isolation. In production the guest network would have its own Internet exit (or the guest SSID would be terminated outside the firewall), so guests would reach the site from the outside like any Internet user.

**DNS on network devices** – R-EDGE-HQ, R-BRANCH, DSW1, DSW2, ASW1, ASW2, SW-BRANCH:

| Command | Used | Reason |
|---|---|---|
| `ip domain-name enterprise.example` | ✅ | Needed for SSH: `crypto key generate rsa` names the key pair hostname.domain (phase 4) |
| `ip name-server 192.168.30.4` | ❌ | Devices address NTP, Syslog, AAA and TFTP by IP. A name server would add a DNS exception to MGMT-IN, reverse lookups in `traceroute`, and a dependency on SRV-DNS – for convenience only |
| `no ip domain-lookup` | ✅ | Lookup is on by default. Without a name server, a mistyped command (`shwo`) is treated as a host name for telnet, broadcast as a DNS query to 255.255.255.255 and blocks the console until timeout |

(`ip domain-name` / `ip domain-lookup` is the classic syntax used in Packet Tracer and on the CCNA exam; IOS-XE writes them as `ip domain name` / `ip domain lookup`.)

```
R-EDGE-HQ#show running-config | include domain
no ip domain-lookup
ip domain-name enterprise.example
```

**Verification**

```
C:\>nslookup www.enterprise.example
Server: [192.168.30.4]
Address:  192.168.30.4

Non-authoritative answer:
Name:   www.enterprise.example
Address:   192.168.100.4
```

| Test | Path | Result |
|---|---|---|
| PC-OFFICE1 browser → `http://www.enterprise.example` | internal DNS → 192.168.100.4, directly to the DMZ | ✅ |
| PUBLIC-DNS browser → `http://www.enterprise.example` | external DNS → 203.0.113.2, static PAT → 192.168.100.4 | ✅ |

("Non-authoritative answer" is a Packet Tracer quirk – SRV-DNS holds the zone.)

**Issues found during DNS**

| What was seen | Cause | Fix |
|---|---|---|
| Records first created as `www.enterprise.example.com` | Inconsistent with the chosen domain | Records recreated as `enterprise.example` on both DNS servers |
| PUBLIC-DNS browser could not open `www.enterprise.example` (IP address worked) | The server's own DNS Server field was empty – the browser had no resolver to ask | DNS Server set to 198.51.100.53 (itself) |

### NTP

**Result:** all seven network devices synchronize to SRV-NTP (192.168.30.5) and keep time in **UTC**.

| Area | Configuration | Devices |
|---|---|---|
| NTP server | Server-PT NTP service on, date and time set in UTC | SRV-NTP |
| NTP client | `ntp server 192.168.30.5` | R-EDGE-HQ, R-BRANCH, DSW1, DSW2, ASW1, ASW2, SW-BRANCH |
| Time zone | none – default UTC (`clock timezone` not configured) | all |

**Design notes**

- **Why NTP matters for a SOC.** Without synchronized time every device has its own clock (Packet Tracer starts in 1993, real devices reset after a reload), and Syslog events from different devices cannot be put on one timeline – it is impossible to tell whether a login on R-EDGE-HQ happened before or after an ACL deny on DSW1. AAA records and certificate validity depend on correct time as well.
- **UTC, not local time.** All sites (the branch could be in another country, the SOC in a third) share one time axis, and there is no daylight-saving jump – when clocks go back, local time repeats an hour and logs from that hour are ambiguous. A SIEM shows times in the analyst's zone anyway.
- **Stratum.** SRV-NTP uses its own clock (reference 127.127.1.1) and is stratum 1; clients are stratum 2. In production the source would be GPS or an external stratum-1/2 server – the reason SRV-NTP is allowed UDP 123 to the Internet.
- **Protect the time source.** NTP spreads whatever time the server has; it does not check whether that time is correct. Whoever controls the NTP server controls the timestamps in every log – only network devices and the DMZ servers may reach it on UDP 123 (segment ACLs in phase 4), and NTP authentication is a possible extension.
- **Source address (Packet Tracer limitation).** The design intent was a fixed source per device (`ntp source`: Loopback10 on R-EDGE-HQ, VLAN 99/199 on the others) so that ACLs can permit exactly one host per device. Packet Tracer does not support `ntp source`, so requests leave from the egress interface:

| Device | Egress toward 192.168.30.5 | Source address |
|---|---|---|
| DSW1 / DSW2 | Vlan30 (directly connected) | 192.168.30.2 / .3 |
| ASW1 / ASW2 | Vlan99 (only IP address) | 192.168.99.4 / .5 |
| R-EDGE-HQ | Gi0/1 or Gi0/2 (ECMP) | 10.0.0.9 or 10.0.0.13 |
| R-BRANCH | S0/3/0 (S0/3/1 in failover) | 10.0.0.2 (10.0.0.6) |
| SW-BRANCH | Vlan199 (only IP address) | 192.168.199.2 |

SERVERS-IN (phase 4) has to cover these addresses.

**Verification**

```
DSW1#show ntp status
Clock is synchronized, stratum 2, reference is 192.168.30.5

DSW1#show ntp associations
address         ref clock       st   when     poll    reach  delay          offset            disp
*~192.168.30.5  127.127.1.1     1    1        16      77     0.00           -40.00            0.12
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured
```

`*` – selected as the time source; `~` – configured; `reach 77` (octal) = 111111 binary, the last six polls succeeded.

**Issues found during NTP**

| What was seen | Cause | Fix |
|---|---|---|
| `ntp source` not available (`ntp ?` lists only authenticate, authentication-key, master, server, trusted-key, update-calendar) | Packet Tracer limitation | Documented; source addresses listed above |
| Devices synchronized to Dec 3 instead of Dec 7 | Wrong date set on SRV-NTP – clients copy whatever the server says | Date corrected on SRV-NTP |
| Clients did not take the corrected date immediately | Poll interval, and a 4-day step is far beyond normal correction (real ntpd refuses steps over 1000 s – the panic threshold – as protection against a false server) | Fast Forward Time / `no ntp server` + `ntp server` to restart the association |

### Syslog

**Result:** all seven network devices send their logs to SRV-SYSLOG (192.168.30.6, UDP 514) with date and time in UTC.

| Area | Configuration | Devices |
|---|---|---|
| Syslog server | `logging host 192.168.30.6` | R-EDGE-HQ, R-BRANCH, DSW1, DSW2, ASW1, ASW2, SW-BRANCH |
| Severity | `logging trap` → level informational (0–6) | all seven |
| Timestamps | `service timestamps log datetime msec` | all seven |
| Privilege logging | `logging userinfo` – logs every change of privilege level | R-EDGE-HQ, R-BRANCH, DSW1, DSW2 (not available on the 2960 in Packet Tracer) |
| Server | Syslog service on, everything else off | SRV-SYSLOG |

Severity levels (IOS keywords):

| Level | Name | Example |
|---|---|---|
| 0 | emergencies | system unusable |
| 1 | alerts | immediate action needed |
| 2 | critical | critical condition |
| 3 | errors | `%LINK-3-UPDOWN` |
| 4 | warnings | |
| 5 | notifications | `%LINEPROTO-5-UPDOWN`, `%SYS-5-CONFIG_I`, `%OSPF-5-ADJCHG` |
| 6 | informational | `%SEC-6-IPACCESSLOGP` – ACL `deny ... log` hits |
| 7 | debugging | `debug` output |

**Design notes**

- **Trap level informational (6).** `logging trap` sends the chosen level and everything more severe. ACL deny entries are level 6, so anything above 6 would drop the basic detection signal of phase 4. Level 7 (debugging) never goes to the server – debug output can reach thousands of messages per second, loading the device CPU and burying real events. Debug stays local and temporary (it is visible in the local buffer, not on the server). Packet Tracer offers only `logging trap debugging` as an explicit level; plain `logging trap` sets the IOS default, informational, verified with `show logging` (`Trap logging: level informational`).
- **`datetime msec` only after NTP.** The timestamp comes from the device clock; before NTP it would have been precise but wrong (PT starts in 1993) – worse than uptime, because it looks credible. A leading `*` in a timestamp marks a clock that is not synchronized.
- **Configuration changes leave a trace off the device.** `%SYS-5-CONFIG_I: Configured from console by console` reaches the server for every change; an attacker cannot remove it with `clear logging`. After AAA and SSH (phase 4) the message names the user and source IP – Syslog and AAA work together.
- **`logging userinfo`** records entries into privileged EXEC – a privilege-escalation signal for the SOC.
- **Source address (Packet Tracer limitation).** `logging source-interface` is not available in Packet Tracer (`logging ?` lists only host, buffered, console, on, trap, userinfo), so the source is the egress interface – the same addresses as for NTP. R-EDGE-HQ shows why a fixed source matters: with ECMP its logs arrived from 10.0.0.13 and can arrive from 10.0.0.9 next time, so one device would look like two in a SIEM. Design intent: `logging source-interface Loopback10` on R-EDGE-HQ and the management interface on the others.

**Verification**

```
R-EDGE-HQ#show logging
    Trap logging: level informational, 29 message lines logged
        Logging to 192.168.30.6  (udp port 514,  audit disabled,
             authentication disabled, encryption disabled, link up),
```

SRV-SYSLOG received messages from all seven devices (time shown in US format, MM.DD.YYYY = 7 December, 08:43 PM = 20:43 UTC):

| Source address | Device |
|---|---|
| 10.0.0.13 | R-EDGE-HQ (Gi0/2, chosen by ECMP) |
| 192.168.30.2 / 192.168.30.3 | DSW1 / DSW2 (Vlan30) |
| 192.168.99.4 / 192.168.99.5 | ASW1 / ASW2 |
| 10.0.0.2 | R-BRANCH (S0/3/0) |
| 192.168.199.2 | SW-BRANCH |

```
%SYS-5-CONFIG_I: Configured from console by console    192.168.30.2    12.07.2026 08:51:01.685 PM
```

Privilege changes on R-EDGE-HQ (`disable`, then `enable`):

```
10.0.0.9   %SYS-5-PRIV_AUTH_PASS: Privilege level set to 1 by unknown ...
10.0.0.9   %SYS-5-PRIV_AUTH_PASS: Privilege level set to 15 by unknown ...
```

"by unknown" – there are no user accounts yet; after AAA (phase 4) the message names the user. The same router sent earlier messages from 10.0.0.13 and these from 10.0.0.9 – the ECMP source change described above, seen live.

(Packet Tracer's Syslog view shows the time the server received the message, not the device's own timestamp; a real server such as rsyslog would keep both.)

**Issues found during Syslog**

| What was seen | Cause | Fix |
|---|---|---|
| `logging trap ?` offers only `debugging` | Packet Tracer limitation | Plain `logging trap` (sets the default, informational), verified in `show logging` |
| `logging source-interface` not available | Packet Tracer limitation | Documented; egress-interface addresses listed above |
| Older buffer messages without date or with uptime only | Generated before `service timestamps log datetime msec` | – |
| Every message shown twice in `show logging` | Packet Tracer display quirk | – |
| `logging userinfo` rejected on ASW1, ASW2, SW-BRANCH | Not supported by the Packet Tracer 2960 image | Configured on routers and DSWs only |

### SNMP

**Result:** SRV-SNMP (192.168.30.9) reads the state of all seven network devices with read-only SNMP.

| Area | Configuration | Devices |
|---|---|---|
| Network management station | SRV-SNMP – Server-PT, 192.168.30.9/28, gateway .1, ASW2 Fa0/7; all server services off; MIB Browser as the SNMP client | SRV-SNMP |
| Switch port | `switchport mode access`, `switchport access vlan 30`, `switchport nonegotiate`, `description SRV-SNMP`, `no cdp enable`, `no lldp transmit`, `no lldp receive`, `spanning-tree portfast`, `spanning-tree bpduguard enable`, `no shutdown` | ASW2 Fa0/7 |
| SNMP agent | `snmp-server community <community> RO` | R-EDGE-HQ, R-BRANCH, DSW1, DSW2, ASW1, ASW2, SW-BRANCH |

The real community string is not published in this repository – a public repo must not contain credentials; it is written as `<community>`, as passwords and keys will be later.

**Design notes**

| Version | Authentication | Encryption |
|---|---|---|
| v1, v2c | community string in **clear text** (the "c" means community-based) | none |
| v3 | user + HMAC (SHA) | AES |

- **Design: SNMPv3 authPriv.** v2c has no real authentication – anyone capturing one packet (e.g. with Wireshark) has the community. v3 adds users, integrity and encryption; authPriv is the only level fit for production. Intended configuration on real IOS:
  ```
  snmp-server group NMS-GROUP v3 priv access <acl>
  snmp-server user nms NMS-GROUP v3 auth sha <password> priv aes 128 <password>
  ```
- **Packet Tracer implementation: v2c, read-only, non-default community.** PT offers only `snmp-server community` (no `user` / `group`), so v3 is not possible. RO only – RW allows SET: shutting interfaces with one packet, copying the configuration to an attacker's TFTP server (CISCO-CONFIG-COPY-MIB) or loading a new one. Changes are made over SSH with AAA, never over SNMP. `public`/`private` are the first strings any scanner tries.
- **A dedicated server, not an IT workstation.** A workstation reads email and browses the web – the most common entry point for an attacker. A compromised workstation with SNMP rights would give a full map of the network without a single scan. The NMS needs a fixed address so that ACLs can name it; DHCP addresses change.
- **What SNMP reveals.** One Get of sysDescr returns the exact model and IOS version – enough to look up known vulnerabilities. That is why SNMP access is limited to one source.
- **Defense in depth (Packet Tracer limitation).** Real IOS binds a standard ACL to the community (`snmp-server community <community> RO <acl>`). Packet Tracer accepts no ACL there (named or numbered), so the community answers any address that knows it. The restriction moves into the network: the phase 4 ACLs permit UDP 161 to network devices only from 192.168.30.9.

**Verification** – MIB Browser on SRV-SNMP, v2c, Get on ASW1 (192.168.99.4):

| OID | Value |
|---|---|
| .1.3.6.1.2.1.1.1.0 (iso.org.dod.internet.mgmt.mib-2.system.sysDescr.0) | Cisco IOS Software, C2960 Software (C2960-LANBASEK…) |

`.0` is the instance of a scalar object. The same Get from PC-IT1 (VLAN 20) with the same community **also succeeds** – proof that without an ACL anyone who knows the community can read the devices. This is the "before" state for the phase 4 ACLs.

**Issues found during SNMP**

| What was seen | Cause | Fix |
|---|---|---|
| `snmp-server community <community> RO SNMP-NMS` rejected; `RO ?` offers only `<cr>` | Packet Tracer does not support an ACL on the community | Unused ACL removed; restriction moved to the phase 4 ACLs |
| No `snmp-server user` / `group` | Packet Tracer supports only v1/v2c | v2c RO; v3 documented as the design |
| MIB Browser: "Cannot perform SNMP query for invalid OID" | OID typed by hand without the `.0` instance | OID selected from the MIB tree |
| First Get from PC-IT1 returned nothing | MIB Browser still on its default community `public` | Community and version set under Advanced |

### TFTP configuration backup

| Area | Configuration | Devices |
|---|---|---|
| Server | TFTP service on, everything else off | SRV-TFTP 192.168.30.8 |
| Backup | `copy running-config tftp:` → host 192.168.30.8, file `<hostname>_<YYYY-MM-DD>_v<n>.cfg` | all seven network devices |

```
R-EDGE-HQ#copy running-config tftp:
Address or name of remote host []? 192.168.30.8
Destination filename [R-EDGE-HQ-confg]? R-EDGE-HQ_2026-12-08_v1.cfg
```

**Design notes**

- **Why backups.** Recovery after a failure or device replacement in minutes; after an attack, a **diff** against the known-good configuration shows what was changed (new user, opened port, modified ACL); with many devices, a reference against configuration drift.
- **running-config, not startup-config** – the backup holds what the device actually runs, including changes not yet saved. `copy` reads *from → to*: `copy running-config tftp:` is a backup, `copy tftp: startup-config` is a restore that overwrites the saved configuration.
- **File names** – hostname exactly as configured, ISO 8601 date (YYYY-MM-DD sorts chronologically by name), version for several backups on one day (before/after a change), `.cfg` extension.
- **TFTP is insecure.** UDP 69, no authentication, no encryption: the whole configuration – SNMP community, later password hashes and the RADIUS key – crosses the network in clear text, and anyone can write to the server, so a backup could be overwritten with a malicious configuration that would be "restored" later. Production uses **SCP** (`copy running-config scp:`) or **SFTP** over SSH. In the lab TFTP is used (CCNA topic, the only option in Packet Tracer), and the phase 4 ACLs allow UDP 69 to SRV-TFTP only from network devices.

**Verification** – SRV-TFTP file list:

```
ASW1_2026-12-08_v1.cfg
ASW2_2026-12-08_v1.cfg
DSW1_2026-12-08_v1.cfg
DSW2_2026-12-08_v1.cfg
R-BRANCH_2026-12-08_v1.cfg
R-EDGE-HQ_2026-12-08_v1.cfg
SW-BRANCH_2026-12-08_v1.cfg
```

The `.bin` files listed below them are IOS images that Packet Tracer preloads on every Server-PT TFTP service (TFTP is also the classic way to transfer IOS images for upgrades).

**Known-good backup after the [final audit](#final-audit)** – all seven devices again, SRV-TFTP file list:

```
ASW1_2026-12-11_v1.cfg
ASW2_2026-12-11_v1.cfg
DSW1_2026-12-11_v1.cfg
DSW2_2026-12-11_v1.cfg
R-BRANCH_2026-12-11_v1.cfg
R-EDGE-HQ_2026-12-11_v1.cfg
SW-BRANCH_2026-12-11_v1.cfg
```

The DSW and R-EDGE-HQ backups do not contain the SVI ACL bindings and HSRP timers – a backup is a copy of the running-config, and Packet Tracer does not write those lines there. The complete configurations are in [`configs/`](configs/).

**Issues found during TFTP**

| What was seen | Cause | Fix |
|---|---|---|
| First attempt `copy tftp: startup-config` | Direction reversed – a restore, not a backup | Aborted; `copy running-config tftp:` |
| `copy startup-config tftp:` with file name on the same line | Startup can miss unsaved changes; IOS asks for the address and file name interactively | `copy running-config tftp:` and answers at the prompts |


## Phase 4 – Security

This is the part closest to what I want to do. I locked down device access first, then added the layer-2 protections, and finished with the ACL policy – each step tested with an attack or a negative test, not only with "it works".

**Result:** management only over SSH with central RADIUS authentication, port security and DHCP snooping on every access port, DAI in the DHCP VLANs, and a least-privilege ACL on every segment – tested with attack and negative tests.

Order: from least to most disruptive – device access first, ACLs last, so every service can still be tested while access is being locked down.

### Device access – local users and SSH

**Result:** all seven network devices accept management only over SSH v2 with a local user; telnet is refused; console and AUX are locked down.

| Area | Configuration | Devices |
|---|---|---|
| Local user | `username <user> privilege 15 secret <password>` (the Packet Tracer 2960 drops `privilege 15` – see [Final audit](#final-audit)) | all seven |
| Privileged EXEC | `enable secret <password>` | all seven |
| Keys | `crypto key generate rsa` → modulus 2048 (key name `<hostname>.enterprise.example`) | all seven |
| SSH | `ip ssh version 2`, `ip ssh time-out 60` (authentication retries: default 3) | all seven |
| VTY | `line vty 0 15`: `login local` (replaced by `login authentication default` with AAA), `transport input ssh`, `exec-timeout 10 0` (the default – not shown in the running-config) | all seven |
| Console | `line con 0`: `login local`, `exec-timeout 10 0`, `transport output ssh` (routers, DSWs) / `transport output none` (2960) | all seven |
| AUX | `line aux 0`: `no exec`, `transport output none`, `exec-timeout 1 0` | R-EDGE-HQ, R-BRANCH |

Credentials are not published in this repository.

**Design notes**

- **SSH prerequisites:** non-default hostname, `ip domain-name` (phase 3), RSA keys, a local user, `login local` and `transport input ssh` on the VTY lines.
- **2048-bit keys.** SSH v2 needs at least 768 bits; 1024 is considered too weak today, 2048 is the recommended minimum. Packet Tracer defaults to 512 – the value must be entered at the prompt (`crypto key generate rsa modulus 2048` on real IOS).
- **Version 2 only.** After key generation IOS runs SSH 1.99 (v1 and v2); v1 has known weaknesses. `show ip ssh` → `SSH Enabled - version 2.0`.
- **Telnet refused** – it sends user name, password and the whole session in clear text, like SNMP v2c and TFTP, but with full control of the device.
- **`secret`, never `password`.** `password` is stored in clear text, or as type 7 with `service password-encryption` – reversible, decoded online in seconds. `secret` is a one-way hash (type 5 MD5 in Packet Tracer; type 8 PBKDF2 or type 9 scrypt on current IOS).
- **No obvious user names** (admin, cisco, root, administrator) – the first entries in every brute-force dictionary.
- **All VTY lines, same rules.** The 2911 and the switches have lines 0–15; securing only 0–4 leaves 5–15 on defaults.
- **Unused AUX port disabled** (`no exec`, per CIS Benchmark) rather than password-protected – an unused service is turned off, as with unused switch ports and server services.
- **Session timeouts.** `exec-timeout 10 0` closes idle sessions so a forgotten console is not left open; `ip ssh time-out 60` (default 120 s) limits unauthenticated sessions that could fill the VTY lines.
- **Lab compromises.** One user name and password on all devices, the same password for the user and `enable secret`, and a short dictionary-based password. In production the users live on the RADIUS server (next step) – the local account is only the fallback when RADIUS is unreachable – passwords are unique, long and kept in a password manager.
- **Lesson – never log out of the only session.** New credentials are tested from a second session (SSH from another host, or `ssh` from the device itself) while the console stays logged in. Locking yourself out means password recovery (`confreg 0x2142`) and the risk of losing unsaved configuration.

**Verification**

```
R-EDGE-HQ#show ip ssh
SSH Enabled - version 2.0
Authentication timeout: 60 secs; Authentication retries: 3

R-EDGE-HQ#crypto key generate rsa
The name for the keys will be: R-EDGE-HQ.enterprise.example
How many bits in the modulus [512]: 2048
% Generating 2048 bit RSA keys, keys will be non-exportable...[OK]

R-EDGE-HQ#show running-config | include username
username <user> privilege 15 secret 5 $1$mERr$...
```

| Test | Result |
|---|---|
| SSH to all seven devices (R-EDGE-HQ via Loopback10 10.10.10.10, the others via their management addresses) | ✅ prompt `#` (privilege 15) |
| `telnet 10.10.10.10` | ❌ `Open` → `[Connection to 10.10.10.10 closed by foreign host]` – the VTY lines accept only SSH |
| `disable` → `enable` | ✅ enable secret accepted |

**Issues found during device access**

| What was seen | Cause | Fix |
|---|---|---|
| `crypto key generate rsa 2048` rejected | Packet Tracer accepts the modulus only at the interactive prompt | Modulus 2048 entered at the prompt |
| `ssh ?` under `line vty` – unrecognized | SSH version is a global setting | `ip ssh version 2` in global configuration |
| `enable secret 5` started | `5` means "the next string is an existing MD5 hash" – a plain password there is unusable and can lock out privileged mode | `enable secret <password>` – IOS computes the hash |
| `% Login invalid` on console and SSH, even from the router itself | The user name with mixed case (and possibly characters such as `!`) did not authenticate in Packet Tracer; a user with an all-capitals name and plain password worked | User re-created in lower case with a password of letters and digits; test accounts removed |
| Logged out of the console with credentials that did not work | Credentials were not tested from a second session first | Recovered; rule adopted: keep the console open until SSH succeeds |
| `transport output none` landed on `line con 0`; `line aux 0` showed `exec-timeout 0 0` (never time out) | Commands entered under the wrong line | Console `transport output ssh`; AUX `no exec`, `exec-timeout 1 0` |
| `no exec` not shown in `show running-config` | Packet Tracer accepts it but does not display it | `exec-timeout 1 0` on AUX as a backstop |
| `transport input` not available under `line aux 0` | Packet Tracer limitation | `no exec` + `transport output none` |
| `transport output ssh` not available on the 2960 console | Packet Tracer 2960 image | `transport output none` – no outbound sessions from access-switch consoles |
| `ssh -l <user> 10.10.10.10` from the console: "ssh connections not permitted from this terminal" | `transport output none` on the console | `transport output ssh` |
| Same hash salt (`$1$mERr$`) for different passwords | Packet Tracer uses a fixed salt; real IOS generates a random salt per password, so the same password gives different hashes on different devices | Documented – an example of why salts exist |

### AAA with RADIUS

**Result:** logins are authenticated centrally by SRV-AAA (192.168.30.7); the local user remains only as a fallback when the server does not answer.

| Area | Configuration | Devices |
|---|---|---|
| AAA | `aaa new-model`, then immediately `aaa authentication login default local` (safe intermediate step) | all seven |
| RADIUS server | `radius-server host 192.168.30.7 key <key>` (default ports 1645/1646); the 2911 and 3650 show it in the running-config as a `radius server 192.168.30.7` block with `auth-port 1645` | all seven |
| Method list | `aaa authentication login default group radius local` | all seven |
| Key protection | `service password-encryption` (real IOS shows the RADIUS key as type 7; Packet Tracer still shows clear text) | all seven |
| Server | AAA service on, RADIUS port 1645; 9 clients (NAS) with the shared key; one RADIUS user (not present locally) | SRV-AAA |

| Client name on SRV-AAA | Client IP | Why |
|---|---|---|
| R-EDGE-HQ | 10.0.0.9, 10.0.0.13 | ECMP toward VLAN 30 – either link can be the source |
| R-BRANCH-S030 / R-BRANCH-S031 | 10.0.0.2 / 10.0.0.6 | primary WAN / failover |
| DSW1 / DSW2 | 192.168.30.2 / 192.168.30.3 | Vlan30, directly connected |
| ASW1 / ASW2 | 192.168.99.4 / 192.168.99.5 | only IP address |
| SW-BRANCH | 192.168.199.2 | only IP address |

**Design notes**

| | RADIUS | TACACS+ |
|---|---|---|
| Transport | UDP 1812/1813 (legacy 1645/1646) | TCP 49 |
| Encrypted | password only | whole payload |
| AAA functions | authentication and authorization combined | separated |
| Per-command authorization | no | yes |
| Typical use | network access – 802.1X, Wi-Fi, VPN | device administration |

- **Why RADIUS here.** TACACS+ is the better protocol for device administration (per-command authorization, full encryption). RADIUS is used because it is the open standard (RFC 2865) and the same server can also authenticate network access (802.1X, VPN users), where TACACS+ does not apply. In production: RADIUS for network access and TACACS+ (e.g. Cisco ISE) for device administration.
- **Local fallback only on no answer.** `group radius local`: the local database is used only when RADIUS does not respond. An **Access-Reject** ends the login – otherwise an attacker would get two attempts per password, one against RADIUS and one against the local database.
- **Safe order.** `aaa new-model` immediately replaces line-level `login local` on every line, so a working list (`default local`) is set right after it; RADIUS goes first in the list only once the server is configured. Consoles stay logged in until the new login is tested.
- **Every source address is a client.** The server silently drops requests from unknown addresses; the device then sees "no answer" and falls back to `local` – logins still work, but without central authentication or logging, an error that is easy to miss. Without `ip radius source-interface` (not in Packet Tracer) all possible egress addresses must be registered: 9 clients for 7 devices.
- **Different user names on RADIUS and locally.** The RADIUS user does not exist locally, so a successful login proves that RADIUS answered.
- **Ports 1645/1646.** Packet Tracer's AAA server listens on 1645; IOS `radius-server host` defaults to 1645/1646 as well. The newer `radius server <name>` syntax (IOS-XE) defaults to 1812/1813 and needs `auth-port 1645 acct-port 1646` to match. The ACLs permit UDP 1645/1646 to SRV-AAA.
- **Privilege after a RADIUS login is 1** (`>`); `enable` follows. Level 15 directly would need `aaa authorization exec` and the `shell:priv-lvl=15` attribute, which Packet Tracer's server does not offer. Login and privileged mode remain two separate steps.
- **The key cannot be hashed** – the device needs it in clear form to sign requests. It is visible in `show running-config` and in every TFTP backup; `service password-encryption` turns it into type 7 (only obfuscation, reversible). Real protection is controlled access to configurations (AAA, protected backups).
- **Syslog now names the user.** `logging userinfo` reported "by unknown" before AAA; now `%SYS-5-PRIV_AUTH_PASS: Privilege level set to 15 by <radius-user>` reaches SRV-SYSLOG – who, on which device, when.

**Verification**

Simulation mode, filter RADIUS, console login on R-EDGE-HQ:

| User | Path | Reply (OSI layer 7 at R-EDGE-HQ) | Login |
|---|---|---|---|
| local-only user | R-EDGE-HQ → DSW2 → ASW2 → SRV-AAA and back | `RADIUS CLIENT: Receive access reject` | ❌ – no fallback after a reject |
| RADIUS user | R-EDGE-HQ → DSW1 → ASW2 → SRV-AAA, reply back via DSW2 | `RADIUS CLIENT: Receive access accept` | ✅ |

The accepted reply (UDP 1645 → 1645, 192.168.30.7 → 10.0.0.9) arrived on Gi0/2 although the request left on Gi0/1 – ECMP asymmetry from phase 2, seen live, and the reason both R-EDGE-HQ addresses are registered clients. The first request got no answer and was retransmitted after 10 s (the first packet waited for ARP).

```
User Access Verification
Username: <radius-user>
Password:
R-EDGE-HQ>en
Password:
R-EDGE-HQ#
*Dec 08, 12:28:08.2828: SYS-5-PRIV_AUTH_PASS: Privilege level set to 15 by <radius-user>

R-EDGE-HQ#show running-config | include aaa|radius
aaa new-model
aaa authentication login default group radius local
radius server 192.168.30.7
```

`show running-config | include aaa|radius` shows the same three lines on all seven devices.

**Issues found during AAA**

| What was seen | Cause | Fix |
|---|---|---|
| `radius-server ?` – unrecognized | RADIUS commands exist only after `aaa new-model` | `aaa new-model` first |
| RADIUS user rejected over SSH; the local user worked | The pattern (local passes, RADIUS user fails) means RADIUS gave no answer. Simulation mode first showed no RADIUS packet for SSH logins, while console logins produced Access-Accept/Reject | `login authentication default` added on the VTY lines; after the Packet Tracer file was reopened, SSH logins also go through RADIUS (RADIUS user lands at `>`, local user rejected). The first conclusion – "PT uses only local for SSH" – was wrong and is corrected here |
| `debug aaa authentication` printed nothing | Packet Tracer limitation | Simulation mode (filter RADIUS, OSI view of each packet) |
| DSW1/DSW2 had both `radius server SRV-AAA` and the host entry | New syntax tried first (defaults to port 1812), then the classic one | `no radius server SRV-AAA` – one server entry |
| DSW2 list left at `default local` | Intermediate step not replaced | `aaa authentication login default group radius local` |
| RADIUS key still in clear text after `service password-encryption` | Packet Tracer does not encrypt the RADIUS key (real IOS shows `key 7 <hex>`) | Command kept – effective on real IOS; documented |
| Mixed-case local user name failed (see device access) | `aaa authentication login ... local` vs `local-case` – user-name case handling; Packet Tracer was inconsistent | Lower-case user names |

**Login behaviour (expected):** while SRV-AAA answers, the local user is rejected on the console and over SSH (Access-Reject, no fallback) – it is a break-glass account for when RADIUS is unreachable. Both console and VTY lines use `login authentication default`.

### Port security

**Result:** every access port and every unused port on the five switches accepts one MAC address; a second address shuts the port down and is reported to SRV-SYSLOG.

| Area | Configuration | Ports |
|---|---|---|
| Port security | `switchport port-security`, `maximum 1`, `mac-address sticky`, `violation shutdown` | ASW1 Fa0/1–24; ASW2 Fa0/1–24; SW-BRANCH Fa0/1–24, Gi0/2; DSW1 Gi1/0/2, Gi1/0/7–24; DSW2 Gi1/0/2, Gi1/0/7–24 |
| Not applied | trunks, EtherChannel, routed ports | trunks carry the MAC addresses of many hosts; routed ports have no MAC learning |

**Design notes**

- **What it prevents.** MAC flooding (CAM table overflow, e.g. `macof`): a full MAC table makes the switch flood frames to all ports like a hub, so the attacker sees other hosts' traffic. And unauthorized devices: a laptop in place of the PC, or a small switch to connect several devices.
- **Maximum 1 everywhere** – one PC, laptop or server per port.
- **Sticky learning** writes the first address seen into the running configuration (`switchport port-security mac-address sticky <mac>`); `copy running-config startup-config` makes it permanent – otherwise the switch relearns after a reload, and the first device could be the attacker's. A device is learned only after it sends a frame: passive servers (Syslog only receives) stayed at 0 until they sent a ping.
- **Unused ports protected too** – defense in depth: they are shut down and in VLAN 800, but if a port is enabled later and the rest is forgotten, port security is already there.
- **Violation mode shutdown** (default) for all ports – the strongest reaction, and the error-disable and link-down messages reach Syslog. `restrict` keeps the port up and logs every violation (log flooding during an attack); `protect` drops silently. Known trade-off: an unknown MAC on a server port would also cut off the server (e.g. DNS for the whole network). No `errdisable recovery` – the port comes back only after someone has looked at the event (`shutdown` / `no shutdown`).

**Verification**

```
ASW1#show port-security
Secure Port MaxSecureAddr CurrentAddr SecurityViolation Security Action
        Fa0/1        1          1                 0         Shutdown
        Fa0/2        1          1                 0         Shutdown
        Fa0/3        1          1                 0         Shutdown
        Fa0/4        1          0                 0         Shutdown
        ...
```

The sticky address on ASW1 Fa0/1 is 00D0.D3E3.CAA1 in VLAN 10 – the same MAC as PC-OFFICE1's DHCP binding.

**Violation test** – PC-OFFICE1's MAC changed to 00D0.D3E3.CAA2, then a ping:

```
%LINK-5-CHANGED: Interface FastEthernet0/1, changed state to administratively down
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1, changed state to down
PM-4-ERR_DISABLE: psecure-violation error detected on Fa0/1, putting Fa0/1 in err-disable state.
PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by MAC address 00D0.D3E3.CAA2 on port FastEthernet0/1.

ASW1#show port-security interface fa0/1
Port Status                : Secure-shutdown
Last Source Address:Vlan   : 00D0.D3E3.CAA2:10
Security Violation Count   : 1

ASW1#show interfaces fa0/1 status
Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1                        err-disabled 10         auto    auto  10/100BaseTX
```

All four messages reached SRV-SYSLOG from 192.168.99.4 in the same millisecond; PSECURE_VIOLATION is severity **2 (critical)** and names the MAC address and the port – the analyst knows where to go physically. The same Syslog view shows `Privilege level set to 15 by <radius-user>` from DSW1 and DSW2: who administered which device, and where an unauthorized device appeared.

Recovery: original MAC restored, `shutdown` / `no shutdown` → `Secure-up`. The violation counter is reset to 0 by the recovery – the history lives on the Syslog server, not on the switch.

**Issues found during port security**

| What was seen | Cause | Fix |
|---|---|---|
| CurrentAddr 0 on active ports after enabling | Sticky learns only from frames the device sends | A ping from each device, then `copy running-config startup-config` |
| PC-IT2 had a static address | Left from the build | Switched to DHCP (user VLANs use DHCP) |

### DHCP snooping

**Result:** on the access switches only the uplinks may deliver DHCP server messages; a rogue DHCP server on an access port is ignored, and each switch records which client holds which address on which port.

| Switch | Snooping VLANs | Trusted ports |
|---|---|---|
| ASW1 | 10, 20, 40, 99 | Gi0/1, Gi0/2 (uplinks to DSW1/DSW2) |
| ASW2 | 20, 30 | Gi0/1, Gi0/2 |
| SW-BRANCH | 50, 199 | Gi0/1 (trunk to R-BRANCH, the branch DHCP server) |

Configuration: `ip dhcp snooping`, `ip dhcp snooping vlan <list>`, `no ip dhcp snooping information option`, `ip dhcp snooping trust` on the uplinks; every other port is untrusted.

**Design notes**

- **The attack.** A rogue DHCP server in the client's VLAN answers faster than the legitimate server behind the relay and hands out its own address as gateway and/or DNS – a man-in-the-middle (on-path) attack, often preceded by DHCP starvation to exhaust the real pool. Port security stops starvation from one port (one MAC), but a rogue server with one MAC passes it.
- **Trusted vs untrusted.** DHCP server messages (OFFER, ACK) are accepted only on trusted ports – where the legitimate replies arrive from the relay (DSWs) or the server (R-BRANCH). On untrusted ports only client messages (DISCOVER, REQUEST) are allowed.
- **Per VLAN, all VLANs with access ports** – including VLAN 30 and the management VLANs with static addresses, in case a device there is ever switched to DHCP.
- **Option 82 disabled.** By default snooping inserts DHCP option 82 into client requests with giaddr 0; the relay on the DSWs and the IOS DHCP server on R-BRANCH drop such packets, and clients would stop getting addresses. `no ip dhcp snooping information option` on the access switches avoids it.
- **The binding table** (MAC, IP, VLAN, **port**) knows where each client is physically connected – information the DHCP server does not have – and is the basis for DAI.

**Verification**

```
ASW1#show ip dhcp snooping binding
MacAddress          IpAddress        Lease(sec)  Type           VLAN  Interface
00:D0:D3:E3:CA:A1   192.168.10.7     0           dhcp-snooping  10    FastEthernet0/1
00:90:2B:BE:E2:2B   192.168.20.6     0           dhcp-snooping  20    FastEthernet0/2

ASW2#show ip dhcp snooping binding
00:0C:CF:6B:B6:E9   192.168.20.7     0           dhcp-snooping  20    FastEthernet0/1

SW-BRANCH#show ip dhcp snooping binding
00:E0:8F:CC:26:9A   192.168.50.6     0           dhcp-snooping  50    FastEthernet0/1
```

**Attack test** – a temporary ROGUE-DHCP server (192.168.10.50) on ASW1 Fa0/4 in VLAN 10, pool with gateway 192.168.10.50:

| PC-OFFICE1 renews | IP | Gateway | DNS | Answered by |
|---|---|---|---|---|
| snooping on | 192.168.10.6 | 192.168.10.1 (HSRP VIP) | 192.168.30.4 | R-EDGE-HQ via the relay ✅ |
| **snooping off for VLAN 10** | 192.168.10.7 | **0.0.0.0** | **0.0.0.0** | **ROGUE-DHCP** ❌ |
| snooping on again | 192.168.10.6 | 192.168.10.1 | 192.168.30.4 | R-EDGE-HQ ✅ |

Without snooping the rogue server wins – it is in the same VLAN, so its OFFER arrives before the legitimate one that travels through the relay. Packet Tracer used the rogue server's default pool (gateway 0.0.0.0), so the result was a denial of service; with the other pool the client's gateway would have been the attacker (man-in-the-middle). With snooping the rogue OFFERs on the untrusted port are dropped. Port security did not help here: the rogue server was the first and only MAC on its port. After the test the rogue server was removed and Fa0/4 returned to its unused state (VLAN 800, shutdown, sticky address cleared).

**Issues found during DHCP snooping**

| What was seen | Cause | Fix |
|---|---|---|
| Binding table empty right after enabling | Entries are created only when the switch sees a DHCP exchange | Clients renewed (Static → DHCP) |
| No log on ASW1 when the rogue OFFER was dropped | Packet Tracer does not log it (real IOS: `%DHCP_SNOOPING-5-DHCP_SNOOPING_UNTRUSTED_PORT`) | Result verified on the client |
| PC-OFFICE1 received .7 instead of .6 after the port-security test | The released .6 is not reused immediately by the Packet Tracer DHCP server; IOS also pings an address before offering it and skips addresses in use | – |
| Rogue pool first not saved | Values entered but neither Add nor Save clicked | Add |

### Dynamic ARP Inspection (DAI)

| Switch | DAI VLANs | Trusted ports |
|---|---|---|
| ASW1 | 10, 20, 40, 99 | Gi0/1, Gi0/2 |
| ASW2 | 20 | Gi0/1, Gi0/2 |
| SW-BRANCH | 50 | Gi0/1 |

Configuration: `ip arp inspection vlan <list>`, `ip arp inspection trust` on the uplinks.

**Design notes**

- **The attack – ARP spoofing / poisoning.** The attacker sends gratuitous (unsolicited) ARP replies: "192.168.10.1 is at my MAC". ARP has no authentication and is stateless – hosts accept replies they never asked for, and the last reply overwrites the cache. The victim sends its gateway traffic to the attacker, who forwards it on: a man-in-the-middle with the same goal as a rogue DHCP server.
- **How DAI works.** Every ARP packet on an untrusted port is checked against the DHCP snooping binding table: the exact IP + MAC pair must exist on that port and VLAN, otherwise the packet is dropped. Uplinks are trusted – the gateway's and remote devices' ARP arrive there and are not in the access switch's binding table.
- **DAI only in VLANs where every host uses DHCP.** Hosts with static addresses are not in the binding table: DAI in VLAN 30 would drop the servers' ARP and take DNS, NTP, Syslog, AAA, TFTP and SNMP down for the whole network – a bigger outage than the attack it prevents. The alternative, an ARP ACL with static IP–MAC entries for the servers (`arp access-list`, `ip arp inspection filter`), needs a change for every server change. The server VLAN is covered by port security and physical access control instead. VLAN 199 has no hosts on access ports.

**Verification**

```
ASW1#show ip arp inspection vlan 20
 Vlan     Configuration    Operation   ACL Match          Static ACL
   20     Enabled          Active
```

**Test – Packet Tracer limitation.** PC-IT1 was set to a static 192.168.20.25 (an IP + MAC pair not in the binding table, like an attacker using a foreign address). Real IOS drops its ARP replies on Fa0/2 and the ping to the gateway fails. In Packet Tracer the ping succeeded even after clearing the ARP caches on the PC (`arp -d`) and both DSWs (`clear arp-cache`); `show ip arp inspection statistics vlan 20` showed 0 forwarded and 0 dropped – no ARP packet was inspected at all. DAI is configured as designed and documented; its enforcement could not be demonstrated in Packet Tracer. PC-IT1 was returned to DHCP.

### ACLs

Implementation of the [ACL policy](#access-control-lists-acls), from the simplest and least disruptive to the most complex.

#### VTY-MGMT – SSH only from VLAN 20 IT

| Area | Configuration | Devices |
|---|---|---|
| ACL | `ip access-list standard VTY-MGMT`: `permit 192.168.20.0 0.0.0.31`, `deny any` | all seven |
| Applied | `line vty 0 15`: `access-class VTY-MGMT in`, `login authentication default`; `line con 0`: `login authentication default` | all seven |

- **`access-class`, not `ip access-group`.** An SSH session to the device can enter through any interface; an interface ACL would have to sit on every interface and filter all transit traffic. `access-class` works on the line itself – who may connect to the device – whatever interface the session came in on. `in` controls connections to the device; `out` would limit connections an administrator opens from it.
- **Why only VLAN 20.** VLAN 10 OFFICE is business administration (office, finance, HR) – no reason to reach network devices. VLAN 99 is where devices are managed (the destination), not a source: switches do not open SSH sessions to each other. A stricter option is a jump host (bastion) in the management VLAN with MFA and session logging, and VTY-MGMT permitting only that host.
- **`deny any log`** is the design (every denied attempt to Syslog as `%SEC-6-IPACCESSLOGS`); Packet Tracer does not accept `log` in a standard ACL, so the entry is `deny any`.

**Verification**

```
C:\>ssh -l <radius-user> 10.10.10.10        (PC-IT1, VLAN 20)
Password:
R-EDGE-HQ>

C:\>ssh -l <radius-user> 10.10.10.10        (PC-OFFICE1, VLAN 10)
% Connection refused by remote host

R-EDGE-HQ#show access-lists VTY-MGMT
Standard IP access list VTY-MGMT
    10 permit 192.168.20.0 0.0.0.31 (2 match(es))
    20 deny any (16 match(es))
```

The connection from VLAN 10 is refused before any login prompt. SSH from PC-IT1 succeeded to all seven devices; PC-OFFICE1 was refused on every device.

#### OUTSIDE-IN – traffic from the Internet (R-EDGE-HQ Gi0/0, in)

```
ip access-list extended OUTSIDE-IN
 remark --- anti-spoofing ---
 10 deny ip 10.0.0.0 0.255.255.255 any
 20 deny ip 172.16.0.0 0.15.255.255 any
 30 deny ip 192.168.0.0 0.0.255.255 any
 40 deny ip 127.0.0.0 0.255.255.255 any
 50 deny ip 0.0.0.0 0.255.255.255 any
 60 deny ip 224.0.0.0 31.255.255.255 any
 70 deny ip host 203.0.113.2 any
 remark --- published services (static PAT) ---
 80 permit tcp any host 203.0.113.2 eq www
 90 permit tcp any host 203.0.113.2 eq 443
 100 permit tcp any host 203.0.113.2 eq smtp
 remark --- return traffic for inside users ---
 110 permit tcp any host 203.0.113.2 established
 120 permit udp any eq domain host 203.0.113.2
 130 permit udp any eq 123 host 203.0.113.2
 140 permit icmp any host 203.0.113.2 echo-reply
 150 permit icmp any host 203.0.113.2 unreachable
 160 permit icmp any host 203.0.113.2 ttl-exceeded
 170 deny ip any any
interface g0/0
 ip access-group OUTSIDE-IN in
```

**Design notes**

- **ACL before NAT on the outside interface.** For traffic arriving on Gi0/0 the inbound ACL is checked first and NAT translates afterwards, so the ACL sees the public address 203.0.113.2, not 192.168.100.4 – an entry for the private address would never match. With a dynamic public address the destination would be `any`: inbound on Gi0/0 only our own address can be reached, and ports without a static NAT entry end on the router. Here the address is static – published services need one, because DNS and MX records point to it.
- **Anti-spoofing (ingress filtering, BCP 38).** Source addresses that can never come from the Internet are dropped first: RFC 1918, loopback, 0.0.0.0/8, multicast/reserved 224.0.0.0/3 and our own public address – typically used to pass rules that trust internal addresses or to hide a DoS source.
- **Published services:** TCP 80 and 443 to SRV-WEB, 25 to SRV-MAIL. POP3 (110) is not published.
- **Return traffic – the ACL is stateless.** Replies to sessions opened from inside also arrive on Gi0/0: TCP with ACK or RST (`established`), DNS replies (UDP **source** port 53 – the port follows the source), NTP replies (source port 123), ICMP echo-reply, unreachable (also needed for Path MTU Discovery) and time-exceeded (traceroute). A new connection from outside (SYN only) does not match `established`.
- **Known limitation.** `established` only checks flags, which an attacker can set (ACK scan); the ACL knows nothing about real sessions. Production uses a stateful firewall (zone-based firewall or an NGFW) that tracks every session.
- **Sequence numbers.** Entries added after the final deny land behind it and never match; the NTP and ttl-exceeded entries were first inserted between existing ones by number (125, 145). Packet Tracer renumbers ACLs when the file is saved and has no `ip access-list resequence`, so in the final audit the list was entered again in order – the numbers above are the current ones.
- **Remarks** document each group inside the configuration (shown in `show running-config` and every backup, not in `show access-lists`).
- **Packet Tracer:** `eq ntp` is not known (port number 123 used), `time-exceeded` is called `ttl-exceeded`, and `log` is not accepted on the final deny (design: `deny ip any any log`).

**Verification**

| Test | From | Result | Entry |
|---|---|---|---|
| `http://www.enterprise.example` | PUBLIC-DNS (outside) | ✅ page from SRV-WEB | 80 `eq www` – 5 matches (every packet of the session has destination port 80) |
| `http://203.0.113.2:110` | PUBLIC-DNS (outside) | ❌ **Request Timeout** – before the ACL the router answered with a TCP reset; now the packet is dropped silently and the router reveals nothing | 170 `deny ip any any` – 11 matches (SYN retransmissions) |
| `ping 198.51.100.1` | PC-OFFICE1 (inside) | ✅ | 140 `echo-reply` – 4 matches |

Counters were cleared (`clear access-list counters OUTSIDE-IN`) before each test – mixed traffic from several tests makes counters hard to attribute. Traffic from inside to 203.0.113.2 is not filtered by OUTSIDE-IN (it does not enter on Gi0/0), so the same :110 test from PC-OFFICE1 still gets the router's reset.

#### DMZ-IN – traffic from the DMZ (R-EDGE-HQ Vlan100, in)

```
ip access-list extended DMZ-IN
 remark --- replies from published services ---
 10 permit tcp host 192.168.100.4 eq www any
 20 permit tcp host 192.168.100.4 eq 443 any
 30 permit tcp host 192.168.100.5 eq smtp any
 40 permit tcp host 192.168.100.5 eq pop3 any
 remark --- connections opened by DMZ servers ---
 50 permit tcp host 192.168.100.5 any eq smtp
 60 permit udp host 192.168.100.5 host 198.51.100.53 eq domain
 70 permit udp 192.168.100.0 0.0.0.15 host 192.168.30.6 eq 514
 80 permit udp 192.168.100.0 0.0.0.15 host 192.168.30.5 eq 123
 90 permit icmp 192.168.100.0 0.0.0.15 any echo-reply
 remark --- everything else, incl. any new connection into the campus ---
 100 deny ip any any
interface vlan 100
 ip access-group DMZ-IN in
```

**Design notes**

- **Private addresses.** Vlan100 is a NAT inside interface: the inbound ACL sees the servers' private addresses (192.168.100.x); NAT translates later, on the way out through Gi0/0.
- **Replies are written with the service port as the source port** – the client sends to port 80, the server answers from port 80 to the client's random port: `permit tcp host 192.168.100.4 eq www any`.
- **What the servers may open themselves:** SRV-MAIL sends mail (TCP 25) and resolves MX records on PUBLIC-DNS (UDP 53); both servers send Syslog (UDP 514) to SRV-SYSLOG and ask SRV-NTP (UDP 123). SRV-WEB opens nothing.
- **Echo-reply** lets IT ping the DMZ for troubleshooting; the DMZ cannot ping anything itself.
- **The final deny is the point of a DMZ:** a compromised web server cannot open any connection into the campus – only one-way UDP messages to two servers.
- **`no ip unreachables`.** When an ACL drops a packet, IOS answers with ICMP "administratively prohibited" from the gateway address – telling an attacker that a filter exists. With the command the router drops silently (timeout). Design: on the DMZ and the outside interface; Packet Tracer does not offer the command, so the drop in the DMZ is still answered with "unreachable".

**Verification** (counters cleared before each test)

| Test | Result | Entry |
|---|---|---|
| PUBLIC-DNS → `http://www.enterprise.example` | ✅ page | 10 |
| PC-OFFICE1 → `http://www.enterprise.example` | ✅ page | 10 |
| **SRV-WEB → `ping 192.168.30.4`** | ❌ `Reply from 192.168.100.1: Destination host unreachable` – the DMZ cannot reach the campus | 100 |
| PC-IT1 → `ping 192.168.100.4` | ✅ TTL 126 (128 − DSW2 − R-EDGE-HQ) | 90 |

#### GUEST-IN – guest VLAN 40 (DSW1 and DSW2, `interface vlan 40`, in)

```
ip access-list extended GUEST-IN
 remark --- control plane: DHCP and HSRP ---
 10 permit udp any eq bootpc any eq bootps
 20 permit udp 192.168.40.0 0.0.0.63 host 224.0.0.102 eq 1985
 remark --- DNS only to PUBLIC-DNS ---
 30 permit udp 192.168.40.0 0.0.0.63 host 198.51.100.53 eq domain
 remark --- no internal networks ---
 40 deny ip 192.168.40.0 0.0.0.63 10.0.0.0 0.255.255.255
 50 deny ip 192.168.40.0 0.0.0.63 172.16.0.0 0.15.255.255
 60 deny ip 192.168.40.0 0.0.0.63 192.168.0.0 0.0.255.255
 remark --- web to the Internet ---
 70 permit tcp 192.168.40.0 0.0.0.63 any eq www
 80 permit tcp 192.168.40.0 0.0.0.63 any eq 443
 90 deny ip any any
interface vlan 40
 ip access-group GUEST-IN in
```

**Design notes**

- **Identical on both DSWs.** The ACL sits closest to the source – the SVI where guest traffic enters L3. With it only on DSW1, a failover to DSW2 would open the whole network to guests. The same applies to every segment ACL on the DSWs. R-EDGE-HQ has no VLAN 40.
- **Control-plane exceptions first.** An inbound ACL on an SVI also filters what the switch itself receives: DHCP (DISCOVER from 0.0.0.0 to 255.255.255.255, and unicast renewals to 10.10.10.10 – an internal address, so the entry comes before the internal deny) and the peer DSW's HSRP hellos (HSRPv2, UDP 1985 to 224.0.0.102) – without them guests get no address and both DSWs become HSRP active.
- **Internal networks denied before web is permitted** – otherwise `permit ... any eq www` would also open SRV-WEB (192.168.100.4) and every internal web server to guests.
- **Web only:** DNS to PUBLIC-DNS and TCP 80/443; no other ports.

**Verification** (LAPTOP-GUEST on ASW1 Fa0/3)

| Test | Result | Entry |
|---|---|---|
| `ipconfig` | ✅ 192.168.40.6/26, gateway 192.168.40.1 – first free address after .1–.5 | 10 |
| `nslookup www.isp.example` (PUBLIC-DNS) | ✅ 198.51.100.1 | 30 (4) |
| `ping 192.168.30.4` (internal DNS) | ❌ `Destination host unreachable` from 192.168.40.2 | 60 |
| `ping 198.51.100.1` (Internet) | ❌ unreachable from 192.168.40.2 – guests get DNS and web only | 90 |
| `http://192.168.100.4` (SRV-WEB by private address) | ❌ Request Timeout – the web permit (70) comes after the deny for 192.168.0.0/16 | 60 |
| `show standby brief` | ✅ Vl40 Active on DSW1, Standby on DSW2 | 20 (1464) |

The guest is translated like every other inside host:

```
R-EDGE-HQ#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
udp 203.0.113.2:1025   192.168.40.6:1025  198.51.100.53:53   198.51.100.53:53
udp 203.0.113.2:1026   192.168.40.6:1026  198.51.100.53:53   198.51.100.53:53
udp 203.0.113.2:1027   192.168.40.6:1027  198.51.100.53:53   198.51.100.53:53
udp 203.0.113.2:1028   192.168.40.6:1028  198.51.100.53:53   198.51.100.53:53
tcp 203.0.113.2:25     192.168.100.5:25   ---                ---
tcp 203.0.113.2:443    192.168.100.4:443  ---                ---
tcp 203.0.113.2:80     192.168.100.4:80   ---                ---
```

#### Segment ACLs – principle

Each `<segment>-IN` ACL filters only what the segment **sends**. It permits two kinds of traffic: connections the segment **opens** (a PC asks DNS, opens the web, sends mail), and **replies** to connections other segments open toward it (IT pings a PC – the PC's echo-reply). Replies *toward* a segment pass the ACL of the segment they come from (a DNS answer to a PC passes SERVERS-IN). The ACLs depend on each other and are tested together.

#### OFFICE-IN – VLAN 10 (DSW1 and DSW2, `interface vlan 10`, in)

```
ip access-list extended OFFICE-IN
 remark --- control plane: DHCP and HSRP ---
 10 permit udp any eq bootpc any eq bootps
 20 permit udp 192.168.10.0 0.0.0.63 host 224.0.0.102 eq 1985
 remark --- internal services ---
 30 permit udp 192.168.10.0 0.0.0.63 host 192.168.30.4 eq domain
 40 permit tcp 192.168.10.0 0.0.0.63 host 192.168.30.4 eq domain
 50 permit tcp 192.168.10.0 0.0.0.63 host 192.168.100.4 eq www
 60 permit tcp 192.168.10.0 0.0.0.63 host 192.168.100.4 eq 443
 70 permit tcp 192.168.10.0 0.0.0.63 host 192.168.100.5 eq smtp
 80 permit tcp 192.168.10.0 0.0.0.63 host 192.168.100.5 eq pop3
 remark --- troubleshooting: ping the gateway, answer IT ---
 90 permit icmp 192.168.10.0 0.0.0.63 host 192.168.10.1 echo
 100 permit icmp 192.168.10.0 0.0.0.63 192.168.20.0 0.0.0.31 echo-reply
 remark --- no other internal networks ---
 110 deny ip any 10.0.0.0 0.255.255.255
 120 deny ip any 172.16.0.0 0.15.255.255
 130 deny ip any 192.168.0.0 0.0.255.255
 remark --- Internet ---
 140 permit ip 192.168.10.0 0.0.0.63 any
 150 deny ip any any
interface vlan 10
 ip access-group OFFICE-IN in
```

DNS uses UDP and TCP 53 (TCP for large answers and zone transfers). The internal deny entries come before the Internet permit – otherwise `permit ip ... any` would open every internal network.

**Verification** (PC-OFFICE1)

| Test | Result | Entry |
|---|---|---|
| DHCP renew | ✅ | 10 |
| `nslookup www.enterprise.example` | ✅ 192.168.100.4 | 30 |
| `http://www.enterprise.example` | ✅ | 50 |
| `ping 198.51.100.1` (Internet) | ✅ | 140 |
| `ping 192.168.20.6` (PC-IT1) | ❌ | 130 |
| `ping 192.168.99.4` (ASW1 management) | ❌ | 130 |
| `show standby brief` | Vl10 Active on DSW1, Standby on DSW2 | 20 |

#### IT-IN – VLAN 20 (DSW1 and DSW2, `interface vlan 20`, in)

```
ip access-list extended IT-IN
 remark --- control plane: DHCP and HSRP ---
 10 permit udp any eq bootpc any eq bootps
 20 permit udp 192.168.20.0 0.0.0.31 host 224.0.0.102 eq 1985
 remark --- internal services ---
 30 permit udp 192.168.20.0 0.0.0.31 host 192.168.30.4 eq domain
 40 permit tcp 192.168.20.0 0.0.0.31 host 192.168.30.4 eq domain
 50 permit tcp 192.168.20.0 0.0.0.31 host 192.168.100.4 eq www
 60 permit tcp 192.168.20.0 0.0.0.31 host 192.168.100.4 eq 443
 70 permit tcp 192.168.20.0 0.0.0.31 host 192.168.100.5 eq smtp
 80 permit tcp 192.168.20.0 0.0.0.31 host 192.168.100.5 eq pop3
 remark --- management of network devices: SSH ---
 90 permit tcp 192.168.20.0 0.0.0.31 192.168.99.0 0.0.0.15 eq 22
 100 permit tcp 192.168.20.0 0.0.0.31 host 10.10.10.10 eq 22
 110 permit tcp 192.168.20.0 0.0.0.31 192.168.199.0 0.0.0.7 eq 22
 remark --- server administration: SSH, RDP ---
 120 permit tcp 192.168.20.0 0.0.0.31 192.168.30.0 0.0.0.15 eq 22
 130 permit tcp 192.168.20.0 0.0.0.31 192.168.30.0 0.0.0.15 eq 3389
 140 permit tcp 192.168.20.0 0.0.0.31 192.168.100.0 0.0.0.15 eq 22
 150 permit tcp 192.168.20.0 0.0.0.31 192.168.100.0 0.0.0.15 eq 3389
 remark --- troubleshooting ---
 160 permit icmp 192.168.20.0 0.0.0.31 any echo
 remark --- no other internal networks ---
 170 deny ip any 10.0.0.0 0.255.255.255
 180 deny ip any 172.16.0.0 0.15.255.255
 190 deny ip any 192.168.0.0 0.0.255.255
 remark --- Internet ---
 200 permit ip 192.168.20.0 0.0.0.31 any
 210 deny ip any any
interface vlan 20
 ip access-group IT-IN in
```

**Verification** (PC-IT1)

| Test | Result | Entry |
|---|---|---|
| SSH to ASW1 (192.168.99.4) | ✅ RADIUS user, prompt `>` | 90 |
| SSH to R-EDGE-HQ (10.10.10.10) | ✅ | 100 |
| `ping 192.168.10.6` (PC-OFFICE1) | ✅ TTL 127 – DSW2 routes between its own SVIs (one hop); the first packet is lost to ARP | 160 out, **OFFICE-IN 100** (echo-reply) back |
| `ping 198.51.100.1` | ✅ | 200 |
| `show standby brief` (DSW2) | Vl20 Active | 20 |

The ping to PC-OFFICE1 shows the dependency between ACLs: the echo request passes IT-IN on DSW2, the echo-reply enters L3 on DSW1 (HSRP active for VLAN 10) and needs OFFICE-IN entry 100. Counters also follow HSRP: a segment's entries increase only on the switch that is active for that VLAN.

#### SERVERS-IN – VLAN 30 (DSW1 and DSW2, `interface vlan 30`, in)

Servers mostly **answer**; only a few open connections themselves.

| Server | Answers (source port = service port) | Opens |
|---|---|---|
| SRV-DNS .4 | DNS (53) to everyone | queries to the Internet (forwarder) |
| SRV-NTP .5 | NTP (123) to everyone | upstream NTP |
| SRV-SYSLOG .6 | nothing – Syslog is UDP, receive only | nothing |
| SRV-AAA .7 | RADIUS (1645/1646) | nothing |
| SRV-TFTP .8 | TFTP data to network devices (from a random port) | nothing |
| SRV-SNMP .9 | nothing | SNMP queries (161) to network devices |
| all | SSH/RDP replies and echo-reply to IT | – |

```
ip access-list extended SERVERS-IN
 remark --- control plane: HSRP ---
 10 permit udp 192.168.30.0 0.0.0.15 host 224.0.0.102 eq 1985
 remark --- SRV-DNS: answers and forwarder ---
 20 permit udp host 192.168.30.4 eq domain any
 30 permit tcp host 192.168.30.4 eq domain any
 40 permit udp host 192.168.30.4 any eq domain
 50 permit tcp host 192.168.30.4 any eq domain
 remark --- SRV-NTP: answers and upstream ---
 60 permit udp host 192.168.30.5 eq 123 any
 70 permit udp host 192.168.30.5 any eq 123
 remark --- SRV-AAA: RADIUS answers ---
 80 permit udp host 192.168.30.7 eq 1645 any
 90 permit udp host 192.168.30.7 eq 1646 any
 remark --- SRV-TFTP: data to network devices ---
 100 permit udp host 192.168.30.8 192.168.99.0 0.0.0.15
 110 permit udp host 192.168.30.8 192.168.199.0 0.0.0.7
 120 permit udp host 192.168.30.8 10.0.0.0 0.0.0.31
 130 permit udp host 192.168.30.8 192.168.30.2 0.0.0.1
 remark --- SRV-SNMP: polls network devices ---
 140 permit udp host 192.168.30.9 192.168.99.0 0.0.0.15 eq snmp
 150 permit udp host 192.168.30.9 192.168.199.0 0.0.0.7 eq snmp
 160 permit udp host 192.168.30.9 10.0.0.0 0.0.0.31 eq snmp
 170 permit udp host 192.168.30.9 host 10.10.10.10 eq snmp
 180 permit udp host 192.168.30.9 192.168.30.2 0.0.0.1 eq snmp
 remark --- replies to IT administration ---
 190 permit tcp 192.168.30.0 0.0.0.15 eq 22 192.168.20.0 0.0.0.31
 200 permit tcp 192.168.30.0 0.0.0.15 eq 3389 192.168.20.0 0.0.0.31
 210 permit icmp 192.168.30.0 0.0.0.15 192.168.20.0 0.0.0.31 echo-reply
 220 deny ip any any
interface vlan 30
 ip access-group SERVERS-IN in
```

**Design notes**

- **Network devices as destinations** (TFTP, SNMP): HQ management 192.168.99.0/28, branch management 192.168.199.0/29, the transit range 10.0.0.0/27 (the routers' source addresses), R-EDGE-HQ Loopback10 and the DSWs themselves – a packet to the switch's own SVI address (192.168.30.2/.3, `0.0.0.1` covers exactly both) is also filtered by the inbound ACL on that SVI.
- **TFTP without a port.** After the first packet to UDP 69 the server continues from a new, random port; an entry with `eq 69` would pass only the first packet and the transfer would stall.
- **Syslog needs nothing** – it is one-way UDP.
- **Safety net while testing:** if RADIUS answers were blocked by mistake, logins fall back to the local user – no lock-out.

**Verification**

| Test | Result | Entry |
|---|---|---|
| PC-OFFICE1: `nslookup www.enterprise.example` | ✅ 192.168.100.4 | 20 |
| ASW1 console: RADIUS user | ✅ | 80 |
| ASW1: `copy running-config tftp:` → `ASW1_2026-12-10_v2.cfg` | ✅ `!!` `[OK - 7896 bytes]` | 100 |
| SRV-SNMP: Get sysDescr on 192.168.99.4 | ✅ `C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE4` | 140 |
| PC-IT1: `ping 192.168.30.4` | ✅ TTL 127 | 210 |
| **SRV-DNS: `ping 192.168.10.6`** (PC-OFFICE1) | ❌ `Reply from 192.168.30.3: Destination host unreachable` – servers do not open connections to users | 220 |
| DSW2: `show standby brief` | Vl30 Active | 10 |

The unreachable comes from 192.168.30.3 – DSW2's own address, not the virtual IP – so it also reveals which switch filters (the reason for `no ip unreachables`, not available in Packet Tracer).

#### MGMT-IN – VLAN 99 (DSW1 and DSW2, `interface vlan 99`, in)

Traffic from VLAN 99 is sent by the network devices themselves: ASW1 (.4) and ASW2 (.5). One more flow enters here: IT managing a DSW through its VLAN 99 address when the **other** DSW is the gateway for VLAN 20 – see the note below the ACL.

| Devices open | Devices answer |
|---|---|
| NTP → SRV-NTP (123) | SNMP → SRV-SNMP (from port 161) |
| Syslog → SRV-SYSLOG (514) | SSH → IT (from port 22) |
| RADIUS → SRV-AAA (1645/1646) | ping → IT (echo-reply) |
| TFTP → SRV-TFTP (all UDP ports) | |
| IT → DSW1/DSW2 SSH and ping (routed in by the peer DSW) | |

```
ip access-list extended MGMT-IN
 remark --- control plane: HSRP ---
 10 permit udp 192.168.99.0 0.0.0.15 host 224.0.0.102 eq 1985
 remark --- services used by network devices ---
 20 permit udp 192.168.99.0 0.0.0.15 host 192.168.30.5 eq 123
 30 permit udp 192.168.99.0 0.0.0.15 host 192.168.30.6 eq 514
 40 permit udp 192.168.99.0 0.0.0.15 host 192.168.30.7 eq 1645
 50 permit udp 192.168.99.0 0.0.0.15 host 192.168.30.7 eq 1646
 60 permit udp 192.168.99.0 0.0.0.15 host 192.168.30.8
 remark --- replies to management ---
 70 permit udp 192.168.99.0 0.0.0.15 eq snmp host 192.168.30.9
 80 permit tcp 192.168.99.0 0.0.0.15 eq 22 192.168.20.0 0.0.0.31
 90 permit icmp 192.168.99.0 0.0.0.15 192.168.20.0 0.0.0.31 echo-reply
 remark --- IT administration of the DSWs, routed in by the peer DSW ---
 100 permit tcp 192.168.20.0 0.0.0.31 192.168.99.2 0.0.0.1 eq 22
 110 permit icmp 192.168.20.0 0.0.0.31 192.168.99.2 0.0.0.1 echo
 120 deny ip any any
interface vlan 99
 ip access-group MGMT-IN in
```

- **Management of the DSWs themselves (entries 100–110).** DSW2 is the gateway for VLAN 20, so an SSH session from PC-IT1 to DSW1 (192.168.99.2) is routed by DSW2 into VLAN 99 and enters DSW1 **inbound on Vlan99** – where MGMT-IN, written for traffic *from* VLAN 99, denied it. The phase 4 tests used SSH to ASW1, which has no SVI ACL, so this was found only in the final audit. Wildcard `0.0.0.1` on .2 matches exactly .2 and .3 – the two DSWs and nothing else.
- **One segment ACL per packet.** A Syslog message from ASW1 passes MGMT-IN on the way in; it leaves through Vlan30 toward SRV-SYSLOG, where there is no outbound ACL – SERVERS-IN only filters what the servers send. Each packet passes the segment ACL where it enters L3 on the sender's side.

**Verification** (counters on DSW1, HSRP active for VLAN 99)

| Test | Result | Entry (matches) |
|---|---|---|
| PC-IT1: SSH to ASW1 as the RADIUS user | ✅ | 80 (30), 40 RADIUS (2) |
| SRV-SNMP: Get sysDescr on 192.168.99.4 | ✅ | 70 (1) |
| ASW1: `copy running-config tftp:` → `ASW1_2026-12-10_v3.cfg` | ✅ `[OK - 7896 bytes]` | 60 (2) |
| ASW1: `conf t` / `end` → SRV-SYSLOG | ✅ `%SYS-5-CONFIG_I` from 192.168.99.4 | 30 (1) |
| NTP (ASW1, ASW2) | ✅ synchronized | 20 (79) |
| **ASW1: `ping 192.168.10.6`** | ❌ `UUUUU` – ICMP unreachable from DSW1: a switch cannot reach a user VLAN | 120 |
| DSW1: `show standby brief` | Vl99 Active | 10 (311) |
| PC-IT1: SSH to DSW1 (192.168.99.2) and DSW2 (.3) – final audit | ✅ after entries 100–110 were added (before: timeout, 35 matches on 120) | 100 |

**Finding closed in the final audit.** Entry 120 once counted 112 matches – far more than the 5 pings of the negative test – while Packet Tracer time was being fast-forwarded. In the final audit the counters were cleared and read again after about two minutes: entry 10 (HSRP) 127 matches, entry 20 (NTP) 16, entry 120 **0**. With the current configuration nothing in VLAN 99 is denied; the earlier source was not identified (Packet Tracer has no `log` on ACLs).

#### BRANCH-IN and BRANCH-MGMT-IN – R-BRANCH (Gi0/0.50 and Gi0/0.199, in)

The same patterns as OFFICE-IN and MGMT-IN, without HSRP (one router).

```
ip access-list extended BRANCH-IN
 remark --- control plane: DHCP (local pool on R-BRANCH) ---
 10 permit udp any eq bootpc any eq bootps
 remark --- HQ services ---
 20 permit udp 192.168.50.0 0.0.0.31 host 192.168.30.4 eq domain
 30 permit tcp 192.168.50.0 0.0.0.31 host 192.168.30.4 eq domain
 40 permit tcp 192.168.50.0 0.0.0.31 host 192.168.100.4 eq www
 50 permit tcp 192.168.50.0 0.0.0.31 host 192.168.100.4 eq 443
 60 permit tcp 192.168.50.0 0.0.0.31 host 192.168.100.5 eq smtp
 70 permit tcp 192.168.50.0 0.0.0.31 host 192.168.100.5 eq pop3
 remark --- troubleshooting: ping the gateway, answer IT ---
 80 permit icmp 192.168.50.0 0.0.0.31 host 192.168.50.1 echo
 90 permit icmp 192.168.50.0 0.0.0.31 192.168.20.0 0.0.0.31 echo-reply
 remark --- no other internal networks ---
 100 deny ip any 10.0.0.0 0.255.255.255
 110 deny ip any 172.16.0.0 0.15.255.255
 120 deny ip any 192.168.0.0 0.0.255.255
 remark --- Internet (via HQ) ---
 130 permit ip 192.168.50.0 0.0.0.31 any
 140 deny ip any any

ip access-list extended BRANCH-MGMT-IN
 remark --- services used by network devices ---
 10 permit udp 192.168.199.0 0.0.0.7 host 192.168.30.5 eq 123
 20 permit udp 192.168.199.0 0.0.0.7 host 192.168.30.6 eq 514
 30 permit udp 192.168.199.0 0.0.0.7 host 192.168.30.7 eq 1645
 40 permit udp 192.168.199.0 0.0.0.7 host 192.168.30.7 eq 1646
 50 permit udp 192.168.199.0 0.0.0.7 host 192.168.30.8
 remark --- replies to management ---
 60 permit udp 192.168.199.0 0.0.0.7 eq snmp host 192.168.30.9
 70 permit tcp 192.168.199.0 0.0.0.7 eq 22 192.168.20.0 0.0.0.31
 80 permit icmp 192.168.199.0 0.0.0.7 192.168.20.0 0.0.0.31 echo-reply
 90 deny ip any any

interface g0/0.50
 ip access-group BRANCH-IN in
interface g0/0.199
 ip access-group BRANCH-MGMT-IN in
```

**Verification**

| Test | Result |
|---|---|
| PC-BRANCH1: DHCP renew | ✅ |
| PC-BRANCH1: `http://www.enterprise.example` | ✅ |
| PC-BRANCH1: `ping 198.51.100.1` (Internet via HQ) | ✅ |
| PC-BRANCH1: `ping 192.168.10.6` (PC-OFFICE1) | ❌ denied |
| PC-IT1: SSH to SW-BRANCH (192.168.199.2) as the RADIUS user – RADIUS over the WAN | ✅ |
| SW-BRANCH: `conf t` / `end` → `%SYS-5-CONFIG_I` on SRV-SYSLOG from 192.168.199.2 | ✅ |
| SW-BRANCH: `ping 192.168.10.6` | ❌ denied |

#### ACL summary

| ACL | Where | Purpose |
|---|---|---|
| NAT-INSIDE | R-EDGE-HQ NAT | which sources are translated |
| VTY-MGMT | all seven devices, VTY | SSH only from VLAN 20 IT |
| OUTSIDE-IN | R-EDGE-HQ Gi0/0 in | anti-spoofing, published services, return traffic |
| DMZ-IN | R-EDGE-HQ Vlan100 in | DMZ answers and needed services only, never into the campus |
| GUEST-IN | DSW1/DSW2 Vlan40 in | DHCP, HSRP, public DNS, web to the Internet |
| OFFICE-IN | DSW1/DSW2 Vlan10 in | internal services, Internet |
| IT-IN | DSW1/DSW2 Vlan20 in | as OFFICE plus device and server administration |
| SERVERS-IN | DSW1/DSW2 Vlan30 in | server answers, DNS/NTP upstream, TFTP and SNMP to devices |
| MGMT-IN | DSW1/DSW2 Vlan99 in | device services (NTP, Syslog, RADIUS, TFTP) and replies to management |
| BRANCH-IN | R-BRANCH Gi0/0.50 in | branch users |
| BRANCH-MGMT-IN | R-BRANCH Gi0/0.199 in | branch device management |

Every segment has one inbound ACL on its gateway; every user and device segment is denied access to the others except for the flows in the [traffic matrix](#access-control-lists-acls).

---

## Final audit

Before publishing, I compared the `show running-config` of all eight devices with this README, line by line, and then tested every segment again – positive and negative tests. The idea was simple: if the README says something, the device must show it. It found more than I expected.

**Findings**

| What was found | Why it matters | Fix |
|---|---|---|
| **No ACL was bound to any SVI** – DSW1 and DSW2 Vlan10–99 and R-EDGE-HQ Vlan100 had no `ip access-group` in the running- or startup-config. ACLs on physical interfaces and subinterfaces (R-EDGE-HQ Gi0/0, R-BRANCH Gi0/0.50/.199) were intact | The whole campus segmentation was gone after the .pkt file had been reopened, although every ACL test had passed while the lab was running | Packet Tracer limitation, reproduced on purpose: after `ip access-group` on an SVI the ACL filters (PC-OFFICE1 → 192.168.30.4 *Destination host unreachable* from 192.168.10.2, counters increase), but the line never appears in the running-config, so `copy run start` and saving the file lose it – after reopening, the same ping passes. A clean `write erase` + reload did not change it. The bindings are kept in [`configs/apply-after-opening.txt`](configs/apply-after-opening.txt) and applied after opening the lab; on real IOS they would be part of the configuration |
| SSH from PC-IT1 to DSW1 (192.168.99.2) timed out | The other DSW routes the session into VLAN 99, where MGMT-IN (written for traffic *from* VLAN 99) denied it | MGMT-IN entries 100–110 – see [MGMT-IN](#mgmt-in--vlan-99-dsw1-and-dsw2-interface-vlan-99-in) |
| HSRP ran on the default 3 s / 10 s, not 1 s / 3 s as designed. The running-config showed `standby 0 timers 1 3` | `standby timers 1 3` was entered without a group number and configured group 0, which does not exist | `standby <group> timers 1 3` on every group. `show standby` then also showed that the standby router uses the timers of the active one: `Hello time 3 sec (cfgd 1 sec)` until both sides were fixed. Like the SVI ACLs, Packet Tracer applies the per-group timers but does not write them to the running-config, so they are in [`configs/apply-after-opening.txt`](configs/apply-after-opening.txt) as well |
| DSW1/DSW2 still carried leftovers of experiments (filters and HSRP groups of a removed feature) that `no` commands could not delete | A configuration that does not match its documentation | Both DSWs rebuilt from a clean configuration (`write erase`, reload, paste), one at a time – HSRP kept the gateways up |
| Routers' console had `transport output none`; R-EDGE-HQ console had no `login authentication default` | The README described settings that were not there | Set as documented. (`exec-timeout 10 0` looked missing everywhere too – it is the IOS default, so the running-config never shows it.) |
| `username … secret` on the three 2960s without `privilege 15` | The local fallback account logs in at privilege 1 on the access switches | Packet Tracer limitation: the 2960 accepts `username … privilege 15 secret …` but keeps the account without it. Documented; `enable secret` still protects privileged mode |
| R-EDGE-HQ: `no passive-interface Loopback10` | The README says the loopback stays passive; an OSPF hello on a loopback is pointless | `passive-interface Loopback10` |
| R-BRANCH Gi0/0.999 had no `encapsulation dot1Q 999 native` | The native VLAN subinterface did nothing | Configured |
| ASW1: DAI not enabled for VLAN 40 | One DHCP-only VLAN without ARP inspection | `ip arp inspection vlan 40` – after which Packet Tracer wrote the list as `10,20,99,99` (VLAN 40 would be lost when the file is reopened). Entering the whole list at once (`ip arp inspection vlan 10,20,40,99`) is written correctly |
| PUBLIC-DNS record `www.isp.example.com` instead of `www.isp.example` | The guest DNS test returned *Non-existent domain* | Record corrected |
| OUTSIDE-IN: a remark sat above the inserted ttl-exceeded entry; old remarks still mentioned removed devices; ASW2 Fa0/7 description had an old server name | Misleading configuration | ACLs entered again in order; descriptions on every used access port |

**Regression tests after the fixes**

| # | From | Test | Result |
|---|---|---|---|
| G1–G6 | LAPTOP-GUEST | DHCP, public DNS, NAT, internal DNS, Internet ping, SRV-WEB by private address | ✅ see [GUEST-IN](#guest-in--guest-vlan-40-dsw1-and-dsw2-interface-vlan-40-in) |
| O1 | PC-OFFICE1 | `nslookup www.enterprise.example` | ✅ 192.168.100.4 (split DNS) |
| O2 | PC-OFFICE1 | `http://www.enterprise.example` | ✅ page from SRV-WEB |
| O3 | PC-OFFICE1 | `ping 198.51.100.1` | ✅ TTL 253 |
| O4 | PC-OFFICE1 | SSH to ASW1 (192.168.99.4) | ❌ timed out – OFFICE-IN |
| I1 | PC-IT1 | SSH to R-EDGE-HQ (10.10.10.10) as the RADIUS user | ✅ |
| I2 | PC-IT1 | SSH to SW-BRANCH (192.168.199.2) – RADIUS over the WAN | ✅ |
| I3 | PC-IT1 | SSH to DSW1 (192.168.99.2) and DSW2 (.3) | ✅ after the MGMT-IN fix |
| I4 | PC-IT1 | `ping 192.168.10.6` (PC-OFFICE1) | ✅ TTL 127 |
| I5 | PC-IT1 | `ping 192.168.50.6` (PC-BRANCH1) | ✅ TTL 125 |
| B1 | PC-BRANCH1 | `nslookup www.enterprise.example` | ✅ 192.168.100.4 – HQ DNS over the WAN |
| B2 | PC-BRANCH1 | `ping 198.51.100.1` | ✅ Internet through HQ |
| B3 | PC-BRANCH1 | `ping 192.168.10.6` | ❌ unreachable from 192.168.50.1 – BRANCH-IN |
| S1 | SRV-DNS | `ping 192.168.10.6` | ❌ unreachable from 192.168.30.3 – SERVERS-IN |
| D1 | SRV-WEB | `ping 192.168.10.6` | ❌ unreachable from 192.168.100.1 – DMZ-IN |
| M1 | ASW1 | `show ntp status` | ✅ synchronized to 192.168.30.5, stratum 2 |
| M2 | ASW1 | `ping 192.168.10.6` | ❌ `.UUUU` – MGMT-IN |
| X1 | PUBLIC-DNS (outside) | `http://203.0.113.2` | ✅ page from SRV-WEB (static PAT) |
| X2 | PUBLIC-DNS (outside) | `http://203.0.113.2:110` | ❌ Request Timeout – OUTSIDE-IN |
| H1 | DSW1, DSW2 | `show standby` | ✅ DSW1 active for 10/40/99, DSW2 for 20/30, all groups 1 s / 3 s |
| R1 | DSW1, DSW2 | `show ip ospf neighbor` | ✅ 1.1.1.1 FULL |

All tests were run with `configs/apply-after-opening.txt` applied.

## Lessons learned

- **"Configured" is not "verified".** A trunk I was sure I had configured on SW-BRANCH was still in DTP *dynamic auto*; `show interfaces switchport` found it before it caused a problem in phase 2. Since then every step ends with a `show` command, and the README only contains output I actually saw.
- **Never log out of the only session.** I locked myself out of R-EDGE-HQ with credentials that did not work. Now new logins are always tested from a second session (SSH from another host) while the console stays open – the same rule applies to ACLs on remote devices.
- **Think in flows, not in lines.** Most ACL problems are about the way back: replies pass the ACL of the segment they come from, an inbound ACL on an SVI also filters HSRP hellos and DHCP, and on the outside interface the ACL sees the public address because it runs before NAT. Writing the traffic matrix first made the ACLs straightforward.
- **Test a control by attacking it.** DHCP snooping only became convincing when the rogue DHCP server won with snooping off and lost with snooping on. Port security showed its value in the Syslog message that named the MAC address and the port.
- **Audit against your own documentation.** Comparing every running-config with the README found eleven differences – among them ACLs that were not saved with the file, HSRP timers configured on a group that does not exist, and a management path blocked by my own ACL. None of them had been caught by the earlier tests. A control is proven only by traffic: GUEST-IN had been "verified" with a test that did not need a guest, and SSH had been tested to ASW1 but never to the DSWs.
- **Know where the simulator ends.** Packet Tracer accepted DAI but never inspected a packet, has no `log` on ACLs and no `ntp source`. I learned to check counters and simulation mode before trusting a result, and to document the gap instead of hiding it – and once my own conclusion (RADIUS over SSH "not supported") turned out to be wrong and had to be corrected.

## Repository structure

```
enterprise-campus-network/
├── README.md
├── enterprise-campus-network.pkt
├── docs/
│   ├── topology.svg      ← logical design diagram
│   ├── physical-topology.svg ← cabling with interface names
│   └── topology-pt.png   ← Packet Tracer screenshot
└── configs/
    ├── R-EDGE-HQ.txt, R-BRANCH.txt, ISP.txt,
    │   DSW1.txt, DSW2.txt, ASW1.txt, ASW2.txt, SW-BRANCH.txt
    │                     ← sanitized `show running-config` per device
    └── apply-after-opening.txt ← commands Packet Tracer does not save
```

## Tools

- Cisco Packet Tracer 9.0
- Claude (Anthropic) – tutor during the build and assistant for writing this documentation
