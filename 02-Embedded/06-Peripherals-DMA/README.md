# Peripherals and DMA

## Objective

Implement and debug register-level peripheral drivers, including interrupt-driven and DMA-based data paths, at the depth required for firmware engineering.

---

## Topics

### Digital I/O and Timing

- GPIO configuration and modes
- Timers and counters
- Input capture and output compare
- PWM generation
- Clock trees and peripheral clocks

### Serial Peripherals

- UART controller operation
- SPI controller operation
- I2C controller operation
- I3C fundamentals
- CAN and CAN FD controller operation

### Analog Interfaces

- ADC operation and sampling
- ADC triggering and sequencing
- DAC operation
- Reference and resolution considerations

### DMA

- DMA controller architecture
- Channels, streams and requests
- Memory-to-memory and peripheral transfers
- Circular buffering
- Double buffering
- DMA interrupts and completion handling
- DMA and cache coherency
- DMA race conditions

### Driver Construction

- Register-level driver structure
- Interrupt-driven peripheral operation
- Error and status handling
- Low-power peripheral operation
- Reusable driver abstractions

---

## Practical Work

Examples:

- Write register-level GPIO, UART and SPI drivers without vendor HAL abstraction
- Implement interrupt-driven and DMA-driven UART reception and compare them
- Implement a circular DMA buffer and handle half and full transfer events
- Investigate and fix a DMA buffer corruption scenario
- Measure throughput and latency for each transfer strategy

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
