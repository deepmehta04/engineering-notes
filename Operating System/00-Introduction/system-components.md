# System Components

> [!NOTE]
> **Module:** Module I – Introduction
>
> **Difficulty:** ⭐⭐☆☆☆
>
> **Prerequisites:**
> - [What is an Operating System](what-is-operating-system.md)
> - [Kernel](kernal.md)
>
> **Scope:** Linux and C only. No Windows or Java.

---

# Learning Objective

After reading this note, you should be able to:

- Define an operating system as both a resource allocator and a control program.
- Name the four major system components and describe each one.
- Explain the difference between the CPU and a device controller.
- Describe the role of the system bus and its three signal groups.
- Explain what firmware and a bootstrap program do before the kernel exists.
- Draw the layered relationship between hardware, kernel, system programs and user programs.

---

# Why Do We Need System Components?

## The Problem

A computer is not a single object. It is a collection of very different parts:

- A CPU that executes instructions but cannot store a file.
- RAM that holds bytes but forgets them when power is removed.
- A disk that remembers data but is thousands of times slower than the CPU.
- A keyboard that produces events nobody is listening for.
- A network card that receives packets while the CPU is busy elsewhere.

If every application had to coordinate all of these parts itself, the result would be chaos. Two programs would fight over the same disk, one program would overwrite another program's memory, and every programmer would need to understand every device.

The operating system exists to turn this collection of parts into a usable, shared machine. To do that, the machine is organised into **components** with clear responsibilities.

---

# Real World Analogy

Think of a large factory.

- The **machines and power lines** are the hardware.
- The **factory floor supervisor** is the kernel. The supervisor does not operate every machine, but decides which machine runs, which worker uses it, and when it must stop.
- The **office staff** are system programs: they write work orders, keep records and prepare reports.
- The **customers** are user programs: they ask for a product and do not care how the factory is wired.

The supervisor is trusted. A customer is not allowed to walk onto the factory floor and rewire a machine. That boundary is exactly the kernel boundary.

---

# Intuition

Every running program sees the machine through layers.

```text
        User
          |
          v
   +------------------+
   |  User Programs   |   browsers, editors, databases
   +------------------+
          |  system calls
          v
   +------------------+
   |  System Programs |   shell, ls, ps, gcc, systemctl
   +------------------+
          |  system calls
          v
   +------------------+
   |      Kernel      |   process, memory, file, device managers
   +------------------+
          |  drivers, IRQ, DMA
          v
   +------------------+
   |     Hardware     |   CPU, RAM, bus, controllers, devices
   +------------------+
```

Each layer hides the layer below it. A user program does not know whether a file lives on an SSD or a network share. The kernel knows, and it does not tell.

---

# Formal Definition

An **operating system** is a program that acts as an intermediary between the user, application programs and the computer hardware. It provides an environment in which programs can execute conveniently and efficiently.

The same operating system is described by two complementary views:

| View | Question it answers | Example |
|---|---|---|
| **Resource allocator** | Who gets which resource, when, and for how long? | Giving a process CPU time, RAM frames, disk blocks, or a printer |
| **Control program** | How is execution controlled and misuse prevented? | Stopping a process from writing another process's memory |

A system component is one part of the overall machine that has a distinct responsibility. The four standard components are **hardware**, the **kernel**, **system programs** and **user programs**.

---

# The Operating System as Resource Allocator

The resources of a computer are finite and shared.

```text
   Many processes want:        The OS decides:
   -------------------        ----------------------------
   CPU time             -->   which process runs next
   RAM frames           -->   which pages stay resident
   disk blocks          -->   where files are stored
   network bandwidth    -->   which socket sends next
   device access        -->   which request reaches the device
```

Allocation must be **efficient** (do not leave the CPU idle) and **fair** (no process waits forever). These two goals conflict, and the scheduler is the place where the conflict is negotiated.

---

# The Operating System as Control Program

Allocation alone is not enough. The system must also prevent a process from taking a resource it was never granted.

The control view covers:

- **Memory protection:** a process cannot read or write another process's address space.
- **Privilege enforcement:** user code cannot execute privileged instructions.
- **Device control:** a process cannot issue raw disk commands directly.
- **Execution control:** a runaway process can be preempted by a timer interrupt.
- **Error detection:** the kernel detects faults and decides whether to retry, report or terminate.

Without the control view, a single buggy program would be enough to corrupt the machine.

---

# The Four System Components

## 1. Hardware

The physical machine: CPU, memory, device controllers, buses and devices.

| Hardware | Role |
|---|---|
| CPU | Executes instructions, issues commands to controllers |
| RAM | Holds the kernel and every process address space |
| Device controller | Converts CPU commands into device-specific signals |
| System bus | Carries addresses, data and control signals |
| Timer | Generates periodic interrupts for preemption |
| Interrupt controller | Delivers device interrupts to a CPU |

Hardware provides **mechanisms**. It does not decide policy.

## 2. Kernel

The core operating-system software. It runs in kernel mode, has full hardware access, and manages:

- processes and threads,
- virtual memory and page tables,
- files and filesystems,
- devices and drivers,
- protection and security.

The kernel is the only component in the **trusted computing base**. See [Kernel](kernal.md).

## 3. System Programs

Software shipped with the operating system that runs in user mode and provides an environment for development and use.

Examples: the shell, `ls`, `cp`, `ps`, `top`, `gcc`, `systemctl`, `ssh`.

They are not privileged. They reach the kernel through the same system calls an ordinary program uses. See [System Programs](system-programs.md).

## 4. User Programs

Applications written by users or third parties: browsers, editors, databases, games.

They run in user mode and must request every privileged operation through the kernel. They may be replaced freely because they are not part of the trusted base.

---

# CPU, Device Controllers and the System Bus

## The CPU

The CPU is the only component that executes a general-purpose instruction stream. It fetches, decodes and executes instructions, and it issues commands to device controllers by writing to their registers.

## Device Controllers

A **device controller** is a specialised processor that manages a class of device: a disk controller, a USB controller, a graphics controller, a network interface.

| Controller part | Purpose |
|---|---|
| Command register | Receives an operation such as read, write, seek or reset |
| Status register | Reports busy, ready, error and completion |
| Data register | Carries a word or byte to and from the device |
| Address register | Holds a memory address for a DMA transfer |
| Local buffer | Holds data in transit |

The CPU says *what* to do; the controller knows *how* to do it for its device.

## The System Bus

The **bus** is the shared communication path between the CPU, memory and controllers. A modern system has many buses (PCIe, memory bus, USB) arranged in a hierarchy, but the logical model has three groups:

```text
   +-----------+        +-------------+        +------------------+
   |    CPU    |        |    Memory   |        | Device controller|
   +-----+-----+        +------+------+        +--------+---------+
         |                     |                        |
         +---------- System bus -------------------------+
                        |          |          |
                   Address bus  Data bus  Control bus
```

| Bus group | Carries |
|---|---|
| Address bus | Which memory location or device register is being selected |
| Data bus | The value being read or written |
| Control bus | Read/write direction, interrupt, clock and arbitration signals |

Because the bus is shared, only one transfer can happen at a time unless arbitration or multiple channels are used. This is why DMA and bus design matter so much. See [Device Controllers and I/O](device-controllers-and-io.md) and [DMA](dma.md).

---

# Bootstrap Program and Firmware

When power is applied, RAM contains nothing useful and the CPU has no operating system to execute.

A small program must exist in **non-volatile** memory. That program is the bootstrap program, usually implemented as motherboard **firmware**:

- **BIOS** (legacy) or **UEFI** (modern) runs a Power-On Self-Test.
- It detects and initialises essential hardware.
- It selects a boot device from the configured boot order.
- It loads a bootloader, which loads the kernel.

```text
   Power on
      |
      v
   Firmware: POST and boot-device selection
      |
      v
   Bootloader: load kernel image and initramfs
      |
      v
   Kernel: initialise subsystems
      |
      v
   init/systemd: start services and login
```

The kernel cannot load itself: it lives on storage that the kernel cannot read until its own drivers exist. Firmware and the bootloader break that circular dependency. The full handoff is described in [Computer Boot Process](computer-boot-process.md).

You can inspect the components from a running Linux system:

```bash
lscpu
lsblk
lsusb
lspci
```

```bash
cat /proc/cpuinfo
cat /proc/meminfo
cat /proc/interrupts
```

Each command reads a kernel-maintained view of the hardware layer. See [System Infrastructure](system-infrastructure.md).

---

# How the Components Cooperate

A single request crosses every layer.

```text
   user types: cat notes.txt
        |
        v
   shell forks and execs /bin/cat
        |
        v
   cat calls open(), read(), write()
        |
        v
   kernel checks permissions, finds the file, asks the block layer
        |
        v
   driver programs the disk controller
        |
        v
   controller transfers data by DMA and raises an interrupt
        |
        v
   kernel wakes cat, which writes bytes to the terminal
```

The user program never issues a disk command. The controller never decides which process should run. Each component does one job and passes the request to the next.

---

# Common Misconceptions

### "The operating system is the kernel."

Incorrect.

The kernel is the privileged core, but the conventional definition of an operating system also includes system libraries, system programs and utilities.

### "Device controllers and device drivers are the same thing."

Incorrect.

A controller is hardware. A driver is kernel software that knows how to program that controller.

### "The CPU executes a program directly from disk."

Incorrect.

Instructions and data must be loaded into RAM before the CPU can execute them. Secondary storage is not directly executable.

### "Firmware is part of the kernel."

Incorrect.

Firmware runs before the kernel is loaded and lives in a separate non-volatile chip. It is provided by the platform vendor, not by the operating system.

### "User programs are part of the operating system."

Incorrect.

User programs run on top of the operating system. System programs are shipped with the OS and are distinguished from ordinary user applications, but both run in user mode.

---

# Interview Questions

### Basic

- Define an operating system as a resource allocator and as a control program.
- What are the four major system components?
- What is the difference between the kernel and system programs?
- What does a bootstrap program do?

### Intermediate

- Why is the system bus shared, and what problem does that create?
- What is the difference between a device controller and a device driver?
- Why must firmware exist before the kernel can run?
- Explain how a user request crosses from user space to hardware.

### Advanced

- Why is the kernel described as part of the trusted computing base while the shell is not?
- How does the hardware enforce the separation between user programs and the kernel?
- Why does a modern system have multiple buses instead of one?
- What would happen if the kernel trusted user-supplied pointers without validation?

---

# University Exam Notes

### Definitions

- **Operating system:** An intermediary between the user, application programs and hardware that allocates resources and controls execution.
- **Resource allocator:** The OS view that decides which process receives which resource and for how long.
- **Control program:** The OS view that prevents programs from misusing hardware and from interfering with each other.
- **System component:** One of hardware, kernel, system programs or user programs.
- **Bootstrap program:** A small program in firmware that locates and loads the kernel.
- **Device controller:** Hardware that manages a device and exposes command, status and data registers.

### Frequently Asked Questions

- Define an operating system. Explain its two views.
- Explain the components of a computer system with a diagram.
- Differentiate between the kernel and system programs.
- Explain the role of the CPU, device controllers and the system bus.
- What is a bootstrap program? Why is it needed?
- Draw and explain the layered structure of a computer system.

---

# Key Takeaways

- The OS is both a **resource allocator** and a **control program**.
- The four components are **hardware, kernel, system programs and user programs**.
- The CPU executes instructions; **device controllers** manage devices; the **bus** connects them.
- The bus carries **addresses, data and control** signals and is a shared resource.
- **Firmware and the bootstrap program** exist because the kernel cannot load itself.
- Each layer hides the layer below it, and every request passes through the kernel boundary.

---

# References

- Operating System Concepts — Silberschatz
- Modern Operating Systems — Tanenbaum and Bos
- Computer Organization and Design — Patterson and Hennessy
- [What is an Operating System](what-is-operating-system.md)
- [Kernel](kernal.md)
- [System Infrastructure](system-infrastructure.md)
- [Computer Boot Process](computer-boot-process.md)
