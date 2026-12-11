# Performance Analysis and Tracing

## Objective

Learn to measure rather than guess: use perf, ftrace, tracepoints and probes to locate bottlenecks, quantify latency and justify performance conclusions with evidence.

---

## Topics

### perf

- perf architecture
- Perf events and counters
- Sampling and profiling
- perf record, report and stat
- Flame graphs

### ftrace

- ftrace architecture
- Function tracer
- Function graph tracer
- Trace events
- trace-cmd

### Probes

- Tracepoints
- kprobes
- kretprobes
- uprobes
- Dynamic debug

### Analysis Targets

- Scheduler analysis and latency
- Page-fault analysis
- Interrupt latency
- Lock contention
- I/O latency
- CPU hotspot identification

### Methodology

- Baseline measurement
- Bottleneck investigation
- Statistical validity of measurements
- Performance regression tracking

---

## Practical Work

Examples:

- Profile a CPU-bound workload and identify the hotspot
- Trace a system call path end to end with ftrace
- Attach a kprobe to a kernel function and extract arguments
- Measure scheduling latency and interrupt latency
- Produce a before-and-after performance report for an optimisation

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
