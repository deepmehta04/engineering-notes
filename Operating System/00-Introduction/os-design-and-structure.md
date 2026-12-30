# OS Design and Structure

> [!NOTE]
> **Module:** Module II – System Structures
>
> **Difficulty:** ⭐⭐⭐⭐☆
>
> **Prerequisites:**
> - [Kernel](kernal.md)
> - [System Infrastructure](system-infrastructure.md)
> - [System Programs](system-programs.md)

---

# Learning Objective

After reading this note, you should be able to:

- Describe the goals that constrain operating-system design.
- Compare monolithic, layered, microkernel, modular and hybrid structures.
- Explain the mechanism-and-policy separation.
- Compare Linux, Windows and macOS structural choices at a high level.
- Explain how a kernel exposes extensions through modules.
- Evaluate a structure by performance, reliability, security and maintainability.
- Use Linux commands to observe kernel modules and configuration.

---

# Why Do We Need to Study OS Design?

## The Problem

An operating system is one of the largest and longest-lived pieces of software in existence. It must:

- run on many hardware configurations,
- support thousands of applications,
- remain secure under hostile input,
- recover from faulty drivers,
- stay fast on the hot path,
- and evolve for decades.

No single structure solves all of these goals. A design that maximises performance may weaken isolation. A design that maximises isolation may add overhead. Studying structures shows the trade-offs rather than pretending one is universally best.

---

# Real World Analogy

Building a large institution.

- A **monolith** is one enormous open-plan office. Everyone can talk instantly, but a fire spreads everywhere.
- A **layered organisation** has strict reporting levels. Each level talks only to its neighbours, which is orderly but slow.
- A **microkernel** is a small leadership team that delegates everything to independent contractors. The core is safe and simple, but coordination costs rise.
- A **modular** system is a core team with plug-in departments that can be added or removed.
- A **hybrid** combines a capable core with some independent services.

The right structure depends on the institution's size, risk tolerance and need for speed.

---

# Intuition

```text
   Monolithic              Layered

   +----------------+      +----------------+
   | applications   |      | applications   |
   +----------------+      +----------------+
   |                |      | layer n        |
   |    kernel      |      +----------------+
   |  (all services)|      | layer n-1      |
   |                |      +----------------+
   +----------------+      | ...            |
   | hardware       |      +----------------+
   +----------------+      | hardware       |
                           +----------------+


   Microkernel             Modular

   +----------------+      +----------------+
   | applications   |      | applications   |
   +----------------+      +----------------+
   | file | net |.. |      | core kernel    |
   | servers in user|      | + loadable     |
   | space          |      |   modules      |
   +----------------+      +----------------+
   | small kernel   |      | hardware       |
   +----------------+      +----------------+
   | hardware       |
   +----------------+
```

---

# Formal Definition

An **operating-system structure** is the way the kernel and its services are decomposed into components and the rules by which those components communicate.

| Structure | Core idea | Strength | Weakness |
|---|---|---|---|
| Monolithic | All kernel services in one address space | Fast calls, simple sharing | Large trusted base, weak fault isolation |
| Layered | Strict hierarchy of layers | Clear abstraction, testable layers | Layer-crossing overhead, rigid design |
| Microkernel | Minimal kernel, services in user space | Isolation, small trusted base | IPC overhead, complexity |
| Modular | Small core plus loadable modules | Extensible, flexible | Modules still run in kernel space |
| Hybrid | Combine approaches | Balance of speed and isolation | Harder to reason about |

---

# Design Goals

| Goal | Question it answers |
|---|---|
| Correctness | Does the system do what it promises? |
| Performance | How much overhead does the OS add? |
| Reliability | Does one fault bring down the system? |
| Security | Can an attacker escape isolation? |
| Extensibility | How easily can new hardware be supported? |
| Portability | How easily can the OS move to new hardware? |
| Maintainability | Can developers understand and change it? |
| Compatibility | Do existing programs continue to run? |

These goals conflict. Security often costs performance. Portability often costs direct hardware access. Extensibility often enlarges the kernel. Design is the art of choosing where to pay.

---

# Monolithic Kernel

A **monolithic kernel** implements all core services in a single kernel address space.

```text
   +---------------------------------------+
   |          applications                 |
   +---------------------------------------+
   |  scheduler | memory | VFS | network  |
   |  drivers   | IPC    | security       |
   +---------------------------------------+
   |              hardware                 |
   +---------------------------------------+
```

## Characteristics

- Services call each other through ordinary function calls.
- All kernel code shares one address space.
- A bug anywhere can corrupt the whole kernel.
- Function calls are cheap, so performance is high.

## Examples

- Traditional UNIX
- Linux, in its default configuration
- BSD variants

## Advantages

- Fast communication between subsystems.
- Efficient use of shared data structures.
- Simpler to optimise the whole system.

## Disadvantages

- Large trusted computing base.
- A faulty driver can crash the kernel.
- Harder to isolate security-sensitive components.

> [!NOTE]
> Linux is often called monolithic, but it also supports loadable modules. The label describes the runtime address space, not the build process.

---

# Layered Structure

A **layered** system organises the kernel into a hierarchy. Each layer uses only the layer below it.

```text
   +--------------------------+
   |  user programs           |
   +--------------------------+
   |  I/O management          |
   +--------------------------+
   |  operator-process comm.  |
   +--------------------------+
   |  memory management       |
   +--------------------------+
   |  processor scheduling    |
   +--------------------------+
   |  hardware                |
   +--------------------------+
```

## Characteristics

- Each layer has a well-defined interface.
- A layer is unaware of the implementation above it.
- Debugging is easier because faults are localised.
- Crossing many layers adds overhead.

## Example

The classic THE operating system by Dijkstra is the textbook layered design.

## Advantages

- Clean abstraction boundaries.
- Layers can be developed and tested independently.
- Easier to reason about correctness.

## Disadvantages

- Performance loss from layer crossings.
- Difficult to fit real systems into a strict hierarchy.
- Lower layers may need services that conceptually belong above them.

---

# Microkernel

A **microkernel** keeps only the minimum in kernel space: address-space management, CPU scheduling, and inter-process communication (IPC). Everything else runs as user-space servers.

```text
   +---------------------------------------+
   |  file server | network server | driver |
   +---------------------------------------+
   |        user-space services            |
   +---------------------------------------+
   |   IPC   |  scheduling |  memory        |
   |          microkernel                   |
   +---------------------------------------+
   |              hardware                 |
   +---------------------------------------+
```

## Characteristics

- Small trusted computing base.
- Drivers and filesystems can run as user processes.
- Components communicate by message passing.
- A crashed server can be restarted without rebooting the kernel.

## Examples

- Mach
- MINIX 3
- QNX
- seL4

## Advantages

- Strong fault isolation.
- Easier security analysis because the core is small.
- Components can be replaced independently.

## Disadvantages

- IPC is slower than a function call.
- More context switches for common operations.
- System complexity moves into user-space servers.

---

# Modular Kernel

A **modular kernel** has a core kernel plus loadable modules that can be added at runtime.

```text
   +---------------------------------------+
   |          applications                 |
   +---------------------------------------+
   |            core kernel                |
   +---------------------------------------+
   |  module  |  module  |  module         |
   |  driver  |  fs      |  netfilter      |
   +---------------------------------------+
   |              hardware                 |
   +---------------------------------------+
```

## Characteristics

- Modules are object files loaded into kernel space.
- They can be inserted and removed without rebooting.
- They still run with full kernel privilege.

## Examples

- Linux kernel modules (`.ko`)
- Solaris
- Many embedded kernels

```bash
lsmod
modinfo ext4
sudo modprobe dummy
sudo modprobe -r dummy
```

```text
module                  size  used by
ext4                  737280  1
dummy                  16384  0
```

## Advantages

- Extend the kernel without rebuilding it.
- Support many devices with a small base image.
- Shorter development cycle for drivers.

## Disadvantages

- A faulty module can still crash the kernel.
- Version and dependency management is required.
- Modules expand the trusted computing base at runtime.

---

# Hybrid Structure

A **hybrid** combines a structured core with selected user-space services or modules.

- Windows NT has a microkernel-inspired executive with many services in kernel mode.
- macOS uses the XNU kernel: Mach plus BSD plus I/O Kit drivers.
- Linux combines a monolithic core with loadable modules and some user-space services.

```text
   macOS XNU:
   +--------------------------------------+
   | applications                         |
   +--------------------------------------+
   | BSD | Mach | I/O Kit | filesystems    |
   +--------------------------------------+
   | hardware                             |
   +--------------------------------------+
```

A hybrid often keeps performance-sensitive services in the kernel and moves less critical ones outside.

---

# Mechanism vs Policy

A key design principle is the separation of **mechanism** and **policy**.

| Term | Meaning | Example |
|---|---|---|
| Mechanism | *How* something is done | Timer interrupt, context switch, priority queue |
| Policy | *What* should be done | Which process runs next, how long the quantum is |

The kernel provides mechanisms. Policies may be set by the kernel, by system programs, or by administrators.

- The scheduler provides a priority queue mechanism; the policy decides the priority values.
- The kernel provides `setpriority`; a system program decides which processes deserve higher priority.
- The kernel provides timers; a daemon decides when to run a backup.

Separating them lets the same mechanism serve many policies without kernel changes.

---

# Comparing Real Systems

| System | Core structure | Extension model | Notable property |
|---|---|---|---|
| Linux | Monolithic with modules | Loadable kernel modules | Broad hardware support |
| Windows NT | Hybrid | Kernel-mode drivers and services | Unified executive |
| macOS | Hybrid XNU | Kernel extensions, some user-space drivers | Mach and BSD combined |
| MINIX 3 | Microkernel | User-space servers | Fault isolation |
| QNX | Microkernel | User-space drivers | Real-time reliability |

The labels are approximations. Real systems blend structures to meet their goals.

---

# Observing Structure on Linux

```bash
uname -r
```

```bash
ls /lib/modules/$(uname -r)/kernel
```

```bash
lsmod | head
```

```bash
cat /proc/filesystems
```

```bash
cat /boot/config-$(uname -r) | grep -E 'CONFIG_MODULES|CONFIG_MODULE_UNLOAD'
```

`/lib/modules` holds the loadable modules for the running kernel. `/proc/filesystems` lists the filesystems the kernel can mount. The kernel configuration shows whether module support is built in.

---

# Common Misconceptions

### "Layered design is always better because it is clean."

Incorrect.

Strict layering can add significant overhead and may not match real dependencies.

### "A microkernel is always more secure."

Incorrect.

A microkernel reduces the trusted core, but user-space servers can still contain vulnerabilities, and IPC itself must be secured.

### "Linux is not monolithic because it has modules."

Incorrect.

Modules run in kernel space. Linux remains monolithic at runtime in its default configuration.

### "A modular kernel isolates faulty drivers."

Incorrect.

A module runs with kernel privilege. A bug in a module can still crash the system.

### "Mechanism and policy are the same thing."

Incorrect.

Mechanism is the capability; policy is the choice made using that capability.

---

# Interview Questions

### Basic

- What is a monolithic kernel?
- What is a microkernel?
- What is a layered operating system?
- What is a loadable kernel module?

### Intermediate

- Compare monolithic and microkernel designs.
- What are the advantages and disadvantages of a layered design?
- Explain mechanism and policy separation with an example.
- How does Linux combine monolithic and modular ideas?

### Advanced

- Why does microkernel IPC cost more than a function call?
- How does a hybrid kernel differ from a true microkernel?
- What belongs in the trusted computing base of a microkernel?
- How would you choose a kernel structure for a safety-critical embedded system?

---

# University Exam Notes

### Definitions

- **Monolithic kernel:** A kernel in which all core services run in one address space.
- **Layered structure:** A kernel organised as a hierarchy in which each layer uses only the layer below.
- **Microkernel:** A minimal kernel providing scheduling, memory management and IPC, with other services in user space.
- **Modular kernel:** A kernel that can load and unload modules at runtime.
- **Hybrid kernel:** A kernel combining characteristics of more than one structure.
- **Mechanism:** The primitive operation the kernel provides.
- **Policy:** The decision about when and how to use a mechanism.

### Frequently Asked Questions

- Explain monolithic, layered and microkernel structures.
- Compare their advantages and disadvantages.
- What is a modular kernel? Give an example.
- Explain mechanism and policy separation.
- Compare Linux, Windows and macOS structures.
- Why is no single OS structure universally best?

---

# Key Takeaways

- OS design is a **trade-off** among performance, isolation, extensibility and maintainability.
- **Monolithic** kernels are fast but have a large trusted base.
- **Layered** kernels are clean but can be slow and rigid.
- **Microkernels** isolate services but pay IPC overhead.
- **Modular** kernels extend at runtime but modules remain privileged.
- **Hybrid** designs blend the approaches.
- **Mechanism and policy** separation allows flexible behaviour without kernel changes.

---

# References

- Operating System Concepts — Silberschatz
- Modern Operating Systems — Tanenbaum
- Linux Kernel Development — Robert Love
- [Kernel](kernal.md)
- [System Infrastructure](system-infrastructure.md)
- [System Programs](system-programs.md)
- [Computing Environments](computing-environments.md)
