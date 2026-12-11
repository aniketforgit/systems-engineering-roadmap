# Advanced Concurrency and Synchronisation

## Objective

Master kernel-level concurrency: atomics, memory barriers, RCU, lock-free patterns and SMP behaviour, together with the practical skills to debug concurrency failures.

---

## Topics

### Atomics and Barriers

- Atomic operations
- Atomic types and APIs
- Compiler barriers
- Memory barriers
- Acquire and release semantics
- Kernel memory model

### Kernel Synchronisation Primitives

- Spinlocks and variants
- Reader-writer locks
- Seqlocks
- Mutexes
- Completions
- Wait queues

### RCU

- RCU concepts and guarantees
- Read-side critical sections
- Grace periods
- RCU update patterns
- RCU-protected data structures

### Lock-Free Programming

- Lock-free fundamentals
- Compare-and-swap patterns
- ABA problem
- Lock-free queues and ring buffers

### SMP Behaviour

- SMP execution model
- Per-CPU data
- Cache-line sharing and false sharing
- Scalability and contention

### Concurrency Failures

- Race conditions
- Deadlocks and lock ordering
- Livelock and starvation
- Lockdep
- KCSAN and concurrency sanitisers
- Practical concurrency debugging

---

## Practical Work

Examples:

- Implement and test a lock-free ring buffer
- Convert a lock-protected structure to RCU and validate it
- Reproduce a deadlock and diagnose it with lockdep
- Measure contention and scalability across CPU counts
- Demonstrate a memory-ordering bug and fix it with barriers

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
