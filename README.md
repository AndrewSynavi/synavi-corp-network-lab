# Multi-VLAN Corporate Network Lab (Cisco Packet Tracer)

Small enterprise network built in Cisco Packet Tracer to practice VLAN segmentation, Layer 3 switching, centralized DHCP/DNS, ACL traffic filtering, and NAT/PAT.

![Network Topology](screenshots/01-network-topology.png)

## What is configured

- **VLANs & Trunking:** 4 departments separated into VLANs (`10`, `20`, `30`, `40`) with 802.1Q trunks between access switches (`2960-24TT`) and the core switch (`3560-24PS`). Native VLAN is changed from default `1` to `99`.
- **Switchport Security:** Access ports have `PortFast`, `BPDU Guard`, and `Port Security` (`sticky MAC`, `restrict` mode) enabled.
- **Inter-VLAN Routing:** Handled by SVIs (`Vlan10` - `Vlan40`) on `SW-CORE` with `ip routing` enabled.
- **Centralized DHCP & DNS:** `SRV-CORE` hosts DHCP pools for all subnets and an internal DNS server. `SW-CORE` forwards DHCP broadcasts using `ip helper-address 192.168.40.10`.
- **Traffic Filtering (ACL):** Extended ACL (`SALES_IN`) applied inbound on `Vlan20` blocks the Sales subnet from initiating connections to IT (`VLAN 10`) and Management (`VLAN 30`), while allowing return traffic, DHCP, server access, and internet access.
- **WAN & NAT:** Point-to-point `/30` transit links between `SW-CORE`, edge router `R1`, and simulated ISP (`ISP-R1`). `R1` runs PAT (`NAT Overload`) so internal hosts can reach the external web server (`EXT-WEB`).

## IP Addressing & VLAN Table

| VLAN | Department | Subnet | Gateway | DHCP Range | Hosts / Ports |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 10 | IT | `192.168.10.0/24` | `192.168.10.1` | `.50 - .99` | `PC IT` (`SW-ACC1 Fa0/2`) |
| 20 | Sales | `192.168.20.0/24` | `192.168.20.1` | `.50 - .99` | `PC Sales` (`SW-ACC1 Fa0/3`), `PC Sales-2` (`SW-ACC2 Fa0/2`) |
| 30 | Management | `192.168.30.0/24` | `192.168.30.1` | `.50 - .99` | `PC Mgmt` (`SW-ACC1 Fa0/4`) |
| 40 | Servers | `192.168.40.0/24` | `192.168.40.1` | `.50 - .99` | `SRV-CORE` (`192.168.40.10`, `SW-ACC2 Fa0/3`) |
| 99 | Native | - | - | - | Trunk Native VLAN (`SW-ACC1/2` <-> `SW-CORE`) |
| - | Transit Link | `10.255.255.0/30` | `.1` (`SW-CORE`) / `.2` (`R1`) | Static | `SW-CORE Fa0/1` <-> `R1 Gig0/1` |
| - | WAN Link | `203.0.113.0/30` | `.2` (`R1`) / `.1` (`ISP-R1`) | Static | `R1 Gig0/0` <-> `ISP-R1 Gig0/1` |
| - | External Web | `8.8.8.0/24` | `8.8.8.1` (`ISP-R1`) | Static | `EXT-WEB` (`8.8.8.8`, `ISP-R1 Gig0/0`) |

## Verification & Testing

### 1. DHCP Scopes & DNS Records (`SRV-CORE`)
All four DHCP pools (`IT_POOL`, `SALES_POOL`, `MGMT_POOL`, `serverPool`) start at `.50`, leaving `.1` to `.49` free for gateways and static infrastructure devices.

![DHCP Pools](screenshots/02-dhcp-server-pools.png)

Local DNS resolves both internal (`srv-core.synavi.local`) and external (`ext-web.com`) hostnames.

![DNS Records](screenshots/03-dns-records.png)

### 2. DHCP Relay & Client Lease
Workstations receive IPv4 addresses, subnet masks, default gateways, and DNS server details automatically across VLANs via `ip helper-address`.

![DHCP Client Lease](screenshots/04-dhcp-client-lease.png)

### 3. Inter-VLAN Routing
`PC IT` (`192.168.10.50`) can reach `PC Mgmt` (`192.168.30.50`) and `SRV-CORE` (`192.168.40.10`) through `SW-CORE`.

![Inter-VLAN Ping](screenshots/05-inter-vlan-routing-ping.png)

### 4. ACL Isolation (`SALES_IN`)
Pings from `PC Sales` (`192.168.20.50`) to IT (`192.168.10.50`) and Management (`192.168.30.50`) are dropped by `SALES_IN` with `Destination host unreachable`.

![ACL Isolation](screenshots/06-acl-sales-isolation.png)

### 5. DNS Resolution, Internet Access & NAT/PAT
`PC Sales` resolves `http://ext-web.com` via `SRV-CORE` and loads the page hosted on `8.8.8.8`.

![Web Browser Test](screenshots/07-dns-web-browser-test.png)

`show ip nat translations` on `R1` confirms private addresses (`192.168.20.50`) are translated to the WAN interface IP (`203.0.113.2`).

![NAT Translations](screenshots/08-nat-pat-translations.png)

## Issues Fixed During Setup

- **Native VLAN mismatch:** After setting `native vlan 99` on `SW-ACC1` and `SW-ACC2`, `SW-CORE` logged `%CDP-4-NATIVE_VLAN_MISMATCH` and dropped frames until `Fa0/5` and `Fa0/6` on `SW-CORE` were updated to match.
- **Wrong subnet in `IT_POOL`:** A typo in the DHCP start IP (`192.168.50.50` instead of `192.168.10.50`) placed `PC IT` outside its `/24` gateway subnet, causing return traffic timeouts until the scope was fixed and the lease renewed.
- **BPDU Guard on uplinks:** Enabling `bpduguard` on trunk ports put the links into `err-disabled` as soon as switches exchanged BPDUs. Removed `bpduguard` and `port-security` from trunk interfaces and kept them strictly on access ports.

## Repository Files

- `synavi-corp-network.pkt` - Cisco Packet Tracer lab file (v8.2+)
- `configs/` - exported `show running-config` files for `SW-CORE`, `SW-ACC1`, `SW-ACC2`, `R1`, and `ISP-R1`
- `screenshots/` - validation screenshots
