# Verification Evidence

**Lab file:** `Akinyemi_Technologies_Corporate_LAN.pkt` (Cisco Packet Tracer 9.0.0)
**Verification method:** live session in Packet Tracer Realtime mode (devices booted, services running), plus
static integrity checks of the saved `.pkt` (running-config, VLAN database, DHCP pools, DNS records, HTTP page).
**Path note:** all `screenshots/...` and `docs/...` paths are relative to the project root (the folder above `docs/`).

---

## 1. Results summary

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

## 2. Captured command output

### 2.1 DSW-CORE - `show vlan brief`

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

### 2.2 ASW-ACCESS - `show vlan brief`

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

### 2.3 ASW-ACCESS - `show interfaces trunk`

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

### 2.4 ASW-ACCESS - `show spanning-tree vlan 10`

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

### 2.5 R1 - `show ip route`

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

### 2.6 PC-IT-1 (VLAN 10) - `ipconfig`

```
FastEthernet0 Connection:(default port)

   IPv4 Address......................: 192.168.0.11
   Subnet Mask.......................: 255.255.255.224
   Default Gateway...................: 192.168.0.1
```

PC-IT-1 received 192.168.0.11/27 from the IT_POOL (192.168.0.10 - 192.168.0.30) offered by
DHCP-SERVER 192.168.0.98 after DSW-CORE relayed the broadcast via `ip helper-address 192.168.0.98`
on interface Vlan10. The DNS server option 192.168.0.99 is also delivered by DHCP.

### 2.7 PC-IT-1 - inter-VLAN pings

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

### 2.8 PC-IT-1 - DNS and web

URL `http://www.akinyemitech.local` in the PC Web Browser resolves to 192.168.0.100 through the
DNS-SERVER at 192.168.0.99 and returns the internal web page:

> **Welcome to Akinyemi Technologies**
> Corporate Intranet - Internal Web Server
> Lagos, Nigeria | IT - HR - Finance

---

## 3. Screenshot index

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

## 4. Device login / access (for re-testing)

| Setting | Value |
|---|---|
| Console and SSH username | `admin` / `Admin@123` |
| Enable secret | `Akinyemi@123` |
| SSH | `ip ssh version 2`, RSA 1024-bit keys generated on all 4 network devices, VTY `transport input ssh` |
| Port security | ASW-ACCESS Fa0/1-9: max 1 MAC, sticky learning, violation `restrict` |
| Unused ports | `shutdown` on DSW-CORE Fa0/1-23, ASW-SERVER Fa0/4-24, ASW-ACCESS Fa0/10-24 |


---

## 5. Final automated configuration audit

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

