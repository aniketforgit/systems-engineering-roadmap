# C and Linux System Programming

## Objective

Develop practical command of the Linux system-call interface, process and thread management, IPC and concurrency from user space, forming the foundation for kernel and driver work.

---

## Topics

### System Call Interface

- User space and kernel boundary
- System call mechanism
- errno and error handling
- libc wrappers versus raw syscalls

### File I/O

- File descriptors
- open, read, write, close
- Offsets and seeking
- Blocking and non-blocking I/O
- Buffered versus unbuffered I/O
- File descriptor duplication and redirection

### Processes

- Process creation with fork()
- Program execution with exec()
- wait() and process termination
- Process hierarchy and orphans
- Zombie processes
- Process credentials

### Signals

- Signal delivery and disposition
- Signal handlers
- Signal masks and blocking
- Async-signal-safe functions
- Reentrancy

### Threads

- POSIX threads
- Thread creation and joining
- Thread-local storage
- Thread cancellation

### IPC

- Pipes and FIFOs
- Message queues
- Shared memory
- mmap() and memory mapping
- Semaphores
- Unix domain sockets

### Concurrency and Synchronisation

- Mutexes
- Condition variables
- Semaphores
- Race conditions and critical sections
- Deadlock in user space

### Networking Basics

- Socket API
- TCP and UDP client/server structure
- Address resolution

---

## Practical Work

Examples:

- Implement a shell-like program using fork, exec and wait
- Build a pipe-based and shared-memory-based IPC exercise
- Write a multi-threaded program with mutexes and condition variables
- Reproduce and fix a race condition
- Implement a basic TCP client and server
- Trace a program's system calls with strace

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
