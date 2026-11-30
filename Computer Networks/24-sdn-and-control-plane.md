# SDN and the Control Plane

## What It Is

**Software-Defined Networking (SDN)** separates the **control plane** (where routing decisions are made) from the **data plane** (where packets are forwarded), and centralises control in software.

```
Traditional network:
  every router runs its own control plane and data plane

SDN:
  one controller computes paths for many switches
  switches just forward according to installed rules
```

```
        ┌──────────────────────────────┐
        │   SDN CONTROLLER (control)   │
        │   topology, policy, paths    │
        └──────────────┬───────────────┘
                       │ southbound API (OpenFlow, PCEP, NETCONF)
        ┌──────────────┼───────────────┐
        ▼              ▼               ▼
    ┌───────┐      ┌───────┐      ┌───────┐
    │Switch │      │Switch │      │Switch │   data plane only
    └───────┘      └───────┘      └───────┘
```

---

## Traditional vs SDN

| | Traditional | SDN |
|---|---|---|
| Control plane | Distributed on every router | Centralised controller |
| Intelligence | In the devices | In software |
| Configuration | Per-device CLI | Central policy / API |
| Topology view | Local | Global |
| Path computation | Each router independently | Controller computes |
| Change speed | Slow, device-by-device | Fast, programmatic |
| Failure domain | Localised | Controller is critical |
| Vendor lock-in | Device-specific | Open interfaces (ideally) |

```
Traditional: "the network is the sum of its devices"
SDN:         "the network is a programmable system"
```

---

## SDN Architecture

```
┌─────────────────────────────────────────┐
│  APPLICATION LAYER                      │
│  intent, security, TE, monitoring apps  │
├─────────────────────────────────────────┤
│           northbound API (REST)         │
├─────────────────────────────────────────┤
│  CONTROL LAYER                          │
│  controller: topology, path computation │
├─────────────────────────────────────────┤
│    southbound API (OpenFlow, PCEP, ...) │
├─────────────────────────────────────────┤
│  INFRASTRUCTURE LAYER                   │
│  switches, routers, virtual switches    │
└─────────────────────────────────────────┘
```

### Northbound API

```
- Applications talk to the controller
- Usually REST / RESTCONF / gRPC
- Intent-based: "allow web traffic", not "install flow entry 47"
```

### Southbound API

```
- Controller talks to the data plane
- OpenFlow, PCEP, NETCONF, gNMI, CLI, vendor APIs
```

---

## OpenFlow

OpenFlow was the original SDN southbound protocol. It defines a **flow table** in each switch.

```
Flow entry:
┌──────────────┬──────────────┬──────────────┬───────────┐
│  Match       │  Priority    │  Counters    │  Actions  │
│  fields      │              │              │           │
└──────────────┴──────────────┴──────────────┴───────────┘
```

Match fields can include:

```
ingress port, src/dst MAC, EtherType, VLAN ID,
src/dst IPv4/IPv6, IP protocol, TCP/UDP ports,
MPLS label, metadata
```

Actions:

```
output port, drop, group, queue,
push/pop VLAN, set field, dec TTL, controller
```

```
Packet arrives → match highest-priority flow entry → apply actions
No match → table-miss entry (usually send to controller or drop)
```

### Flow table pipeline

```
Table 0 ──► Table 1 ──► Table 2 ──► ... ──► output

Each table can:
  - match and apply actions
  - goto another table
  - send to controller
  - drop
```

This pipeline lets the controller express multi-stage policy (classification → routing → ACL → QoS).

---

## Controllers

| Controller | Notes |
|---|---|
| ONOS | Carrier-grade, high availability, intent framework |
| OpenDaylight (ODL) | Modular, broad protocol support |
| Ryu | Lightweight Python controller, good for learning |
| Floodlight | Java, OpenFlow-focused |
| POX | Educational Python controller |
| Cisco APIC / VMware NSX | Commercial SDN platforms |

```
Controller responsibilities:
  - discover topology (via OpenFlow, LLDP, BGP-LS)
  - compute paths
  - install flow entries
  - react to failures
  - expose APIs to applications
  - enforce policy
```

---

## Programmable Data Planes

### Open vSwitch (OVS)

```
- Software switch
- Supports OpenFlow, VXLAN, GRE, VLANs
- Common in hypervisors and cloud
```

### P4

```
- Programming language for packet processing
- Defines the parser, match-action pipeline, and deparser
- Runs on P4-capable ASICs, SmartNICs, and software switches
- Enables custom protocols and telemetry (INT)
```

```
OpenFlow:  controller programs flow entries
P4:        you program how the pipeline itself works
```

---

## SDN Use Cases

| Use case | How SDN helps |
|---|---|
| Data centre | Automated fabric, VM mobility, overlay networks |
| SD-WAN | Central policy across MPLS, Internet, LTE |
| Traffic engineering | Global path computation, bandwidth |
| Network slicing | Per-slice isolation and policy |
| Security | Central ACLs, micro-segmentation |
| Cloud networking | VPCs, virtual routers, overlays |

### SD-WAN

```
       ┌──────── SD-WAN controller ────────┐
       │ policy: app-aware, path selection │
       └───────────────┬───────────────────┘
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
   Branch 1        Branch 2        Branch 3
   MPLS + Internet + LTE, IPsec overlay
```

```
SD-WAN = SDN principles applied to WAN:
  - central policy
  - multiple transports (MPLS, broadband, LTE)
  - application-aware path selection
  - encrypted overlay (IPsec)
```

---

## SDN and Routing Protocols

SDN does not eliminate routing protocols — it often uses them.

```
BGP-LS   → controller learns topology and TE information via BGP
PCEP     → controller computes and signals paths to routers
BGP      → controllers peer with routers for routing information
NETCONF  → controller configures devices
gNMI     → streaming telemetry
```

```
Common hybrid:
  - BGP/OSPF still run between routers
  - controller collects topology (BGP-LS) and computes TE paths
  - controller signals paths (PCEP) or installs flows (OpenFlow)
```

---

## Intent-Based Networking

```
Intent: "video conferencing must have < 50 ms latency"
   ↓
Controller translates to policy:
   - classify video flows
   - steer over low-latency paths
   - reserve bandwidth
   - verify continuously
```

```
IBN = intent + automation + assurance
     (what you want, not how to configure it)
```

---

## Pros and Cons

| Pros | Cons |
|---|---|
| Global network view | Controller is a single point of failure |
| Central policy and automation | Scalability limits (controller capacity) |
| Fast, programmatic changes | Control-plane latency to devices |
| Vendor-neutral interfaces (ideally) | Vendor implementations differ |
| Easier traffic engineering | Blast radius of a bad policy is large |
| Better telemetry and verification | Requires new skills and tooling |

```
SDN moves complexity from many devices into a controller
and the software that drives it.
```

---

## Quick Revision

| Concept | Key Point |
|---|---|
| SDN | Separate control and data planes |
| Controller | Central brain; computes and installs paths |
| Northbound API | Apps ↔ controller (REST, intent) |
| Southbound API | Controller ↔ devices (OpenFlow, PCEP, NETCONF) |
| OpenFlow | Flow tables with match/action entries |
| Table-miss | Default rule when no flow matches |
| OVS | Software switch supporting OpenFlow |
| P4 | Programmable packet pipeline |
| SD-WAN | SDN for WAN with overlay and app-aware routing |
| BGP-LS | Topology export to controller |
| PCEP | Controller signals paths to routers |
| Intent-based | Declare outcome, controller implements |

- SDN centralises control but not necessarily forwarding
- OpenFlow = match/action flow tables
- Controllers need high availability or they become the outage
- Most real deployments are hybrid: protocols + controller
- SD-WAN is the most widespread enterprise SDN use case
- Intent-based networking is the automation layer on top

---

← [23-mpls-and-label-switching](23-mpls-and-label-switching.md) • [↑ Computer Networks](README.md) • [25-ipv6-routing](25-ipv6-routing.md) →
