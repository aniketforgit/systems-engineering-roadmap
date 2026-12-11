# Pointers and Memory Management

## Objective

Develop complete confidence with pointers, dynamic allocation and memory ownership, which underpins all systems and kernel code.

---

## Topics

### Pointer Semantics

- Pointer declaration and dereferencing
- Pointer arithmetic
- Pointers and arrays
- Pointers to pointers
- const and pointers
- void pointers and generic code
- Function pointers

### Dynamic Allocation

- malloc, calloc, realloc and free
- Allocation failure handling
- Allocator behaviour and overhead
- Heap fragmentation
- Custom allocators

### Ownership and Lifetime

- Ownership conventions
- Dangling pointers
- Use-after-free
- Double free
- Memory leaks
- Reference counting

### Debugging Memory

- Valgrind
- AddressSanitizer
- Leak detection
- Heap inspection techniques

---

## Practical Work

Examples:

- Implement a dynamic array and a string builder with correct ownership rules
- Implement a simple allocator over a static buffer
- Deliberately introduce and then detect use-after-free and leaks with sanitizers
- Write generic container code using void pointers and function pointers

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
