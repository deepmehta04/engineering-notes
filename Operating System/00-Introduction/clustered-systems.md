# Clustered Systems

> [!NOTE]
> **Module:** Module I – Introduction
>
> **Difficulty:** ⭐⭐⭐☆☆
>
> **Prerequisites:**
> - [Multiprocessor Systems](multiprocessor-systems.md)
> - [Storage Hierarchy](storage-hierarchy.md)
>
> **Scope:** Linux and C only. No Windows or Java.

---

# Learning Objective

After reading this note, you should be able to:

- Define a cluster and explain why it is used.
- Distinguish scale-up from scale-out.
- Explain what a SAN is and how it differs from NAS and a file server.
- Compare asymmetric clustering with symmetric clustering.
- Explain failover, heartbeat, quorum and split-brain.
- Explain how load balancing works across cluster nodes.
- Name the main Linux clustering components and what each does.

---

# Why Do We Need Clustered Systems?

## The Problem

One computer has limits.

- A single CPU socket can hold only so many cores.
- A single machine has finite memory slots and PCIe lanes.
- A single power supply, motherboard or network card is a single point of failure.
- A single machine cannot survive a disk controller failure, a kernel panic or a flood.

Some workloads need more capacity than one machine can provide. Others need to keep running when a machine dies.

A **cluster** solves both problems by connecting several independent computers so they cooperate as one service.

---

# Real World Analogy

A hospital with several doctors on call.

- One doctor can see only one patient at a time and cannot work 24 hours without rest.
- Several doctors can share the patient load.
- If one doctor becomes ill, the others take over the shift.
- A shared records system lets any doctor continue a case.
- A pager system tells the others when one stops responding.

A cluster is the on-call team. The shared records are shared storage. The pager is the heartbeat.

---

# Intuition

A cluster is a group of nodes that cooperate.

```text
   clients
      |
      v
   +--------+       +--------+       +--------+
   | node A | <---> | node B | <---> | node C |
   +---+----+       +---+----+       +---+----+
       |                |                |
       +----------------+----------------+
                        |
                  shared storage
                    (SAN / NAS)
```

Each node is a complete computer with its own CPU, memory and operating system. They are not a single multiprocessor machine; they communicate over a network.

---

# Formal Definition

A **cluster** is a set of independent computers, called nodes, connected by a network and configured to cooperate in providing a service, sharing work and/or providing redundancy.

**Scale-up** means making one machine bigger: more CPUs, more memory, more I/O.

**Scale-out** means adding more machines. Clusters are scale-out.

| Property | Scale-up | Scale-out |
|---|---|---|
| Method | Bigger single machine | More machines |
| Limit | Hardware and cost ceiling | Practical limits of coordination |
| Failure | One machine, one risk | Can tolerate node failure |
| Complexity | Lower software complexity | Higher coordination complexity |
| Examples | Large SMP server | Web farm, database cluster |

---

# Why Clusters Are Used

| Goal | How a cluster helps |
|---|---|
| **High availability** | If one node fails, another takes over |
| **Scalability** | Add nodes to handle more load |
| **Performance** | Distribute work across nodes |
| **Maintenance** | Take one node offline without stopping service |
| **Cost** | Commodity nodes can be cheaper than one large server |

Not every application clusters well. A workload that cannot be partitioned, or that requires strong shared state, is hard to scale out.

---

# Shared Storage: SAN and NAS

Clusters often need every node to see the same data.

## SAN

A **Storage Area Network** is a dedicated high-speed network of block storage devices. Nodes see raw block devices (LUNs), not files.

```text
   node A ---\
   node B ----+---- SAN switch ---- [ disk array ]
   node C ---/                        (block LUNs)
```

A SAN exposes **blocks**. The node's filesystem decides how to interpret them. Because block access is not safely shared by two ordinary filesystems at once, a cluster filesystem or a distributed lock manager is required.

## NAS

**Network Attached Storage** exposes **files** over a network protocol such as NFS or SMB. The storage device owns the filesystem.

| Property | SAN | NAS |
|---|---|---|
| Exposes | Block devices | Files and directories |
| Filesystem lives on | The client node | The storage appliance |
| Protocol | Fibre Channel, iSCSI | NFS, SMB |
| Typical use | Databases, cluster filesystems | File sharing, home directories |
| Sharing | Needs cluster-aware filesystem | Built in |

A SAN is not the same as a file server, and it is not the cluster itself. It is the shared storage layer the cluster uses.

---

# Asymmetric Clustering

In **asymmetric clustering**, one node is active and the others are standbys.

```text
   +-------------+        +-------------+
   |  Active A   |        | Standby B   |
   | serves load |        | monitors A  |
   +------+------+        +------+------+
          |                      |
          +------ heartbeat -----+
          |
     shared storage
```

If the active node fails, the standby detects the missing heartbeat, mounts the shared storage and takes over the service address.

| Advantage | Disadvantage |
|---|---|
| Simple to reason about | Standby capacity is idle |
| Clear failover target | Wastes hardware |
| Fewer locking problems | Failover time can be seconds to minutes |

---

# Symmetric Clustering

In **symmetric clustering**, all nodes are active and share the work.

```text
   +-------------+   +-------------+   +-------------+
   |  Active A   |   |  Active B   |   |  Active C   |
   | serves load |   | serves load |   | serves load |
   +------+------+   +------+------+   +------+------+
          |                 |                 |
          +-----------------+-----------------+
                            |
                      shared storage
```

If one node fails, the survivors redistribute its work.

| Advantage | Disadvantage |
|---|---|
| Full use of hardware | Needs shared storage and careful locking |
| Better throughput | More complex coordination |
| Graceful degradation | Split-brain risk |

---

# Failover

**Failover** is the process of moving a service from a failed node to a healthy one.

```text
   1. Node A is serving the service and holding the virtual IP.
   2. Node A stops sending heartbeats.
   3. Node B decides A is dead after a timeout.
   4. Node B fences A to ensure A cannot write shared storage.
   5. Node B mounts the storage and claims the virtual IP.
   6. Clients reconnect to node B.
```

**Fencing** (also called STONITH, "shoot the other node in the head") is essential. Without it, a node that is merely slow might still be writing to shared storage when the standby takes over, corrupting data.

---

# Heartbeat

A **heartbeat** is a periodic signal a node sends to prove it is alive.

| Property | Value |
|---|---|
| Channel | Dedicated network link or serial cable |
| Interval | Typically tens to hundreds of milliseconds |
| Timeout | Several missed beats before declaring failure |
| Risk | False positives cause unnecessary failover |

A dedicated heartbeat link is preferred because a congested public network can delay heartbeats and trigger a false failure.

---

# Quorum and Split-Brain

**Split-brain** happens when two halves of a cluster each believe the other is dead and both try to serve the same resource.

```text
   network partition
   +---------+     X     +---------+
   | nodes   |           | nodes   |
   | A and B |           | C and D |
   +---------+           +---------+
        both sides think they are the only survivors
```

**Quorum** prevents this by requiring a majority of votes before a partition may act.

| Cluster size | Quorum |
|---|---|
| 3 nodes | 2 |
| 5 nodes | 3 |
| 2 nodes | Needs a tie-breaker or witness |

Without quorum, a partition must stop serving rather than risk corruption.

---

# Load Balancing

Symmetric clusters distribute work across nodes. Common strategies:

| Strategy | How it works |
|---|---|
| Round robin | Requests go to nodes in turn |
| Least connections | Send to the node with the fewest active sessions |
| Least response time | Send to the fastest node |
| Consistent hashing | Map keys to nodes with minimal reshuffling |
| Source affinity | Keep a client on the same node |

Load balancing can happen at a hardware load balancer, a virtual IP, a DNS layer or an application-level proxy.

---

# Linux Clustering Components

| Component | Role |
|---|---|
| **Corosync** | Cluster messaging and membership |
| **Pacemaker** | Resource manager: starts, stops and moves services |
| **DRBD** | Replicated block device over the network |
| **Ceph** | Distributed object, block and file storage |
| **NFS / GFS2 / OCFS2** | Shared or cluster filesystems |
| **Keepalived** | Virtual IP failover using VRRP |
| **HAProxy** | Load balancing across active nodes |

```bash
pcs status
corosync-cfgtool -s
drbdadm status
ceph -s
```

A typical two-node Linux service cluster uses Corosync for membership, Pacemaker for resource control and a shared or replicated disk for data.

---

# Common Misconceptions

### "A cluster is just a multiprocessor machine."

Incorrect.

A multiprocessor shares memory and runs one OS instance. A cluster is several independent machines with their own memory and OS, connected by a network.

### "A SAN is the same as NAS."

Incorrect.

A SAN exposes block devices. NAS exposes files. They solve different problems.

### "More nodes always means more availability."

Incorrect.

More nodes add coordination and split-brain risk. Availability depends on quorum, fencing and correct configuration.

### "Failover is instantaneous."

Incorrect.

Detection, fencing and service restart take time. Failover can be seconds to minutes.

### "Load balancing and high availability are the same thing."

Incorrect.

Load balancing spreads work. High availability keeps the service running after a failure. A cluster often needs both.

---

# Interview Questions

### Basic

- What is a cluster? Why is it used?
- Differentiate between scale-up and scale-out.
- What is a SAN? How does it differ from NAS?
- What is failover?

### Intermediate

- Compare asymmetric and symmetric clustering.
- What is a heartbeat, and why does it need a dedicated link?
- What is split-brain, and how does quorum prevent it?
- What is fencing, and why is it necessary before failover?

### Advanced

- How would you design a two-node cluster with no shared storage?
- Why does a cluster filesystem need distributed locking?
- How do consistent hashing and least-connections load balancing differ?
- What happens when a cluster loses quorum, and why is that safer than serving?

---

# University Exam Notes

### Definitions

- **Cluster:** A group of independent computers connected by a network that cooperate to provide a service.
- **Node:** One computer in a cluster.
- **SAN:** A dedicated network of shared block storage.
- **NAS:** A storage appliance that exposes files over a network.
- **Asymmetric clustering:** One active node with one or more standbys.
- **Symmetric clustering:** All nodes are active and share the load.
- **Failover:** Moving a service from a failed node to a healthy one.
- **Heartbeat:** A periodic liveness signal between nodes.
- **Quorum:** A majority requirement that prevents split-brain.
- **Split-brain:** Two partitions both believing they should serve the same resource.

### Frequently Asked Questions

- Define a clustered system and explain its goals.
- Differentiate between asymmetric and symmetric clustering.
- Explain SAN and NAS with diagrams.
- What is failover? Explain its steps.
- What is a heartbeat? Why is it needed?
- Explain quorum and split-brain.
- How does load balancing work in a cluster?

---

# Key Takeaways

- A cluster is **several independent machines** cooperating, not one multiprocessor.
- Clusters provide **high availability** and **scale-out** capacity.
- A **SAN** exposes blocks; **NAS** exposes files.
- **Asymmetric** clustering uses a standby; **symmetric** clustering keeps all nodes active.
- **Failover** requires a **heartbeat**, **fencing** and often **shared storage**.
- **Quorum** prevents **split-brain** after a network partition.
- **Load balancing** spreads work; high availability survives failure.

---

# References

- Operating System Concepts — Silberschatz
- Distributed Systems — Tanenbaum and van Steen
- Pacemaker and Corosync documentation
- [Multiprocessor Systems](multiprocessor-systems.md)
- [Storage Hierarchy](storage-hierarchy.md)
- [Computing Environments](computing-environments.md)
- `man 1 pcs`, `man 8 drbdadm`
