# Device Controllers and I/O

> [!NOTE]
> **Module:** Module I – Introduction
>
> **Difficulty:** ⭐⭐⭐☆☆
>
> **Prerequisites:**
> - [System Components](system-components.md)
> - [Interrupts and I/O](../01-cpu-execution/interrupts.md)
>
> **Scope:** Linux and C only. No Windows or Java.

---

# Learning Objective

After reading this note, you should be able to:

- Explain how the CPU and a device controller cooperate during I/O.
- Describe the command, status, data and address registers of a controller.
- Distinguish memory-mapped I/O from port-mapped I/O.
- Explain what a device-status table is and why the kernel maintains one.
- Trace an I/O request from a system call to device completion.
- Compare polling handoff with interrupt handoff and say when each is used.
- Read `/proc/interrupts`, `/sys/class` and `lspci` to inspect real devices.

---

# Why Do We Need Device Controllers?

## The Problem

A CPU executes billions of instructions per second. A disk platter spins at thousands of revolutions per minute. A keyboard produces events at human speed. A network card receives packets at line rate.

These devices do not speak the CPU's language. A disk needs a head moved to a track, a sector located, a block read and an error checked. A network card needs a frame buffered, a checksum verified and a descriptor ring advanced.

If the CPU had to perform every one of those steps itself, it would spend almost all of its time waiting on slow mechanical and electrical events.

The solution is to give each device its own **controller**: a small processor that understands the device and exposes a simple register interface to the CPU.

---

# Real World Analogy

A restaurant kitchen.

- The **customer** is a user process.
- The **waiter** is the CPU: takes the order and passes it on.
- The **kitchen station** is the device controller: knows how to cook one class of dish.
- The **pass window** is the register interface: orders go in, status comes out.
- The **bell** is the interrupt: the kitchen rings it when a dish is ready.

The waiter does not cook. The kitchen does not decide what the customer wants. Each does one job, and the bell removes the need for the waiter to stare at the pass window all night.

---

# Intuition

The CPU interacts with a controller through a small number of registers.

```text
        +-------------------+
        |       CPU         |
        +---------+---------+
                  |
        command   |   status
        data      |   interrupt
                  v
        +-------------------+
        | Device controller |
        |  cmd  status data |
        |  addr  buffer     |
        +---------+---------+
                  |
                  v
             +---------+
             | Device  |
             +---------+
```

The controller hides the device. The kernel talks to the controller. The CPU never sees the platter, the laser or the radio.

---

# Formal Definition

A **device controller** is a hardware component that manages one class of device, accepts high-level commands from the CPU through registers, performs the device-specific operation, and reports completion by changing a status register and/or raising an interrupt.

**Memory-mapped I/O (MMIO)** places controller registers in the normal physical address space, so the CPU accesses them with ordinary load and store instructions.

**Port-mapped I/O (PMIO)** places controller registers in a separate I/O address space, accessed with special instructions such as `in` and `out` on x86.

| Property | Memory-mapped I/O | Port-mapped I/O |
|---|---|---|
| Address space | Normal memory addresses | Separate I/O port space |
| CPU instructions | `mov`, `ldr`, `str` | `in`, `out` on x86 |
| Privilege | Any instruction, but mapping is privileged | Privileged instruction |
| Typical use | PCIe devices, ARM systems | Legacy x86 devices |
| Linux access | `ioremap()`, `readl()`, `writel()` | `inb()`, `outb()` |

---

# Controller Registers

A controller exposes a small register file. The exact layout is device-specific, but the pattern is stable.

| Register | Direction | Purpose |
|---|---|---|
| Command | CPU to controller | Start an operation: read, write, seek, reset |
| Status | Controller to CPU | Busy, ready, error, completion |
| Data | Both | One word or byte of payload |
| Address | CPU to controller | Memory address for a DMA transfer |
| Count | CPU to controller | Number of bytes or blocks to transfer |

```text
   CPU writes command register
        |
        v
   controller sets status = BUSY
        |
        v
   controller performs the operation
        |
        v
   controller sets status = READY or ERROR
        |
        v
   controller raises an interrupt
```

The status register is the contract. The kernel may poll it or wait for an interrupt, but it always reads the same bits.

---

# The Device-Status Table

The kernel cannot afford to ask every device what it is doing. It keeps its own bookkeeping structure, usually called the **device-status table**, one entry per device or device class.

| Field | Meaning |
|---|---|
| Device identifier | Name and type, for example `sda`, `nvme0n1`, `eth0` |
| State | Idle, busy, ready, error, offline |
| Current operation | Read, write, seek, reset, idle |
| Request queue | Pending requests and the processes waiting on them |
| Buffer address | Memory used for the current transfer |
| Controller registers | MMIO addresses or I/O port numbers |
| Driver | Which driver owns the device |

```text
   read(fd, buf, n)
        |
        v
   kernel looks up the device in the device-status table
        |
        v
   state = BUSY, request queued, process marked waiting
        |
        v
   driver programs the controller
        |
        v
   completion interrupt updates the table and wakes the process
```

The table turns physical signals into a state machine that the scheduler and the process manager can reason about.

---

# The I/O Request Path

A single read crosses several layers.

```text
   application: read(fd, buf, n)
        |
        v
   system call interface
        |
        v
   virtual filesystem: resolve fd to a file and offset
        |
        v
   filesystem: map file offset to a block number
        |
        v
   page cache: is the block already in memory?
        |                         |
        | hit                     | miss
        v                         v
   copy to user buffer       block layer queue
                                  |
                                  v
                            device driver
                                  |
                                  v
                            device controller
                                  |
                                  v
                            interrupt or DMA completion
```

The controller is only the last step. Everything above it is bookkeeping that makes the device safe to share.

---

# Polling Handoff

In a polling design, the CPU repeatedly reads the status register.

```text
   while (status == BUSY)
       read status register;

   read data register;
```

| Advantage | Disadvantage |
|---|---|
| Simple, no interrupt setup | Wastes CPU cycles while waiting |
| Predictable latency | Scales badly with many devices |
| No interrupt controller needed | Cannot sleep or run another task |

Polling is reasonable when the wait is extremely short and predictable, such as a few cycles inside a driver, or when interrupts are unavailable early in boot.

---

# Interrupt Handoff

In an interrupt design, the controller raises an interrupt when the operation completes.

```text
   CPU programs controller and continues other work
        |
        v
   controller finishes and asserts IRQ
        |
        v
   interrupt controller delivers a vector to a CPU
        |
        v
   CPU saves state and runs the ISR
        |
        v
   ISR acknowledges the device, marks completion, wakes the process
```

| Advantage | Disadvantage |
|---|---|
| CPU does useful work while the device operates | Requires an interrupt controller and vector table |
| Scales to many devices | Handler overhead per event |
| Natural fit for blocking I/O | Shared IRQ lines need careful handling |

For bulk transfers, the interrupt normally arrives once per block, not once per byte, because DMA moves the data. See [DMA](dma.md).

---

# Observing Devices on Linux

Linux exposes devices through `/dev`, `/sys` and `/proc`.

```bash
ls -l /dev/sda /dev/null /dev/tty1
```

```text
brw-rw---- 1 root disk 8,  0 ... /dev/sda
crw-rw-rw- 1 root root 1,  3 ... /dev/null
crw-rw-rw- 1 root tty  4,  1 ... /dev/tty1
```

The `b` and `c` prefixes mean block and character device. The numbers are the major and minor device numbers that route the request to a driver.

```bash
cat /proc/interrupts
```

```text
            CPU0       CPU1
 12:      88123      87904   IO-APIC  12-fasteoi   nvme0q0
 141:    102934     104211   PCI-MSI 318721-edge   nvme0q1
```

```bash
lspci -nn
lspci -vv -s 00:1f.2
lsusb
```

```bash
cat /proc/iomem
ls /sys/class/net
cat /sys/block/nvme0n1/queue/scheduler
```

MMIO regions appear in `/proc/iomem`, and the device tree appears under `/sys`. The `lspci -vv` output shows the BARs (Base Address Registers) that map controller registers into memory.

---

# Writing to a Device in C

A character device can be controlled with ordinary file operations and `ioctl`.

```c
#include <fcntl.h>
#include <stdio.h>
#include <sys/ioctl.h>
#include <unistd.h>

int main(void)
{
    int fd = open("/dev/tty", O_RDWR);
    if (fd < 0) {
        perror("open");
        return 1;
    }

    int rows = 0;
    if (ioctl(fd, TIOCGWINSZ, &rows) == -1) {
        perror("ioctl");
        close(fd);
        return 1;
    }

    printf("terminal rows: %d\n", rows);
    close(fd);
    return 0;
}
```

The `ioctl()` call is the generic escape hatch for device-specific commands. The driver interprets the request code and the argument.

> [!NOTE]
> On Linux, a device is not only a file. It is a file, a set of sysfs attributes, a driver binding and an interrupt line. `/dev` gives you the data path; `/sys` gives you the control path.

---

# Common Misconceptions

### "A device driver is hardware."

Incorrect.

A driver is kernel software. The controller is hardware. The driver knows how to program the controller.

### "Memory-mapped I/O means the device is RAM."

Incorrect.

MMIO maps device registers into the address space. Reading such an address can have side effects and must not be treated as ordinary cached memory.

### "Polling is always slower than interrupts."

Incorrect.

Polling has lower per-event overhead and can be faster for very short, predictable waits. Interrupts win when waits are long or the device is bursty.

### "One interrupt is raised per byte during a disk read."

Incorrect.

With DMA, the CPU programs a block transfer and receives one completion interrupt per block. Interrupt-driven I/O without DMA may interrupt per word or per byte, which is expensive.

### "The kernel communicates with a device directly."

Incorrect.

The kernel communicates with a device controller through the controller's registers. The controller communicates with the device.

---

# Interview Questions

### Basic

- What is a device controller? What registers does it expose?
- What is the difference between memory-mapped I/O and port-mapped I/O?
- What is a device-status table?
- What is the difference between polling and interrupt-driven I/O?

### Intermediate

- Trace a `read()` from user space to a device completion interrupt.
- Why does the kernel keep a device-status table instead of asking each device?
- When would a driver choose polling over interrupts?
- Why must MMIO accesses often bypass the CPU cache?

### Advanced

- How does Linux route an interrupt to the correct driver?
- What is the role of the IOMMU in device I/O?
- Why is interrupt coalescing used on high-speed network cards?
- How would you debug a device that raises interrupts but never completes a request?

---

# University Exam Notes

### Definitions

- **Device controller:** Hardware that manages a device and exposes command, status and data registers to the CPU.
- **Memory-mapped I/O:** A scheme in which device registers occupy normal physical addresses.
- **Port-mapped I/O:** A scheme in which device registers occupy a separate I/O address space.
- **Device-status table:** A kernel structure recording the state, queue and buffer of each device.
- **Polling:** Repeatedly reading a status register until the device is ready.
- **Interrupt-driven I/O:** The device signals completion by raising an interrupt.

### Frequently Asked Questions

- Explain the role of a device controller with a diagram.
- Differentiate between memory-mapped I/O and port-mapped I/O.
- Explain the device-status table and its fields.
- Compare polling and interrupt-driven I/O.
- Trace the steps of an I/O request from a system call to completion.
- What is the role of the driver in the I/O path?

---

# Key Takeaways

- A **controller** is hardware; a **driver** is the kernel software that programs it.
- Controllers expose **command, status, data, address and count** registers.
- **MMIO** uses normal loads and stores; **PMIO** uses a separate I/O space.
- The **device-status table** is the kernel's bookkeeping for device state and waiters.
- **Polling** is simple and low-latency; **interrupts** free the CPU during long waits.
- Bulk transfers use **DMA** so one completion interrupt covers a whole block.

---

# References

- Operating System Concepts — Silberschatz
- Linux Device Drivers — Corbet, Rubini and Kroah-Hartman
- The Linux Programming Interface — Kerrisk
- [System Components](system-components.md)
- [Interrupts and I/O](../01-cpu-execution/interrupts.md)
- [DMA](dma.md)
- `man 4 mem`, `man 2 ioctl`, `man 5 sysfs`
