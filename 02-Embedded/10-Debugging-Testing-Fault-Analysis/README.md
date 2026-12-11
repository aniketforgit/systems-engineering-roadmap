# Debugging, Testing and Fault Analysis

## Objective

Diagnose firmware failures systematically with hardware debug tools, and build automated testing that catches regressions before hardware does.

---

## Topics

### Debug Interfaces

- JTAG and SWD
- Debug probes
- GDB with embedded targets
- Breakpoints and watchpoints
- Register and memory inspection
- Semihosting and trace output

### Fault Analysis

- HardFault
- UsageFault
- BusFault
- MemManage fault
- Fault status registers
- Stacked frame analysis
- Fault handler implementation
- Post-mortem fault logging

### Failure Classes

- Stack corruption
- Memory corruption
- Task hangs and deadlocks
- Watchdog resets
- Intermittent and timing-dependent failures

### Observability

- Tracing
- Profiling
- Instrumentation strategies
- Logging in constrained systems

### Testing

- Unit testing firmware
- Test doubles and hardware abstraction for testability
- Integration testing
- Hardware-in-the-loop testing
- Static analysis
- MISRA C awareness

---

## Practical Work

Examples:

- Implement a fault handler that decodes and logs fault status registers
- Deliberately trigger each fault type and analyse the cause from the dump
- Investigate a stack corruption to root cause
- Implement watchdog-based recovery and verify it
- Build an automated unit test suite that runs on host and on target

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
