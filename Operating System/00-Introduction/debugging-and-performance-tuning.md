# Debugging and Performance Tuning

> [!NOTE]
> **Module:** Module II – System Structures
>
> **Difficulty:** ⭐⭐⭐⭐☆
>
> **Prerequisites:**
> - [System Programs](system-programs.md)
> - [System Calls](../01-cpu-execution/system-calls.md)
>
> **Scope:** Linux and C only. No Windows or Java.

---

# Learning Objective

After reading this note, you should be able to:

- Explain why kernel and system debugging is harder than application debugging.
- Use `dmesg`, `strace`, `ltrace`, `gdb`, `valgrind` and `perf` for common tasks.
- Read `/proc` and `/sys` to inspect kernel state.
- Explain what a core dump is and how to analyse one.
- Distinguish profiling, tracing and sampling.
- Identify CPU, memory, I/O and lock bottlenecks.
- Apply a measurement-first tuning workflow.
- Avoid common tuning mistakes.

---

# Why Do We Need Debugging and Performance Tuning?

## The Problem

A program can be correct in the lab and still fail in production.

- It leaks memory slowly until the machine swaps.
- It blocks on a lock under high concurrency.
- It spends most of its time in one unexpected function.
- It crashes once a week with no message.
- It is fast on a laptop and slow on a server.

Without tools and method, developers guess. Guessing produces changes that do not fix the cause and may add new bugs.

Debugging finds **why** a system misbehaves. Performance tuning finds **where** time and resources are spent, then changes the system based on measurement.

---

# Real World Analogy

A hospital diagnosis.

- The **symptom** is a fever: the program is slow.
- The **history** is logs: `dmesg`, application logs and metrics.
- The **scan** is profiling: `perf` shows where time goes.
- The **biopsy** is tracing: `strace` shows the exact calls.
- The **treatment** is a targeted change, followed by a re-test.

A doctor does not operate before diagnosing. An engineer should not optimise before measuring.

---

# Intuition

```text
   symptom
      |
      v
   observe  -> logs, metrics, dmesg, /proc
      |
      v
   locate   -> perf, strace, gdb, valgrind
      |
      v
   hypothesise
      |
      v
   change one thing
      |
      v
   measure again  -> compare with baseline
      |
      v
   keep or revert
```

Debugging is a loop, not a single command.

---

# Formal Definition

**Debugging** is the process of locating, understanding and removing defects in a system.

**Performance tuning** is the process of measuring a system, identifying bottlenecks and changing the system to improve a chosen metric.

| Term | Question | Typical tools |
|---|---|---|
| Debugging | Why did it fail? | `gdb`, core dumps, `strace`, sanitizers |
| Profiling | Where does time go? | `perf record`, `gprof` |
| Tracing | What events happened? | `strace`, `ftrace`, `bpftrace` |
| Monitoring | What is happening now? | `top`, `vmstat`, `iostat`, `sar` |
| Benchmarking | How fast is it under a fixed load? | `wrk`, `fio`, custom harness |

---

# Debugging Tools

## dmesg

`dmesg` reads the kernel ring buffer. It is the first place to look for hardware, driver and kernel errors.

```bash
dmesg -T | tail -n 50
dmesg -l err,crit,alert,emerg
```

```text
[Wed Dec  3 10:14:02 2026] usb 1-2: device descriptor read/64, error -110
[Wed Dec  3 10:14:07 2026] EXT4-fs (sda1): mounted filesystem with ordered data mode
```

## strace

`strace` traces system calls. Use it when a program hangs, fails to open a file or behaves differently from expectations.

```bash
strace -f -e trace=openat,read,write ./app
strace -c ./app
```

```text
openat(AT_FDCWD, "/etc/hosts", O_RDONLY) = 3
read(3, "127.0.0.1 localhost\n", 4096)  = 22
close(3)                                = 0
```

## ltrace

`ltrace` traces library calls, such as `malloc` and `strlen`.

```bash
ltrace -c ./app
```

## gdb

`gdb` is the GNU debugger. It inspects a running process or a core dump.

```bash
gdb ./app
```

```text
(gdb) run
(gdb) bt
(gdb) frame 2
(gdb) print variable
(gdb) info locals
(gdb) break main
(gdb) continue
```

For a core dump:

```bash
coredumpctl list
coredumpctl gdb <pid>
```

```text
(gdb) bt full
(gdb) info registers
(gdb) thread apply all bt
```

## valgrind

`valgrind` detects memory errors and leaks in user-space programs.

```bash
valgrind --leak-check=full --show-leak-kinds=all ./app
```

```text
==1234== HEAP SUMMARY:
==1234==     in use at exit: 1,024 bytes in 1 blocks
==1234==   total heap usage: 3 allocs, 2 frees, 2,048 bytes allocated
```

## Sanitizers

Compile with sanitizers for fast runtime checks.

```bash
gcc -fsanitize=address -g -o app app.c
gcc -fsanitize=thread -g -o app app.c
gcc -fsanitize=undefined -g -o app app.c
```

| Sanitizer | Detects |
|---|---|
| AddressSanitizer | Buffer overflow, use-after-free, leaks |
| ThreadSanitizer | Data races |
| UndefinedBehaviorSanitizer | Integer overflow, invalid shifts, misaligned access |

---

# Inspecting Kernel State

## /proc

`/proc` exposes process and kernel information as virtual files.

```bash
cat /proc/meminfo
cat /proc/cpuinfo
cat /proc/loadavg
cat /proc/<pid>/status
cat /proc/<pid>/maps
cat /proc/<pid>/stack
```

```text
MemTotal:       16324512 kB
MemAvailable:    9821312 kB
```

## /sys

`/sys` exposes devices, drivers and kernel objects.

```bash
ls /sys/class/net
cat /sys/class/net/eth0/operstate
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
```

## ftrace

`ftrace` traces kernel functions and events.

```bash
sudo mount -t tracefs tracefs /sys/kernel/tracing
sudo sh -c 'echo function > /sys/kernel/tracing/current_tracer'
sudo cat /sys/kernel/tracing/trace
```

`bpftrace` provides programmable tracing with eBPF.

```bash
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s\n", str(args->filename)); }'
```

---

# Performance Analysis

## CPU: perf

`perf` samples hardware and software events.

```bash
perf stat ./app
perf record -g ./app
perf report
perf top
```

```text
 Performance counter stats for './app':

       1,234.56 msec task-clock
            120      context-switches
              2      cpu-migrations
         45,678      page-faults
      3,456,789      cycles
```

`perf record -g` captures call stacks. `perf report` shows which functions consumed the most samples.

## Memory

```bash
free -h
vmstat 1
cat /proc/<pid>/status | grep -E 'VmRSS|VmSwap'
```

| Symptom | Likely cause |
|---|---|
| High RSS, stable over time | Working set is genuinely large |
| RSS grows without bound | Leak or unbounded cache |
| High swap use | Memory pressure |
| Many major page faults | Poor locality or insufficient memory |

## I/O

```bash
iostat -xz 1
iotop
```

| Metric | Meaning |
|---|---|
| `%util` | Device busy percentage |
| `await` | Average I/O wait time |
| `r/s`, `w/s` | Reads and writes per second |
| `aqu-sz` | Average queue length |

## Locks and Scheduling

```bash
perf sched record ./app
perf sched latency
```

```bash
cat /proc/<pid>/sched
cat /proc/<pid>/schedstat
```

High context-switch counts, run-queue latency or involuntary preemption point to scheduling or lock contention.

---

# Core Dumps

A **core dump** is a snapshot of a process's memory and registers at the moment it crashed.

```bash
ulimit -c unlimited
cat /proc/sys/kernel/core_pattern
```

```text
|/usr/lib/systemd/systemd-coredump %P %u %g %s %t %c %h
```

```bash
coredumpctl list
coredumpctl gdb ./app
```

Inside `gdb`, use `bt`, `frame`, `print`, `info registers` and `thread apply all bt` to reconstruct the failure.

> [!TIP]
> Compile with `-g -O0` or `-g -Og` for readable debug information. Optimised code can reorder and inline, making the backtrace misleading.

---

# A Measurement-First Workflow

```text
   1. Define the metric.       latency, throughput, memory, CPU?
   2. Measure a baseline.      same workload, same machine, repeated.
   3. Find the bottleneck.     CPU, memory, I/O, lock, network?
   4. Form one hypothesis.
   5. Change one thing.
   6. Measure again.
   7. Keep the change only if the metric improves without regressions.
   8. Document the result.
```

| Stage | Question | Tool |
|---|---|---|
| Baseline | What is normal? | `perf stat`, benchmarks |
| Locate | Where is time spent? | `perf record`, `strace` |
| Confirm | Is the cause real? | targeted experiments |
| Validate | Did it improve? | same benchmark, repeated |

> [!IMPORTANT]
> Never optimise based on intuition alone. Measure first, change one variable and measure again.

---

# Common Misconceptions

### "Debugging means adding print statements everywhere."

Sometimes useful, but structured tools such as `gdb`, `strace` and sanitizers find causes faster and with less noise.

### "Optimisation is about writing clever code."

Usually not.

The largest gains come from better algorithms, fewer allocations, better locality and removing unnecessary work. Micro-optimisation without profiling often wastes effort.

### "A core dump is only for crashes."

Core dumps are also useful for hangs and for inspecting state at a chosen moment, if triggered deliberately.

### "The kernel ring buffer is only for boot messages."

`dmesg` records runtime hardware, driver and filesystem events throughout the system's life.

### "Performance tuning is a one-time task."

Workloads and hardware change. Tuning is a recurring measurement process.

---

# Interview Questions

### Basic

- What is the difference between debugging and performance tuning?
- What does `strace` do?
- What is a core dump?
- What is `dmesg` used for?

### Intermediate

- How does `perf` sample CPU activity?
- How do you find a memory leak in a C program?
- What do `/proc` and `/sys` expose?
- How do you analyse a crash with `gdb`?

### Advanced

- Compare tracing and sampling for performance analysis.
- How would you diagnose high system time versus high user time?
- How does `bpftrace` differ from `ftrace`?
- Why can optimised builds make debugging harder?

---

# University Exam Notes

### Definitions

- **Debugging:** Locating and removing defects.
- **Performance tuning:** Measuring and improving a chosen performance metric.
- **Core dump:** A snapshot of process memory and registers at failure.
- **Profiling:** Measuring where time or resources are spent.
- **Tracing:** Recording a sequence of events.
- **Sanitizer:** A compile-time instrumentation that detects runtime errors.

### Frequently Asked Questions

- Differentiate debugging and performance tuning.
- Explain the use of `dmesg`, `strace` and `gdb`.
- What is a core dump? How is it analysed?
- Explain CPU and memory profiling with `perf`.
- Describe a measurement-first tuning workflow.
- What are common performance bottlenecks?

---

# Key Takeaways

- **Measure before changing.** Intuition is a poor substitute for profiling.
- **`dmesg`** for kernel messages, **`strace`** for system calls, **`gdb`** for crashes.
- **Sanitizers** catch memory and threading bugs early.
- **`perf`** profiles CPU, **`vmstat`** and **`free`** reveal memory pressure, **`iostat`** reveals I/O.
- **Core dumps** make post-mortem debugging possible.
- Change one variable at a time and re-measure.

---

# References

- The Linux Programming Interface — Kerrisk
- Systems Performance — Brendan Gregg
- Linux Kernel Development — Robert Love
- [System Programs](system-programs.md)
- [System Calls](../01-cpu-execution/system-calls.md)
- [System Infrastructure](system-infrastructure.md)
- `man 1 strace`, `man 1 gdb`, `man 1 perf`, `man 5 proc`
