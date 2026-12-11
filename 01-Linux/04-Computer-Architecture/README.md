# Computer Architecture

## Objective

Understand how CPUs execute instructions, how memory is addressed and cached, and how hardware behaviour explains performance and concurrency effects observed in kernel and driver code.

---

## Topics

### CPU Execution

- CPU execution model
- Registers and register files
- Instruction cycle
- Instruction set fundamentals
- Privilege levels in hardware

### Caches

- Cache hierarchy: L1, L2 and L3
- Cache lines and associativity
- Cache hits, misses and replacement
- Write-back and write-through
- Cache coherence protocols
- False sharing

### Memory Management Hardware

- MMU
- TLB
- Virtual-to-physical address translation
- Page-table walks
- Page sizes and huge pages

### Memory Ordering

- Program order versus execution order
- Memory models
- Store buffers
- Memory barriers at hardware level

### Pipelines and Parallelism

- CPU pipelines
- Hazards and stalls
- Branch prediction
- Speculative execution
- Out-of-order execution
- Multicore execution
- Shared-memory behaviour

---

## Practical Work

Examples:

- Measure cache-line effects and false sharing experimentally
- Measure TLB miss cost with varying access patterns
- Observe branch misprediction cost with a microbenchmark
- Inspect cache and CPU topology on the host system
- Correlate perf counters with architectural behaviour

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
