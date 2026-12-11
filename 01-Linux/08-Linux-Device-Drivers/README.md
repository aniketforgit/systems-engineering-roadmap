# Linux Device Drivers

## Objective

Develop end-to-end device-driver engineering capability: the full driver lifecycle from discovery and probe through runtime operation, interrupts, DMA, power management, removal and error recovery.

---

## Topics

### Kernel Modules

- Module structure
- Module loading and unloading
- Module parameters
- Symbol export and licensing
- Module dependencies

### Character Drivers

- Device numbers: major and minor
- cdev registration
- File operations
- open, read, write, release
- ioctl
- User-space data copying
- Device nodes and udev

### Linux Device Model

- Buses, devices and drivers
- kobject and kset
- Device registration
- Driver binding and matching
- sysfs
- procfs and debugfs

### Platform and Device Tree

- Platform devices and drivers
- Device Tree syntax and bindings
- Device Tree parsing in drivers
- Resource description
- Device discovery and enumeration
- probe and remove

### Hardware Access

- MMIO and register access
- ioremap and accessors
- I/O port access
- DMA mapping APIs
- Coherent and streaming DMA
- Scatter-gather
- IOMMU fundamentals

### Interrupts and Deferred Work

- Interrupt registration
- Shared interrupts
- Threaded interrupt handlers
- Top half and bottom half design
- Tasklets and workqueues
- Kernel timers and delayed work

### Concurrency in Drivers

- Spinlocks in interrupt context
- Mutexes in process context
- Per-device locking design
- Reference counting

### Power Management

- Runtime power management
- System suspend and resume
- Power states
- Wakeup sources

### Lifecycle and Robustness

- Resource acquisition and release ordering
- Managed device resources
- Remove and cleanup paths
- Error handling and unwinding
- Driver debugging techniques

---

## Practical Work

Examples:

- Write a character driver with full file operations and ioctl
- Expose driver state through sysfs and debugfs
- Write a platform driver bound through Device Tree under QEMU
- Implement interrupt handling with a deferred bottom half
- Implement a DMA transfer path and validate it
- Implement runtime PM and suspend/resume support
- Deliberately break the error path and verify cleanup correctness

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
