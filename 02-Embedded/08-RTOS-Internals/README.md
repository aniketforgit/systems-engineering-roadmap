# RTOS Internals

## Objective

Understand how an RTOS actually works by reading its source: scheduling, context switching, synchronisation primitives and their real-time implications.

---

## Topics

### Scheduler

- RTOS architecture
- Preemptive and cooperative scheduling
- Ready lists and priorities
- Tick-based scheduling
- Tickless idle
- Time slicing
- Real-time scheduling theory

### Tasks and Context

- Task control block
- Task stacks and sizing
- Task states and transitions
- Context switch implementation
- Idle task
- Stack overflow detection

### Synchronisation

- Queues
- Semaphores
- Mutexes
- Priority inversion and inheritance
- Event groups
- Task notifications
- Timeouts and blocking semantics

### Memory and Safety

- RTOS memory allocation schemes
- Static versus dynamic object creation
- ISR-safe APIs
- Critical sections in an RTOS
- Thread safety
- Lock-free fundamentals

### Scaling and Failure

- SMP fundamentals
- Deadlocks in RTOS designs
- Race conditions and reentrancy
- Scheduling latency
- Debugging RTOS behaviour

### Implementations

- FreeRTOS kernel source
- Zephyr kernel source
- Comparison of design choices

---

## Practical Work

Examples:

- Trace the FreeRTOS context switch path in source and on hardware
- Implement a producer-consumer design with queues and measure latency
- Reproduce priority inversion and resolve it with priority inheritance
- Construct a deadlock and diagnose it
- Measure scheduling latency and jitter under load
- Compare FreeRTOS and Zephyr implementations of the same mechanism

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
