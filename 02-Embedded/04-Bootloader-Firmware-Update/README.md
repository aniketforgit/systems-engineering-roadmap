# Bootloader and Firmware Update

## Objective

Design and implement a reliable firmware update path, including validation, rollback and recovery from interrupted updates.

---

## Topics

### Bootloader Architecture

- Bootloader responsibilities
- Boot decision logic
- Memory partitioning
- Jump to application
- Peripheral deinitialisation before handover

### Update Mechanism

- Transport selection
- Image reception and staging
- Flash programming and erase constraints
- Write alignment and page handling
- Progress and state tracking

### Validation

- CRC verification
- Firmware integrity
- Version and compatibility checks
- Application validation before boot

### Reliability

- A/B images
- Rollback
- Recovery mechanisms
- Interrupted-update handling
- Power-loss safety
- Update state persistence

### Security

- Secure boot fundamentals
- Signature verification
- Anti-rollback protection
- Key handling overview

---

## Practical Work

Examples:

- Implement a bootloader that validates and boots an application image
- Implement a serial-based firmware update flow
- Verify firmware integrity and reject a corrupted image
- Implement A/B images with rollback
- Interrupt an update at several points and verify recovery each time

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
