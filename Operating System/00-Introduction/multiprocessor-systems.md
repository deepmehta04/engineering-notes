# Multiprocessor Systems

> [!NOTE]
> **Module:** Module I – Introduction
>
> **Difficulty:** ⭐⭐⭐☆☆
>
> **Prerequisites:**
> - [System Components](system-components.md)
> - [Storage Hierarchy](storage-hierarchy.md)
>
> **Scope:** Linux and C only. No Windows or Java.

---

# Learning Objective

After reading this note, you should be able to:

- Distinguish a single-processor system from a multiprocessor system.
- Explain symmetric multiprocessing and asymmetric multiprocessing.
- Describe dual-core and multicore designs and what they share.
- Explain why cache coherence is necessary.
- Explain NUMA and why remote memory is slower than local memory.
- Describe the scheduling implications of multiple CPUs: run queues, affinity and load balancing.
- Use `lscpu`, `nproc`, `taskset` and `numactl` to observe and control CPU placement.

---

# Why Do We Need Multiprocessor Systems?

## The Problem

A single CPU core can execute only one instruction stream at a time.

Clock frequency stopped scaling around the mid-2000s because of power and heat limits. The only practical way to add compute capacity was to put more cores on a chip.

But multiple CPUs create new problems:

- They share memory, so caches can hold conflicting copies.
- They share devices, so interrupts must be routed.
- They run tasks concurrently, so the scheduler needs per-CPU queues and load balancing.
- Their memory may not be equally close, so placement affects latency.

Multiprocessor support is therefore not just "more hardware". It changes the operating system's design.

---

# Real World Analogy

A kitchen with several cooks.

- **One cook, one station:** only one dish is prepared at a time. Simple, but limited.
- **Several cooks, shared pantry:** more dishes at once, but they must not collide at the pantry.
- **Several cooks, separate pantries connected by a corridor:** each cook is fastest at their own pantry. Reaching into another cook's pantry works, but takes longer.

That last case is NUMA. Sharing works, but proximity matters.

---

# Intuition

```text
   Single processor

   +------+
   | CPU  |----+----> memory
   +------+    |
               +----> devices

   One instruction stream at a time.


   Symmetric multiprocessor

   +------+   +------+   +------+
   | CPU0 |   | CPU1 |   | CPU2 |
   +--+---+   +--+---+   +--+---+
      |          |          |
      +----------+----------+
                 |
              memory
```

All CPUs in the symmetric case are peers. Any CPU can run any task, including kernel code.

---

# Formal Definition

A **multiprocessor system** is a computer with two or more processors that share memory and devices and are managed by a single operating-system instance.

**Symmetric multiprocessing (SMP)** is a design in which all processors are peers: each can execute kernel code, handle interrupts and run any task.

**Asymmetric multiprocessing (AMP)** is a design in which one processor is the master and the others are subordinates that execute assigned work.

---

# Single-Processor vs Multiprocessor

| Aspect | Single processor | Multiprocessor |
|---|---|---|
| CPUs | One | Two or more |
| Parallel execution | One instruction stream | True parallel streams |
| Throughput | Limited by one core | Scales with cores and workload |
| Reliability | Single point of failure | Can survive one CPU failure |
| OS complexity | One run queue | Per-CPU queues, locking, affinity |
| Cost | Lower | Higher |

A single processor can still give the illusion of multitasking by rapidly switching between processes. A multiprocessor can execute several processes literally at the same instant.

---

# SMP vs Asymmetric Multiprocessing

| Aspect | Symmetric multiprocessing | Asymmetric multiprocessing |
|---|---|---|
| CPU roles | All peers | One master, rest subordinate |
| Kernel execution | Any CPU | Master only |
| Scheduling | Per-CPU queues with load balancing | Master assigns work |
| Complexity | Higher synchronisation cost | Simpler coordination |
| Failure of master | Not applicable | Can cripple the system |
| Typical use | Modern servers, desktops, phones | Specialised or embedded systems |

```text
   SMP:                          Asymmetric:

   +-----+  +-----+              +-----------+
   |CPU0 |  |CPU1 |              |  master   |
   +--+--+  +--+--+              +-----+-----+
      |        |                       |
      +--------+                  +----+----+
          |                       |         |
       memory                  slave 0   slave 1
```

The exam phrase to remember: **in SMP all CPUs are peers; in AMP one CPU is the master.**

---

# Dual-Core and Multicore Design

A **core** is an independent execution unit inside one processor package.

- **Dual-core** means two cores in one package.
- **Multicore** means many cores in one package.
- **Simultaneous multithreading (SMT)** lets one physical core present two logical CPUs to the OS.

```text
   +------------------ processor package ------------------+
   |  +--------+  +--------+  +--------+  +--------+        |
   |  | core 0 |  | core 1 |  | core 2 |  | core 3 |        |
   |  +---+----+  +---+----+  +---+----+  +---+----+        |
   |      |           |           |           |             |
   |      +-----------+-----+-----+-----------+             |
   |                        |                               |
   |                  shared L3 cache                       |
   +------------------------+-------------------------------+
                            |
                     memory controller
```

Cores usually have private L1 and L2 caches and share the last-level cache. Sharing gives fast core-to-core communication but also creates contention and coherence traffic.

---

# Cache Coherence

Each core caches memory independently. If two cores cache the same address and one writes it, the other may hold a stale copy.

**Cache coherence** is the set of rules that keeps those copies consistent.

```text
   core 0 cache: x = 10
   core 1 cache: x = 10

   core 0 writes x = 20
        |
        v
   coherence protocol invalidates core 1's copy

   core 1 reads x
        |
        v
   miss: fetch x = 20 from memory or from core 0's cache
```

Common protocols include **MESI** (Modified, Exclusive, Shared, Invalid). The cache line can be in one of four states:

| State | Meaning |
|---|---|
| Modified | Dirty, owned by this cache, not in memory |
| Exclusive | Clean, owned by this cache, matches memory |
| Shared | Clean, may be present in other caches |
| Invalid | Not valid, must be fetched |

Coherence is enforced in hardware, but it costs time: a write to a shared line can trigger invalidations and bus traffic.

---

# Non-Uniform Memory Access (NUMA)

In a NUMA system, each CPU socket has its own local memory controller. Memory attached to the local socket is fast; memory attached to another socket is reachable but slower.

```text
   +------------------+                 +------------------+
   | Socket 0         |                 | Socket 1         |
   | CPU0     CPU1    |                 | CPU2     CPU3    |
   |   |        |     |                 |   |        |     |
   | local RAM 0      |<-- interconnect ->| local RAM 1    |
   +------------------+                 +------------------+
        local: fast                       remote: slower
```

| Property | Local memory | Remote memory |
|---|---|---|
| Path | Own memory controller | Interconnect to another socket |
| Latency | Lower | Higher |
| Bandwidth | Higher | Shared and contended |
| OS strategy | Keep threads and data together | Avoid migration and remote allocation |

NUMA contrasts with **UMA** (uniform memory access), where every CPU reaches shared memory at roughly the same cost.

```bash
lscpu | grep -i numa
numactl --hardware
```

```text
available: 2 nodes (0-1)
node 0 cpus: 0 1 2 3
node 0 size: 32768 MB
node 1 cpus: 4 5 6 7
node 1 size: 32768 MB
```

A thread on node 0 that reads memory allocated on node 1 pays the interconnect latency. The OS tries to keep a thread and its memory on the same node.

---

# Scheduling Implications

Multiple CPUs change the scheduler.

## Per-CPU run queues

Each CPU has its own run queue. This reduces lock contention but requires **load balancing** so one CPU does not sit idle while another has a long queue.

```text
   CPU0 run queue: [P1] [P2] [P3]
   CPU1 run queue: []

   load balancer migrates a task from CPU0 to CPU1
```

## Processor affinity

A task runs faster on a CPU whose cache and TLB already hold its working set. **Affinity** pins a task to a CPU or a set of CPUs.

| Affinity | Meaning |
|---|---|
| Soft affinity | The scheduler tries to keep the task on the same CPU |
| Hard affinity | The task may run only on the specified CPUs |

```bash
taskset -c 0,1 ./program
taskset -p $$
```

## NUMA-aware placement

On a NUMA machine, affinity must consider memory locality, not just CPU load. Running a task on a CPU far from its data can be worse than waiting for a busy local CPU.

```c
#define _GNU_SOURCE
#include <sched.h>
#include <stdio.h>
#include <unistd.h>

int main(void)
{
    cpu_set_t set;
    CPU_ZERO(&set);
    CPU_SET(0, &set);

    if (sched_setaffinity(0, sizeof set, &set) == -1) {
        perror("sched_setaffinity");
        return 1;
    }

    printf("running on CPU %d\n", sched_getcpu());
    return 0;
}
```

## Amdahl's law

Adding cores does not scale speed without limit. If a fraction `p` of the work is parallel and `1 - p` is serial, the maximum speedup with `N` processors is:

```text
   speedup = 1 / ((1 - p) + p / N)
```

Even a small serial fraction caps the benefit. This is why a parallel program can stop improving after a few cores.

---

# Observing CPUs on Linux

```bash
lscpu
nproc
cat /proc/cpuinfo
```

```bash
lscpu | grep -E 'Socket|Core|Thread|NUMA'
```

```text
Socket(s):              1
Core(s) per socket:     8
Thread(s) per core:     2
NUMA node(s):           1
```

```bash
ls /sys/devices/system/cpu
cat /sys/devices/system/cpu/cpu0/topology/thread_siblings_list
```

These files describe the topology: which logical CPUs share a core, which share a cache, and which belong to which NUMA node.

---

# Common Misconceptions

### "Adding cores always doubles performance."

Incorrect.

Amdahl's law, memory bandwidth, cache contention and locking limit scaling. A serial section can dominate.

### "NUMA means some memory is unreachable."

Incorrect.

Remote memory is reachable, just slower. The OS prefers local allocation but can access any node.

### "SMP and multicore are the same thing."

Partially correct.

Multicore is one way to build an SMP system. SMP is about all processors being peers; multicore is about placing several cores in one package.

### "Cache coherence is the operating system's job."

Incorrect.

Coherence is enforced by hardware protocols. The OS must still handle memory ordering, barriers and NUMA placement.

### "Processor affinity always improves performance."

Incorrect.

Pinning can help locality, but it can also prevent load balancing and leave a core overloaded. Affinity is a tool, not a default.

---

# Interview Questions

### Basic

- Differentiate between a single-processor and a multiprocessor system.
- What is SMP? What is asymmetric multiprocessing?
- What is a core? What is dual-core?
- What is NUMA?

### Intermediate

- Why is cache coherence necessary in a multicore system?
- Explain soft affinity versus hard affinity.
- Why does the scheduler need per-CPU run queues?
- What is the difference between UMA and NUMA?

### Advanced

- How does a cache coherence protocol such as MESI work?
- How does Amdahl's law limit multicore scaling?
- Why can pinning a thread to a core make a program slower?
- How would you diagnose a NUMA imbalance on a Linux server?

---

# University Exam Notes

### Definitions

- **Multiprocessor system:** A computer with two or more processors sharing memory and devices.
- **Symmetric multiprocessing:** A design in which all processors are peers and can run kernel code.
- **Asymmetric multiprocessing:** A design with one master processor and subordinate processors.
- **Core:** An independent execution unit inside a processor package.
- **Cache coherence:** Hardware rules that keep cached copies of shared memory consistent.
- **NUMA:** A memory architecture in which access time depends on the memory's distance from the CPU.
- **Processor affinity:** The tendency or requirement for a task to run on a particular CPU.

### Frequently Asked Questions

- Differentiate between single-processor and multiprocessor systems.
- Explain SMP and asymmetric multiprocessing with diagrams.
- What is multicore design? What do cores share?
- Explain cache coherence and the MESI protocol.
- What is NUMA? Why is remote memory slower?
- What are the scheduling implications of multiple CPUs?
- State Amdahl's law and explain its significance.

---

# Key Takeaways

- Multiprocessors provide true parallelism but complicate the OS.
- **SMP:** all CPUs are peers. **AMP:** one master, several subordinates.
- **Cores** share last-level cache and a memory controller; private caches need **coherence**.
- **NUMA** makes local memory faster than remote memory, so placement matters.
- The scheduler needs **per-CPU run queues**, **affinity** and **load balancing**.
- **Amdahl's law** limits how much extra cores can help.

---

# References

- Operating System Concepts — Silberschatz
- Computer Organization and Design — Patterson and Hennessy
- Linux Kernel Development — Robert Love
- [System Components](system-components.md)
- [Storage Hierarchy](storage-hierarchy.md)
- [Clustered Systems](clustered-systems.md)
- [Context Switching](../01-cpu-execution/context-switching.md)
- `man 1 lscpu`, `man 1 taskset`, `man 8 numactl`
