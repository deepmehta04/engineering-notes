# Routing Troubleshooting

## The Method

Routing problems are usually one of:

```
1. The route is missing
2. The route is wrong
3. The route is not preferred
4. The route points to an unreachable next hop
5. The protocol never formed an adjacency
6. Policy is filtering the route
7. The data plane does not match the control plane
```

Work bottom-up and prove each layer before moving on.

```
L1 physical       → link up, errors, optics
L2 data link      → VLAN, MAC, MTU, STP
L3 addressing     → IP, mask, subnet, duplicate
L3 routing        → route present? correct? preferred?
Protocol          → adjacency/neighbour state
Policy            → filters, route maps, ACLs
Data plane        → does traffic actually forward?
```

```
Rule: do not debug BGP before you have verified IP reachability.
```

---

## Toolbox

| Tool | Use |
|---|---|
| `ping` | Basic reachability, loss, latency |
| `traceroute` / `tracert` | Path, where it breaks, loops |
| `mtr` | Continuous path + loss per hop |
| `show ip route` | Control-plane routing table |
| `show ip route <prefix>` | Why this prefix resolves the way it does |
| `show ip protocols` | Protocol config, timers, neighbours, AD |
| `show ip interface brief` | Interface state |
| `show ip arp` / `show ipv6 neighbors` | L2 resolution |
| `tcpdump` / Wireshark | On-wire truth |
| `show logging` | Protocol events, interface flaps |
| `debug` commands | Detailed protocol behaviour (use carefully) |
| `show tech-support` | Snapshot for escalation |

```
Prefer `show` commands over `debug` — debug can overwhelm a busy router.
If you must debug, use ACLs/conditions to limit output.
```

---

## Step 1 — Is It a Routing Problem?

```
ping <destination>
traceroute <destination>
```

```
Ping succeeds, app fails        → MTU, firewall, DNS, app, NAT
Ping fails, traceroute reaches  → return path / firewall / asymmetric
Traceroute stops mid-path       → routing blackhole or filter
Traceroute loops                → routing loop
Traceroute shows high latency   → suboptimal path
```

```
A ping failure does not prove a routing failure.
ICMP may be blocked while TCP works.
```

---

## Step 2 — Is the Route Present?

```
show ip route <prefix>
show ip route <prefix> longer-prefixes
show ip route <protocol>
```

```
If the route is missing:
  - Is the source network advertised?
  - Is the interface up/up and not passive?
  - Is an inbound/outbound filter blocking it?
  - Is the protocol adjacency established?
  - Is the prefix within a summarised range that is being filtered?
  - Is there a more specific route elsewhere?
```

```
If the route is present but wrong:
  - Is it the expected next hop?
  - Is the metric what you expect?
  - Is there a competing route with lower AD?
  - Is a summary covering it?
```

---

## Step 3 — Is the Next Hop Reachable?

```
show ip route <next-hop>
ping <next-hop>
show ip arp <next-hop>
```

```
A route can be installed but unusable:
  - next hop unreachable via the IGP (BGP)
  - recursive route resolves to a dead interface
  - ARP fails on the outgoing link
  - next hop is reachable only through the route itself
```

```
BGP especially: if the IGP cannot reach NEXT_HOP,
the BGP route is not eligible for best-path selection.
```

---

## Step 4 — Is the Protocol Adjacent?

### OSPF

```
show ip ospf neighbor
show ip ospf interface
show ip ospf database
```

| Symptom | Check |
|---|---|
| No neighbour | Area ID, hello/dead, auth, MTU, ACL, passive interface |
| Stuck in INIT | One side not hearing the other (L2, ACL, multicast) |
| Stuck in 2-WAY | Normal for DROther↔DROther on broadcast |
| Stuck in EXSTART/EXCHANGE | MTU mismatch, duplicate router ID |
| Stuck in LOADING | Missing LSAs, corruption, MTU |
| Flapping | Unstable link, CPU, hello timer mismatch |

```
OSPF needs:
  same area, same hello/dead, same auth, same MTU,
  unique router IDs, IP protocol 89 allowed.
```

### BGP

```
show ip bgp summary
show ip bgp neighbors <ip>
show ip bgp <prefix>
```

| Symptom | Check |
|---|---|
| Idle | No neighbour config, no route to peer |
| Active | TCP 179 blocked, wrong address, no route |
| Connect | TCP in progress, firewall |
| OpenSent | OPEN sent, waiting; AS mismatch possible |
| OpenConfirm | Waiting for KEEPALIVE |
| Established, no routes | Inbound filter, next hop, session policy |
| Flapping | Hold timer, link instability, max-prefix |

```
BGP needs:
  TCP 179 reachable, correct remote-as, update-source,
  eBGP multihop if not directly connected, matching auth,
  and no ACL blocking the session.
```

### RIP

```
show ip protocols
show ip route rip
debug ip rip
```

| Symptom | Check |
|---|---|
| No routes | `network` statement, passive interface, version mismatch |
| Slow convergence | Timers, hold-down, split horizon |
| Wrong metric | Hop count, offset list |
| Routes missing | Distribute list, auto-summary, 15-hop limit |

---

## Step 5 — Is Policy Blocking It?

```
show route-map
show ip prefix-list
show ip access-lists
show ip bgp neighbors <ip> routes
show ip bgp neighbors <ip> advertised-routes
```

```
Common policy mistakes:
  - implicit deny at the end of a route map
  - prefix list with the wrong ge/le
  - distribute list applied in the wrong direction
  - ACL missing "permit" for the routing protocol
  - BGP outbound filter blocking your own prefix
  - redistribution without a seed metric
```

```
Remember: route filters affect ROUTING updates, not DATA traffic.
A missing route and a blocked packet are different problems.
```

---

## Common Failure Patterns

### Routing loop

```
Symptom:
  traceroute shows the same routers repeating
  TTL exceeded messages
  high CPU, link saturation

Causes:
  - mutual redistribution without tags/filters
  - summarization covering unallocated space
  - inconsistent static routes
  - count-to-infinity in a broken DV design
  - stale BGP routes after a policy change

Fix:
  - find the loop with traceroute
  - check the routing table on each hop
  - look for routes pointing at each other
  - add filters/tags/AD corrections
```

### Blackhole

```
Symptom:
  traffic reaches a router and disappears
  ping fails beyond a point

Causes:
  - summary route to Null0 covering real addresses
  - next hop unreachable
  - route installed but interface down
  - firewall/ACL drop
  - MTU blackhole (large packets fail, small succeed)

Fix:
  - `show ip route <prefix>` at the last responding hop
  - check next-hop reachability
  - test with different packet sizes (MTU)
```

### Asymmetric routing

```
Symptom:
  ping works, TCP sessions hang or reset
  stateful firewall drops return traffic
  traceroute differs in each direction

Causes:
  - ECMP
  - multiple uplinks with different policies
  - summarization
  - BGP best-path differences

Fix:
  - verify both directions
  - check firewall state
  - tune LOCAL_PREF / MED / metrics
```

### MTU / fragmentation

```
Symptom:
  small pings work, large transfers stall
  SSH connects but freezes
  websites partially load

Causes:
  - path MTU smaller than the packet
  - ICMP "fragmentation needed" blocked
  - tunnel overhead (GRE, IPsec, VXLAN)

Fix:
  - ping with DF and increasing sizes
  - `show ip interface` MTU
  - adjust MSS clamping or MTU
  - allow ICMP type 3 code 4
```

### Duplicate router ID / duplicate IP

```
Symptom:
  OSPF adjacency flaps or refuses to form
  intermittent connectivity

Check:
  show ip ospf
  show ip interface brief
  show ip arp
```

### Summarization blackhole

```
Symptom:
  some subnets work, others in the same summary fail

Cause:
  summary covers space that is not actually routed

Fix:
  advertise more specifics, or install a Null0 route
  deliberately, or fix the address plan
```

---

## Data Plane vs Control Plane

```
Control plane says: "route exists"
Data plane says:    "packet actually forwards"

They can disagree because of:
  - FIB programming failure
  - hardware/software inconsistency
  - TCAM exhaustion
  - ACL or QoS policy dropping traffic
  - ECMP hash selecting a broken path
```

```
If `show ip route` looks correct but traffic fails:
  - check interface counters
  - check ACL/QoS counters
  - capture traffic on ingress and egress
  - test from the router itself vs through the router
```

---

## IPv6 Troubleshooting

```
ping6 / ping -6
traceroute6
show ipv6 route
show ipv6 neighbors
show ipv6 interface
show ipv6 ospf neighbor
show bgp ipv6 unicast summary
```

| Symptom | Check |
|---|---|
| No global address | RA received? SLAAC/DHCPv6? DAD failed? |
| Neighbour unreachable | NDP entry, link-local reachability |
| Route missing | IGP/BGP address family activated? |
| BGP session up, no routes | AFI/SAFI activation, next-hop reachability |
| Large packets fail | PMTUD, ICMPv6 Packet Too Big blocked |

```
IPv6 common gotchas:
  - forgetting `ipv6 unicast-routing`
  - BGP neighbour not activated in the ipv6 address family
  - link-local next hop without an outgoing interface
  - ICMPv6 blocked (NDP and PMTUD depend on it)
```

---

## Troubleshooting Flow

```
1. Confirm the symptom and scope
     one host? one subnet? one direction? one app?

2. Check L1/L2
     interface up? errors? VLAN? STP? ARP/NDP?

3. Check L3 addressing
     correct IP/mask/gateway? duplicate? overlapping subnets?

4. Check the routing table
     route present? correct next hop? preferred route?

5. Check the protocol
     adjacency up? LSDB/neighbours correct? timers/auth?

6. Check policy
     filters, route maps, redistribution, summarization?

7. Check the data plane
     counters, ACLs, QoS, MTU, capture?

8. Change one thing at a time and verify
```

```
Document what you checked. Half of troubleshooting is
proving what is NOT the problem.
```

---

## Lab Exercises

```
1. Build a 3-router OSPF triangle. Break a link and observe convergence.
2. Configure RIPv2 with split horizon off and reproduce count-to-infinity.
3. Build eBGP between two ASes, then break it with a wrong remote-as.
4. Add an iBGP session without next-hop-self and observe the route failure.
5. Create a summary route that blackholes a subnet; diagnose it.
6. Configure mutual redistribution and create a loop; fix it with tags.
7. Build an ECMP topology and test per-flow hashing.
8. Configure OSPFv3 and break it with an MTU mismatch.
9. Configure BGP with an inbound prefix filter and verify with
   `advertised-routes` / `routes`.
10. Inject a default route in three different ways and compare AD.
```

---

## Quick Revision

| Symptom | First check |
|---|---|
| No route | Protocol adjacency, network statement, filters |
| Wrong route | AD, metric, summary, longest prefix match |
| Route but no traffic | Next-hop reachability, ACL, MTU, data plane |
| OSPF stuck | Area, hello/dead, auth, MTU, router ID |
| BGP Active | TCP 179, remote-as, route to peer |
| BGP up, no routes | Inbound filter, next hop, AF activation |
| Intermittent | Flapping link, duplicate IP/ID, ECMP, MTU |
| Loops | Mutual redistribution, summaries, stale routes |
| Slow convergence | Timers, hold-down, SPF tuning, BFD |

- Prove L1/L2/L3 before debugging routing protocols
- A route in the RIB does not guarantee the FIB forwards
- Check the return path, not just the forward path
- Policy filters routes, not packets
- MTU blackholes look like "some sites work, some don't"
- Change one variable at a time

---

← [25-ipv6-routing](25-ipv6-routing.md) • [↑ Computer Networks](README.md)
