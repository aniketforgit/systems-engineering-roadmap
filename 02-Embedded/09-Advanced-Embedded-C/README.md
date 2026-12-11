# Advanced Embedded C

## Objective

Apply C precisely in a constrained, concurrent, hardware-facing environment, connecting to the continuous C programming track without repeating introductory material.

---

## Topics

### Memory and Pointers

- Pointer semantics and memory layout
- Pointer arithmetic and aliasing
- Alignment requirements
- Structure packing and padding
- Type punning and unions

### Hardware Access

- volatile semantics and correct use
- const correctness
- Memory-mapped register access
- Register definition patterns
- Bitfields and their portability pitfalls
- Bit manipulation techniques

### Abstraction

- Function pointers
- Callback design
- Driver abstraction layers
- Opaque types and encapsulation
- Macros and inline functions

### Constrained Programming

- Memory-constrained programming
- Avoiding dynamic allocation
- Code size and optimisation effects
- Compiler behaviour and intrinsics

### Correctness

- ISR-safe code
- Concurrency-safe data access
- Undefined behaviour in embedded code
- Defensive coding
- Error propagation patterns

---

## Practical Work

Examples:

- Implement register access layers using both struct overlays and macros and compare generated code
- Demonstrate a bug caused by a missing volatile and analyse the disassembly
- Implement a callback-based driver interface
- Measure code size impact of design choices
- Write ISR-safe shared-data access and prove its correctness

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
