# Embedded Linux and MCU Integration

## Objective

Connect the two tracks: design systems where Linux handles general-purpose work and an MCU or coprocessor handles real-time work, with reliable communication between them.

---

## Topics

### System Partitioning

- MCU versus application processor roles
- Partitioning real-time and non-real-time work
- Latency and determinism requirements
- System architecture trade-offs

### Communication

- Linux-to-MCU UART communication
- SPI and I2C from Linux
- Protocol design across the boundary
- Flow control and error recovery
- Shared memory and IPC

### Coprocessor Frameworks

- remoteproc fundamentals
- RPMsg fundamentals
- Firmware loading and lifecycle management from Linux
- Coprocessor state and error handling

### Linux Side Integration

- Device Tree for connected hardware
- Linux driver for an MCU-attached device
- User-space versus kernel-space handling
- sysfs and character device interfaces

---

## Practical Work

Examples:

- Implement a framed protocol between Linux and an MCU over UART
- Write a Linux driver that exposes an MCU-controlled peripheral
- Describe the attached hardware in Device Tree and bind the driver
- Implement firmware load and restart of a coprocessor from Linux
- Measure end-to-end latency across the boundary

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
