# Storage Hierarchy

> [!NOTE]
> **Module:** Module I – Introduction
>
> **Difficulty:** ⭐⭐⭐☆☆
>
> **Prerequisites:**
> - [System Components](system-components.md)
> - [System Infrastructure](system-infrastructure.md)
>
> **Scope:** Linux and C only. No Windows or Java.

---

# Learning Objective

After reading this note, you should be able to:

- Distinguish main memory from secondary storage by volatility, speed and cost.
- Compare HDD and SSD on access latency, random access and write behaviour.
- Draw the full storage hierarchy from registers to tape.
- Explain the caching principle and why it works.
- Define temporal and spatial locality and give examples of each.
- Compute an effective access time from a hit ratio.
- Explain how the Linux page cache and block layer use the hierarchy.
- Use `lsblk`, `free`, `vmstat` and `iostat` to observe storage behaviour.

---

# Why Do We Need a Storage Hierarchy?

## The Problem

No single storage technology satisfies every requirement.

- **Registers** are fast but tiny: a few hundred bytes.
- **Cache** is fast but small: a few megabytes.
- **RAM** is large but volatile and expensive per byte.
- **SSDs** are non-volatile but slower than RAM.
- **HDDs** are cheap and huge but mechanically slow.
- **Tape** is very cheap and very large but painfully slow.

A computer needs a place for the currently executing instructions (small, fast), a place for the working set of every process (large, moderately fast), and a place for every file ever saved (huge, cheap, persistent).

The solution is not one memory. It is a **hierarchy** of memories, each smaller and faster than the one below it.

---

# Real World Analogy

An office worker's information.

- **On the desk:** the paper being read right now. Fast to reach, almost no space. This is a register or L1 cache.
- **In the desk drawer:** current project files. Still fast, slightly more space. This is RAM.
- **In the filing cabinet:** everything for this month. Takes a moment to fetch. This is an SSD.
- **In the basement archive:** old records. Huge capacity, slow to retrieve. This is an HDD or tape.

You keep the most-used material closest. That is caching, and it is the whole reason the hierarchy works.

---

# Intuition

Each level trades speed for size and cost.

```text
   +-------------------------+   fastest, smallest, most expensive
   | Registers               |
   +-------------------------+
   | L1 cache                |
   +-------------------------+
   | L2 cache                |
   +-------------------------+
   | L3 cache                |
   +-------------------------+
   | Main memory (DRAM)      |
   +-------------------------+
   | SSD (NAND flash)        |
   +-------------------------+
   | HDD (magnetic disk)     |
   +-------------------------+
   | Tape / object archive   |   slowest, largest, cheapest
   +-------------------------+
```

The CPU checks each level in order. A hit avoids going lower. A miss pays the latency of the next level and installs the data closer.

---

# Formal Definition

The **storage hierarchy** is an ordered arrangement of storage levels in which each level is faster, smaller and more expensive per byte than the level below it, and in which data is copied upward on demand to exploit locality.

**Main memory** is the volatile working store that the CPU addresses directly with load and store instructions.

**Secondary storage** is non-volatile storage whose contents must be loaded into main memory before the CPU can execute or process them.

| Property | Main memory (DRAM) | HDD | SSD (NAND flash) |
|---|---|---|---|
| Volatility | Volatile | Non-volatile | Non-volatile |
| Latency | Nanoseconds | Milliseconds | Microseconds |
| Random access | Uniform and fast | Poor: seek and rotation | Good |
| Sequential throughput | Very high | Moderate | High |
| Cost per byte | Highest | Lowest | Intermediate |
| Typical use | Process address spaces | Bulk and archival | OS, applications, caches |

---

# HDD vs SSD

## Hard Disk Drive

An HDD stores data on rotating magnetic platters. A mechanical arm moves a read/write head to the correct track.

Access time is the sum of three parts:

```text
   access time = seek time + rotational delay + transfer time
```

- **Seek time:** move the head to the right track.
- **Rotational delay:** wait for the sector to pass under the head.
- **Transfer time:** read or write the bytes.

Because the head must move, random access is expensive and sequential access is much faster. Disk scheduling tries to order requests to reduce total seek distance.

## Solid State Drive

An SSD stores data in NAND flash cells. There are no moving parts, so there is no seek or rotational delay.

Flash is organised into **pages** and **blocks**:

- Reads are page-based.
- Writes are page-based.
- Erases are block-based.

A page cannot be overwritten in place. The controller must write a new page and later erase the whole block. The **flash translation layer** hides this with wear levelling and garbage collection.

```text
   flash block
   +--------+--------+--------+--------+
   | page 0 | page 1 | page 2 | page 3 |
   +--------+--------+--------+--------+
        ^
        erase happens at the whole-block level
```

This is why SSDs have excellent random reads but can slow down on sustained random writes when free blocks run out.

---

# Caching and the Hierarchy

Caching copies a small amount of data from a slower level into a faster one. The next access may hit the cache and avoid the slow level.

```text
   CPU requests address X
        |
        v
   is X in cache?
        | yes                  | no
        v                      v
   use cached copy        fetch the block containing X
   (hit)                        |
                                v
                          install in cache
                                |
                                v
                          deliver X to CPU
```

A **hit** avoids the lower level. A **miss** pays the lower latency and may evict something else.

The **hit ratio** is the fraction of accesses that hit. The **effective access time** is:

```text
   EAT = hit_ratio * cache_time
       + (1 - hit_ratio) * lower_level_time
```

For example, with a 0.9 hit ratio, 1 ns cache access and 100 ns memory access:

```text
   EAT = 0.9 * 1 + 0.1 * 100
       = 0.9 + 10
       = 10.9 ns
```

That is far below the 100 ns cost of always going to memory.

---

# Locality

Caching works because programs do not access memory uniformly. They exhibit **locality of reference**.

## Temporal locality

A location that was used recently is likely to be used again soon.

```c
for (int i = 0; i < n; i++)
    total += array[i];
```

The loop counter and the `total` variable are reused every iteration and stay in registers or cache.

## Spatial locality

Locations near a recently used address are likely to be used soon.

```c
for (int i = 0; i < n; i++)
    process(array[i]);
```

Array elements are adjacent, so one cache line fetch serves several iterations.

Locality is why a cache line is larger than a single word, and why a page is larger than a single cache line.

---

# The Hierarchy in a Running Linux System

Linux uses the hierarchy at several layers.

| Level | Linux mechanism |
|---|---|
| Registers, L1/L2/L3 | CPU hardware, not controlled by the OS |
| Main memory | Page allocator, virtual memory, page tables |
| SSD/HDD | Page cache, block layer, filesystem |
| Tape/archive | Backup software, cold storage |

The **page cache** holds recently read or written file data in RAM. A read that hits the page cache never reaches the disk.

```bash
free -h
```

```text
               total        used        free      shared  buff/cache   available
Mem:            31Gi       8.2Gi       1.1Gi       312Mi        22Gi        22Gi
Swap:          8.0Gi          0B       8.0Gi
```

The `buff/cache` column is mostly file data cached from storage. Linux uses free memory as a cache and reclaims it when processes need memory.

```bash
vmstat 1 5
```

```text
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa
 2  0      0 1100000  40000 2200000    0    0    14     8  900  200  4  2 93  1
```

- `bi` and `bo` are blocks in and out per second.
- `wa` is the percentage of time the CPU waited on I/O.
- A high `wa` with a low `bi`/`bo` often means a slow storage device.

```bash
lsblk -o NAME,ROTA,SIZE,MOUNTPOINT
```

```text
NAME        ROTA   SIZE MOUNTPOINT
nvme0n1        0 953.9G
├─nvme0n1p1    0   512M /boot/efi
└─nvme0n1p2    0 953.4G /
```

`ROTA=0` means the device does not rotate, which is a hint that it is an SSD or NVMe device.

---

# Measuring Storage Behaviour

```bash
df -hT
findmnt -T /home
cat /sys/block/nvme0n1/queue/rotational
```

```bash
iostat -xz 1
```

```text
Device   r/s     w/s     rkB/s    wkB/s   await  %util
nvme0n1  124.0   48.0    4096.0   1024.0   0.21   3.20
sda        8.0   12.0     512.0    384.0   8.40  41.00
```

- `await` is the average time per request.
- `%util` is the fraction of time the device was busy.

A high `%util` with low throughput suggests many small random requests, which is exactly where an HDD suffers and an SSD does not.

---

# Writing Cache-Friendly Code in C

The order of memory access can change performance by an order of magnitude.

```c
#include <stdlib.h>

#define N 2048

static int a[N][N];

long row_major(void)
{
    long sum = 0;
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++)
            sum += a[i][j];
    return sum;
}

long column_major(void)
{
    long sum = 0;
    for (int j = 0; j < N; j++)
        for (int i = 0; i < N; i++)
            sum += a[i][j];
    return sum;
}
```

The row-major loop touches consecutive addresses and enjoys spatial locality. The column-major loop jumps a whole row on each access and pays a cache miss per element. Same work, very different cost.

```bash
perf stat -e cache-references,cache-misses ./a.out
```

---

# Common Misconceptions

### "More RAM always means a faster system."

Incorrect.

More RAM helps when it prevents swapping or holds a larger working set. If the workload fits already, extra RAM does little.

### "SSDs have no write cost because they have no moving parts."

Incorrect.

Flash writes require erase operations at block granularity, and sustained writes can slow down due to garbage collection and wear levelling.

### "A cache hit and a cache miss cost roughly the same."

Incorrect.

A miss can cost two orders of magnitude more and may also evict useful data, causing further misses.

### "The CPU can execute code directly from secondary storage."

Incorrect.

Code must be loaded into RAM first. Secondary storage is not directly executable.

### "The storage hierarchy is only about hardware."

Incorrect.

The OS extends it with the page cache, buffer cache, swap and filesystem caches. Software caching is as important as hardware caching.

---

# Interview Questions

### Basic

- Differentiate between main memory and secondary storage.
- Compare HDD and SSD.
- Draw the storage hierarchy.
- What are temporal and spatial locality?

### Intermediate

- Compute effective access time for a given hit ratio.
- Why does a cache line contain several words?
- How does the Linux page cache use free memory?
- Why is random access expensive on an HDD but cheap on an SSD?

### Advanced

- Why do SSDs slow down on sustained random writes?
- How does the block layer reorder requests, and why does it help an HDD more than an SSD?
- How would you measure whether a workload is I/O-bound?
- What is the difference between a page cache hit and a TLB hit?

---

# University Exam Notes

### Definitions

- **Storage hierarchy:** An ordered set of storage levels, each faster and smaller than the level below.
- **Volatile memory:** Memory that loses its contents when power is removed.
- **Secondary storage:** Non-volatile storage that must be loaded into memory before use.
- **Cache hit:** An access served by a faster level.
- **Cache miss:** An access that must fetch from a slower level.
- **Temporal locality:** Reuse of a recently accessed location.
- **Spatial locality:** Reuse of a location near a recently accessed one.
- **Effective access time:** The average access time weighted by the hit ratio.

### Frequently Asked Questions

- Explain the storage hierarchy with a diagram.
- Differentiate between main memory and secondary storage.
- Compare HDD and SSD with respect to latency, cost and access method.
- Explain the principle of locality with examples.
- Compute effective access time from a hit ratio.
- Explain the role of caching in the storage hierarchy.

---

# Key Takeaways

- The hierarchy trades **speed, size and cost**; no single memory fits all needs.
- **RAM** is volatile and directly addressable; **secondary storage** is persistent but not executable.
- **HDD** suffers from seek and rotation; **SSD** suffers from erase granularity and write amplification.
- **Caching** works because of **temporal and spatial locality**.
- **Effective access time** depends heavily on the hit ratio.
- Linux extends the hardware hierarchy with the **page cache** and **block layer**.

---

# References

- Operating System Concepts — Silberschatz
- Computer Organization and Design — Patterson and Hennessy
- The Linux Programming Interface — Kerrisk
- [System Components](system-components.md)
- [System Infrastructure](system-infrastructure.md)
- [Multiprocessor Systems](multiprocessor-systems.md)
- `man 1 lsblk`, `man 1 iostat`, `man 5 proc`
