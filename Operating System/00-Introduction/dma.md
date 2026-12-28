# Direct Memory Access (DMA)

> [!NOTE]
> **Module:** Module I – Introduction
>
> **Difficulty:** ⭐⭐⭐⭐☆
>
> **Prerequisites:**
> - [Device Controllers and I/O](device-controllers-and-io.md)
> - [Interrupts and I/O](../01-cpu-execution/interrupts.md)
>
> **Scope:** Linux and C only. No Windows or Java.

---

# Learning Objective

After reading this note, you should be able to:

- Explain why programmed and interrupt-driven I/O are insufficient for bulk transfers.
- Describe the DMA architecture and the role of the DMA controller.
- List the registers used to set up a DMA transfer.
- Trace a full DMA transfer from CPU setup to completion interrupt.
- Explain cycle stealing and the difference between burst and transparent DMA.
- Compare DMA with interrupt-driven I/O in CPU cost and interrupt frequency.
- Describe how Linux exposes DMA through the DMA engine API and sysfs.

---

# Why Do We Need DMA?

## The Problem

Suppose the CPU must read a 4 KB block from a disk.

With **programmed I/O**, the CPU issues a command, then repeatedly reads the data register and stores each word into memory. For 4 KB and a 4-byte word, that is about 1024 load/store pairs, all performed by the CPU.

With **interrupt-driven I/O**, the CPU still moves every word, but the device interrupts after each one so the CPU does not have to poll. That is even worse: 1024 interrupts for one block.

Neither design is acceptable. Moving bytes is a mechanical task that the CPU is very bad at compared with the device and memory system. The CPU is valuable because it executes logic, not because it copies data.

The solution is to let a dedicated engine move the data directly between the device and memory, with the CPU involved only at the start and the end.

---

# Real World Analogy

A warehouse and a shop.

- The **shop manager** is the CPU. The manager is expensive and should not carry boxes.
- The **warehouse** is memory.
- The **delivery van** is the device controller.
- The **forklift driver** is the DMA controller.

The manager gives one instruction: "move these 400 boxes from bay 12 to the shop". The forklift driver does the whole move. The manager receives one phone call when it is finished, not 400 calls, one per box.

DMA is the forklift. Programmed I/O is the manager carrying every box personally.

---

# Intuition

Three architectures, from worst to best CPU cost.

```text
   Programmed I/O

   CPU  <-- reads/writes every word -->  Controller  <-->  Device


   Interrupt-driven I/O

   CPU  <-- one interrupt per word -->  Controller  <-->  Device
        <-- moves every word -------->


   DMA

   CPU  <-- setup once + one IRQ -->  DMA engine  <-->  Controller
                                          |
                                          v
                                       Memory
```

In DMA, the data path does not pass through the CPU at all. The CPU programs the engine and gets out of the way.

---

# Formal Definition

**Direct Memory Access (DMA)** is a hardware mechanism that allows a device controller to transfer a block of data directly to or from main memory without the CPU moving each byte.

A **DMA controller** (or DMA engine) is the component that performs the transfer. It holds the source address, destination address, byte count and direction, and it signals completion with an interrupt.

| Property | Value |
|---|---|
| Data path | Device ↔ memory, not through the CPU |
| CPU involvement | Setup and completion only |
| Granularity | A block, not a byte |
| Completion signal | One interrupt per block |
| Shared resource | The memory bus |
| Main cost | Bus contention and cache coherence |

---

# DMA Controller Registers

A classic DMA controller exposes a small register set. Modern PCIe devices often integrate the engine into the device, but the logical model is the same.

| Register | Purpose |
|---|---|
| Source address | Where the block starts |
| Destination address | Where the block goes |
| Count | Number of bytes or words to transfer |
| Control | Direction, width, increment mode, interrupt enable |
| Status | Busy, complete, error |
| Mode | Burst or single-cycle, channel selection |

```text
   +-----------------------------+
   |       DMA controller        |
   |-----------------------------|
   | source  = 0x100000          |
   | dest    = 0x80000000        |
   | count   = 4096              |
   | control = READ | IRQ_ENABLE |
   | status  = BUSY              |
   +--------------+--------------+
                  |
        +---------+---------+
        |                   |
        v                   v
     Memory             Device controller
```

A transfer descriptor is often a structure in memory rather than a set of registers, especially for **scatter-gather DMA**.

---

# The Transfer Flow

```text
   1. The driver allocates a DMA-capable buffer in memory.

   2. The driver writes source, destination, count and direction into the
      DMA controller.

   3. The driver starts the transfer.

   4. The DMA engine requests the bus and moves data directly between the
      device and memory.

   5. The engine updates its count and status as the block progresses.

   6. On completion, the engine raises one interrupt.

   7. The ISR checks the status, unmaps the buffer and wakes the waiting
      process.
```

```text
   CPU          DMA engine        Memory          Device
    |                |               |               |
    |-- setup ------>|               |               |
    |-- start ------>|               |               |
    |                |-- read req -->|               |
    |                |<-- data ------|               |
    |                |-- write ------>|               |
    |                |<----- data -------------------|
    |                |-- write ------>|               |
    |                |               |               |
    |                |-- completion interrupt -------|
    |<-- IRQ --------|               |               |
    |-- handle ----->|               |               |
```

Only steps 1, 2, 3 and 7 involve the CPU. Steps 4 to 6 are the engine's job.

---

# Cycle Stealing

The DMA engine and the CPU share the memory bus. When the engine needs the bus, it takes a cycle that the CPU could have used.

This is called **cycle stealing**.

```text
   Without DMA:

   CPU: | fetch | exec | fetch | exec | fetch | exec |


   With cycle stealing:

   CPU: | fetch | exec | ---- | exec | fetch | ---- |
                         ^                  ^
                      DMA takes         DMA takes
                      the bus           the bus
```

The CPU is slowed slightly, but it is not stopped. The trade is excellent: a small slowdown for the CPU, in exchange for eliminating thousands of per-byte operations.

## Burst vs transparent DMA

| Mode | Behaviour | Effect |
|---|---|---|
| **Burst DMA** | The engine holds the bus for a whole block | Fastest transfer, longest CPU stall |
| **Cycle stealing** | The engine takes one cycle at a time | CPU slows slightly, transfer is slower |
| **Transparent DMA** | The engine uses only bus cycles the CPU is not using | No CPU slowdown, lowest throughput |

Modern systems often use a memory controller that arbitrates between CPU and DMA requests, so the simple bus model is an approximation.

---

# Scatter-Gather DMA

A single logical transfer is rarely one contiguous physical block. The kernel may have a buffer split across many pages.

**Scatter-gather DMA** lets the engine walk a list of descriptors, each pointing at one fragment.

```text
   descriptor 0: address 0x1000, length 4096
   descriptor 1: address 0x9000, length 4096
   descriptor 2: address 0x12000, length 2048
        |
        v
   +--------+     +--------+
   | desc 0 |---->| desc 1 |---->| desc 2 |----> end
   +--------+     +--------+     +--------+
```

This removes the need to copy a buffer into one contiguous region before a transfer, which is a major performance win for networking and storage.

---

# DMA vs Interrupt-Driven I/O

| Aspect | Interrupt-driven I/O | DMA |
|---|---|---|
| Who moves data | CPU | DMA engine |
| CPU work per block | Per word or per byte | Setup and completion |
| Interrupts per block | Many | One |
| Best for | Small, infrequent transfers | Bulk transfers |
| Latency to first byte | Low | Slightly higher due to setup |
| Bus contention | Low | Present, but manageable |
| Complexity | Moderate | Higher: descriptors, mapping, coherency |

The two are not competitors. Most real drivers use both: DMA for the data and interrupts for completion and error reporting.

---

# Cache Coherence and the IOMMU

DMA writes to memory behind the CPU's back. If the CPU has a stale copy of that memory in its cache, it may read old data.

The platform must ensure coherence by one of these mechanisms:

- **Coherent DMA:** hardware keeps caches consistent automatically. Common on x86.
- **Non-coherent DMA:** software must flush or invalidate caches around the transfer. Common on some ARM systems.
- **Bounce buffers:** data is copied through a region that is safe for the device.

The **IOMMU** (Input/Output Memory Management Unit) translates device addresses, just as the MMU translates CPU addresses. It provides:

- isolation between devices,
- protection against a device writing to arbitrary physical memory,
- support for virtual addresses in device drivers,
- safer passthrough for virtual machines.

---

# DMA on Linux

Linux abstracts DMA through the **DMA engine** subsystem and the DMA API.

```bash
ls /sys/class/dma
cat /proc/interrupts
dmesg | grep -i dma
```

```bash
lspci -vv -s 00:1f.2
```

The `lspci -vv` output shows capabilities such as bus mastering, which is required for a device to initiate DMA.

A driver typically follows this sequence:

```c
#include <linux/dma-mapping.h>

dma_addr_t dma_handle;
void *cpu_addr;

cpu_addr = dma_alloc_coherent(dev, size, &dma_handle, GFP_KERNEL);
if (!cpu_addr)
    return -ENOMEM;

writel(dma_handle, dev_regs + DMA_SOURCE);
writel(size, dev_regs + DMA_COUNT);
writel(DMA_START, dev_regs + DMA_CONTROL);
```

```c
dma_free_coherent(dev, size, cpu_addr, dma_handle);
```

The exact API differs between coherent and streaming mappings, but the shape is always: allocate, map, program, start, wait for completion, unmap, free.

---

# Common Misconceptions

### "DMA eliminates interrupts."

Incorrect.

DMA eliminates per-byte CPU transfers and per-byte interrupts. It still raises one interrupt per block to report completion.

### "DMA means the CPU is completely idle during the transfer."

Incorrect.

The CPU can run other work, but the DMA engine competes for the memory bus. Cycle stealing slows the CPU slightly.

### "DMA is always faster than programmed I/O."

Incorrect.

For a single byte, the setup cost of DMA is larger than the transfer. DMA wins for blocks, not for tiny transfers.

### "A DMA transfer uses virtual addresses directly."

Incorrect.

The device usually sees bus or physical addresses. The kernel maps buffers and may use an IOMMU to translate them.

### "DMA removes the need for cache management."

Incorrect.

On non-coherent systems, the driver must flush or invalidate caches around a transfer. On coherent systems the hardware handles it, but the driver still follows the DMA API rules.

---

# Interview Questions

### Basic

- What is DMA? Why is it needed?
- What registers does a DMA controller use?
- How many interrupts does a DMA transfer raise?
- Differentiate between DMA and interrupt-driven I/O.

### Intermediate

- What is cycle stealing, and how does it affect the CPU?
- Explain burst DMA versus transparent DMA.
- What is scatter-gather DMA, and why is it useful?
- Why does a DMA buffer need special allocation?

### Advanced

- How does an IOMMU improve device isolation?
- What is the difference between coherent and streaming DMA mappings?
- How would you debug a DMA transfer that completes but delivers corrupted data?
- Why can DMA cause cache coherence problems, and how are they solved?

---

# University Exam Notes

### Definitions

- **DMA:** A mechanism that transfers a block of data directly between a device and memory without CPU involvement per byte.
- **DMA controller:** Hardware that performs the transfer using source, destination and count registers.
- **Cycle stealing:** The DMA engine taking memory bus cycles that the CPU could have used.
- **Scatter-gather DMA:** A transfer that walks a list of descriptors covering non-contiguous memory.
- **IOMMU:** Hardware that translates and isolates device addresses.

### Frequently Asked Questions

- Explain DMA architecture with a diagram.
- List the registers of a DMA controller and their purpose.
- Explain the steps of a DMA transfer.
- What is cycle stealing?
- Compare DMA with interrupt-driven I/O.
- What is scatter-gather DMA?
- What is the role of the IOMMU?

---

# Key Takeaways

- DMA moves **blocks**, not bytes, and removes the CPU from the data path.
- The CPU performs **setup and completion**; the engine does the transfer.
- One **completion interrupt** replaces thousands of per-word interrupts.
- **Cycle stealing** slows the CPU slightly because the bus is shared.
- **Scatter-gather** descriptors avoid copying fragmented buffers.
- **Cache coherence** and the **IOMMU** are the two correctness concerns that make DMA safe.

---

# References

- Operating System Concepts — Silberschatz
- Linux Device Drivers — Corbet, Rubini and Kroah-Hartman
- Linux Kernel Documentation — `driver-api/dma-engine.rst`
- [Device Controllers and I/O](device-controllers-and-io.md)
- [Interrupts and I/O](../01-cpu-execution/interrupts.md)
- [Storage Hierarchy](storage-hierarchy.md)
- `man 2 mmap`, `man 5 proc`
