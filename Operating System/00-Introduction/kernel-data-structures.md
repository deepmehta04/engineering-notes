# Kernel Data Structures

> [!NOTE]
> **Module:** Module I – Introduction
>
> **Difficulty:** ⭐⭐⭐☆☆
>
> **Prerequisites:**
> - [Kernel](kernal.md)
> - [System Infrastructure](system-infrastructure.md)
>
> **Scope:** Linux and C only. No Windows or Java.

---

# Learning Objective

After reading this note, you should be able to:

- Explain why the kernel uses a small set of simple data structures.
- Describe linked lists, binary search trees, hash maps and bitmaps.
- State the complexity of search, insert and delete for each.
- Identify where each structure is used inside a Linux kernel.
- Explain the trade-offs between time, memory and ordering.
- Read and write simple C implementations of each structure.

---

# Why Do We Need Specialised Kernel Data Structures?

## The Problem

The kernel cannot use whatever data structure is convenient. It has hard constraints:

- It cannot sleep inside interrupt context, so it cannot rely on blocking memory allocation.
- It must not recurse deeply, because the kernel stack is small.
- It must be fast on the hot path, with predictable worst cases.
- It must avoid fragmentation and per-node allocation when possible.
- It must work before the memory allocator is fully initialised.

A general-purpose `std::map` or a language runtime collection is not available. The kernel builds its own small toolkit and uses each structure only where its properties fit.

---

# Real World Analogy

A workshop with a few trusted tools.

- A **chain** of hooks is a linked list: easy to add or remove a hook, slow to find a particular one.
- A **filing tree** is a binary search tree: ordered and searchable, but it must be kept balanced.
- A **set of labelled pigeonholes** is a hash map: near-instant lookup if you know the label.
- A **row of light switches** is a bitmap: one bit per item, ideal for used/free tracking.

A good worker does not use a hammer for every job. The kernel picks the tool that matches the access pattern.

---

# Intuition

```text
   Linked list        Binary search tree       Hash map            Bitmap

   [A]->[B]->[C]            20                  key -> bucket       1 0 1 1 0
                            /  \                 42 -> [2]
                          10    30               17 -> [5]
```

Each structure answers a different question well.

| Question | Best structure |
|---|---|
| Insert and remove frequently at arbitrary positions | Linked list |
| Find the smallest or next key in order | Balanced BST |
| Find an object by ID quickly | Hash map |
| Track used and free units compactly | Bitmap |

---

# Formal Definition

A **kernel data structure** is a data organisation chosen for predictable performance and memory behaviour inside the operating system kernel, often with intrusive links stored inside the objects themselves.

An **intrusive** data structure embeds the linkage fields in the object rather than allocating a separate node. Linux linked lists and red-black trees are intrusive: the object contains the `list_head` or `rb_node`.

---

# Linked Lists

A linked list stores each element in a node with a pointer to the next node.

```text
   head -> [ data | next ] -> [ data | next ] -> [ data | NULL ]
```

## Singly linked list

- Each node points forward.
- Traversal is one-directional.
- Insertion at the head is O(1).

## Doubly linked list

- Each node points forward and backward.
- Insertion and deletion at a known node are O(1).
- Extra pointer per node.

## Linux `list_head`

Linux uses an intrusive circular doubly linked list.

```c
struct list_head {
    struct list_head *next;
    struct list_head *prev;
};
```

An object embeds a `list_head` and is recovered with `container_of`.

```c
#include <linux/list.h>

struct task_entry {
    int pid;
    struct list_head link;
};

static LIST_HEAD(task_list);

static void add_task(struct task_entry *t)
{
    list_add_tail(&t->link, &task_list);
}
```

## Where linked lists are used

| Use | Why a list fits |
|---|---|
| Run queues | Frequent insert and remove |
| Free lists | O(1) allocation and release |
| Device and driver lists | Dynamic membership |
| Interrupt handler chains | Add and remove handlers |
| Wait queues | Tasks wait and wake |

| Operation | Complexity |
|---|---|
| Search | O(n) |
| Insert at head | O(1) |
| Insert after a known node | O(1) |
| Delete a known node | O(1) with a doubly linked list |
| Ordered traversal | O(n), no fast search |

---

# Binary Search Trees

A binary search tree keeps keys ordered: everything in the left subtree is smaller, everything in the right subtree is larger.

```text
            20
          /    \
        10      30
       /  \    /  \
      5   15  25  35
```

An unbalanced BST degenerates into a linked list and loses its advantage. Kernels therefore use **balanced** trees, most commonly a **red-black tree**, which guarantees O(log n) height.

Linux exposes red-black trees through `<linux/rbtree.h>`.

```c
struct rb_node {
    unsigned long parent_color;
    struct rb_node *right;
    struct rb_node *left;
};
```

## Where trees are used

| Use | Why a tree fits |
|---|---|
| Scheduler queues by virtual runtime | Ordered, efficient minimum lookup |
| Virtual memory areas | Ordered interval search by address |
| Timer and hrtimer queues | Find the next expiry |
| Filesystem extent and inode maps | Ordered lookup |
| Network routing tables | Longest-prefix and ordered search |

| Operation | Balanced BST | Unbalanced BST |
|---|---|---|
| Search | O(log n) | O(n) worst case |
| Insert | O(log n) | O(n) worst case |
| Delete | O(log n) | O(n) worst case |
| Ordered traversal | O(n) | O(n) |
| Find minimum | O(log n) | O(n) worst case |

---

# Hash Maps

A hash map computes a hash of a key and uses it as an index into a bucket array.

```text
   key 42 --> hash(42) % 8 --> bucket[2] --> [42, value] -> ...
```

Collisions are handled by chaining or open addressing.

Linux provides several hash table forms:

- `<linux/hashtable.h>` for a fixed-size chained hash table,
- `<linux/hlist_head.h>` for hash chains without a full doubly linked list,
- the **XArray** and **IDR** for integer-indexed lookup,
- per-subsystem hash tables for inodes, dentries and PIDs.

```c
#include <linux/hashtable.h>

struct cached_item {
    int id;
    struct hlist_node node;
};

DEFINE_HASHTABLE(item_table, 10);

static void insert_item(struct cached_item *item)
{
    hash_add(item_table, &item->node, item->id);
}

static struct cached_item *find_item(int id)
{
    struct cached_item *item;
    hash_for_each_possible(item_table, item, node, id) {
        if (item->id == id)
            return item;
    }
    return NULL;
}
```

## Where hash maps are used

| Use | Why a hash map fits |
|---|---|
| PID lookup | One key, fast lookup |
| Inode and dentry cache | Millions of entries, read-heavy |
| Network connection tracking | Five-tuple lookup |
| Page cache by file offset | Direct key lookup |
| Device and module lookup | Name-to-object mapping |

| Operation | Average | Worst case |
|---|---|---|
| Search | O(1) | O(n) with many collisions |
| Insert | O(1) | O(n) |
| Delete | O(1) | O(n) |
| Ordered traversal | Not supported | Not supported |

---

# Bitmaps

A bitmap is an array of bits. Each bit represents one item: allocated or free, present or absent, ready or not.

```text
   bit index:   0 1 2 3 4 5 6 7
   value:       1 0 1 1 0 0 1 0

   block 0 used, block 1 free, block 2 used, ...
```

Linux uses bitmaps for:

| Use | Meaning of a bit |
|---|---|
| Block allocation | Disk block used or free |
| Frame allocation | Physical page used or free |
| Inode allocation | Inode used or free |
| CPU masks | Which CPUs a task may run on |
| Interrupt affinity | Which CPUs handle an IRQ |
| Poll and event sets | Which file descriptors are ready |

```c
#include <linux/bitmap.h>

DECLARE_BITMAP(free_blocks, 4096);

static void mark_used(unsigned int block)
{
    set_bit(block, free_blocks);
}

static int find_free(void)
{
    return find_first_zero_bit(free_blocks, 4096);
}
```

The CPU can scan many bits per instruction, so finding a free bit is fast even for large maps.

| Operation | Complexity |
|---|---|
| Test or set a bit | O(1) |
| Find first zero | O(n / word_size) |
| Count set bits | O(n / word_size) |
| Iterate all set bits | O(number of set bits) using `for_each_set_bit` |
| Memory | One bit per item, minimal |

---

# Complexity and Trade-offs

| Structure | Search | Insert | Delete | Ordered | Overhead |
|---|---|---|---|---|---|
| Linked list | O(n) | O(1) | O(1) | No | Two pointers per node |
| Balanced BST | O(log n) | O(log n) | O(log n) | Yes | Three pointers and colour |
| Hash map | O(1) average | O(1) average | O(1) average | No | Buckets plus chain pointers |
| Bitmap | O(1) by index | O(1) | O(1) | By index | One bit per item |

## Choosing a structure

- Need **ordered** iteration or a minimum? Use a balanced tree.
- Need **fast lookup by a single key**? Use a hash map.
- Need **frequent insert and delete** with no search? Use a list.
- Need **compact tracking** of many yes/no facts? Use a bitmap.

> [!TIP]
> The kernel does not pick the theoretically fastest structure. It picks the structure whose worst case and memory cost are acceptable for that subsystem.

---

# Common Misconceptions

### "A hash map is always O(1)."

Incorrect.

Average lookup is O(1), but a poor hash function or adversarial keys can cause O(n) chains. The kernel sizes and hashes tables carefully.

### "A binary tree is always O(log n)."

Incorrect.

Only a balanced tree guarantees O(log n). An unbalanced tree can degenerate into a list.

### "Bitmaps are only for small sets."

Incorrect.

Bitmaps scale well because each machine word holds many bits, and hardware instructions can scan them quickly.

### "Linked lists are obsolete because arrays are faster."

Incorrect.

Lists win when elements are inserted and removed at arbitrary positions and when nodes are already embedded in objects.

### "The kernel can use any C library collection."

Incorrect.

The kernel has no standard library and runs under strict constraints on sleeping, recursion and memory allocation.

---

# Interview Questions

### Basic

- Name four data structures used in the kernel and give one use for each.
- What is a linked list? What is a bitmap?
- What is a hash map?
- What is a binary search tree?

### Intermediate

- Why does Linux use an intrusive linked list?
- Why must a search tree used in the kernel be balanced?
- Compare a hash map and a balanced tree for PID lookup.
- How does a bitmap make block allocation fast?

### Advanced

- Why does the Linux scheduler use a red-black tree rather than a hash map?
- How would you choose between a hash table and an XArray for integer keys?
- What is the worst case of a hash table, and how does the kernel mitigate it?
- Why are intrusive data structures important for cache locality?

---

# University Exam Notes

### Definitions

- **Linked list:** A sequence of nodes connected by pointers.
- **Binary search tree:** A tree in which each node's left subtree holds smaller keys and its right subtree holds larger keys.
- **Balanced tree:** A tree whose height is kept logarithmic by rotations or colouring.
- **Hash map:** A key-value structure that uses a hash function to index a bucket array.
- **Bitmap:** An array of bits used to represent the state of many items.
- **Intrusive structure:** A structure whose links are embedded in the objects it organises.

### Frequently Asked Questions

- Explain linked lists, BSTs, hash maps and bitmaps with examples.
- Compare their time complexities for search, insert and delete.
- Where are linked lists used in an operating system?
- Why does the kernel use balanced trees?
- Explain the use of bitmaps in memory and disk management.
- What are the trade-offs between hash maps and trees?

---

# Key Takeaways

- The kernel uses a **small, predictable toolkit**: lists, balanced trees, hash maps and bitmaps.
- **Linked lists** excel at frequent insert and delete with O(1) splicing.
- **Balanced trees** provide ordered O(log n) operations.
- **Hash maps** provide average O(1) lookup without ordering.
- **Bitmaps** track many yes/no facts in one bit per item.
- **Intrusive** links avoid separate allocations and improve locality.

---

# References

- Operating System Concepts — Silberschatz
- Linux Kernel Development — Robert Love
- Linux Kernel Documentation — `core-api/`
- [Kernel](kernal.md)
- [System Infrastructure](system-infrastructure.md)
- [System Calls](../01-cpu-execution/system-calls.md)
