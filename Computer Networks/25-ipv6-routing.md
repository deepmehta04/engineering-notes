# IPv6 Routing

## What It Is

**IPv6** replaces IPv4's 32-bit addresses with **128-bit** addresses. Routing concepts stay the same — longest prefix match, IGP/EGP, metrics — but the addressing, neighbour discovery, and protocol details change.

```
IPv4:  32 bits   192.168.1.1
IPv6:  128 bits  2001:0db8:0000:0000:0000:0000:0000:0001
                 2001:db8::1   (compressed)
```

| Property | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits | 128 bits |
| Notation | Dotted decimal | Hexadecimal with `:` |
| Header | Variable, with checksum | Fixed 40 bytes, no checksum |
| Broadcast | Yes | No (multicast instead) |
| Fragmentation | Routers and hosts | Hosts only (routers send Packet Too Big) |
| ARP | ARP | NDP (ICMPv6) |
| Address config | DHCP / manual | SLAAC / DHCPv6 / manual |
| NAT | Common | Not required (abundance of addresses) |

---

## IPv6 Address Types

| Type | Prefix | Meaning |
|---|---|---|
| Global unicast | `2000::/3` | Routable on the Internet |
| Link-local | `fe80::/10` | Valid only on one link; auto-configured |
| Unique local | `fc00::/7` | Private (like RFC 1918) |
| Multicast | `ff00::/8` | One-to-many |
| Loopback | `::1/128` | Local host |
| Unspecified | `::/128` | No address (e.g., DAD source) |

Common multicast addresses:

| Address | Meaning |
|---|---|
| `ff02::1` | All nodes on the link |
| `ff02::2` | All routers on the link |
| `ff02::5` | All OSPFv3 routers |
| `ff02::6` | OSPFv3 DR/BDR |
| `ff02::9` | RIPng routers |
| `ff02::a` | EIGRPv6 routers |
| `ff02::1:2` | DHCPv6 servers/relays |

```
Address structure (typical /64):
┌──────────── 48 bits ────────────┬── 16 ──┬──── 64 bits ────┐
│        global routing prefix    │ subnet │  interface ID   │
└─────────────────────────────────┴────────┴─────────────────┘

2001:0db8:abcd:0012:0000:0000:0000:0001
└──── /48 ────┘└ /64 ┘└──── interface ID ────┘
```

```
/64 is the standard subnet size — SLAAC requires it.
/128 is a single host route.
```

---

## Neighbor Discovery (NDP)

IPv6 replaces ARP with **NDP**, built on ICMPv6.

| Message | ICMPv6 type | Purpose |
|---|---|---|
| Router Solicitation (RS) | 133 | Host asks for a router |
| Router Advertisement (RA) | 134 | Router announces prefix, default gateway, flags |
| Neighbor Solicitation (NS) | 135 | "Who has this address?" / DAD check |
| Neighbor Advertisement (NA) | 136 | "I have it, here is my MAC" |
| Redirect | 137 | Better first hop available |

### Address configuration

```
SLAAC (Stateless Address Autoconfiguration):
  1. Host generates link-local address (fe80::/64)
  2. DAD checks it is unique
  3. Host sends RS
  4. Router replies with RA containing prefix + flags
  5. Host forms global address from prefix + interface ID
  6. Host uses router as default gateway

DHCPv6:
  Stateful  → server assigns address + options
  Stateless → server provides options only (DNS, etc.);
              address still comes from SLAAC

RA flags:
  A = autonomous (use SLAAC)
  M = managed (use DHCPv6 for address)
  O = other (use DHCPv6 for other config)
```

### Duplicate Address Detection (DAD)

```
Host sends NS for its own tentative address.
If someone replies with NA → address is in use → don't use it.
```

```
NDP is the IPv6 control plane for the local link.
It is not a routing protocol — it is how hosts find routers
and resolve link-layer addresses.
```

---

## IPv6 Routing Basics

The forwarding logic is the same as IPv4:

```
1. Longest prefix match in the IPv6 routing table
2. If no match → default route ::/0
3. Decrement hop limit
4. Forward to next hop (link-local or global)
```

```
IPv6 routing table entries look like:
  2001:db8:1::/64      via 2001:db8:ffff::1
  2001:db8:2::/48      via fe80::1, GigabitEthernet0/0
  ::/0                 via 2001:db8:ffff::1
```

```
Next hops are often link-local addresses (fe80::...).
That is normal and correct — the outgoing interface is required.
```

Static route:

```
ipv6 route 2001:db8:2::/64 2001:db8:ffff::2
ipv6 route ::/0 2001:db8:ffff::1
```

---

## IPv6 Routing Protocols

| Protocol | Transport | Multicast | Notes |
|---|---|---|---|
| RIPng | UDP 521 | `ff02::9` | Distance vector, hop limit 15 |
| OSPFv3 | IP 89 | `ff02::5`, `ff02::6` | Link state, per-link |
| EIGRPv6 | IP 88 | `ff02::a` | Advanced DV, Cisco |
| IS-IS | L2 | — | Multiprotocol, carries IPv6 via TLVs |
| MP-BGP | TCP 179 | — | Carries IPv6 and VPNv6 routes |

```
The algorithms do not change:
  RIPng  = Bellman-Ford
  OSPFv3 = Dijkstra
  EIGRPv6 = DUAL
  BGP    = path vector
```

---

## OSPFv3

OSPFv3 is OSPF for IPv6, but it is not just "OSPFv2 with longer addresses."

| Feature | OSPFv2 | OSPFv3 |
|---|---|---|
| Address family | IPv4 | IPv6 (and AF extensions) |
| Router ID | 32-bit | 32-bit (still IPv4-style) |
| Interface addressing | Per subnet | Per link |
| Next hop | IPv4 address | Link-local address |
| Authentication | Built-in (MD5/SHA) | IPsec |
| Multicast | 224.0.0.5 / .6 | ff02::5 / ff02::6 |
| LSA types | 1–7 | 1–7 + 8 (Link) + 9 (Intra-Area Prefix) |
| Multiple prefixes per link | One subnet per interface | Multiple IPv6 prefixes per link |

```
OSPFv3 runs per LINK, not per subnet.
Two routers can share an adjacency and exchange multiple prefixes.
```

Configuration:

```
ipv6 unicast-routing
ipv6 router ospf 1
 router-id 1.1.1.1

interface GigabitEthernet0/0
 ipv6 address 2001:db8:1::1/64
 ipv6 ospf 1 area 0
```

---

## RIPng

```
- UDP port 521 (not 520)
- Multicast ff02::9
- Hop limit 15, 16 = infinity
- Uses link-local next hops
- No built-in authentication (uses IPsec)
```

```
ipv6 router rip RIPNG
interface GigabitEthernet0/0
 ipv6 rip RIPNG enable
```

---

## BGP for IPv6

BGP-4 originally carried only IPv4. IPv6 uses **Multiprotocol BGP (MP-BGP)**.

```
New attributes:
  MP_REACH_NLRI    → advertise IPv6 (or VPNv6) routes
  MP_UNREACH_NLRI  → withdraw them

AFI = 2 (IPv6)
SAFI = 1 (unicast)
```

```
router bgp 65001
 address-family ipv6 unicast
  neighbor 2001:db8::2 activate
  network 2001:db8:100::/48
```

```
Common gotcha: the BGP session itself can run over IPv4
while carrying IPv6 routes (and vice versa).
The transport and the address family are independent.
```

---

## IPv6 and the IGP/BGP Relationship

```
Same as IPv4:
  - IGP provides reachability to internal prefixes
  - IGP provides reachability to the BGP next hop
  - BGP provides external prefixes and policy

Difference:
  - next hops are often link-local
  - the outgoing interface matters
  - multiple IPv6 prefixes can share one link (OSPFv3)
```

---

## Transition Mechanisms

IPv4 and IPv6 coexist. Common approaches:

### Dual stack

```
- Run IPv4 and IPv6 simultaneously on interfaces and applications
- The preferred long-term approach
- DNS returns A and AAAA records; hosts choose
```

### Tunneling (IPv6 over IPv4)

| Mechanism | How |
|---|---|
| 6in4 | Manual tunnel, protocol 41 |
| 6to4 | Automatic, `2002::/16`, uses public IPv4 |
| Teredo | UDP-based, NAT traversal |
| ISATAP | Intra-site automatic tunnel |

```
Tunnels carry IPv6 packets inside IPv4 packets across IPv4-only paths.
```

### Translation

| Mechanism | How |
|---|---|
| NAT64 + DNS64 | IPv6-only hosts reach IPv4 via translation |
| 464XLAT | CLAT + PLAT for IPv4 apps on IPv6-only networks |
| SIIT | Stateless IP/ICMP translation |

```
Translation rewrites headers between IPv4 and IPv6.
It breaks end-to-end transparency and is a last resort.
```

### Prefix delegation

```
DHCPv6-PD lets a router request a prefix (e.g., /56)
from the ISP and subdivide it into /64s for its LANs.
```

---

## IPv6 Routing Considerations

| Consideration | Detail |
|---|---|
| /64 per LAN | Standard; SLAAC depends on it |
| Link-local next hops | Normal; need outgoing interface |
| No broadcast | Use multicast groups |
| No router fragmentation | Routers send ICMPv6 Packet Too Big; PMTUD matters |
| Header has no checksum | Relies on link and transport checksums |
| Extension headers | Routing, Fragment, Hop-by-Hop, Destination Options |
| Security | IPsec is mandatory-capable, not mandatory-in-use |
| Address planning | Hierarchical /48s and /56s make summarization easy |

```
IPv6 makes address planning easier: you have enough space
to allocate by topology, which makes summarization clean.
```

---

## Quick Revision

| Concept | Key Point |
|---|---|
| IPv6 | 128-bit addresses, hex notation |
| Global unicast | `2000::/3` |
| Link-local | `fe80::/10` |
| Unique local | `fc00::/7` |
| Multicast | `ff00::/8` |
| Subnet size | /64 standard for LANs |
| NDP | RS/RA, NS/NA, redirect (ICMPv6) |
| SLAAC | Host builds address from RA prefix |
| DAD | Duplicate address detection via NS/NA |
| RIPng | UDP 521, ff02::9 |
| OSPFv3 | IP 89, per-link, ff02::5/6 |
| EIGRPv6 | IP 88, ff02::a |
| BGP | MP-BGP with MP_REACH/UNREACH_NLRI |
| Transition | Dual stack, tunnels, NAT64/DNS64 |
| Prefix delegation | DHCPv6-PD hands out prefixes |

- IPv6 routing is still longest prefix match + IGP/EGP
- NDP replaces ARP and also handles router discovery
- /64 is the standard subnet size
- OSPFv3 works per link, not per subnet
- BGP carries IPv6 through multiprotocol extensions
- Dual stack is the preferred transition strategy

---

← [24-sdn-and-control-plane](24-sdn-and-control-plane.md) • [↑ Computer Networks](README.md) • [26-routing-troubleshooting](26-routing-troubleshooting.md) →
