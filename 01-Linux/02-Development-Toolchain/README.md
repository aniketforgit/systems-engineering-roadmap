# Development Toolchain

## Objective

Understand how C source becomes a running program on Linux, and gain fluency with the compilation, build, debugging and version-control tools used throughout kernel and driver development.

---

## Topics

### Compilation Pipeline

- GCC driver and compilation stages
- Preprocessing
- Compilation to assembly
- Assembly to object code
- Linking
- Compiler flags and optimisation levels

### Libraries and Binaries

- Static libraries
- Shared libraries
- Dynamic linking and the loader
- Symbol resolution and relocation
- ELF file structure
- Sections, segments and symbol tables

### Build Systems

- Make fundamentals
- Makefile rules, targets and dependencies
- Variables and pattern rules
- Recursive and non-recursive builds
- Kbuild basics

### Debugging

- GDB fundamentals
- Breakpoints and watchpoints
- Stack inspection and backtraces
- Memory and register inspection
- Core dump analysis

### Version Control

- Git object model
- Branching and merging
- Rebase and history rewriting
- Collaborative development workflows
- Patch-based workflows

### Cross-Compilation

- Toolchain components
- Target triplets
- sysroots
- Cross-compilation workflow

---

## Practical Work

Examples:

- Inspect intermediate output from each compilation stage
- Build and link against static and shared libraries
- Examine ELF structure with readelf, objdump and nm
- Write non-trivial Makefiles for multi-file projects
- Debug a crashing program and a core dump with GDB
- Build a program using a cross-toolchain

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
