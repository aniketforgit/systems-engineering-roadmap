# Embedded Linux

## Objective

Learn to bring up and customise Linux on embedded hardware: bootloader, kernel configuration, root filesystem, cross-toolchains and board-level debugging.

---

## Topics

### Bootloader

- U-Boot architecture
- U-Boot configuration and build
- U-Boot environment and commands
- Boot scripts
- Kernel and Device Tree loading

### Kernel for Embedded Targets

- Kernel configuration for a board
- Board support and Device Tree
- Kernel size and feature trade-offs
- Driver enablement

### Root Filesystem

- Root filesystem layout
- BusyBox
- Init and startup sequence
- Device nodes and udev/mdev
- Filesystem types for flash and eMMC

### Toolchains

- Cross-toolchain construction
- sysroots and libraries
- Cross-compiling applications
- Debugging cross-compiled binaries

### Board Bring-Up

- Bring-up sequence
- Serial console and early debugging
- Peripheral enablement
- Customisation
- Field debugging techniques

---

## Practical Work

Examples:

- Build U-Boot, a kernel and a root filesystem for a target and boot it end to end
- Create a minimal BusyBox root filesystem from scratch
- Cross-compile and debug an application on the target
- Modify the Device Tree to enable a peripheral and validate it
- Document a repeatable bring-up procedure

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
