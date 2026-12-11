# Interrupts and Real-Time Behaviour

## Objective

Design interrupt-driven firmware with predictable timing, and be able to reason about and measure latency, preemption and determinism.

---

## Topics

### Interrupt Mechanics

- Interrupt latency
- Priority and preemption
- Interrupt nesting
- Interrupt masking
- Pending and active states
- Spurious and shared interrupts

### ISR Design

- ISR responsibilities and constraints
- Short ISR principle
- Deferred processing
- ISR-to-task communication
- Reentrancy
- Race conditions with ISRs

### Critical Sections

- Critical section techniques
- Interrupt disabling cost
- Atomic access to shared data
- volatile and compiler effects

### Real-Time Properties

- WCET
- Deadlines
- Jitter
- Determinism
- Priority inversion
- Schedulability reasoning

### Data Transfer Strategies

- Polling
- Interrupt-driven transfer
- DMA-driven transfer
- Trade-off analysis

---

## Practical Work

Examples:

- Measure interrupt latency with a GPIO toggle and a logic analyser or timer
- Demonstrate nested interrupts with different priority configurations
- Reproduce priority inversion and measure its effect
- Implement ISR-to-task handoff with a lock-free buffer
- Compare polling, interrupt and DMA approaches for the same peripheral

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
