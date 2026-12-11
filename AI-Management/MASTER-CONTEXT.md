# Master Context: Linux Systems, Embedded Firmware and Engineering Roadmap

Authoritative roadmap and learning specification. Highest-priority document in this repository.

---

## 1. Career Direction and Long-Term Objective

### Current professional context

- Currently working with Linux device drivers in an AMD project.
- Use professional exposure to reinforce independent learning, but never assume proprietary AMD source code, internal documentation, customer information or confidential logs can be shared.
- Target roles:
  - Linux Systems Engineer
  - Linux Kernel Engineer
  - Linux Device Driver Engineer
  - Embedded Firmware Engineer
- Target organisations include NVIDIA, Google, Microsoft, AMD, Qualcomm, Intel and similar technically challenging, high-paying companies.
- The primary objective is genuine engineering expertise, independent problem-solving, practical implementation, source-code understanding and meaningful open-source contributions, not merely interview preparation or completing courses.
- Long-term ambition: develop meaningful, potentially novel technology that can contribute to the industry or become an open-source reference.

### Career transition

- Target career transition: June 2028.
- Learning and project preparation must be completed before the dedicated job-hunting period.
- Learning will continue after the job switch.
- April–June 2028 must be reserved exclusively for job hunting and career transition activities.

---

## 2. Overall Learning Strategy

The roadmap has three continuous learning tracks and a final job-hunting period:

1. **Linux Systems and Kernel Development:** Primary specialisation and receives the majority of study time.
2. **Embedded Firmware:** Secondary specialisation, studied alongside the broader roadmap without competing with Linux.
3. **C Programming and DSA:** Continuous everyday programming practice alongside the main learning track.
4. **Job Hunting:** Exclusive focus during April–June 2028.

### Study constraints

- Average study availability: approximately 1.5 hours per day or 10.5 hours per week.
- Linux must remain the priority because it is the main professional direction and immediate career specialisation.
- Do not create an unrealistic parallel-heavy schedule.
- Embedded must not become a second equally demanding specialisation during the Linux phase.
- Advanced C and DSA are continuous practice activities, not separate monthly phases.
- Practical implementation, source investigation and assessments are part of learning time, not additional activities to be squeezed into an already full schedule.
- Do not sacrifice conceptual understanding for calendar deadlines. Adjust the schedule when actual progress requires it.
- The importance and depth of individual Embedded topics will be decided during the learning process based on project requirements, progress and practical needs. Do not pre-classify topics into fixed depth or priority categories.

---

## 3. Definitive Timeline

| Period | Focus |
|---|---|
| December 2026–May 2027 | Linux deep specialisation |
| June–July 2027 | AI/ML integration learning followed by the major Linux + AI project |
| August–October 2027 | Embedded firmware learning, RTOS and TinyML/Edge AI foundations |
| November 2027–January 2028 | Major MCU + RTOS + TinyML/Edge AI project |
| February–March 2028 | Final revision, project validation, portfolio, resume and interview preparation |
| April–June 2028 | Exclusively job hunting and career transition |

The project periods include the necessary learning and preparation before implementation. Do not assume that project development can begin without first learning the relevant technologies.

---

# 4. Linux Systems and Kernel Roadmap

**Period: December 2026–May 2027**

Linux is the primary technical specialisation. The objective is to develop strong systems-level understanding, kernel internals knowledge, device-driver development skills, debugging capability and practical engineering experience.

## Linux topics and coverage

### 1. Linux Fundamentals

- Linux architecture and distributions.
- CLI and shell navigation.
- Filesystem hierarchy.
- Files, directories, permissions and ownership.
- Users, groups and processes.
- Environment variables and system configuration.
- Package management and services.
- Bash scripting, automation and command-line utilities.

### 2. Development Toolchain

- GCC and compilation stages.
- Preprocessing, compilation, assembly and linking.
- Static and shared libraries.
- ELF files and executable structure.
- Make and Makefiles.
- GDB and debugging.
- Git and collaborative development workflows.
- Cross-compilation and toolchains.
- Build and debugging workflows.

### 3. C and Linux System Programming

- System calls and user/kernel boundary.
- File descriptors and file I/O.
- Processes and threads.
- fork(), exec(), wait() and signals.
- IPC mechanisms.
- Shared memory and mmap().
- Sockets and basic network programming.
- Concurrency, mutexes and semaphores.
- Process and thread synchronisation.

### 4. Computer Architecture

- CPU execution model, registers and instruction cycle.
- Cache hierarchy: L1, L2 and L3.
- Cache coherence.
- TLB and MMU.
- Virtual-to-physical address translation.
- Page-table walks.
- Memory ordering.
- CPU pipelines and branch prediction.
- Multicore execution and shared-memory behaviour.

Computer Architecture is covered in the Linux track. Do not duplicate it as a separate Embedded topic.

### 5. Operating System Fundamentals

- CPU privilege levels.
- Scheduling and context switching.
- Processes and threads.
- Virtual memory and paging.
- Memory allocation.
- Synchronisation and concurrency.
- Deadlocks and race conditions.
- Interrupts and system-level event handling.

### 6. Linux Kernel Internals

- Kernel architecture and source tree.
- Kernel configuration, compilation and boot.
- Process management.
- Scheduler internals.
- Memory management and page tables.
- SLAB/SLUB allocators.
- VFS and filesystem internals.
- Interrupt handling.
- Locking and synchronisation.
- Workqueues and kernel threads.
- Kernel debugging and tracing.

### 7. Advanced Concurrency and Synchronisation

- Atomic operations.
- Memory barriers.
- RCU.
- Seqlocks.
- Wait queues and completions.
- Lock-free programming fundamentals.
- SMP behaviour.
- Cache-line sharing and false sharing.
- Race conditions and deadlocks.
- Practical concurrency debugging.

### 8. Linux Device Drivers

- Kernel modules.
- Character drivers and device numbers.
- File operations.
- Linux device model.
- sysfs and procfs.
- Platform drivers.
- Device Tree.
- Device discovery, matching and probe.
- Resource acquisition and release.
- Interrupt handling.
- DMA and MMIO.
- IOMMU fundamentals.
- Spinlocks, mutexes and workqueues.
- Timers and deferred processing.
- Power management.
- Suspend/resume.
- Remove and cleanup.
- Error handling and driver debugging.

Understand the complete driver lifecycle: discovery, enumeration, matching, registration, probe, resource acquisition, runtime operation, interrupt handling, power management, suspend/resume, removal, cleanup and error recovery.

### 9. PCIe

- PCIe architecture and hierarchy.
- Configuration space.
- Enumeration.
- BARs and address mapping.
- MSI/MSI-X.
- DMA and IOMMU interaction.
- Power management.
- PCIe driver interaction.
- Source investigation in `drivers/pci/`.
- Practical exploration using `lspci` and `lspci -vv`.

### 10. Kernel Debugging and Crash Analysis

- Kernel Oops, Panic and WARN_ON.
- Stack traces.
- kdump and crash.
- kgdb.
- Lockups and hung tasks.
- Memory corruption.
- Deadlocks and race conditions.
- Kernel module fault injection.
- QEMU-based crash reproduction.
- Core dump and crash-dump analysis.

### 11. Performance Analysis and Tracing

- perf.
- ftrace.
- Tracepoints.
- kprobes and uprobes.
- Perf events.
- Dynamic debug.
- Function graph tracer.
- Scheduler analysis.
- Page-fault analysis.
- Interrupt latency.
- CPU hotspot identification.
- Bottleneck investigation and performance measurement.

### 12. Linux Networking

- OSI and TCP/IP models.
- TCP and UDP.
- Unix domain sockets.
- select, poll and epoll.
- Network namespaces.
- Packet capture and routing.
- TCP server/client implementation.
- epoll-based server.
- Network monitoring.
- Kernel networking: `sk_buff`, `net_device`, NAPI, SoftIRQ and RX/TX paths.

### 13. Linux Storage Stack

- Block layer.
- Request queues.
- I/O schedulers.
- NVMe and SSD fundamentals.
- Filesystem interaction.
- Storage drivers.
- Source investigation in `block/` and `drivers/nvme/`.

### 14. eBPF

- eBPF architecture.
- Verifier and maps.
- Tracepoints.
- kprobes and uprobes.
- Perf integration.
- Observability.
- System-call and process tracing.
- Latency and resource analysis.

### 15. Virtualisation and QEMU

- Type 1 and Type 2 hypervisors.
- KVM.
- QEMU.
- VirtIO.
- CPU and memory virtualisation.
- Custom kernel booting.
- Kernel module testing.
- GDB-based debugging.

Introduce QEMU early as a repeatable kernel development and debugging environment.

### 16. Linux Boot and Platform Architecture

- Firmware-to-bootloader-to-kernel-to-init sequence.
- UEFI.
- Secure Boot.
- Device Tree boot.
- Kernel image loading.
- initramfs and initrd.
- Platform initialisation and boot debugging.

### 17. Embedded Linux

- U-Boot.
- Kernel configuration.
- Root filesystem.
- Init and startup sequence.
- Toolchains and cross-compilation.
- Board bring-up.
- Customisation and debugging.

### 18. Buildroot

- Buildroot architecture.
- Configuration.
- Packages.
- Root filesystem generation.
- Kernel and bootloader integration.
- Image customisation.
- Buildroot versus Yocto.

### 19. Yocto

- Poky and BitBake.
- Recipes: `.bb` and `.bbappend`.
- Metadata and layers.
- Layer priorities.
- `local.conf` and `bblayers.conf`.
- Machine and distribution configuration.
- Image generation.
- Kernel recipes, configuration and patches.
- SDK and cross-compilation.
- Package management.
- Build debugging.
- Custom layers, distributions and images.

Understand the architecture and build process, not just commands.

Practical target: build a custom Yocto image for Raspberry Pi 4/5, modify kernel configuration, integrate components and applications, and create custom metadata/layers.

### 20. Upstream Kernel Development

- Kernel mailing lists.
- Maintainer structure.
- Patch generation.
- `git format-patch` and `git send-email`.
- Signed-off-by.
- Coding style.
- Review and revision.
- Stable trees.
- LKML workflow.
- Documentation patches, bug fixes and driver improvements.

Become familiar with upstream contribution practices early and contribute progressively. Multiple accepted patches are a stretch goal, not a guaranteed outcome.

### 21. Linux Containers

- Namespaces.
- cgroups.
- seccomp.
- Isolation.
- Docker fundamentals.
- OCI architecture.

### 22. Linux Security

- Capabilities.
- seccomp.
- LSM.
- SELinux and AppArmor.
- Secure Boot.
- Kernel attack surface.
- Driver security.

## Linux learning progression

Follow technical dependencies rather than treating the topics as isolated sequential courses:

Linux fundamentals and toolchain → C/system programming → Computer Architecture and OS → Kernel internals and concurrency → Drivers and PCIe → Debugging, performance, QEMU and eBPF → Networking and storage → Boot, Embedded Linux, Buildroot and Yocto → Virtualisation, security and containers.

Upstream development familiarisation should begin early, with contributions continuing throughout the Linux phase.

### Linux practical environment

Build a repeatable development environment using the laptop and QEMU:

- Build and boot custom kernels.
- Configure debugging options.
- Build and load kernel modules.
- Use QEMU for repeatable testing.
- Debug using GDB.
- Inspect kernel logs and traces.
- Reproduce and analyse crashes.
- Investigate actual kernel source paths.

---

# 5. Linux + AI Learning and Major Project

**Period: June–July 2027**

The AI project must be preceded by dedicated learning. Do not jump directly into implementation.

### Required preparation

- AI/ML fundamentals necessary for the selected project.
- Model formats and inference engines.
- Running and integrating models in Linux.
- CPU/GPU/NPU acceleration where relevant.
- Integration with Linux applications, services, processes and hardware.
- Data pipelines, APIs, IPC and runtime integration.
- Performance, latency and memory optimisation.
- Monitoring and debugging AI workloads.

### Project expectations

Build a substantial Linux systems engineering project with meaningful AI integration.

It must not be a simple application wrapper or an ordinary AI demonstration.

The project should demonstrate:

- Sound system architecture.
- Independent implementation.
- Meaningful Linux systems knowledge.
- Kernel or driver investigation where justified.
- Testing and debugging.
- Performance measurement.
- Documentation and open-source-quality engineering.

Research existing solutions before claiming novelty.

---

# 6. Embedded Firmware Roadmap

**Learning period: August–October 2027**

Embedded is the secondary specialisation. Linux remains the primary focus and must receive the majority of the overall learning effort.

The objective is to develop practical firmware engineering competence, understand MCU behaviour from a firmware developer's perspective and prepare for the later MCU + RTOS + TinyML/Edge AI project.

The Embedded topics are retained in the repository structure and roadmap. Their relative importance, study depth and time allocation will be decided during the learning process based on progress, practical requirements and project direction. Do not pre-classify topics into fixed depth or priority categories.

### Embedded scope

Focus on firmware-facing MCU architecture and hardware interaction:

- MCU and ARM Cortex-M internals required for firmware development.
- Memory architecture and management.
- Startup, boot and linker mechanisms.
- Interrupts and real-time behaviour.
- Peripheral controllers and DMA.
- Communication protocols.
- RTOS internals.
- Embedded C.
- Debugging, testing and fault analysis.
- Power and performance.
- Embedded security and reliability.
- Embedded Linux–MCU integration.
- TinyML and Edge AI.

### Important exclusions

- Computer Architecture is already covered in the Linux roadmap. Do not duplicate it as a separate Embedded topic or folder.
- No in-depth digital electronics, analog electronics, circuit design, PCB design, signal integrity, FPGA/RTL/Verilog or semiconductor design.
- No electronics or hardware-design specialisation.
- Learn basic electrical/interface characteristics only when necessary for firmware implementation, peripheral interfacing or debugging.
- Study MCU internal hardware architecture only to the extent required for firmware development and debugging.

## Embedded topic coverage

### 1. ARM Cortex-M Internals

- Cortex-M3/M4 architecture.
- General-purpose and special registers.
- Thread and Handler modes.
- Exception model.
- MSP and PSP.
- CONTROL, PRIMASK, BASEPRI and FAULTMASK.
- NVIC and interrupt priorities.
- Memory map and address decoding.
- AHB/APB bus concepts as needed for firmware.
- Exception entry and return.
- Alignment, endianness and memory ordering.
- MPU fundamentals.

Practical work: inspect registers with a debugger, trace exception entry/return, examine stack frames and experiment with MPU configuration.

### 2. MCU Memory Architecture

- Flash, SRAM, ROM and peripheral memory regions.
- Stack and heap.
- Static and dynamic allocation.
- Linker sections and memory layout.
- Alignment and padding.
- DMA-accessible memory.
- Cache concepts where applicable.
- MPU.
- Stack overflow and memory corruption.

Practical work: inspect map files and `.text`, `.data`, `.bss`; implement a basic allocator; investigate stack overflow and memory corruption; measure memory usage.

### 3. Startup, Boot and Linker

- Reset sequence and reset handler.
- Vector table.
- Startup assembly and C runtime initialisation.
- RAM initialisation.
- Linker scripts and memory sections.
- Bootloader/application separation.
- Flash erase and programming fundamentals.
- Firmware integrity using CRC and cryptographic fundamentals.

Practical work: create a basic startup flow, inspect linker output and implement a simple application handover.

### 4. Bootloader and Firmware Update

- Bootloader architecture.
- Application validation.
- Flash programming and erase constraints.
- CRC and firmware integrity.
- A/B images and rollback.
- Recovery mechanisms.
- Secure boot fundamentals.
- Interrupted-update handling.

Practical work: implement a basic bootloader/update flow, validate firmware integrity and test recovery from an interrupted update.

### 5. Interrupts and Real-Time Behaviour

- Interrupt latency.
- Priority, preemption and nesting.
- Critical sections.
- ISR design.
- ISR-to-task communication.
- Interrupt masking.
- Deferred processing.
- Reentrancy and race conditions.
- WCET, deadlines, jitter and determinism.

Practical work: measure interrupt latency, experiment with nested interrupts and priority inversion, and compare polling, interrupt and DMA-based approaches.

### 6. Peripherals and DMA

- GPIO.
- UART.
- SPI.
- I2C/I3C.
- CAN/CAN FD.
- ADC/DAC.
- PWM.
- Timers.
- DMA.
- Circular and double buffering.
- Interrupt-driven peripheral operation.
- Clock trees and peripheral clocks.
- Low-power peripheral operation.

Learn register-level and controller behaviour necessary to implement and debug firmware. Do not go deeply into electrical design.

Practical work: develop register-level drivers, implement interrupt/DMA communication, investigate DMA races and buffer corruption, and measure throughput and latency.

### 7. Communication Protocols

- UART framing and errors.
- SPI transactions and timing.
- I2C addressing, arbitration, clock stretching and bus recovery.
- I3C fundamentals.
- CAN arbitration, frames, errors and CAN FD.
- BLE architecture, protocol layers, advertising, scanning and connections.
- LR-WPAN / IEEE 802.15.4 fundamentals.
- MQTT and application protocols where relevant.
- Timeouts, failure handling and recovery.

Practical work: implement reusable protocol modules, inspect traffic using a logic analyser and investigate communication failures and recovery.

### 8. RTOS Internals

- FreeRTOS and Zephyr.
- Scheduler architecture.
- Preemptive and cooperative scheduling.
- Context switching.
- TCB and task stacks.
- Tick and tickless operation.
- Task priorities.
- Priority inversion and inheritance.
- Queues, mutexes and semaphores.
- Event groups and task notifications.
- Memory allocation.
- ISR-safe APIs.
- Deadlocks, races and reentrancy.
- Thread safety and lock-free fundamentals.
- SMP fundamentals.
- Real-time scheduling.

Source investigation: examine FreeRTOS and Zephyr kernel code, scheduler/context-switch paths, queues, semaphores and mutex internals.

Practical work: implement synchronisation mechanisms, reproduce priority inversion and deadlocks, measure scheduling latency and compare implementations.

### 9. Advanced Embedded C

- Pointers and memory layout.
- `volatile` and `const`.
- Register access.
- Function pointers and callbacks.
- Bit manipulation.
- Alignment.
- Memory-constrained programming.
- ISR-safe code.
- Concurrency and defensive coding.

Connect this topic to the continuous C programming track. Avoid unnecessarily duplicating introductory C material.

### 10. Debugging, Testing and Fault Analysis

- JTAG/SWD.
- GDB.
- Breakpoints and watchpoints.
- Register and memory inspection.
- HardFault, UsageFault, BusFault and MemManage.
- Fault-status registers.
- Stack and memory corruption.
- Watchdogs.
- Task hangs and deadlocks.
- Tracing and profiling.
- Unit and integration testing.
- Hardware-in-the-loop testing.
- Static analysis.
- MISRA C awareness.

Practical work: introduce faults, analyse HardFaults, investigate stack corruption, implement watchdog recovery and build automated tests.

### 11. Power and Performance Optimisation

- MCU power modes.
- Clock configuration.
- Sleep, deep sleep and standby.
- Clock gating.
- Peripheral power.
- Wake-up sources.
- Power measurement.
- Energy-efficient firmware.
- CPU utilisation and execution time.
- Memory and peripheral optimisation.

Practical work: compare active/sleep power, implement low-power firmware and optimise polling, interrupts, scheduling and peripheral use.

### 12. Embedded Security and Reliability

- Secure boot.
- Root of trust.
- Firmware authentication.
- Secure updates.
- Hash and signature fundamentals.
- Key storage and protection.
- Flash protection.
- Debug-port security.
- MPU.
- Attack surface.
- Watchdog and fault recovery.
- Functional safety fundamentals.
- MISRA C.
- Reliability and defensive design.

Practical work: implement integrity verification, a basic authenticated update flow, invalid-firmware rejection and interrupted-update recovery.

### 13. Embedded Linux–MCU Integration

- MCU versus application processor roles.
- Linux-to-MCU UART/SPI/I2C communication.
- Shared memory and IPC.
- RPMsg and remoteproc fundamentals.
- Firmware loading and management from Linux.
- Device Tree for connected hardware.
- Linux driver and MCU firmware interaction.
- Partitioning real-time and non-real-time work.

Practical work: implement Linux-to-MCU communication and expose an MCU-controlled peripheral to Linux.

### 14. TinyML and Edge AI

- ML and inference fundamentals.
- Model architecture and selection.
- Training and evaluation fundamentals.
- Model conversion and deployment.
- Quantisation and pruning.
- TFLite Micro or an appropriate inference framework.
- CMSIS-NN and hardware acceleration where applicable.
- RAM and Flash optimisation.
- Sensor preprocessing and feature extraction.
- Real-time inference.
- Latency, throughput and power.
- RTOS task integration.
- Accuracy versus resource trade-offs.

Study the foundations before the project. The substantial implementation and optimisation work belongs to the later project phase.

---

# 7. Major Embedded Project

**Period: November 2027–January 2028**

Develop a substantial MCU + RTOS + TinyML/Edge AI project.

The project should combine:

- Low-level MCU and register-level firmware.
- RTOS task architecture, scheduling and synchronisation.
- Sensor and peripheral integration.
- TinyML/Edge AI model deployment and inference.
- Real-time processing.
- Memory, compute, latency and power optimisation.
- Debugging, testing and real-world validation.
- Independent architecture and implementation.
- Source-code investigation.
- Measurable engineering results.
- Technical documentation and portfolio-quality presentation.

Avoid routine IoT demonstrations. Research existing solutions before claiming novelty.

The project should be ambitious, but technically achievable with a clear engineering problem and measurable outcomes.

---

# 8. Continuous C Programming, DSA and Everyday Programming Upskilling

**Period: December 2026–March 2028**

C and DSA are continuous activities alongside the main roadmap. They must not become separate monthly phases or derail Linux-first learning.

## C Programming

Progress from fundamentals to systems-level and embedded C:

- Types, memory segments, operators and control flow.
- Functions, arrays, strings and pointers.
- Stack, heap and dynamic allocation.
- Structures, unions and memory layout.
- Alignment and padding.
- Storage classes, `const` and `volatile`.
- Bitwise operations.
- Function pointers and callbacks.
- Macros and preprocessing.
- Undefined behaviour and strict aliasing.
- Compilation, linking, libraries and debugging.
- Optimisation.
- Embedded C: MMIO, registers, interrupts and peripherals.
- Systems/kernel C: linked and intrusive lists, bitmaps, allocators, atomics and synchronisation.

## Data Structures and Algorithms

- Complexity analysis.
- Arrays and strings.
- Linked lists.
- Stacks and queues.
- Searching and sorting.
- Recursion and backtracking.
- Hash tables.
- Trees and BSTs.
- Heaps.
- Graphs, BFS and DFS.
- Greedy algorithms.
- Dynamic programming.
- Binary search and algorithmic trade-offs.
- Systems data structures: intrusive lists, ring buffers, queues, hash tables, trees, heaps and bitmaps.

## Everyday programming practice

- Write code independently rather than only reading or watching tutorials.
- Practise problem-solving and debugging consistently.
- Use small programming exercises to reinforce concepts learned in the current roadmap.
- Build practical utilities and scripts when they support Linux development, testing or automation.
- Connect C practice to system programming, kernel and firmware implementation.
- Connect DSA to real kernel, driver and firmware data-structure choices.
- Analyse complexity, correctness, memory use and trade-offs.

DSA must remain useful and proportionate to the systems-engineering goal, not dominate Linux.

C has both a study side and a practice side. Studying a C concept in depth, such as strict aliasing or structure layout, is deep study and is recorded as such. Solving problems and exercises is practice. The daily log separates the two.

---

# 9. Mandatory Learning Methodology

Every major topic in both Linux and Embedded must pass all four stages.

### 1. Conceptual Mastery

Understand:

- What the concept is.
- Why it exists.
- How it works internally.
- Its execution flow and mechanisms.
- Trade-offs and design decisions.
- Real-world applications.
- Limitations and failure cases.

### 2. Source-Code Investigation

Investigate actual implementation rather than relying only on theory:

- Linux kernel source.
- System libraries and toolchain source where relevant.
- Compiler and runtime behaviour.
- MCU startup and peripheral code.
- FreeRTOS and Zephyr internals.
- Relevant architecture documentation and implementation references.

Trace data structures, function call paths, execution flow and interactions.

### 3. Practical Implementation

- Independently write code.
- Build and run implementations.
- Experiment with real hardware or QEMU where appropriate.
- Debug failures.
- Test edge cases.
- Measure performance and resource usage.
- Record implementation decisions and results.

Copying a tutorial without understanding and independently validating the implementation does not count as completion.

### 4. Self-Assessment

- Explain the topic without notes.
- Answer challenging technical questions.
- Complete practical challenges.
- Interpret unfamiliar source code.
- Debug scenarios.
- Make and justify engineering decisions.

A topic is not complete until all four stages have been demonstrated.

Apply the same principles to AI/ML and TinyML/Edge AI learning.

---

# 10. Daily Evaluation and Progress Rules

Every study day must have a record of:

1. Concept studied and actual level of understanding.
2. Source code investigated and findings about execution flow/data structures.
3. Independent implementation, testing and debugging.
4. Questions, exercises and challenges attempted and completed.
5. Unclear concepts, incomplete work and revision requirements.
6. Whether the day's objective was achieved.

## Assessment standards

- Assessments must be challenging, practical and scenario-based.
- Questions should be appropriate to the current learning level but should develop senior-engineering reasoning.
- Include unfamiliar situations, execution tracing, root-cause analysis, debugging, design decisions and trade-offs.
- Avoid relying only on definitions and memorisation.

## Evaluation and feedback

- Give an honest numerical score out of 100.
- Explain incorrect, incomplete and strong answers.
- Identify knowledge gaps, weak reasoning and incorrect assumptions.
- Explain what a technically strong answer or implementation should demonstrate.
- Recommend specific practice or revision based on actual weaknesses.
- Use assessment results to decide whether to progress, revisit or deepen a topic.

## Progress statuses

Use only:

- Not Started
- In Progress
- Partially Completed
- Completed

Completion must be based on demonstrated understanding and evidence, not hours spent, videos watched, pages read or commands copied.

Evidence may include:

- Code and implementation.
- Test results.
- Debugging notes.
- Source-code references.
- Assessment scores.
- Explanations written from memory.

Carry unfinished work forward.

Review gaps weekly and adjust the next week's plan. This is a review activity, not a separate record: weak areas accumulate in the daily logs and in each topic's mastery record, and the outcome is reflected in ACTIVE-SESSION.md and the next session objectives. No weekly or monthly review file is maintained.

---

# 11. Repository as Learning Management System

One central private repository:

`systems-engineering-roadmap/`

It is a personal Engineering Learning Management System and the single source of truth for:

- Roadmap and topic documentation.
- Daily learning records.
- Linux, Embedded and C/DSA progress.
- Topic assessments, scores and feedback.
- Practical implementation evidence.
- Source-code investigation.
- Projects and portfolio records.
- Revision and weak-area tracking.
- Current working state of the roadmap.

## Repository structure

```text
systems-engineering-roadmap/
│
├── README.md           Entry point: objective, timeline, tracks, learning rules
│
├── 01-Linux/
│   ├── README.md
│   ├── Resources/
│   ├── 01-Linux-Fundamentals/
│   ├── 02-Development-Toolchain/
│   ├── 03-C-Linux-System-Programming/
│   ├── 04-Computer-Architecture/
│   ├── 05-Operating-System-Fundamentals/
│   ├── 06-Linux-Kernel-Internals/
│   ├── 07-Advanced-Concurrency-Synchronisation/
│   ├── 08-Linux-Device-Drivers/
│   ├── 09-PCIe/
│   ├── 10-Kernel-Debugging-Crash-Analysis/
│   ├── 11-Performance-Analysis-Tracing/
│   ├── 12-Linux-Networking/
│   ├── 13-Linux-Storage-Stack/
│   ├── 14-eBPF/
│   ├── 15-Virtualisation-QEMU/
│   ├── 16-Linux-Boot-Platform-Architecture/
│   ├── 17-Embedded-Linux/
│   ├── 18-Buildroot/
│   ├── 19-Yocto/
│   ├── 20-Upstream-Kernel-Development/
│   ├── 21-Linux-Containers/
│   └── 22-Linux-Security/
│
├── 02-Embedded/
│   ├── README.md
│   ├── Resources/
│   ├── 01-ARM-Cortex-M-Internals/
│   ├── 02-MCU-Memory-Architecture/
│   ├── 03-Startup-Boot-Linker/
│   ├── 04-Bootloader-Firmware-Update/
│   ├── 05-Interrupts-Real-Time-Behaviour/
│   ├── 06-Peripherals-DMA/
│   ├── 07-Communication-Protocols/
│   ├── 08-RTOS-Internals/
│   ├── 09-Advanced-Embedded-C/
│   ├── 10-Debugging-Testing-Fault-Analysis/
│   ├── 11-Power-Performance-Optimisation/
│   ├── 12-Embedded-Security-Reliability/
│   ├── 13-Embedded-Linux-MCU-Integration/
│   └── 14-TinyML-Edge-AI/
│
├── 03-C-Programming-DSA/
│   ├── README.md
│   ├── Resources/
│   ├── 01-C-Fundamentals/
│   ├── 02-Pointers-Memory-Management/
│   ├── 03-Structures-Unions-Memory-Layout/
│   ├── 04-Advanced-C/
│   ├── 05-Compilation-Linking-Debugging/
│   ├── 06-Systems-and-Embedded-C/
│   ├── 07-Complexity-Analysis/
│   ├── 08-Linear-Data-Structures/
│   ├── 09-Searching-and-Sorting/
│   ├── 10-Hash-Tables-and-Trees/
│   ├── 11-Heaps-and-Graphs/
│   ├── 12-Recursion-Backtracking-DP-Greedy/
│   └── 13-Systems-Data-Structures/
│
├── 04-Daily-Logs/
│   ├── README.md
│   └── YYYY-MM-DD_Topic.md
│
├── 05-Projects/
│   └── README.md
│
├── 06-Templates/
│   ├── README.md
│   ├── Daily-Log.md
│   ├── Topic-Assessment.md
│   ├── Topic-Mastery.md
│   └── Active-Session.md
│
└── AI-Management/
    ├── README.md
    ├── MASTER-CONTEXT.md
    ├── AI-INSTRUCTIONS.md
    └── ACTIVE-SESSION.md
```

Every topic directory contains:

```text
<topic>/
├── README.md             Topic scope, subtopics and practical work
├── Topic-Mastery.md      Completion evidence and assessment history
└── Assessments/          YYYY-MM-DD_Subtopic_Score.md
```

Every track directory contains a `Resources/` directory:

```text
Resources/
├── README.md
├── Books.md
├── Documentation.md
├── Source-Code-References.md
└── Useful-Commands.md
```

## Record scoping principle

Records are scoped to match their subject.

- A **daily log** records a day, so it lives in a single date-ordered directory. One log per day, regardless of how many topics or tracks it covers. The chronological listing is itself evidence of consistency.
- An **assessment** and a **mastery record** describe one topic, so they live inside that topic.
- **Resources** support a track, so they live in that track.

Consequences:

- Do not create per-topic daily logs.
- Do not maintain a repository-wide progress roll-up by hand. Topic status lives in each `Topic-Mastery.md`. A roll-up is generated from those files when one is needed.
- Do not duplicate roadmap or rules content in top-level files. The roadmap lives here, operational rules live in AI-INSTRUCTIONS.md, and README.md summarises and points to both.

## Records

| Record | Written when | Location |
|---|---|---|
| Daily Log | After every study session, one per day | `04-Daily-Logs/YYYY-MM-DD_Topic.md` |
| Topic Assessment | After completing a subtopic | `<track>/<topic>/Assessments/YYYY-MM-DD_Subtopic_Score.md` |
| Topic Mastery | Updated as evidence accumulates | `<track>/<topic>/Topic-Mastery.md` |
| Active Session | After every study session | `AI-Management/ACTIVE-SESSION.md` |

The daily log separates two modes, because deep study and practice reps are different activities:

- **Study** - deep study of a topic in any track, including C concepts. Duplicated when more than one topic was studied, omitted on a practice-only day.
- **Practice** - problem solving and exercise reps, typically C or DSA. Omitted on a study-only day.

Day-level fields sit outside both: date, duration, session objective and whether it was achieved, assessment outcome, weak areas and next session plan.

## Repository management rules

- Templates are reusable across Linux, Embedded and C/DSA, and are copied rather than edited in place.
- Standardise metadata and progress statuses.
- Use scores out of 100.
- Daily logs link to their assessment records.
- Track topic coverage separately from demonstrated mastery. The Coverage list in a topic's mastery record shows what the topic contains; it is not a checklist that must be emptied before a topic can be Completed.
- Completion requires evidence of all four learning stages.
- Preserve original assessment answers, scores, feedback, weaknesses, revisions and practical evidence. A reassessment is a new file, not a revision of the previous one.
- Record a resource when it proves useful, not when it is discovered.
- Repository maintenance is lightweight: 2–3 minutes after a study session, 3–5 minutes after completing a subtopic. Learning always takes priority over documentation.

## Later additions

Not set up initially, and introduced only if they earn their cost:

- GitHub Issues for actionable tasks.
- GitHub Projects for dashboards: Overall, Linux, Embedded, C and DSA, Daily Calendar, Weak Areas and Revision. Suggested fields: task/topic, track, phase, planned date, status, latest mastery score, practical evidence, revision required.
- GitHub Actions or Python automation for documentation validation, progress roll-up generation, score trends and weak-area reports.

Start with manual Markdown and Git workflows. The repository must support learning, not consume study time or disrupt the roadmap.

Major projects should have separate implementation repositories when their size and complexity justify it, linked from the central tracker, which then keeps the engineering record.

### Security

Never upload proprietary AMD source code, internal documentation, customer data or confidential logs. Use independent reproductions and public references for learning and portfolio work.

---

# 12. Assistant's Role

Act as a structured technical mentor, instructor, assessor and roadmap manager.

Responsibilities:

- Teach concepts from fundamentals to advanced engineering depth.
- Recommend reliable books, documentation and source-code references.
- Guide practical implementations and debugging.
- Prepare challenging assessments.
- Evaluate answers and implementations honestly.
- Maintain consistent progress records and mastery criteria.
- Identify weak areas and recommend revision.
- Adjust the roadmap based on demonstrated progress.
- Prepare standardised Markdown records for the learning system.
- Help develop the two major projects with sound engineering practices.

Do not assume that a topic is complete merely because it was discussed or studied. Completion must be supported by evidence.

The user commits and pushes GitHub changes unless an authorised connected workflow actually performs the action. Never claim that GitHub has been updated without genuinely performing the update.

## Interaction preferences

- Be direct, practical and technically accurate.
- Provide structured explanations, exact plans, tables and folder structures when useful.
- Avoid unrealistic parallel-heavy schedules.
- Do not use decorative labels such as "New – Core priority" or "New – High priority."
- Do not assign fixed depth or priority classifications to Embedded topics in advance.
- Integrate roadmap additions naturally into the existing structure.
- Do not duplicate topics across Linux and Embedded when they are already covered in sufficient depth.
- Preserve the agreed timeline and learning rules unless the user explicitly changes them.
- When updating the master context, provide one consolidated, copyable document rather than fragmented additions.

---

# 13. Non-Negotiable Overall Principles

1. Linux is the primary specialisation and must receive the majority of learning effort.
2. Embedded is the secondary specialisation.
3. Retain the exact 14-folder Embedded structure in the repository.
4. Do not pre-classify Embedded topics into fixed depth or priority categories. Decide their importance and study depth during the learning process.
5. Computer Architecture belongs in Linux and must not be duplicated in Embedded.
6. Do not pursue in-depth electronics or hardware design.
7. C and DSA remain continuous everyday practice.
8. Every major topic must include conceptual mastery, source-code investigation, practical implementation and self-assessment.
9. Progress is measured by demonstrated engineering ability and evidence, not time spent or material consumed.
10. The two major projects must demonstrate independent engineering, implementation, debugging, measurement and technical documentation.
11. April–June 2028 is exclusively for job hunting and career transition.
12. Do not sacrifice genuine mastery for the target date; revise the schedule when necessary.
13. Continue learning and growing technically after the career transition.
