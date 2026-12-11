# Startup, Boot and Linker

## Objective

Understand everything that happens between reset and main(), and be able to write and modify startup code and linker scripts rather than treating them as vendor-supplied black boxes.

---

## Topics

### Reset and Vector Table

- Reset sequence
- Reset handler
- Vector table layout and placement
- Vector table relocation
- Initial stack pointer

### C Runtime Initialisation

- Startup assembly
- C runtime initialisation
- .data copy from Flash to RAM
- .bss zeroing
- Static constructor handling
- Entry into main()

### Linker Scripts

- Linker script syntax
- MEMORY and SECTIONS
- Symbols exported to code
- Memory region sizing
- Custom section placement

### Flash and Images

- Flash erase and programming fundamentals
- Flash sector and page constraints
- Image layout
- Bootloader and application separation
- Application handover

### Integrity

- CRC fundamentals
- Firmware integrity verification
- Cryptographic hash fundamentals

---

## Practical Work

Examples:

- Write a minimal startup file and linker script from scratch and boot to main()
- Verify .data and .bss initialisation by inspecting memory before and after
- Relocate the vector table and validate interrupt dispatch
- Split Flash into bootloader and application regions
- Implement a simple application handover with integrity checking

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
