# Computing Environments

> [!NOTE]
> **Module:** Module I – Introduction
>
> **Difficulty:** ⭐⭐⭐☆☆
>
> **Prerequisites:**
> - [Clustered Systems](clustered-systems.md)
> - [System Programs](system-programs.md)
>
> **Scope:** Linux and C only. No Windows or Java.

---

# Learning Objective

After reading this note, you should be able to:

- Compare client-server and peer-to-peer environments.
- Explain how virtualization works and distinguish Type 1 from Type 2 hypervisors.
- Explain the defining properties of cloud computing.
- Describe the constraints of real-time embedded systems.
- Explain what open-source means for an operating system.
- Match each environment to the OS features it stresses.
- Give a concrete Linux example for each environment.

---

# Why Do We Need to Study Computing Environments?

## The Problem

The same operating-system concepts appear in very different settings.

A web server, a phone, a car's brake controller and a cloud data centre all have a scheduler, memory management and device drivers. But their priorities differ:

- A server optimises throughput and concurrency.
- A phone optimises energy and responsiveness.
- A brake controller optimises a hard deadline.
- A cloud host optimises isolation and elasticity.

An OS design that is excellent for one environment can be wrong for another. Understanding the environment explains why the design choices were made.

---

# Real World Analogy

Transport for different jobs.

- A **bus** moves many passengers on a fixed route. This is client-server: one central service, many clients.
- A **carpool** lets every participant both drive and ride. This is peer-to-peer.
- A **rental fleet** gives each driver an isolated vehicle from a shared pool. This is virtualization and cloud.
- An **ambulance** must arrive within a fixed time, no matter the traffic. This is real-time.
- An **open-source vehicle design** lets anyone inspect and modify the plans. This is open source.

Each environment is a different contract about sharing, timing and control.

---

# Intuition

```text
   Client-server              Peer-to-peer

   client --> server          peer <--> peer
   client --> server          peer <--> peer
   client --> server          peer <--> peer

   centralized                decentralized


   Virtualization             Cloud

   +------------------+       +------------------+
   | host OS/hypervisor|      | provider network |
   |  guest  guest     |      | elastic resources|
   +------------------+       +------------------+
```

The environment determines what the OS must guarantee: centralised service, decentralised cooperation, isolation, elasticity, deadline or openness.

---

# Formal Definition

A **computing environment** is the combination of hardware, operating system, network and usage model in which programs run.

| Environment | Defining idea | Primary OS concern |
|---|---|---|
| Client-server | Clients request services from a central server | Concurrency, authentication, scalability |
| Peer-to-peer | Peers act as both client and server | Decentralised discovery, trust, churn |
| Virtualization | A hypervisor runs multiple guest systems on one host | Isolation, resource partitioning, device emulation |
| Cloud computing | Elastic resources delivered over a network | Multi-tenancy, scheduling, metering, fault tolerance |
| Real-time embedded | Correctness depends on meeting deadlines | Deterministic scheduling, low latency, small footprint |
| Open-source | Source code is available and modifiable | Transparency, community development, customisation |

---

# Client-Server

A **client** requests a service. A **server** provides it. The server usually owns the data and the shared resource.

```text
   browser  --- HTTP --->  web server  --->  database
   mail app --- IMAP --->  mail server
   client   --- SQL  --->  database server
```

| Aspect | Detail |
|---|---|
| Centralisation | Server is the authority |
| OS concern | Many concurrent connections, fairness, security |
| Scaling | Vertical (bigger server) or horizontal (more servers) |
| Failure | Server failure stops the service unless replicated |
| Linux example | `nginx`, `postgresql`, `sshd` |

The server OS must handle thousands of sockets, protect tenants from each other and log activity. The client OS mostly needs a network stack and a user interface.

---

# Peer-to-Peer

In a **peer-to-peer** system, every node can act as both client and server. There is no single owner of the data.

```text
   peer A <----> peer B
     ^  \        /  ^
     |   \      /   |
     v    v    v    v
   peer C <----> peer D
```

| Aspect | Detail |
|---|---|
| Decentralisation | No central authority |
| OS concern | Discovery, trust, churn, NAT traversal |
| Scaling | Grows with participants |
| Failure | Resilient to individual node loss |
| Linux example | BitTorrent clients, IPFS nodes |

Peer-to-peer changes the security model. A peer cannot assume that another peer is honest, so content hashing, signatures and reputation matter.

---

# Virtualization

**Virtualization** runs one or more guest operating systems on a host by inserting a **hypervisor** between the guests and the hardware.

## Type 1 hypervisor

Runs directly on the hardware, with no host OS beneath it.

```text
   +--------+ +--------+ +--------+
   | guest  | | guest  | | guest  |
   +--------+ +--------+ +--------+
   |        Type 1 hypervisor     |
   +------------------------------+
   |           hardware           |
   +------------------------------+
```

Examples: KVM (as a kernel module), Xen, VMware ESXi.

## Type 2 hypervisor

Runs as an application on top of a host OS.

```text
   +--------+ +--------+
   | guest  | | guest  |
   +--------+ +--------+
   |   Type 2 hypervisor  |
   +----------------------+
   |       host OS        |
   +----------------------+
   |       hardware       |
   +----------------------+
```

Examples: VirtualBox, QEMU running as a process.

| Aspect | Type 1 | Type 2 |
|---|---|---|
| Position | On bare metal | On a host OS |
| Performance | Higher | Lower |
| Use | Data centres | Desktops, development |

## Containers are not virtual machines

A container shares the host kernel and isolates processes with namespaces and cgroups. It virtualises the operating-system environment, not the hardware.

| Property | Virtual machine | Container |
|---|---|---|
| Kernel | Separate guest kernel | Shared host kernel |
| Isolation | Strong, hardware-assisted | Process-level namespaces |
| Startup | Seconds | Milliseconds |
| Density | Lower | Higher |
| Linux tools | KVM, QEMU | `namespaces`, `cgroups`, Docker, Podman |

```bash
ls /sys/fs/cgroup
unshare --pid --fork --mount-proc bash
```

---

# Cloud Computing

**Cloud computing** delivers computing resources over a network on demand, with elasticity and measured usage.

| Property | Meaning |
|---|---|
| On-demand self-service | Resources are provisioned without human intervention |
| Broad network access | Reachable over standard networks |
| Resource pooling | Many tenants share a pool of hardware |
| Elasticity | Scale up and down with demand |
| Measured service | Usage is metered and billed |

| Service model | What the provider manages | Example |
|---|---|---|
| IaaS | Hardware, network, virtualization | Virtual machines, block storage |
| PaaS | Runtime and platform | Managed application hosting |
| SaaS | The whole application | Web mail, office suites |

The cloud OS concern is **multi-tenancy**: one physical machine hosts workloads from different customers, so isolation, scheduling fairness and accounting become critical.

---

# Real-Time Embedded Systems

A **real-time system** must produce the correct result *by a deadline*. Being late is a failure, even if the answer is correct.

| Type | Requirement | Example |
|---|---|---|
| Hard real-time | A missed deadline is a system failure | Airbag, brake control |
| Firmware real-time | Occasional misses degrade quality | Video streaming, audio |
| Soft real-time | Late results are less useful but tolerated | Interactive UI |

| Aspect | General-purpose OS | Real-time OS |
|---|---|---|
| Goal | Throughput and fairness | Predictability and bounded latency |
| Scheduler | Best-effort, fair | Priority or deadline-based |
| Interrupt latency | Variable | Carefully bounded |
| Memory | Paging allowed | Often no demand paging |
| Footprint | Large | Small |
| Linux example | `PREEMPT_RT` patch set | FreeRTOS, Zephyr |

Embedded systems often run in C with no virtual memory and no user/kernel separation, because every cycle and every byte matters.

---

# Open-Source Systems

An **open-source** operating system publishes its source code under a licence that allows study, modification and redistribution.

| Aspect | Closed source | Open source |
|---|---|---|
| Source access | Restricted | Available |
| Auditability | Vendor only | Anyone |
| Customisation | Vendor roadmap | Local patches possible |
| Support | Vendor contract | Community and vendors |
| Examples | Proprietary systems | Linux, BSD, FreeRTOS |

Open source does not mean insecure or unsupported. It means the code can be inspected, which is valuable for security review, education and long-term maintenance.

---

# Comparing the Environments

| Environment | Sharing model | Failure model | Key metric |
|---|---|---|---|
| Client-server | Central server | Server down means service down | Throughput and latency |
| Peer-to-peer | Decentralised | Node loss tolerated | Availability and trust |
| Virtualization | Host partitions guests | Guest failure is isolated | Isolation and density |
| Cloud | Pooled multi-tenant | Provider fault tolerance | Elasticity and cost |
| Real-time embedded | Dedicated device | Missed deadline is failure | Worst-case latency |
| Open source | Shared codebase | Community maintenance | Transparency and control |

---

# Observing Environments on Linux

```bash
systemd-detect-virt
```

```text
kvm
```

```bash
cat /proc/1/cgroup
lsns
```

```bash
uname -a
cat /etc/os-release
```

`systemd-detect-virt` reports whether the system is a virtual machine or container. `lsns` lists namespaces, which are the basis of container isolation. `/etc/os-release` identifies the distribution.

---

# Common Misconceptions

### "A container is a lightweight virtual machine."

Incorrect.

A container shares the host kernel. A virtual machine runs its own kernel under a hypervisor.

### "Cloud computing is just someone else's computer."

Partially true but incomplete.

Cloud adds elasticity, metering, multi-tenancy and managed services. The interesting problems are isolation and scheduling at scale.

### "Real-time means fast."

Incorrect.

Real-time means **predictable**. A slow but bounded response can be real-time; a fast but occasionally late response is not.

### "Peer-to-peer has no servers."

Incorrect.

Pure peer-to-peer may have no dedicated server, but many systems use trackers, bootstrap nodes or rendezvous servers.

### "Open source means no security."

Incorrect.

Openness allows independent audit. Security depends on engineering practice, not on whether the source is visible.

---

# Interview Questions

### Basic

- Compare client-server and peer-to-peer.
- What is virtualization? Name two hypervisor types.
- What are the defining properties of cloud computing?
- What is a real-time system?

### Intermediate

- Compare a virtual machine and a container.
- Why does a real-time OS avoid demand paging?
- What does multi-tenancy require from a cloud OS?
- How does peer-to-peer change the trust model?

### Advanced

- How does KVM use hardware virtualization extensions?
- Why is worst-case latency more important than average latency in a real-time system?
- How do namespaces and cgroups together provide container isolation?
- What are the security risks of running untrusted code in a shared cloud host?

---

# University Exam Notes

### Definitions

- **Client-server:** A model in which clients request services from a central server.
- **Peer-to-peer:** A model in which nodes act as both clients and servers.
- **Virtualization:** Running one or more guest systems on a host through a hypervisor.
- **Hypervisor:** Software that creates and manages virtual machines.
- **Cloud computing:** On-demand, elastic, measured computing resources delivered over a network.
- **Real-time system:** A system whose correctness depends on meeting deadlines.
- **Open-source system:** A system whose source code is available for study and modification.

### Frequently Asked Questions

- Compare client-server and peer-to-peer environments.
- Explain virtualization and the two hypervisor types.
- Differentiate between a virtual machine and a container.
- Explain the characteristics of cloud computing.
- What is a real-time system? Differentiate hard and soft real-time.
- What is open-source software? What are its advantages?

---

# Key Takeaways

- The environment determines which OS properties matter most.
- **Client-server** centralises authority; **peer-to-peer** decentralises it.
- **Virtualization** isolates whole systems; **containers** isolate processes on a shared kernel.
- **Cloud** adds elasticity, multi-tenancy and metering.
- **Real-time** is about bounded latency, not raw speed.
- **Open source** enables audit, customisation and long-term maintenance.

---

# References

- Operating System Concepts — Silberschatz
- Distributed Systems — Tanenbaum and van Steen
- Linux Kernel Documentation — `namespaces`, `cgroup-v2`
- [Clustered Systems](clustered-systems.md)
- [System Programs](system-programs.md)
- [Multiprocessor Systems](multiprocessor-systems.md)
- [Storage Hierarchy](storage-hierarchy.md)
