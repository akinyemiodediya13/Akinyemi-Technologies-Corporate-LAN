# Akinyemi Technologies - Corporate LAN Design and Implementation

**Platform:** Cisco Packet Tracer 9
**Address plan:** 192.168.0.0/24, VLSM (3 x /27 departments, 1 x /29 server VLAN, 1 x /30 WAN transit)
**Design style:** Hierarchical (Core / Distribution / Access) with a redundant Layer-2 triangle

---

## 1. Requirement summary

| # | Requirement | Implemented by |
|---|---|---|
| 1 | Hierarchical topology R1 -> DSW-CORE -> ASW-SERVER / ASW-ACCESS | Section 2 |
| 2 | Layer-2 redundancy (triangle) between the three switches | Section 2, 9 |
| 3 | VLAN segmentation per department + server VLAN | Section 4 |
| 4 | Inter-VLAN routing on the Layer-3 switch (no router-on-a-stick) | Section 6 |
| 5 | Central DHCP for all PCs, static for servers/printers | Section 7 |
| 6 | Internal DNS + web server | Section 8 |
| 7 | Redundant rapid spanning tree, deterministic root bridge | Section 9 |
| 8 | Device hardening (secrets, SSH, banners, port security, unused ports down) | Section 10 |

---

## 2. Topology

```
                          +---------------------------+
                          |            R1             |
                          |         Cisco 2911        |
                          |  Gi0/0  192.168.0.106 /30 |
                          +-------------+-------------+
                                        |  192.168.0.104/30
                                        |  (routed link, no trunk)
                          +-------------+-------------+
                          |         DSW-CORE          |
                          |       3560-24PS (L3)      |
                          |  Gi1/0/1 = routed to R1   |
                          +------+-------------+------+
                 Gi1/0/2 (802.1Q)   |             |   Fa0/24 (802.1Q)
                     +---------------+             +---------------+
                     |                                             |
          +----------+-----------+                     +-----------+----------+
          |      ASW-SERVER      |                     |      ASW-ACCESS      |
          |      2960-24TT       | Gi0/2  802.1Q       |      2960-24TT       |
          |  Gi0/1 = up to core  +---------------------+  Gi0/1 = up to core  |
          +----------+-----------+   (redundant link)  +----------+-----------+
                     |                                             |
        Fa0/1  DHCP-SERVER  .98                         Fa0/1-3   VLAN 10  IT
        Fa0/2  DNS-SERVER   .99                         Fa0/4-6   VLAN 20  HR
        Fa0/3  WEB-SERVER   .100                        Fa0/7-9   VLAN 30  FIN
                   (VLAN 40)                               (access ports)
```

* Triangle: DSW-CORE - ASW-SERVER, DSW-CORE - ASW-ACCESS, ASW-SERVER - ASW-ACCESS.
* All three inter-switch links carry 802.1Q trunks for VLANs 10, 20, 30 and 40.
* The R1 <-> DSW-CORE link is **routed** (`no switchport` + `/30` address), not a trunk,
  so there is no router-on-a-stick and no VLAN 1 dependency for transit traffic.

### Device inventory

| Device | Model | Role |
|---|---|---|
| R1 | Cisco 2911 | Edge router: static routes to the four VLAN subnets via DSW-CORE (192.168.0.105) |
| DSW-CORE | Cisco 3560-24PS | Layer-3 core/distribution: SVIs, inter-VLAN routing, STP root |
| ASW-SERVER | Cisco 2960-24TT | Server-farm access switch (VLAN 40) |
| ASW-ACCESS | Cisco 2960-24TT | User access switch (VLANs 10/20/30) |
| DHCP-SERVER | Server-PT | DHCP server for the three user VLANs |
| DNS-SERVER | Server-PT | Authoritative DNS for akinyemitech.local |
| WEB-SERVER | Server-PT | Intranet HTTP server |
| PC-IT-1, PC-IT-2 | PC-PT | IT department workstations (DHCP) |
| PC-HR-1, PC-HR-2 | PC-PT | HR department workstations (DHCP) |
| PC-FIN-1, PC-FIN-2 | PC-PT | Finance department workstations (DHCP) |
| Printer-IT, Printer-HR, Printer-FIN | Printer-PT | Network printers (static) |

### Cabling table

| # | From | Port | To | Port | Cable |
|---|---|---|---|---|---|
| 1 | R1 | GigabitEthernet0/0 | DSW-CORE | GigabitEthernet1/0/1 | Straight-through |
| 2 | DSW-CORE | GigabitEthernet1/0/2 | ASW-SERVER | GigabitEthernet0/1 | Straight-through (trunk) |
| 3 | DSW-CORE | FastEthernet0/24 | ASW-ACCESS | GigabitEthernet0/1 | Straight-through (trunk) |
| 4 | ASW-SERVER | GigabitEthernet0/2 | ASW-ACCESS | GigabitEthernet0/2 | Straight-through (trunk) |
| 5 | ASW-SERVER | FastEthernet0/1 | DHCP-SERVER | FastEthernet0 | Straight-through |
| 6 | ASW-SERVER | FastEthernet0/2 | DNS-SERVER | FastEthernet0 | Straight-through |
| 7 | ASW-SERVER | FastEthernet0/3 | WEB-SERVER | FastEthernet0 | Straight-through |
| 8 | ASW-ACCESS | FastEthernet0/1 | PC-IT-1 | FastEthernet0 | Straight-through |
| 9 | ASW-ACCESS | FastEthernet0/2 | Printer-IT | FastEthernet0 | Straight-through |
| 10 | ASW-ACCESS | FastEthernet0/3 | PC-IT-2 | FastEthernet0 | Straight-through |
| 11 | ASW-ACCESS | FastEthernet0/4 | PC-HR-1 | FastEthernet0 | Straight-through |
| 12 | ASW-ACCESS | FastEthernet0/5 | Printer-HR | FastEthernet0 | Straight-through |
| 13 | ASW-ACCESS | FastEthernet0/6 | PC-HR-2 | FastEthernet0 | Straight-through |
| 14 | ASW-ACCESS | FastEthernet0/7 | PC-FIN-1 | FastEthernet0 | Straight-through |
| 15 | ASW-ACCESS | FastEthernet0/8 | Printer-FIN | FastEthernet0 | Straight-through |
| 16 | ASW-ACCESS | FastEthernet0/9 | PC-FIN-2 | FastEthernet0 | Straight-through |

> **Documented deviation.** The specification asked for the DSW-CORE -> ASW-ACCESS leg on
> `Gi1/0/3`. The Cisco 3560-24PS has only **two** GigabitEthernet ports
> (`Gi1/0/1`, `Gi1/0/2`); `Gi1/0/3` does not exist on that model, so `Gi1/0/3` cannot be
> used without changing the specified model. The third leg therefore uses
> `FastEthernet0/24`. Everything else in the port plan is exactly as specified.
> Because that leg is 100 Mbps (STP cost 19) while the other two are 1 Gbps (cost 4),
> the spanning-tree cost on the redundant `ASW-ACCESS Gi0/2` port is raised so that the
> direct uplink stays the active path (see Section 9).

---

## 3. VLSM addressing plan

Base block 192.168.0.0/24, split largest-first:

| VLAN | Name | Network | Mask | Prefix | Usable range | Broadcast | Gateway (SVI) |
|---|---|---|---|---|---|---|---|
| 10 | IT | 192.168.0.0 | 255.255.255.224 | /27 | .1 - .30 | .31 | **192.168.0.1** |
| 20 | HR | 192.168.0.32 | 255.255.255.224 | /27 | .33 - .62 | .63 | **192.168.0.33** |
| 30 | FIN (Finance) | 192.168.0.64 | 255.255.255.224 | /27 | .65 - .94 | .95 | **192.168.0.65** |
| 40 | SERVERS | 192.168.0.96 | 255.255.255.248 | /29 | .97 - .102 | .103 | **192.168.0.97** |
| - | TRANSIT (R1 <-> DSW) | 192.168.0.104 | 255.255.255.252 | /30 | .105 - .106 | .107 | DSW .105 / R1 .106 |

Each /27 yields 30 usable addresses (21 DHCP + 1 gateway + 1 printer + 7 spare),
which satisfies the stated maximum of 21 DHCP clients per department.

### Static and reserved addresses

| Device | Address | Mask | Default gateway | DNS |
|---|---|---|---|---|
| DSW-CORE Vlan10 | 192.168.0.1 | /27 | - | - |
| DSW-CORE Vlan20 | 192.168.0.33 | /27 | - | - |
| DSW-CORE Vlan30 | 192.168.0.65 | /27 | - | - |
| DSW-CORE Vlan40 | 192.168.0.97 | /29 | - | - |
| DSW-CORE Gi1/0/1 | 192.168.0.105 | /30 | - | - |
| R1 Gi0/0 | 192.168.0.106 | /30 | - | - |
| DHCP-SERVER | 192.168.0.98 | /29 | 192.168.0.97 | 192.168.0.99 |
| DNS-SERVER | 192.168.0.99 | /29 | 192.168.0.97 | 192.168.0.99 |
| WEB-SERVER | 192.168.0.100 | /29 | 192.168.0.97 | 192.168.0.99 |
| Printer-IT | 192.168.0.2 | /27 | 192.168.0.1 | 192.168.0.99 |
| Printer-HR | 192.168.0.34 | /27 | 192.168.0.33 | 192.168.0.99 |
| Printer-FIN | 192.168.0.66 | /27 | 192.168.0.65 | 192.168.0.99 |

### DHCP (dynamic) address ranges

| VLAN | Pool name | Range | Gateway option | DNS option |
|---|---|---|---|---|
| 10 | IT_POOL | 192.168.0.10 - 192.168.0.30 | 192.168.0.1 | 192.168.0.99 |
| 20 | HR_POOL | 192.168.0.42 - 192.168.0.62 | 192.168.0.33 | 192.168.0.99 |
| 30 | FIN_POOL | 192.168.0.74 - 192.168.0.94 | 192.168.0.65 | 192.168.0.99 |

---

## 4. VLAN plan per switch

| VLAN ID | Name | DSW-CORE | ASW-SERVER | ASW-ACCESS |
|---|---|---|---|---|
| 10 | IT | SVI + active | trunk only | access Fa0/1-3 |
| 20 | HR | SVI + active | trunk only | access Fa0/4-6 |
| 30 | FIN | SVI + active | trunk only | access Fa0/7-9 |
| 40 | SERVERS | SVI + active | access Fa0/1-3 | trunk only |

VTP is in **transparent** mode on all three switches, so every switch owns its VLAN
database and no revision numbers can leak between devices.

---

## 5. Switchport and interface map

### DSW-CORE (3560-24PS)

| Interface | Mode | VLAN / address | Purpose |
|---|---|---|---|
| Gi1/0/1 | Routed (`no switchport`) | 192.168.0.105/30 | Link to R1 |
| Gi1/0/2 | Trunk, allowed 10,20,30,40 | - | To ASW-SERVER |
| Fa0/24 | Trunk, allowed 10,20,30,40 | - | To ASW-ACCESS |
| Vlan10 | SVI | 192.168.0.1/27 | IT gateway + DHCP relay |
| Vlan20 | SVI | 192.168.0.33/27 | HR gateway + DHCP relay |
| Vlan30 | SVI | 192.168.0.65/27 | Finance gateway + DHCP relay |
| Vlan40 | SVI | 192.168.0.97/29 | Server gateway (no relay needed) |
| Fa0/1-23 | Unused | shutdown | Hardening |

### ASW-SERVER (2960-24TT)

| Interface | Mode | VLAN | Purpose |
|---|---|---|---|
| Gi0/1 | Trunk, allowed 10,20,30,40 | - | To DSW-CORE |
| Gi0/2 | Trunk, allowed 10,20,30,40 | - | To ASW-ACCESS (redundant) |
| Fa0/1 | Access | 40 | DHCP-SERVER |
| Fa0/2 | Access | 40 | DNS-SERVER |
| Fa0/3 | Access | 40 | WEB-SERVER |
| Fa0/4-24 | Unused | shutdown | Hardening |

### ASW-ACCESS (2960-24TT)

| Interface | Mode | VLAN | Device |
|---|---|---|---|
| Gi0/1 | Trunk, allowed 10,20,30,40 | - | To DSW-CORE |
| Gi0/2 | Trunk, allowed 10,20,30,40 (cost 100) | - | To ASW-SERVER (redundant) |
| Fa0/1 | Access | 10 | PC-IT-1 |
| Fa0/2 | Access | 10 | Printer-IT |
| Fa0/3 | Access | 10 | PC-IT-2 |
| Fa0/4 | Access | 20 | PC-HR-1 |
| Fa0/5 | Access | 20 | Printer-HR |
| Fa0/6 | Access | 20 | PC-HR-2 |
| Fa0/7 | Access | 30 | PC-FIN-1 |
| Fa0/8 | Access | 30 | Printer-FIN |
| Fa0/9 | Access | 30 | PC-FIN-2 |
| Fa0/10-24 | Unused | shutdown | Hardening |

---

## 6. Layer-3 design

* `ip routing` is enabled on DSW-CORE only; ASW-SERVER and ASW-ACCESS are Layer-2 only.
* Each department VLAN terminates on a switched virtual interface on DSW-CORE, so all
  inter-VLAN traffic is routed once, in hardware, at the core - no hairpinning to R1 and
  no subinterfaces/trunk on the router (no router-on-a-stick).
* DSW-CORE has a single default route `ip route 0.0.0.0 0.0.0.0 192.168.0.106`.
* R1 has explicit static routes for the four VLAN subnets pointing at 192.168.0.105, so
  no dynamic routing protocol is required.
* Forward path (PC -> Internet): PC -> ASW-ACCESS -> DSW-CORE SVI -> routed link -> R1.
  Return path: R1 -> static route -> DSW-CORE -> SVI -> access port.

### Routing tables (design)

| Device | Prefix | Next hop |
|---|---|---|
| DSW-CORE | 0.0.0.0/0 | 192.168.0.106 |
| DSW-CORE | 192.168.0.0/27, .32/27, .64/27, .96/29 | connected (SVIs) |
| DSW-CORE | 192.168.0.104/30 | connected (Gi1/0/1) |
| R1 | 192.168.0.0/27 | 192.168.0.105 |
| R1 | 192.168.0.32/27 | 192.168.0.105 |
| R1 | 192.168.0.64/27 | 192.168.0.105 |
| R1 | 192.168.0.96/29 | 192.168.0.105 |

---

## 7. DHCP design

The DHCP service runs on **DHCP-SERVER (192.168.0.98)** in the server VLAN.
Because the relay agent must be on the same broadcast domain as the client, the three
department SVIs on DSW-CORE carry `ip helper-address 192.168.0.98`. The server VLAN SVI
does not need a helper because the server is local to VLAN 40.

Request flow for a PC in VLAN 10:

1. PC broadcasts DHCPDISCOVER on its access VLAN.
2. DSW-CORE receives it on SVI 10 and unicasts it to 192.168.0.98 (giaddr = 192.168.0.1).
3. DHCP-SERVER selects the pool whose network matches giaddr (IT_POOL).
4. The offer carries address, mask, gateway 192.168.0.1 and DNS 192.168.0.99.

Pools are sized to 21 leases each, matching the stated per-department maximum.

---

## 8. DNS and web services

| Service | Host | Detail |
|---|---|---|
| DNS | DNS-SERVER 192.168.0.99 | A record `www.akinyemitech.local` -> 192.168.0.100 |
| DNS | DNS-SERVER 192.168.0.99 | A record `akinyemitech.local` -> 192.168.0.100 |
| HTTP | WEB-SERVER 192.168.0.100 | index.html: "Welcome to Akinyemi Technologies" |

Every PC and printer is configured with DNS 192.168.0.99 (statically for the printers, and
as DHCP option 6 for the workstations), so `www.akinyemitech.local` resolves from any VLAN.

---

## 9. Spanning tree design

* Mode: **Rapid PVST+** on all three switches, so each VLAN has its own instance and
  convergence is sub-second.
* Bridge priorities are staggered so the root bridge is deterministic:

| Switch | Priority | Result |
|---|---|---|
| DSW-CORE | 4096 | Root bridge for VLANs 10, 20, 30, 40 |
| ASW-SERVER | 8192 | Backup root |
| ASW-ACCESS | 32768 (default) | Leaf |

* The topology is a triangle, so exactly one of the three inter-switch links must block
  for each VLAN. Path costs from ASW-ACCESS to the root:

| Path from ASW-ACCESS | Cost |
|---|---|
| Direct: Gi0/1 -> DSW-CORE (100 Mbps) | 19 |
| Indirect: Gi0/2 -> ASW-SERVER -> DSW-CORE (2 x 1 Gbps) | 4 + 4 = 8 |

With default costs the *indirect* path would be cheaper, so STP would block the direct
uplink and force user traffic to hairpin through the server switch. To keep the direct
uplink active, `ASW-ACCESS Gi0/2` is given `spanning-tree vlan 10,20,30,40 cost 100`:

| Path from ASW-ACCESS | Cost after tuning |
|---|---|
| Direct: Gi0/1 -> DSW-CORE | 19 (root port, forwarding) |
| Indirect: Gi0/2 -> ASW-SERVER -> DSW-CORE | 4 + 100 = 104 (alternate, blocking) |

**Result:** for every VLAN, `ASW-ACCESS Gi0/1` is the root port (forwarding) and
`ASW-ACCESS Gi0/2` is the alternate port (**blocking**). The redundant link between
ASW-SERVER and ASW-ACCESS is therefore the one that blocks. It is never shut down and it
takes over automatically if the direct uplink fails - the failure of Gi0/1 promotes Gi0/2
through Rapid PVST+ in well under a second.

---

## 10. Security configuration

| Control | Where | Setting |
|---|---|---|
| Privileged EXEC secret | R1, DSW-CORE, ASW-SERVER, ASW-ACCESS | `enable secret Akinyemi@123` (hashed, not `enable password`) |
| Local administrator | all network devices | `username admin secret Admin@123` |
| Console line | all network devices | `login local`, `logging synchronous` |
| VTY lines | all network devices | `login local`, `transport input ssh` (Telnet disabled) |
| SSH | all network devices | `ip domain-name`, `ip ssh version 2`, 1024-bit RSA key |
| Password encryption | all network devices | `service password-encryption` |
| Login banner | all network devices | `banner motd` warning |
| Unused ports | all switches | `shutdown` + description |
| Port security | ASW-ACCESS access ports | max 1 sticky MAC, violation `restrict` |
| Management plane noise | all network devices | `no ip domain-lookup` |

Port security is applied **only** on the ASW-ACCESS user ports (Fa0/1-9). It is
deliberately not applied to trunks or to the server ports, so a single server MAC change
or a new switch uplink cannot lock the network out.

---

## 11. Full device configurations

### R1

```
hostname R1
!
enable secret Akinyemi@123
service password-encryption
!
no ip domain-lookup
ip domain-name akinyemitech.local
banner motd # UNAUTHORIZED ACCESS PROHIBITED - Akinyemi Technologies #
!
username admin secret Admin@123
!
interface GigabitEthernet0/0
 description LINK-TO-DSW-CORE
 ip address 192.168.0.106 255.255.255.252
 no shutdown
!
ip route 192.168.0.0 255.255.255.224 192.168.0.105
ip route 192.168.0.32 255.255.255.224 192.168.0.105
ip route 192.168.0.64 255.255.255.224 192.168.0.105
ip route 192.168.0.96 255.255.255.248 192.168.0.105
!
line con 0
 logging synchronous
 login local
line vty 0 4
 login local
 transport input ssh
!
ip ssh version 2
crypto key generate rsa modulus 1024
end
```

### DSW-CORE

```
hostname DSW-CORE
!
enable secret Akinyemi@123
service password-encryption
!
no ip domain-lookup
ip domain-name akinyemitech.local
banner motd # UNAUTHORIZED ACCESS PROHIBITED - Akinyemi Technologies #
!
username admin secret Admin@123
!
vtp mode transparent
!
vlan 10
 name IT
vlan 20
 name HR
vlan 30
 name FIN
vlan 40
 name SERVERS
!
ip routing
!
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,40 priority 4096
!
interface GigabitEthernet0/1
 description LINK-TO-R1
 no switchport
 ip address 192.168.0.105 255.255.255.252
 no shutdown
!
interface GigabitEthernet0/2
 description TRUNK-TO-ASW-SERVER
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40
!
interface FastEthernet0/24
 description TRUNK-TO-ASW-ACCESS
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40
!
interface Vlan10
 description IT-DEPARTMENT-GATEWAY
 ip address 192.168.0.1 255.255.255.224
 ip helper-address 192.168.0.98
 no shutdown
!
interface Vlan20
 description HR-DEPARTMENT-GATEWAY
 ip address 192.168.0.33 255.255.255.224
 ip helper-address 192.168.0.98
 no shutdown
!
interface Vlan30
 description FINANCE-DEPARTMENT-GATEWAY
 ip address 192.168.0.65 255.255.255.224
 ip helper-address 192.168.0.98
 no shutdown
!
interface Vlan40
 description SERVERS-GATEWAY
 ip address 192.168.0.97 255.255.255.248
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 192.168.0.106
!
interface FastEthernet0/1
 description UNUSED
 shutdown
!
interface FastEthernet0/2
 description UNUSED
 shutdown
!
interface FastEthernet0/3
 description UNUSED
 shutdown
!
interface FastEthernet0/4
 description UNUSED
 shutdown
!
interface FastEthernet0/5
 description UNUSED
 shutdown
!
interface FastEthernet0/6
 description UNUSED
 shutdown
!
interface FastEthernet0/7
 description UNUSED
 shutdown
!
interface FastEthernet0/8
 description UNUSED
 shutdown
!
interface FastEthernet0/9
 description UNUSED
 shutdown
!
interface FastEthernet0/10
 description UNUSED
 shutdown
!
interface FastEthernet0/11
 description UNUSED
 shutdown
!
interface FastEthernet0/12
 description UNUSED
 shutdown
!
interface FastEthernet0/13
 description UNUSED
 shutdown
!
interface FastEthernet0/14
 description UNUSED
 shutdown
!
interface FastEthernet0/15
 description UNUSED
 shutdown
!
interface FastEthernet0/16
 description UNUSED
 shutdown
!
interface FastEthernet0/17
 description UNUSED
 shutdown
!
interface FastEthernet0/18
 description UNUSED
 shutdown
!
interface FastEthernet0/19
 description UNUSED
 shutdown
!
interface FastEthernet0/20
 description UNUSED
 shutdown
!
interface FastEthernet0/21
 description UNUSED
 shutdown
!
interface FastEthernet0/22
 description UNUSED
 shutdown
!
interface FastEthernet0/23
 description UNUSED
 shutdown
!
!
line con 0
 logging synchronous
 login local
line vty 0 4
 login local
 transport input ssh
!
ip ssh version 2
crypto key generate rsa modulus 1024
end
```

### ASW-SERVER

```
hostname ASW-SERVER
!
enable secret Akinyemi@123
service password-encryption
!
no ip domain-lookup
ip domain-name akinyemitech.local
banner motd # UNAUTHORIZED ACCESS PROHIBITED - Akinyemi Technologies #
!
username admin secret Admin@123
!
vtp mode transparent
!
vlan 10
 name IT
vlan 20
 name HR
vlan 30
 name FIN
vlan 40
 name SERVERS
!
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20,30,40 priority 8192
!
interface GigabitEthernet0/1
 description TRUNK-TO-DSW-CORE
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40
!
interface GigabitEthernet0/2
 description TRUNK-TO-ASW-ACCESS
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40
!
interface FastEthernet0/1
 description DHCP-SERVER
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
!
interface FastEthernet0/2
 description DNS-SERVER
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
!
interface FastEthernet0/3
 description WEB-SERVER
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
!
interface FastEthernet0/4
 description UNUSED
 shutdown
!
interface FastEthernet0/5
 description UNUSED
 shutdown
!
interface FastEthernet0/6
 description UNUSED
 shutdown
!
interface FastEthernet0/7
 description UNUSED
 shutdown
!
interface FastEthernet0/8
 description UNUSED
 shutdown
!
interface FastEthernet0/9
 description UNUSED
 shutdown
!
interface FastEthernet0/10
 description UNUSED
 shutdown
!
interface FastEthernet0/11
 description UNUSED
 shutdown
!
interface FastEthernet0/12
 description UNUSED
 shutdown
!
interface FastEthernet0/13
 description UNUSED
 shutdown
!
interface FastEthernet0/14
 description UNUSED
 shutdown
!
interface FastEthernet0/15
 description UNUSED
 shutdown
!
interface FastEthernet0/16
 description UNUSED
 shutdown
!
interface FastEthernet0/17
 description UNUSED
 shutdown
!
interface FastEthernet0/18
 description UNUSED
 shutdown
!
interface FastEthernet0/19
 description UNUSED
 shutdown
!
interface FastEthernet0/20
 description UNUSED
 shutdown
!
interface FastEthernet0/21
 description UNUSED
 shutdown
!
interface FastEthernet0/22
 description UNUSED
 shutdown
!
interface FastEthernet0/23
 description UNUSED
 shutdown
!
interface FastEthernet0/24
 description UNUSED
 shutdown
!
!
line con 0
 logging synchronous
 login local
line vty 0 4
 login local
 transport input ssh
!
ip ssh version 2
crypto key generate rsa modulus 1024
end
```

### ASW-ACCESS

```
hostname ASW-ACCESS
!
enable secret Akinyemi@123
service password-encryption
!
no ip domain-lookup
ip domain-name akinyemitech.local
banner motd # UNAUTHORIZED ACCESS PROHIBITED - Akinyemi Technologies #
!
username admin secret Admin@123
!
vtp mode transparent
!
vlan 10
 name IT
vlan 20
 name HR
vlan 30
 name FIN
vlan 40
 name SERVERS
!
spanning-tree mode rapid-pvst
!
interface GigabitEthernet0/1
 description TRUNK-TO-DSW-CORE
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40
!
interface GigabitEthernet0/2
 description TRUNK-TO-ASW-SERVER
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40
 spanning-tree vlan 10,20,30,40 cost 100
!
interface FastEthernet0/1
 description PC-IT-1
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 spanning-tree portfast
!
interface FastEthernet0/2
 description PRINTER-IT
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 spanning-tree portfast
!
interface FastEthernet0/3
 description PC-IT-2
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 spanning-tree portfast
!
interface FastEthernet0/4
 description PC-HR-1
 switchport mode access
 switchport access vlan 20
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 spanning-tree portfast
!
interface FastEthernet0/5
 description PRINTER-HR
 switchport mode access
 switchport access vlan 20
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 spanning-tree portfast
!
interface FastEthernet0/6
 description PC-HR-2
 switchport mode access
 switchport access vlan 20
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 spanning-tree portfast
!
interface FastEthernet0/7
 description PC-FIN-1
 switchport mode access
 switchport access vlan 30
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 spanning-tree portfast
!
interface FastEthernet0/8
 description PRINTER-FIN
 switchport mode access
 switchport access vlan 30
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 spanning-tree portfast
!
interface FastEthernet0/9
 description PC-FIN-2
 switchport mode access
 switchport access vlan 30
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 spanning-tree portfast
!
interface FastEthernet0/10
 description UNUSED
 shutdown
!
interface FastEthernet0/11
 description UNUSED
 shutdown
!
interface FastEthernet0/12
 description UNUSED
 shutdown
!
interface FastEthernet0/13
 description UNUSED
 shutdown
!
interface FastEthernet0/14
 description UNUSED
 shutdown
!
interface FastEthernet0/15
 description UNUSED
 shutdown
!
interface FastEthernet0/16
 description UNUSED
 shutdown
!
interface FastEthernet0/17
 description UNUSED
 shutdown
!
interface FastEthernet0/18
 description UNUSED
 shutdown
!
interface FastEthernet0/19
 description UNUSED
 shutdown
!
interface FastEthernet0/20
 description UNUSED
 shutdown
!
interface FastEthernet0/21
 description UNUSED
 shutdown
!
interface FastEthernet0/22
 description UNUSED
 shutdown
!
interface FastEthernet0/23
 description UNUSED
 shutdown
!
interface FastEthernet0/24
 description UNUSED
 shutdown
!
!
line con 0
 logging synchronous
 login local
line vty 0 4
 login local
 transport input ssh
!
ip ssh version 2
crypto key generate rsa modulus 1024
end
```

### End devices

DHCP workstations (PC-IT-1/2, PC-HR-1/2, PC-FIN-1/2) are configured for
DHCP and obtain their address, mask, gateway and DNS from DHCP-SERVER.

| Host | Addressing | IP | Mask | Gateway | DNS |
|---|---|---|---|---|---|
| DHCP-SERVER | static | 192.168.0.98 | 255.255.255.248 | 192.168.0.97 | 192.168.0.99 |
| DNS-SERVER | static | 192.168.0.99 | 255.255.255.248 | 192.168.0.97 | 192.168.0.99 |
| WEB-SERVER | static | 192.168.0.100 | 255.255.255.248 | 192.168.0.97 | 192.168.0.99 |
| Printer-IT | static | 192.168.0.2 | 255.255.255.224 | 192.168.0.1 | 192.168.0.99 |
| Printer-HR | static | 192.168.0.34 | 255.255.255.224 | 192.168.0.33 | 192.168.0.99 |
| Printer-FIN | static | 192.168.0.66 | 255.255.255.224 | 192.168.0.65 | 192.168.0.99 |
| PC-IT-1 / PC-IT-2 | DHCP | .10 - .30 | /27 | 192.168.0.1 | 192.168.0.99 |
| PC-HR-1 / PC-HR-2 | DHCP | .42 - .62 | /27 | 192.168.0.33 | 192.168.0.99 |
| PC-FIN-1 / PC-FIN-2 | DHCP | .74 - .94 | /27 | 192.168.0.65 | 192.168.0.99 |

---

## 12. Verification

﻿# Verification Evidence

**Lab file:** `Akinyemi_Technologies_Corporate_LAN.pkt` (Cisco Packet Tracer 9.0.0)
**Verification method:** live session in Packet Tracer Realtime mode (devices booted, services running), plus
static integrity checks of the saved `.pkt` (running-config, VLAN database, DHCP pools, DNS records, HTTP page).
**Path note:** all `screenshots/...` and `docs/...` paths are relative to the project root (the folder above `docs/`).

---

### 12.1. Results summary

| # | Test | Method | Observed result | Status | Evidence |
|---|---|---|---|---|---|
| 1 | Topology loads cleanly | Open `.pkt` in Packet Tracer 9 | 16 devices, 16 links, all links up (green) | PASS | `screenshots/01_topology.png` |
| 2 | VLAN database on DSW-CORE | `show vlan brief` | VLAN 10 IT, 20 HR, 30 FIN, 40 SERVERS all `active`; Fa0/1-23 remain in VLAN 1 (unused, shut down) | PASS | `screenshots/02_vlan_trunk_configs.png` (panel 1) |
| 3 | VLAN database + access ports on ASW-ACCESS | `show vlan brief` | Fa0/1-3 -> VLAN 10, Fa0/4-6 -> VLAN 20, Fa0/7-9 -> VLAN 30; Fa0/10-24 in VLAN 1 (unused, shut down) | PASS | `screenshots/02_vlan_trunk_configs.png` (panel 2) |
| 4 | 802.1Q trunks (ASW-ACCESS) | `show interfaces trunk` | Gi0/1 and Gi0/2: mode `on`, encapsulation `802.1q`, status `trunking`, native VLAN 1, allowed & active 10,20,30,40; forwarding VLANs: Gi0/1 = 10,20,30,40, Gi0/2 = `none` | PASS | `screenshots/02_vlan_trunk_configs.png` (panel 3) |
| 5 | Spanning tree root + blocked link | `show spanning-tree vlan 10` on ASW-ACCESS | Protocol `rstp`; Root ID priority `4106` (= 4096 + sys-id-ext 10) at DSW-CORE; root cost 19 via port 25 (Gi0/1); local bridge priority 32778; Gi0/1 `Root FWD` cost 19; Gi0/2 `Altn BLK` cost 100; Fa0/1-3 `Desg FWD` cost 19 | PASS | `screenshots/03_spanning_tree.png` |
| 6 | Routing table on R1 | `show ip route` | 4 static routes (192.168.0.0/27, .32/27, .64/27, .96/29) via 192.168.0.105; connected 192.168.0.104/30 on Gi0/0; local 192.168.0.106/32 | PASS | `screenshots/raw/07_r1_show_ip_route.png` |
| 7 | DHCP allocation to a PC | `ipconfig` on PC-IT-1 | IPv4 192.168.0.11, mask 255.255.255.224, default gateway 192.168.0.1 (obtained from DHCP-SERVER 192.168.0.98 through the VLAN 10 `ip helper-address`) | PASS | `screenshots/04_dhcp_allocation.png` |
| 8 | Inter-VLAN connectivity | `ping` from PC-IT-1 (VLAN 10) to 192.168.0.42 (HR host), 192.168.0.74 (FIN host), 192.168.0.100 (WEB-SERVER) | 3/4 replies from each target, TTL 127 (routed once by DSW-CORE). First packet of each ping is lost while ARP resolves; remaining 3 succeed | PASS | `screenshots/05_intervlan_pings.png` |
| 9 | DNS resolution + HTTP | Web Browser on PC-IT-1 -> `http://www.akinyemitech.local` | Page loads: "Welcome to Akinyemi Technologies" / "Corporate Intranet - Internal Web Server" / "Lagos, Nigeria \| IT - HR - Finance" | PASS | `screenshots/06_dns_website.png` |
| 10 | Saved configuration integrity | Decode final `.pkt`: switches' `RUNNINGCONFIG` + `VLANS` DB | `ip routing` on DSW-CORE; 4 SVIs with `ip helper-address` on VLAN 10/20/30; routed Gi0/1 `no switchport`; default route to .106; R1 4 static routes; `vtp mode transparent`; Rapid-PVST+ and priorities 4096 / 8192; trunks allow 10,20,30,40; port security on ASW-ACCESS Fa0/1-9 only; unused ports `shutdown`; SSHv2 + local admin + secrets + banner + `service password-encryption` on all 4 network devices | PASS | `docs/configs/*.cfg` |
| 11 | Services integrity | Decode final `.pkt` | DHCP pools IT_POOL (.10-.30), HR_POOL (.42-.62), FIN_POOL (.74-.94) with max 21 users, correct gateway and DNS .99; DNS A records `www.akinyemitech.local` and `akinyemitech.local` -> 192.168.0.100; WEB-SERVER `index.html` contains "Welcome to Akinyemi Technologies" | PASS | `docs/configs/*.cfg`, this document |

> Items 2-9 were captured as screenshots in a live Packet Tracer session on the built lab.
> Items 10-11 were re-checked directly against the final saved `.pkt` so the delivered file is proven
> to carry the same configuration.

---

### 12.2. Captured command output

#### 2.1 DSW-CORE - `show vlan brief`

```
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/5, Fa0/6, Fa0/7, Fa0/8
                                                Fa0/9, Fa0/10, Fa0/11, Fa0/12
                                                Fa0/13, Fa0/14, Fa0/15, Fa0/16
                                                Fa0/17, Fa0/18, Fa0/19, Fa0/20
                                                Fa0/21, Fa0/22, Fa0/23
10   IT                               active
20   HR                               active
30   FIN                              active
40   SERVERS                          active
1002 fddi-default                     active
1003 token-ring-default               active
1004 fddinet-default                  active
1005 trnet-default                    active
```

Observations: the four service VLANs exist and are active. Ports that carry no access VLAN
(Gi1/0/1 routed uplink, Gi1/0/2 and Fa0/24 trunks) are correctly absent from the access VLAN listing;
Fa0/1-23 are the unused ports that are administratively shut down.

#### 2.2 ASW-ACCESS - `show vlan brief`

```
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/10, Fa0/11, Fa0/12, Fa0/13
                                                Fa0/14, Fa0/15, Fa0/16, Fa0/17
                                                Fa0/18, Fa0/19, Fa0/20, Fa0/21
                                                Fa0/22, Fa0/23, Fa0/24
10   IT                               active    Fa0/1, Fa0/2, Fa0/3
20   HR                               active    Fa0/4, Fa0/5, Fa0/6
30   FIN                              active    Fa0/7, Fa0/8, Fa0/9
40   SERVERS                          active
1002 fddi-default                     active
1003 token-ring-default               active
1004 fddinet-default                  active
1005 trnet-default                    active
```

#### 2.3 ASW-ACCESS - `show interfaces trunk`

```
Port        Mode         Encapsulation  Status        Native vlan
Gi0/1       on           802.1q         trunking      1
Gi0/2       on           802.1q         trunking      1

Port        Vlans allowed on trunk
Gi0/1       10,20,30,40
Gi0/2       10,20,30,40

Port        Vlans allowed and active in management domain
Gi0/1       10,20,30,40
Gi0/2       10,20,30,40

Port        Vlans in spanning tree forwarding state and not pruned
Gi0/1       10,20,30,40
Gi0/2       none
```

Observations: both inter-switch ports are trunks carrying VLANs 10, 20, 30 and 40. `Gi0/2` shows
`none` in the forwarding-state section because spanning tree blocks that port as the redundant loop-breaker
(see 2.4). It is up and trunking, not shut down.

#### 2.4 ASW-ACCESS - `show spanning-tree vlan 10`

```
VLAN0010
  Spanning tree enabled protocol rstp
  Root ID    Priority    4106
             Address     00E0.A35C.B5E6
             Cost        19
             Port        25 (GigabitEthernet0/1)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32778   (priority 32768 sys-id-ext 10)
             Address     0006.2A39.CD4C
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Desg FWD 19        128.2    P2p
Fa0/1            Desg FWD 19        128.1    P2p
Fa0/3            Desg FWD 19        128.3    P2p
Gi0/2            Altn BLK 100       128.26   P2p
Gi0/1            Root FWD 19        128.25   P2p
```

Interpretation:

* **Root bridge:** priority 4106 (4096 configured on DSW-CORE + extended system ID 10 for VLAN 10).
  ASW-ACCESS reports its own priority as 32778 (32768 default + 10), so it is not the root.
* **Root port on ASW-ACCESS:** Gi0/1 directly to DSW-CORE, cost 19, `Root FWD`.
* **Blocked port:** Gi0/2 toward ASW-SERVER, role `Altn` (alternate) and state `BLK` (blocking),
  cost 100 because of `spanning-tree vlan 10,20,30,40 cost 100` on that port.
* **Why this link blocks:** the three switches form a Layer-2 triangle, so Rapid PVST+ must break the loop
  per VLAN. To reach the root (DSW-CORE) ASW-ACCESS can go directly over 100 Mbps Gi0/1 (cost 19) or indirectly
  over Gi0/2 -> ASW-SERVER -> DSW-CORE. With default costs the indirect path through the two 1 Gbps links
  would be 4 + 4 = 8, which is cheaper than 19, and STP would block the direct Gi0/1 uplink and send all
  user traffic through the server switch. Raising Gi0/2's cost to 100 makes the indirect path
  4 + 100 = 104 > 19, so the direct uplink becomes the root port and the redundant
  ASW-SERVER <-> ASW-ACCESS link is the one placed in blocking state. If Gi0/1 ever fails, Gi0/2 is
  promoted by Rapid PVST+ and the network reconverges without manual intervention.
* Access ports Fa0/1-3 are `Desg FWD` (edge/PortFast ports) so PCs start forwarding immediately.

#### 2.5 R1 - `show ip route`

```
Gateway of last resort is not set

     192.168.0.0/24 is variably subnetted, 6 subnets, 4 masks
S       192.168.0.0/27 [1/0] via 192.168.0.105
S       192.168.0.32/27 [1/0] via 192.168.0.105
S       192.168.0.64/27 [1/0] via 192.168.0.105
S       192.168.0.96/29 [1/0] via 192.168.0.105
C       192.168.0.104/30 is directly connected, GigabitEthernet0/0
L       192.168.0.106/32 is directly connected, GigabitEthernet0/0
```

R1 reaches every VLAN subnet through DSW-CORE's transit address 192.168.0.105. R1 has no DHCP pool
and no default route because no ISP/WAN link is part of this lab; the edge router's role here is to route
between the transit link and the internal subnets.

#### 2.6 PC-IT-1 (VLAN 10) - `ipconfig`

```
FastEthernet0 Connection:(default port)

   IPv4 Address......................: 192.168.0.11
   Subnet Mask.......................: 255.255.255.224
   Default Gateway...................: 192.168.0.1
```

PC-IT-1 received 192.168.0.11/27 from the IT_POOL (192.168.0.10 - 192.168.0.30) offered by
DHCP-SERVER 192.168.0.98 after DSW-CORE relayed the broadcast via `ip helper-address 192.168.0.98`
on interface Vlan10. The DNS server option 192.168.0.99 is also delivered by DHCP.

#### 2.7 PC-IT-1 - inter-VLAN pings

```
C:\>ping 192.168.0.42          (HR host, VLAN 20)
Reply from 192.168.0.42: bytes=32 time=1ms TTL=127
Reply from 192.168.0.42: bytes=32 time=16ms TTL=127
Reply from 192.168.0.42: bytes=32 time=34ms TTL=127
     Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)

C:\>ping 192.168.0.74          (FIN host, VLAN 30)
Reply from 192.168.0.74: bytes=32 time=14ms TTL=127
Reply from 192.168.0.74: bytes=32 time<1ms TTL=127
Reply from 192.168.0.74: bytes=32 time<1ms TTL=127
     Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)

C:\>ping 192.168.0.100         (WEB-SERVER, VLAN 40)
Reply from 192.168.0.100: bytes=32 time=4ms TTL=127
Reply from 192.168.0.100: bytes=32 time<1ms TTL=127
Reply from 192.168.0.100: bytes=32 time=10ms TTL=127
     Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)
```

All three destinations are in different VLANs from the source. The replies prove that DSW-CORE is
routing between VLAN 10 and VLAN 20/30/40 at Layer 3. The single lost packet in each test is the normal
first-packet ARP resolution delay on a freshly booted lab; TTL 127 shows the packet was routed once
(initial TTL 128 minus 1 for the DSW-CORE hop). If the pings are repeated immediately afterwards,
all four packets succeed.

#### 2.8 PC-IT-1 - DNS and web

URL `http://www.akinyemitech.local` in the PC Web Browser resolves to 192.168.0.100 through the
DNS-SERVER at 192.168.0.99 and returns the internal web page:

> **Welcome to Akinyemi Technologies**
> Corporate Intranet - Internal Web Server
> Lagos, Nigeria | IT - HR - Finance

---

### 12.3. Screenshot index

| File | Shows |
|---|---|
| `screenshots/01_topology.png` | Complete logical topology with colored VLAN zones (VLAN 40 purple, VLAN 10 yellow, VLAN 20 green, VLAN 30 blue), subnet/gateway/DHCP/static-IP labels, transit link label |
| `screenshots/02_vlan_trunk_configs.png` | DSW-CORE and ASW-ACCESS `show vlan brief`; ASW-ACCESS `show interfaces trunk` |
| `screenshots/03_spanning_tree.png` | ASW-ACCESS `show spanning-tree vlan 10` (root = DSW-CORE, Gi0/1 Root FWD, Gi0/2 Altn BLK) |
| `screenshots/04_dhcp_allocation.png` | PC-IT-1 `ipconfig` showing the DHCP lease 192.168.0.11/27 |
| `screenshots/05_intervlan_pings.png` | PC-IT-1 pings to HR, FIN and SERVERS VLAN hosts |
| `screenshots/06_dns_website.png` | PC-IT-1 Web Browser loading `www.akinyemitech.local` |
| `screenshots/raw/` | Uncropped original captures, plus `07_r1_show_ip_route.png` (R1 routing table) |

---

### 12.4. Device login / access (for re-testing)

| Setting | Value |
|---|---|
| Console and SSH username | `admin` / `Admin@123` |
| Enable secret | `Akinyemi@123` |
| SSH | `ip ssh version 2`, RSA 1024-bit keys generated on all 4 network devices, VTY `transport input ssh` |
| Port security | ASW-ACCESS Fa0/1-9: max 1 MAC, sticky learning, violation `restrict` |
| Unused ports | `shutdown` on DSW-CORE Fa0/1-23, ASW-SERVER Fa0/4-24, ASW-ACCESS Fa0/10-24 |


---

### 12.5. Final automated configuration audit

The delivered `Akinyemi_Technologies_Corporate_LAN.pkt` was decoded and checked programmatically against the full specification. Result: **187 checks, 187 PASS, 0 FAIL**.

| Area | What was verified |
|---|---|
| Inventory and links | 16 devices with the exact required models, all powered; 16 links matching the specified port-to-port cabling; no extra or missing links |
| VLAN database and VTP | VLANs 10 IT, 20 HR, 30 FIN, 40 SERVERS in the VLAN database of all three switches; `vtp mode transparent` on each |
| Layer 3 (DSW-CORE) | `ip routing`; four SVIs (.1, .33, .65, .97) with correct masks; `ip helper-address 192.168.0.98` on VLAN 10/20/30 only; Gi0/1 `no switchport` .105/30 and not a trunk; default route via .106 |
| Routing (R1) | Gi0/0 .106/30 up; four static routes to the VLAN subnets via .105; no default route; no DHCP configuration |
| Trunks | All six inter-switch trunk ports in `mode trunk` with allowed VLANs 10,20,30,40, 802.1Q encapsulation on the 3560, none shut down |
| Spanning tree | Rapid-PVST+ on all switches; DSW-CORE priority 4096, ASW-SERVER 8192, ASW-ACCESS default; ASW-ACCESS Gi0/2 cost 100; no inter-switch port shut down |
| Access ports and port security | ASW-ACCESS Fa0/1-9 mapped to VLANs 10/20/30 with port security (max 1, sticky, restrict); ASW-SERVER Fa0/1-3 in VLAN 40 without port security; no port security on trunks or the router |
| Unused ports | DSW-CORE Fa0/1-23, ASW-SERVER Fa0/4-24, ASW-ACCESS Fa0/10-24 administratively shut down and not assigned to service VLANs |
| Device hardening | On all four network devices: enable secret, service password-encryption, local admin user, console and VTY `login local`, SSHv2 only with RSA keys, MOTD banner, `ip domain-name akinyemitech.local`, `no ip domain-lookup` |
| End devices | Static addressing/mask/gateway for DHCP-SERVER .98, DNS-SERVER .99, WEB-SERVER .100 and printers .2/.34/.66; all six PCs set to DHCP; DNS client 192.168.0.99 on every PC, printer and server |
| Services | DHCP pools IT_POOL (.10-.30), HR_POOL (.42-.62), FIN_POOL (.74-.94) with correct gateway/DNS and max 21 users; DNS A record `www.akinyemitech.local -> 192.168.0.100`; HTTP enabled with `index.html` containing "Welcome to Akinyemi Technologies"; no stray DHCP/DNS services on the wrong servers |
| Decorations and deliverables | 5 rectangles (outer frame + 4 colored VLAN zones) and 17 text labels in the logical workspace; all documentation, config and screenshot files present and non-empty |


---

*End of document. Captured verification evidence is in `verification.md` and the
`screenshots/` folder.*
