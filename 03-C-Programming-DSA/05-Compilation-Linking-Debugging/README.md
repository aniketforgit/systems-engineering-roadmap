# Compilation, Linking and Debugging

## Objective

Understand what the toolchain does to your code and be able to debug at the level of generated instructions when source-level reasoning is insufficient.

---

## Topics

### Translation

- Translation units
- Preprocessing output
- Compilation to assembly
- Assembly and object files
- Reading generated assembly

### Linking

- Symbol resolution
- Relocation
- Static libraries
- Shared libraries and dynamic linking
- Link order
- Weak and strong symbols
- Link-time optimisation

### Binaries

- ELF structure
- Sections and segments
- Symbol tables
- Debug information
- Binary inspection tools

### Optimisation

- Optimisation levels
- Inlining
- Loop transformations
- Effects of optimisation on debugging
- Reading optimised code

### Debugging

- GDB workflows
- Breakpoints, watchpoints and conditions
- Backtrace analysis
- Core dump analysis
- Debugging optimised builds

---

## Practical Work

Examples:

- Take one source file through every stage and inspect the output of each
- Resolve a deliberate link error caused by link order and by symbol duplication
- Compare generated assembly across optimisation levels for a hot function
- Debug a crash from a core dump to the responsible source line

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
