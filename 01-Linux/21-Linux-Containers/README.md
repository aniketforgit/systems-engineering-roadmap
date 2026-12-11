# Linux Containers

## Objective

Understand containers as a composition of kernel mechanisms rather than as a product, and be able to build isolation primitives directly from namespaces and cgroups.

---

## Topics

### Namespaces

- Namespace concept
- PID namespace
- Mount namespace
- Network namespace
- UTS, IPC and user namespaces
- Namespace lifecycle and APIs

### cgroups

- cgroup v1 and v2
- Controllers
- CPU, memory and I/O limits
- cgroup hierarchy and delegation
- Resource accounting

### Security Mechanisms

- Capabilities
- seccomp filters
- Mount and filesystem isolation
- Rootless containers

### Container Platforms

- Docker fundamentals
- Container images and layers
- OCI runtime and image specifications
- runc and containerd overview

---

## Practical Work

Examples:

- Create an isolated environment manually with unshare and chroot
- Write a minimal container runtime in C using clone and namespaces
- Apply cgroup limits and demonstrate enforcement
- Apply a seccomp filter and observe blocked syscalls
- Compare a hand-built container with a Docker container

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
