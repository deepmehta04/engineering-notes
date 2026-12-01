# Operating System

Notes are organised in two layers:

1. **Syllabus modules (Modules 1–9)** — exam-oriented coverage of the full syllabus, with every listed topic as an explicit heading.
2. **Deep dives** — Linux/C-focused notes on individual mechanisms, with code, kernel structures, and observability commands.

Start with the [syllabus notes](syllabus/README.md) if you are following the course order. Use the deep dives when you want implementation detail.

---

## Syllabus modules

| Module | Notes | Main topics |
|---|---|---|
| 1 | [Introduction & System Architecture](syllabus/module-01-introduction-and-architecture/README.md) | OS role, hardware organization, interrupts/DMA, multiprocessor designs, dual-mode operation |
| 2 | [Operating-System Structures](syllabus/module-02-os-structures/README.md) | Services, interfaces, system calls, OS architectures, boot |
| 3 | [Processes & IPC](syllabus/module-03-processes-and-ipc/README.md) | Process states, PCB, fork/exec/wait, IPC mechanisms, RPC |
| 4 | [Threads & Concurrency](syllabus/module-04-threads-and-concurrency/README.md) | Thread models, libraries, Amdahl's law, threading issues |
| 5 | [CPU Scheduling](syllabus/module-05-cpu-scheduling/README.md) | Metrics, classic algorithms, MLFQ, real-time and kernel schedulers |
| 6 | [Process Synchronization](syllabus/module-06-process-synchronization/README.md) | Critical section, atomic instructions, semaphores, monitors, classic problems |
| 7 | [Deadlocks](syllabus/module-07-deadlocks/README.md) | Coffman conditions, RAG, Banker's algorithm, detection and recovery |
| 8 | [Main Memory Management](syllabus/module-08-main-memory-management/README.md) | Protection, paging hardware, fragmentation, TLB, swapping |
| 9 | [Virtual Memory Management](syllabus/module-09-virtual-memory-management/README.md) | Demand paging, replacement algorithms, frame allocation, thrashing |

Full index: [syllabus/README.md](syllabus/README.md).

---

## Deep dives

### Foundations and structure

| Note | Topics |
|---|---|
| [What is an OS?](00-Introduction/what-is-operating-system.md) | OS definition, shell/kernel, batch, multiprogramming, time-sharing, multiprocessing, distributed/network/RTOS |
| [History of Operating Systems](00-Introduction/history-of-operating-systems.md) | Generations of OS design |
| [Kernel](00-Introduction/kernal.md) | Kernel role and structure |
| [OS Services and Functions](00-Introduction/os-services-and-functions.md) | User-facing and system-facing services |
| [System Infrastructure](00-Introduction/system-infrastructure.md) | System components and infrastructure |
| [CLI and GUI](00-Introduction/cli-and-gui.md) | Shells and graphical interfaces |
| [Computer Boot Process](00-Introduction/computer-boot-process.md) | BIOS/UEFI, firmware, bootstrap loader |

### Execution and CPU mechanisms

| Note | Topics |
|---|---|
| [CPU Modes](01-cpu-execution/cpu-modes.md) | User/kernel mode, mode bit, privileged instructions |
| [Interrupts and I/O](01-cpu-execution/interrupts.md) | Polling, interrupts, IDT, ISR, top/bottom halves |
| [System Calls](01-cpu-execution/system-calls.md) | Trap flow, syscall table, parameter passing |
| [Context Switching](01-cpu-execution/context-switching.md) | PCB save/restore, switch overhead |
| [Critical Section](01-cpu-execution/critical-section.md) | Entry/exit protocols, requirements |

### Processes and threads

| Note | Topics |
|---|---|
| [Processes](02-processes/processes.md) | Process model and memory layout |
| [Process States](02-processes/process-states.md) | Five-state model and transitions |
| [Process Control Block](02-processes/process-control-block.md) | PCB fields |
| [Process Creation](02-processes/process-creation.md) | Process trees and creation flow |
| [fork()](<02-processes/fork().md>) | Fork semantics and copy-on-write |
| [exec()](<02-processes/exec().md>) | Process image replacement |
| [wait()](<02-processes/wait().md>) | Child reaping |
| [Zombie and Orphan Processes](02-processes/zombie-and-orphan-processes.md) | Termination edge cases |
| [Scheduling Queues](02-processes/queues.md) | Ready and device queues |
| [Threads](02-processes/threads.md) | User/kernel threads and threading models |

### Concurrency and synchronization

| Note | Topics |
|---|---|
| [Concurrency vs Parallelism](03-concurrency/concurrency-vs-parallelism.md) | Core distinction |
| [Amdahl's Law](03-concurrency/amdahls-law.md) | Speedup bound and worked examples |
| [Thread-to-Process Mapping](03-concurrency/thread-to-process-mapping.md) | Multithreading models |
| [Threading Issues](03-concurrency/threading-issues.md) | fork/exec, signals, cancellation, TLS |
| [Race Condition](05-synchronization/race-condition.md) | Lost updates and interleavings |
| [Peterson's Algorithm](05-synchronization/petersons-algorithm.md) | Two-process software solution |
| [Test-and-Set](05-synchronization/test-and-set.md) | Atomic hardware primitive |
| [Mutex](05-synchronization/mutex.md) | Mutual exclusion locks |
| [Semaphores](05-synchronization/semaphores.md) | Counting/binary semaphores, futex, POSIX |
| [Synchronization Problems](05-synchronization/synchronization-problems.md) | Bounded buffer, readers-writers, dining philosophers |

### Scheduling

| Note | Topics |
|---|---|
| [CPU Scheduling Algorithms](04-cpu-scheduling/cpu-scheduling-algorithms.md) | FCFS, SJF, SRTF, priority, RR, CFS |
| [Multilevel Queue Scheduling](04-cpu-scheduling/multilevel-queue-scheduling.md) | Fixed queue classes |
| [Multilevel Feedback Queue](04-cpu-scheduling/multilevel-feedback-queue.md) | Adaptive priority queues |

### Interprocess communication

| Note | Topics |
|---|---|
| [IPC](02-processes/ipc.md) | Pipes, FIFOs, queues, shared memory, signals, sockets, RPC |

---

## Suggested path

- **Course/exam preparation:** follow the nine modules in order.
- **Implementation depth:** open the relevant deep dive from the end of each module note.
- **Revision:** use each section's `Exam Checklist`, `Common Mistakes`, and `Key Takeaways` blocks.
