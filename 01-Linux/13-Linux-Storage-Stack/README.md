# Linux Storage Stack

## Objective

Understand how I/O travels from the filesystem through the block layer to the device, and how storage drivers, queues and schedulers determine performance.

---

## Topics

### Block Layer

- Block layer architecture
- bio structure
- Request construction and merging
- Request queues
- blk-mq and multi-queue architecture
- Plugging

### I/O Scheduling

- I/O scheduler role
- mq-deadline, BFQ and Kyber
- Scheduler selection and tuning
- Latency versus throughput trade-offs

### Devices and Drivers

- Block device drivers
- SCSI layer overview
- NVMe architecture
- NVMe queues and commands
- SSD fundamentals and wear behaviour
- Source investigation in block/ and drivers/nvme/

### Filesystem Interaction

- Page cache and writeback
- Buffered versus direct I/O
- fsync and durability
- Filesystem to block layer path

---

## Practical Work

Examples:

- Write a minimal block device driver
- Trace an I/O request from write() to device submission
- Compare I/O schedulers under a controlled workload
- Measure buffered versus direct I/O latency and throughput
- Inspect NVMe queue structure and device characteristics

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
