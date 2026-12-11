# Embedded Security and Reliability

## Objective

Build firmware that resists tampering and recovers from faults, covering secure boot, authenticated updates, protection mechanisms and reliability engineering.

---

## Topics

### Secure Boot

- Root of trust
- Secure boot chain
- Firmware authentication
- Hash fundamentals
- Signature fundamentals
- Anti-rollback

### Key and Data Protection

- Key storage and protection
- Secure elements overview
- Flash read and write protection
- Debug-port security
- Device identity

### Runtime Protection

- MPU-based isolation
- Privilege separation in firmware
- Attack surface analysis
- Input validation
- Fault-injection awareness

### Reliability

- Watchdog design
- Fault recovery strategies
- Brown-out and power-fail handling
- Error detection and reporting
- Defensive design
- Functional safety fundamentals
- MISRA C

---

## Practical Work

Examples:

- Implement firmware integrity verification at boot
- Implement an authenticated update flow and reject an unsigned image
- Enable readout and debug protection and verify the effect
- Use the MPU to isolate a subsystem and demonstrate containment
- Recover deterministically from an interrupted update and a watchdog reset

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
