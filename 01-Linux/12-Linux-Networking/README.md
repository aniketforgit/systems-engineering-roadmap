# Linux Networking

## Objective

Understand networking from the socket API down to the kernel packet path, including sk_buff handling, NAPI and the RX/TX paths, plus practical server implementation and diagnosis.

---

## Topics

### Protocol Fundamentals

- OSI and TCP/IP models
- IP addressing and routing
- TCP connection lifecycle
- TCP flow and congestion control
- UDP
- ICMP

### Socket Programming

- Socket API
- TCP server and client implementation
- UDP communication
- Unix domain sockets
- select, poll and epoll
- Non-blocking and event-driven servers

### Kernel Networking

- sk_buff structure and lifetime
- net_device
- RX path
- TX path
- NAPI
- SoftIRQ in networking
- Netfilter hooks
- Queueing disciplines

### Network Configuration and Namespaces

- Interface configuration
- Routing tables
- Network namespaces
- Virtual interfaces and bridges

### Diagnosis

- Packet capture
- tcpdump and Wireshark
- ss and netstat
- Network monitoring
- Throughput and latency measurement

---

## Practical Work

Examples:

- Implement a TCP server and client
- Implement an epoll-based concurrent server and measure its scaling
- Build an isolated topology using network namespaces and virtual interfaces
- Capture and analyse a TCP handshake and teardown
- Trace a packet through the kernel RX path in source

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
