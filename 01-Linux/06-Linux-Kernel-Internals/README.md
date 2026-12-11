# Linux Kernel Internals

## Objective

Understand the architecture and major subsystems of the Linux kernel from source, including process management, scheduling, memory management, VFS, interrupts and locking.

---

## Topics

### Kernel Architecture

- Monolithic kernel design
- Kernel source tree layout
- Kernel subsystems and their interactions
- Kernel APIs and coding conventions

### Build and Boot

- Kernel configuration
- Kconfig and defconfigs
- Kernel compilation
- Kernel image and modules
- Kernel boot sequence
- Kernel command line

### Process Management

- task_struct
- Process creation in the kernel
- Process states
- Kernel threads
- Process termination and reaping

### Scheduler Internals

- Scheduler architecture
- Scheduling classes
- CFS and run queues
- Load balancing
- Preemption model
- Context switch path

### Memory Management

- Kernel address space layout
- Page tables in the kernel
- Page allocator and buddy system
- SLAB and SLUB allocators
- kmalloc and vmalloc
- Page cache
- Memory reclaim

### VFS and Filesystems

- VFS abstraction
- superblock, inode, dentry and file
- File operations
- Mounting and namespaces
- Filesystem implementation overview

### Interrupts and Deferred Work

- Interrupt handling in the kernel
- Top half and bottom half
- SoftIRQs and tasklets
- Workqueues
- Kernel timers

### Locking

- Spinlocks
- Mutexes and semaphores
- Atomic operations
- Locking rules and context restrictions

### Debugging and Tracing

- printk and log levels
- Dynamic debug
- Kernel debugging options
- Tracing entry points

---

## Practical Work

Examples:

- Configure, build and boot a custom kernel under QEMU
- Navigate the kernel source for a chosen subsystem and document call paths
- Add instrumentation to an existing kernel path and observe output
- Write a kernel thread and a workqueue-based deferred-work example
- Trace a system call from entry to subsystem implementation

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
