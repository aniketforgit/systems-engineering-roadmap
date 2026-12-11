# ARM Cortex-M Internals

## Objective

Understand Cortex-M processor behaviour from a firmware developer's perspective: execution modes, registers, the exception model and the memory map.

---

## Topics

### Core Architecture

- Cortex-M3/M4 architecture
- General-purpose registers
- Special registers
- Thread mode and Handler mode
- Privileged and unprivileged execution
- Instruction set overview

### Stacks and Control

- MSP and PSP
- Stack frames on exception entry
- CONTROL register
- PRIMASK, BASEPRI and FAULTMASK

### Exception Model

- Exception types and vector table
- Exception entry and return
- EXC_RETURN
- Tail-chaining and late arrival
- NVIC
- Interrupt priorities and grouping
- Priority preemption

### Memory and Buses

- Memory map and address decoding
- Bit-banding
- AHB and APB bus concepts as needed for firmware
- Alignment
- Endianness
- Memory ordering and barriers

### Protection

- MPU fundamentals
- MPU regions and attributes
- MPU use cases in firmware

---

## Practical Work

Examples:

- Inspect core registers with a debugger during execution
- Trace exception entry and return and decode the stacked frame
- Examine EXC_RETURN values for different exception sources
- Experiment with BASEPRI versus PRIMASK masking
- Configure the MPU and trigger a protected-region fault

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
