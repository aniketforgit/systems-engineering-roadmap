# Linux Boot and Platform Architecture

## Objective

Understand the complete boot path from firmware to init, and gain the ability to debug failures at each stage of platform initialisation.

---

## Topics

### Boot Sequence

- Firmware to bootloader to kernel to init
- Power-on and reset behaviour
- Bootloader responsibilities
- Kernel image loading and decompression
- Early kernel initialisation
- init and the first user-space process

### Firmware Interfaces

- BIOS and UEFI
- UEFI boot services and variables
- EFI stub boot
- Secure Boot
- ACPI overview

### Device Description

- Device Tree boot
- Device Tree blob loading
- Platform description and resource discovery

### Early User Space

- initramfs and initrd
- Early mount and pivot_root
- init systems
- systemd boot sequence

### Debugging

- Early printk and console setup
- Boot parameter debugging
- Boot failure analysis
- Boot time measurement

---

## Practical Work

Examples:

- Build a custom initramfs and boot it
- Boot a kernel through each stage under QEMU with logging at each step
- Deliberately break the boot and diagnose the stage of failure
- Measure and analyse boot time
- Boot a Device Tree based target and inspect the live Device Tree

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
