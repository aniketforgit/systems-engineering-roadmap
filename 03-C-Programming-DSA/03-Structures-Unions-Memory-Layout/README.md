# Structures, Unions and Memory Layout

## Objective

Understand exactly how aggregate types are laid out in memory, which determines correctness in driver, protocol and firmware code.

---

## Topics

### Aggregates

- Structure definition and access
- Nested structures
- Structure assignment and passing
- Arrays of structures
- Flexible array members

### Layout

- Alignment requirements
- Padding
- Structure size calculation
- offsetof
- Packed structures and their cost
- Endianness and serialisation

### Unions and Bitfields

- Union semantics
- Type punning rules
- Bitfields
- Bitfield portability pitfalls
- Register overlay patterns

### Systems Usage

- Protocol message layout
- Hardware register structures
- Structure layout and cache behaviour
- Layout optimisation

---

## Practical Work

Examples:

- Predict structure sizes by hand and verify with sizeof and offsetof
- Reorder structure members to reduce padding and measure the saving
- Implement endian-safe serialisation and deserialisation
- Build a register overlay for a real peripheral and verify generated accesses

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
