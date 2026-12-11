# Power and Performance Optimisation

## Objective

Measure and reduce energy and execution cost in firmware, understanding the trade-offs between responsiveness, throughput and power.

---

## Topics

### Power Modes

- MCU power modes
- Sleep, deep sleep and standby
- Wake-up sources and latency
- Retention and state loss
- Reset and wake-up behaviour

### Clocks and Peripherals

- Clock configuration and sources
- Clock gating
- Clock scaling
- Peripheral power control
- Low-power peripheral operation

### Measurement

- Power measurement techniques
- Current profiling
- Energy per operation
- Duty cycle analysis

### Execution Efficiency

- CPU utilisation measurement
- Execution time measurement
- Hot path identification
- Memory access optimisation
- Compiler optimisation effects

### Design Trade-offs

- Energy-efficient firmware architecture
- Polling versus interrupt versus DMA energy cost
- Scheduling and wake-up strategy
- Latency versus power trade-offs

---

## Practical Work

Examples:

- Measure current in active and each low-power mode
- Implement an event-driven low-power firmware design and quantify the saving
- Profile execution time of the main processing path
- Optimise a hot path and measure the improvement
- Compare energy cost of polling, interrupt and DMA for the same workload

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
