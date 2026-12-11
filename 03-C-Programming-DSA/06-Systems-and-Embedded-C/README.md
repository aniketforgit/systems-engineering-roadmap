# Systems and Embedded C

## Objective

Apply C to kernel, driver and firmware contexts: hardware access, concurrency-safe code and the data-structure idioms used in real systems code.

---

## Topics

### Hardware Access

- Memory-mapped I/O
- Register access patterns
- volatile in hardware contexts
- Barriers and ordering in C
- Interrupt-facing code

### Concurrency in C

- Shared data hazards
- Atomic operations
- Memory ordering
- Lock-based and lock-free patterns
- Reentrancy and signal safety

### Kernel-Style C

- Kernel coding conventions
- container_of pattern
- Intrusive data structures
- Error handling and goto unwinding
- Reference counting patterns
- Allocation in constrained contexts

### Constrained Environments

- Avoiding dynamic allocation
- Static object pools
- Code and data size awareness
- Freestanding versus hosted environments

---

## Practical Work

Examples:

- Implement an intrusive linked list with container_of and use it in two different structures
- Implement a single-producer single-consumer lock-free ring buffer
- Write a register access layer and verify generated loads and stores
- Refactor error handling in an existing program into kernel-style goto unwinding

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
