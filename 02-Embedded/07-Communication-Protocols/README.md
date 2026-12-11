# Communication Protocols

## Objective

Implement robust protocol handling with correct framing, timing, error detection and recovery, and be able to diagnose bus failures with real tools.

---

## Topics

### Wired Protocols

- UART framing, baud rate and errors
- SPI transactions, modes and timing
- I2C addressing and transactions
- I2C arbitration and clock stretching
- I2C bus recovery
- I3C fundamentals

### CAN

- CAN frame format
- Arbitration
- Error states and bus-off handling
- Filtering
- CAN FD
- Higher-layer protocol overview

### Wireless and Networked

- BLE architecture and protocol layers
- Advertising and scanning
- Connections and GATT
- LR-WPAN / IEEE 802.15.4 fundamentals
- MQTT and application protocols where relevant

### Robustness

- Protocol framing and message integrity
- Timeouts
- Retries and backoff
- Failure handling and recovery
- Bus fault diagnosis

---

## Practical Work

Examples:

- Implement a reusable framed protocol over UART with CRC and timeout handling
- Implement an I2C driver and recover a stuck bus deliberately
- Capture and decode SPI and I2C traffic with a logic analyser
- Implement CAN transmission and reception with error-state handling
- Investigate a communication failure to root cause

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
