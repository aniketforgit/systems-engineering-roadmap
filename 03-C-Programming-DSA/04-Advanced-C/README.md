# Advanced C

## Objective

Master the parts of C that separate competent systems engineers from application programmers: undefined behaviour, the preprocessor, qualifiers and compiler interaction.

---

## Topics

### Qualifiers and Storage

- const semantics
- volatile semantics and correct use
- restrict
- Storage classes
- static at file and function scope
- extern and linkage

### Preprocessor

- Macro expansion rules
- Function-like macros and pitfalls
- Token pasting and stringification
- Conditional compilation
- Include guards
- X-macros

### Bit Manipulation

- Bitwise operators
- Masking, setting and clearing
- Shifts and their undefined cases
- Bit counting and manipulation idioms
- Bitmaps

### Function Pointers and Dispatch

- Function pointer syntax
- Callback patterns
- Dispatch tables
- Operation structures

### Undefined Behaviour

- Undefined, unspecified and implementation-defined behaviour
- Strict aliasing
- Signed overflow
- Alignment violations
- Sequence point violations
- Compiler assumptions and their consequences

---

## Practical Work

Examples:

- Write macros that are correct under all argument expressions and prove it
- Demonstrate a strict-aliasing bug and the resulting code generation difference
- Implement a dispatch-table driven state machine
- Implement a bitmap allocator
- Compile with sanitizers and strict warnings and eliminate every diagnostic

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
