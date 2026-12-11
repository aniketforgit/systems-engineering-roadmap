# Virtualisation and QEMU

## Objective

Establish QEMU as a repeatable kernel development and debugging environment, and understand the virtualisation mechanisms that make it work.

---

## Topics

### Virtualisation Concepts

- Type 1 and Type 2 hypervisors
- CPU virtualisation
- Memory virtualisation and nested paging
- I/O virtualisation
- Device passthrough and SR-IOV overview

### KVM

- KVM architecture
- KVM and QEMU interaction
- vCPU execution
- KVM ioctl interface

### QEMU

- QEMU architecture
- Machine and device models
- Emulation versus acceleration
- Command-line configuration
- Disk images and snapshots

### VirtIO

- VirtIO architecture
- Virtqueues
- VirtIO device drivers
- Paravirtualised I/O performance

### Kernel Development Workflow

- Booting custom kernels
- Root filesystem and initramfs for testing
- Kernel module testing in a VM
- GDB-based kernel debugging
- Snapshot-based reproducible testing

---

## Practical Work

Examples:

- Build a reusable QEMU setup that boots a self-built kernel
- Attach GDB to the QEMU kernel and break on a chosen function
- Load and test a kernel module inside the VM
- Add an emulated device and bind a driver to it
- Script the whole build-boot-test cycle

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
