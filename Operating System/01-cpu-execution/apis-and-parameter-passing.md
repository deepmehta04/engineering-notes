# APIs and Parameter Passing

> [!NOTE]
> **Module:** Module II – System Structures
>
> **Difficulty:** ⭐⭐⭐⭐☆
>
> **Prerequisites:**
> - [System Calls](system-calls.md)
> - [CPU Modes](cpu-modes.md)

---

# Learning Objective

After reading this note, you should be able to:

- Define an API, an ABI and a system call, and explain how they differ.
- Explain why a portable API is valuable to programmers.
- Compare POSIX, Win32 and Java APIs at a high level.
- Explain the main ways parameters cross an API boundary.
- Describe the System V AMD64 calling convention.
- Explain how Linux passes system call arguments in registers.
- Describe how a pointer parameter is validated by the kernel.
- Explain the risk of time-of-check to time-of-use bugs.
- Write C code that passes parameters by register, by stack and by pointer.

---

# Why Do We Need APIs and Parameter Passing?

## The Problem

A program calls a library function:

```c
ssize_t n = read(fd, buffer, count);
```

This looks simple, but several questions hide behind it:

- Where does the function live?
- Does it run in user mode or kernel mode?
- Which CPU registers hold `fd`, `buffer` and `count`?
- Are the values passed by value or by reference?
- Who checks that `buffer` is a valid address?
- What happens if the call fails?
- Can the same source code compile on another operating system?

An **API** answers what the programmer may call. An **ABI** answers how the call is represented at the machine level. **Parameter passing** is the bridge between them.

Without a shared convention, every function call would need its own private agreement about registers, stack layout and return values.

---

# Real World Analogy

Sending a parcel through a courier.

- The **API** is the service counter: the forms, rules and allowed parcel types.
- The **ABI** is the physical packing standard: box dimensions, label placement and barcode format.
- **Parameter passing** is how the contents are placed in the box.
- **Parameter validation** is the courier checking that the address exists and the parcel is allowed.

Two different courier companies can offer the same counter service (API) while using different packing standards (ABI). A sender who follows the counter rules can still be rejected if the parcel is packed incorrectly.

---

# Intuition

```text
   source code
        |
        v
   +-----------------------------+
   |  API: read(fd, buf, count)  |
   +-----------------------------+
        |
        v
   +-----------------------------+
   |  ABI: arguments in registers|
   |  RDI, RSI, RDX; result RAX  |
   +-----------------------------+
        |
        v
   +-----------------------------+
   |  machine code: call / syscall
   +-----------------------------+
```

The API is the promise. The ABI is the physical delivery. Parameter passing is the loading plan.

---

# Formal Definition

An **application programming interface (API)** is the set of functions, types, constants and protocols that a programmer may use to request services from a library or an operating system.

An **application binary interface (ABI)** is the machine-level contract between compiled code and its environment: calling convention, data layout, register usage, stack alignment and system call numbers.

A **system call** is the kernel entry point that implements a privileged operation. It is reached through the ABI.

| Term | Level | Example |
|---|---|---|
| API | Source code | `read(fd, buf, n)` |
| ABI | Machine code | `RDI = fd`, `RSI = buf`, `RDX = n`, `RAX = 0` |
| System call | Kernel entry | `syscall` instruction with `SYS_read` |
| Library wrapper | User-space adapter | glibc `read()` translating `-errno` |

---

# API Layers

## POSIX

POSIX defines a portable API for UNIX-like systems: files, processes, signals, threads, sockets and timers.

```c
ssize_t read(int fd, void *buf, size_t count);
pid_t fork(void);
int pthread_create(pthread_t *thread, const pthread_attr_t *attr,
                   void *(*start)(void *), void *arg);
```

A program written to POSIX can often be recompiled on Linux, BSD and macOS with few changes.

## Win32

Win32 is the native API of Windows. It uses handles, `DWORD` and `HANDLE` types, and its own error model based on `GetLastError()`.

```c
BOOL ReadFile(HANDLE hFile, LPVOID lpBuffer, DWORD nBytesToRead,
              LPDWORD lpNumberOfBytesRead, LPOVERLAPPED lpOverlapped);
```

The same concept as `read()` appears with a different API, a different ABI and a different error convention.

## Java API

The Java API is a language-level abstraction. The Java Virtual Machine (JVM) translates Java calls into native calls or system calls on the host.

```java
int n = input.read(buffer);
```

The Java programmer sees neither the host ABI nor the host system call number. The JVM hides that portability layer.

| API | Runs on | Hides the ABI? | Error model |
|---|---|---|---|
| POSIX | UNIX-like OS | No | Return `-1` and `errno` |
| Win32 | Windows | No | `BOOL` and `GetLastError` |
| Java | JVM | Yes | Exceptions |

---

# Where Parameters Can Travel

| Location | Speed | Capacity | Typical use |
|---|---|---|---|
| Registers | Fastest | Small, limited count | First arguments, return values |
| Stack | Fast | Large, grows as needed | Extra arguments, local state |
| Memory block | Medium | Very large | Structures and arrays |
| Memory table | Medium | Large, indirect | System call argument blocks |
| Global or per-thread storage | Medium | Shared | Thread-local state, `errno` |

---

# Register Passing

The fastest way to pass a small number of parameters is in CPU registers.

## System V AMD64 calling convention

Used by Linux and most UNIX-like systems on x86-64.

| Purpose | Registers |
|---|---|
| Integer and pointer arguments 1–6 | `RDI`, `RSI`, `RDX`, `RCX`, `R8`, `R9` |
| Floating-point arguments 1–8 | `XMM0`–`XMM7` |
| Additional arguments | Stack |
| Return value | `RAX` |
| Callee-saved | `RBX`, `RBP`, `R12`–`R15` |

```c
#include <stdio.h>

static long add3(long a, long b, long c)
{
    return a + b + c;
}

int main(void)
{
    long result = add3(10, 20, 30);
    printf("%ld\n", result);
    return 0;
}
```

```text
   a -> RDI = 10
   b -> RSI = 20
   c -> RDX = 30
   return -> RAX = 60
```

## Linux system call ABI

Linux system calls use a related but distinct convention.

| Purpose | Register |
|---|---|
| Syscall number | `RAX` |
| Argument 1 | `RDI` |
| Argument 2 | `RSI` |
| Argument 3 | `RDX` |
| Argument 4 | `R10` |
| Argument 5 | `R8` |
| Argument 6 | `R9` |
| Return value | `RAX` |

```text
   Register RCX is used by the syscall instruction for the return RIP.
   Register R11 is used for saved RFLAGS.
   A syscall has at most six integer arguments.
```

See [System Calls](system-calls.md) for the full transition mechanism.

---

# Stack Passing

When there are more arguments than registers, or when a function is variadic, the extra arguments go on the stack.

```c
#include <stdio.h>

static long add6(long a, long b, long c, long d, long e, long f)
{
    return a + b + c + d + e + f;
}

static long add8(long a, long b, long c, long d,
                 long e, long f, long g, long h)
{
    return a + b + c + d + e + f + g + h;
}

int main(void)
{
    printf("%ld\n", add6(1, 2, 3, 4, 5, 6));
    printf("%ld\n", add8(1, 2, 3, 4, 5, 6, 7, 8));
    return 0;
}
```

```text
   add6: all six arguments fit in RDI, RSI, RDX, RCX, R8, R9

   add8: arguments 1-6 fit in registers
         arguments 7-8 are pushed on the stack
```

The compiler handles this layout. A programmer should not hand-write it unless writing assembly or a low-level runtime.

---

# Block and Table Passing

When many parameters belong together, or when the argument list is too large for registers, the caller can place them in a memory block and pass a pointer.

```c
#include <stdio.h>

struct request {
    int operation;
    long offset;
    long length;
    void *buffer;
    int flags;
    int timeout_ms;
};

static long submit(struct request *r)
{
    return r->operation + r->offset + r->length + r->flags + r->timeout_ms;
}

int main(void)
{
    struct request r = {
        .operation = 1,
        .offset = 4096,
        .length = 512,
        .buffer = NULL,
        .flags = 2,
        .timeout_ms = 100
    };

    printf("%ld\n", submit(&r));
    return 0;
}
```

```text
   caller builds:          kernel or callee reads:
   +----------------+      +----------------+
   | operation      | <--- | pointer in RDI |
   | offset         |      +----------------+
   | length         |
   | buffer         |      One register carries
   | flags          |      a whole structure.
   | timeout_ms     |
   +----------------+
```

This is the **block** or **table** method. It scales to any number of fields and keeps the calling convention simple.

> [!NOTE]
> Some architectures and some system calls use a dedicated argument block. Linux mostly prefers registers plus pointers to user memory, but the principle is the same.

---

# Pointer Parameters and Validation

A pointer is just a number. Passing a pointer to the kernel does not prove that the address is valid, mapped, readable or owned by the caller.

Consider a private kernel helper that naively trusts a user pointer.

```c
static long unsafe_read(int fd, const char *user_buffer, size_t count)
{
    return copy_from_user_buffer(fd, user_buffer, count);
}
```

If `user_buffer` points into kernel memory, the user could read data it should never see. If it points to an unmapped page, the kernel would fault while running with kernel privileges.

The kernel therefore validates and copies explicitly.

```text
   check the pointer range
        |
        v
   copy_from_user()
        |
        v
   operate on the kernel-side copy
        |
        v
   copy_to_user() when returning data
```

```c
static long safe_read(int fd, const char __user *user_buffer, size_t count)
{
    char kernel_buffer[256];

    if (count > sizeof kernel_buffer)
        return -EINVAL;

    if (copy_from_user(kernel_buffer, user_buffer, count) != 0)
        return -EFAULT;

    return process_bytes(fd, kernel_buffer, count);
}
```

| Check | Why it is needed |
|---|---|
| Address is in user range | Prevent access to kernel memory |
| Range does not overflow | Prevent wrap-around bypasses |
| Page is mapped and readable | Prevent kernel page faults |
| Copy is made before use | Prevent concurrent modification |
| Size is bounded | Prevent unbounded allocation |

---

# Time-of-Check to Time-of-Use

A **time-of-check to time-of-use (TOCTOU)** bug occurs when a parameter is validated and then used later, while another thread can change it in between.

```text
   thread A: check path is safe
        |
        v
   thread B: replace the path with a symlink
        |
        v
   thread A: open the path
        |
        v
   the kernel opens the wrong file
```

```c
if (access(path, W_OK) == 0) {
    int fd = open(path, O_WRONLY);
}
```

The check and the use are separate system calls. The file can change between them. Safer designs validate and act in one operation, or use file descriptors and `fstat`/`fchmod` instead of path-based calls.

| Unsafe pattern | Safer pattern |
|---|---|
| `access()` then `open()` | `open()` then `fstat()` |
| Check a pointer then copy | `copy_from_user()` immediately |
| Validate a filename then open | `openat()` with a directory fd |
| Check a buffer size then read | Read with a bounded length |

---

# Return Values and Error Reporting

Different APIs report errors differently.

| API | Success | Failure |
|---|---|---|
| POSIX | Useful value or `0` | `-1`, with `errno` set |
| Raw Linux syscall | Useful value or `0` | Negative `-errno` |
| Win32 | `TRUE` or a valid handle | `FALSE` or `INVALID_HANDLE_VALUE`, with `GetLastError()` |
| Java | Return value | Exception |

```c
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

int main(void)
{
    int fd = open("/no/such/file", O_RDONLY);
    if (fd == -1) {
        int saved = errno;
        fprintf(stderr, "open failed: %s\n", strerror(saved));
        return 1;
    }

    close(fd);
    return 0;
}
```

The API caller must know which convention applies. Reading `errno` after a successful call is meaningless.

---

# API Stability and Compatibility

| Property | API | ABI |
|---|---|---|
| Changes | Recompile often needed | Recompile always needed |
| Stability | Source-level compatibility | Binary-level compatibility |
| Example break | Removing a function | Changing argument registers |
| Who cares | Application developers | Compiler and OS developers |

A stable ABI lets an old binary run on a new kernel. A stable API lets old source compile against a new library. Linux places great importance on ABI stability for user space; it changes internal kernel APIs freely.

---

# Common Misconceptions

### "An API and an ABI are the same."

Incorrect.

The API is the source-level contract. The ABI is the machine-level contract. The same API can have different ABIs on different architectures.

### "A system call is just another function call."

Incorrect.

A system call crosses a privilege boundary and follows a special ABI. It also has a small, fixed argument limit.

### "Passing a pointer gives the kernel a safe reference."

Incorrect.

A pointer is only an address. The kernel must validate the range and copy the data.

### "POSIX guarantees an ABI."

Incorrect.

POSIX is a source-level API standard. It does not guarantee binary compatibility across operating systems or architectures.

### "More parameters always mean a slower call."

Mostly incorrect.

A few extra register arguments cost almost nothing. The expensive parts are memory copies, cache misses and the work done inside the callee.

---

# Interview Questions

### Basic

- What is an API?
- What is an ABI?
- How is a system call different from a library function call?
- What are the common ways to pass parameters?

### Intermediate

- Explain the System V AMD64 calling convention.
- How does Linux pass system call arguments?
- Why does the kernel use `copy_from_user()`?
- Compare register, stack and block parameter passing.

### Advanced

- Why is a stable ABI important for an operating system?
- Explain a TOCTOU vulnerability and how to avoid it.
- How does a variadic function locate its extra arguments?
- Why can the same API have different ABIs on different architectures?

---

# University Exam Notes

### Definitions

- **API:** The source-level interface through which a programmer uses a library or OS service.
- **ABI:** The machine-level contract for calling functions and system calls.
- **System call:** A controlled entry into the kernel to request a privileged service.
- **Calling convention:** The rules for passing arguments, returning values and preserving registers.
- **Parameter passing:** The mechanism by which arguments reach a function or system call.
- **TOCTOU:** A race in which a value changes between validation and use.

### Frequently Asked Questions

- Define API and ABI and differentiate them.
- Explain the different parameter-passing methods.
- How are parameters passed to system calls in Linux?
- What is the role of registers in parameter passing?
- Why must the kernel validate user pointers?
- Explain TOCTOU with an example.

---

# Key Takeaways

- The **API** is what you may call. The **ABI** is how the call is encoded.
- Register passing is fast but limited; stack and block passing scale further.
- Linux system calls use `RAX` for the number and `RDI`, `RSI`, `RDX`, `R10`, `R8`, `R9` for arguments.
- The kernel never trusts a user pointer: validate, copy and bound.
- **TOCTOU** bugs arise when checking and using are separate operations.
- POSIX, Win32 and Java expose different APIs and error models over the same hardware.

---

# References

- Operating System Concepts — Silberschatz
- The Linux Programming Interface — Kerrisk
- System V Application Binary Interface, AMD64 Architecture Processor Supplement
- [System Calls](system-calls.md)
- [CPU Modes](cpu-modes.md)
- [OS Design and Structure](../00-Introduction/os-design-and-structure.md)
- Linux Kernel Documentation — `user_access` and `uaccess`
- `man 2 syscall`, `man 7 posix`
