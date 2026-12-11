# Linux Security

## Objective

Understand the kernel security model and the attack surface exposed by drivers and system interfaces, and apply defensive practice to your own kernel code.

---

## Topics

### Privilege Model

- Users, groups and setuid
- Capabilities
- Privilege separation
- Credential management in the kernel

### Kernel Security Frameworks

- Linux Security Modules
- SELinux
- AppArmor
- seccomp
- Integrity measurement overview

### Boot and Platform Security

- Secure Boot
- Module signing
- Lockdown mode
- Trusted boot concepts

### Attack Surface

- System call attack surface
- ioctl interfaces
- Copy to and from user space
- Input validation in kernel code
- Information leaks
- Common kernel vulnerability classes

### Driver Security

- Driver attack surface
- Validating device and user input
- Safe resource handling
- Hardening techniques
- Fuzzing kernel interfaces

---

## Practical Work

Examples:

- Audit one of your own drivers for input validation and leak issues
- Apply capabilities and seccomp to restrict a program and verify the effect
- Write and enforce a basic AppArmor or SELinux policy
- Sign a kernel module and test enforcement
- Fuzz an ioctl interface and triage the results

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
