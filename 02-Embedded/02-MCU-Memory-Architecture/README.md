# MCU Memory Architecture

## Objective

Understand how memory is organised and consumed on an MCU, and how linker sections, allocation choices and DMA constraints determine firmware correctness and footprint.

---

## Topics

### Memory Regions

- Flash
- SRAM
- ROM
- Peripheral memory regions
- Memory-mapped I/O
- Tightly coupled memory where applicable

### Program Memory Layout

- Linker sections
- .text, .data, .bss and .rodata
- Memory layout and map files
- Alignment and padding
- Section placement

### Runtime Memory

- Stack layout and growth
- Heap
- Static allocation
- Dynamic allocation and its risks
- Allocator design for constrained systems
- Memory pools

### Hardware Considerations

- DMA-accessible memory
- Cache concepts where applicable
- Cache maintenance for DMA buffers
- MPU and memory protection

### Failure Modes

- Stack overflow
- Heap exhaustion and fragmentation
- Memory corruption
- Detection techniques

---

## Practical Work

Examples:

- Inspect the map file and account for every byte of Flash and SRAM used
- Place a variable in a chosen section and verify it in the map and at runtime
- Implement a fixed-block memory pool allocator
- Instrument stack usage and trigger a controlled stack overflow
- Investigate a deliberately introduced memory corruption

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
