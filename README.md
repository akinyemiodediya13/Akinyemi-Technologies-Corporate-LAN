# Akinyemi Technologies — Corporate LAN (Cisco Packet Tracer 9)

A complete, redundant, VLAN-segmented corporate LAN for **Akinyemi Technologies**, built as a
Cisco Packet Tracer 9.0.0 lab and documented end to end.

```
                    R1  (2911 edge router, 192.168.0.106/30)
                     |
                 DSW-CORE  (3560-24PS, Layer-3 core, 192.168.0.105/30)
                  /     \
        ASW-SERVER ---- ASW-ACCESS        <- redundant Layer-2 triangle (Rapid PVST+)
             |              |
     DHCP / DNS / WEB    IT / HR / FIN users + printers
        (VLAN 40)         (VLAN 10 / 20 / 30)
```

## Deliverables

| Path | What it is |
|---|---|
| `Akinyemi_Technologies_Corporate_LAN.pkt` | The Packet Tracer 9 lab file — open this in Cisco Packet Tracer 9.0.0 |
| `docs/Akinyemi_Technologies_Corporate_LAN_Report.md` | Full design & implementation report: requirement mapping, topology, VLSM plan, VLAN/interface/cabling tables, Layer-3 design, DHCP/DNS/HTTP, spanning tree, security, all device configurations, and verification |
| `docs/verification.md` | Captured verification evidence, CLI outputs, test matrix and screenshot index |
| `docs/configs/R1.cfg`, `DSW-CORE.cfg`, `ASW-SERVER.cfg`, `ASW-ACCESS.cfg` | Full running-configuration of each network device extracted from the `.pkt` |
| `screenshots/01_topology.png` | Logical topology with colored VLAN zones (purple Servers, yellow IT, green HR, blue FIN), subnet/gateway/DHCP/IP labels |
| `screenshots/02_vlan_trunk_configs.png` | `show vlan brief` (DSW-CORE, ASW-ACCESS) and `show interfaces trunk` (ASW-ACCESS) |
| `screenshots/03_spanning_tree.png` | `show spanning-tree vlan 10` on ASW-ACCESS (root = DSW-CORE, Gi0/1 Root FWD, Gi0/2 Altn BLK) |
| `screenshots/04_dhcp_allocation.png` | PC-IT-1 `ipconfig` — DHCP lease 192.168.0.11/27, gateway 192.168.0.1 |
| `screenshots/05_intervlan_pings.png` | PC-IT-1 pings to HR (192.168.0.42), FIN (192.168.0.74) and WEB (192.168.0.100) |
| `screenshots/06_dns_website.png` | `http://www.akinyemitech.local` → "Welcome to Akinyemi Technologies" |
| `screenshots/raw/` | Uncropped original captures, including R1 `show ip route` |

## Opening and using the lab

1. Open `Akinyemi_Technologies_Corporate_LAN.pkt` with **Cisco Packet Tracer 9.0.0**.
2. Stay in **Realtime** mode and let the devices finish booting (time starts advancing); all links show green.
3. The logical workspace is organised by VLAN zone with labels for each subnet, gateway, DHCP range and
   static address. Move the mouse-wheel / use the scrollbars if your window is smaller than the canvas.

### Device access

| Item | Value |
|---|---|
| Console / SSH username | `admin` |
| Console / SSH password | `Admin@123` |
| Enable secret | `Akinyemi@123` |
| SSH | SSHv2 only, 1024-bit RSA keys generated, VTY `transport input ssh` |

The servers are Server-PT devices managed from their Desktop tab (DHCP, DNS, HTTP services);
PCs obtain their addressing by DHCP.

## Addressing plan — 192.168.0.0/24 VLSM

| VLAN | Name | Subnet | Gateway | Hosts / notes |
|---|---|---|---|---|
| 10 | IT | 192.168.0.0/27 | 192.168.0.1 | DHCP .10–.30 (PC-IT-1, PC-IT-2); Printer-IT .2 static |
| 20 | HR | 192.168.0.32/27 | 192.168.0.33 | DHCP .42–.62 (PC-HR-1, PC-HR-2); Printer-HR .34 static |
| 30 | FIN | 192.168.0.64/27 | 192.168.0.65 | DHCP .74–.94 (PC-FIN-1, PC-FIN-2); Printer-FIN .66 static |
| 40 | SERVERS | 192.168.0.96/29 | 192.168.0.97 | DHCP-SERVER .98, DNS-SERVER .99, WEB-SERVER .100 (static) |
| — | Transit | 192.168.0.104/30 | — | DSW-CORE Gi0/1 .105 ↔ R1 Gi0/0 .106 (routed `no switchport`, not a trunk) |

DNS on every device: `192.168.0.99`. Record: `www.akinyemitech.local` → `192.168.0.100`
(plus `akinyemitech.local` → `192.168.0.100`). Web page: "Welcome to Akinyemi Technologies".

## Design highlights

* **Hierarchy:** R1 edge router → DSW-CORE Layer-3 switch (`ip routing`, four SVIs, DHCP relay via
  `ip helper-address 192.168.0.98` on VLAN 10/20/30) → ASW-SERVER (VLAN 40 server farm) and
  ASW-ACCESS (VLAN 10/20/30 user ports).
* **Redundancy:** triangular Layer-2 topology, all inter-switch links are 802.1Q trunks allowing
  VLANs 10,20,30,40 (`vtp mode transparent`). Rapid PVST+ with DSW-CORE (priority 4096) as root,
  ASW-SERVER 8192, ASW-ACCESS default. To keep the direct 100 Mbps uplink active for ASW-ACCESS,
  `spanning-tree vlan 10,20,30,40 cost 100` is set on ASW-ACCESS Gi0/2, so Gi0/1 is Root FWD and
  **Gi0/2 is Alternate/Blocking** — the redundant ASW-SERVER↔ASW-ACCESS link is up but blocked and
  takes over automatically if Gi0/1 fails.
* **Routing:** DSW-CORE default route to 192.168.0.106; R1 has four static routes to the VLAN
  subnets via 192.168.0.105. Inter-VLAN traffic is routed in hardware at DSW-CORE (no router-on-a-stick).
* **Security (all 4 network devices):** enable secret, local admin with hashed secret, console + VTY
  `login local`, SSHv2 only, `service password-encryption`, login banner, `no ip domain-lookup`.
  Unused switch ports are shut down. Port security (max 1 sticky MAC, violation `restrict`) is applied
  only to the ASW-ACCESS access ports Fa0/1–9.
* **DHCP:** pools IT_POOL (.10–.30), HR_POOL (.42–.62), FIN_POOL (.74–.94), 21 users max each,
  gateway + DNS .99 options.

## Documented deviations / notes

* **DSW-CORE → ASW-ACCESS leg uses `Fa0/24`** (instead of `Gi1/0/3`): the 3560-24PS has only two
  Gigabit ports (`Gi1/0/1`, `Gi1/0/2`), so the third triangle leg uses `FastEthernet0/24`. All other
  ports follow the specification exactly.
* **R1 has no default route / ISP link**, because the lab scope is the corporate LAN only; R1's role is
  to route between the transit link and the four internal VLAN subnets.
* **VLAN 30 is named `FIN`** in the VLAN database and configurations (Finance department).
* First ping from a freshly booted PC loses one packet while ARP resolves; subsequent replies succeed
  (3/4 replies captured, TTL 127 = one routed hop through DSW-CORE).

## Verification at a glance

| Check | Result |
|---|---|
| Topology / link status | 16 devices, 16 links, all up |
| VLAN database (DSW-CORE, ASW-ACCESS, ASW-SERVER) | VLANs 10 IT, 20 HR, 30 FIN, 40 SERVERS active |
| Trunks | ASW-ACCESS Gi0/1 + Gi0/2 `802.1q`, `trunking`, allowed/active 10,20,30,40 |
| Spanning tree | Root = DSW-CORE (priority 4106 in VLAN 10); ASW-ACCESS Gi0/1 Root FWD cost 19; Gi0/2 Altn BLK cost 100 |
| Routing | R1: 4 static routes via 192.168.0.105 + connected 192.168.0.104/30 |
| DHCP | PC-IT-1: 192.168.0.11 /27, gateway 192.168.0.1 |
| Inter-VLAN pings | .42 (HR), .74 (FIN), .100 (WEB) — replies, TTL 127 |
| DNS + HTTP | `http://www.akinyemitech.local` → "Welcome to Akinyemi Technologies" |

See `docs/verification.md` and the `screenshots/` folder for the captured evidence.
