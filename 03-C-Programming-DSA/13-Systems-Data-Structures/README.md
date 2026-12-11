# Systems Data Structures

## Objective

Study and implement the data structures actually used in kernels, drivers and firmware, where memory, concurrency and determinism constrain the design.

---

## Topics

### Intrusive Structures

- Intrusive linked lists
- container_of
- Linux list.h implementation
- Intrusive trees
- Embedding versus containing

### Buffers and Queues

- Ring buffers
- Lock-free single-producer single-consumer queues
- kfifo
- Batching and flow control
- ISR-safe queue design

### Lookup Structures

- Kernel hash tables
- Red-black trees in the kernel
- Radix trees and XArray
- IDR and ID allocation
- Bitmaps

### Allocation Structures

- Free lists
- Object pools
- Slab-style allocation
- Fixed-block allocators for firmware

### Concurrency-Aware Design

- RCU-protected structures
- Per-CPU data structures
- Lock granularity
- Cache-line alignment and false sharing
- Deterministic worst-case behaviour

---

## Practical Work

Examples:

- Implement an intrusive list and compare it with the kernel's list.h implementation
- Implement a lock-free SPSC ring buffer and test it under concurrent load
- Implement a bitmap allocator and an object pool
- Study one real kernel data structure in source and document its design decisions
- Measure false sharing and fix it with cache-line alignment

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
