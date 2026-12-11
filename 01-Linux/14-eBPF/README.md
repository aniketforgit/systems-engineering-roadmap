# eBPF

## Objective

Use eBPF as a first-class observability and tracing tool, understanding the execution model, verifier constraints and maps well enough to write and debug custom programs.

---

## Topics

### Architecture

- eBPF execution model
- eBPF instruction set and JIT
- Program types
- Attach points
- Helper functions
- The verifier and its constraints

### Data and Communication

- Map types
- Per-CPU maps
- Ring buffers and perf buffers
- User-space and kernel communication

### Tracing Attachments

- Tracepoints
- kprobes and kretprobes
- uprobes
- Perf event integration
- BTF and CO-RE

### Tooling

- bpftrace
- libbpf
- BCC
- bpftool

### Applications

- System-call tracing
- Process and scheduler observability
- Latency analysis
- Resource usage analysis
- Networking and security use cases

---

## Practical Work

Examples:

- Write bpftrace one-liners for syscall and latency analysis
- Write a libbpf program with a map and ring buffer output
- Trace a kernel function's arguments and return values
- Build a small custom observability tool for a real question
- Investigate and resolve a verifier rejection

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
