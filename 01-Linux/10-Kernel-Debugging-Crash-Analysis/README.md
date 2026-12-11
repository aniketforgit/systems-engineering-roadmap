# Kernel Debugging and Crash Analysis

## Objective

Develop the ability to diagnose kernel failures from first principles: read Oops output, analyse crash dumps, debug live kernels and perform systematic root-cause analysis.

---

## Topics

### Failure Reports

- Kernel Oops
- Kernel Panic
- WARN_ON and BUG_ON
- Stack traces and symbol resolution
- Decoding register dumps
- Taint flags

### Crash Dumps

- kdump and kexec
- vmcore capture
- The crash utility
- Dump analysis workflow

### Live Debugging

- kgdb and kdb
- GDB against a QEMU kernel
- Breakpoints in kernel code
- Inspecting kernel data structures

### Failure Classes

- Lockups and hung tasks
- Soft and hard lockup detectors
- Memory corruption
- Use-after-free and double-free
- KASAN and other sanitisers
- Deadlocks and race conditions

### Reproduction

- Kernel module fault injection
- QEMU-based crash reproduction
- Minimal reproducers
- Bisection

---

## Practical Work

Examples:

- Write a module that triggers an Oops and analyse the output fully
- Configure kdump and analyse a captured vmcore
- Debug a running kernel under QEMU with GDB
- Introduce a use-after-free and catch it with KASAN
- Reproduce and bisect a deliberately introduced regression

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
