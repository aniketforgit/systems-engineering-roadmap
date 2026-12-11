# Buildroot

## Objective

Understand Buildroot's architecture and build process well enough to produce customised, reproducible embedded Linux images rather than only running its commands.

---

## Topics

### Architecture

- Buildroot design and philosophy
- Build process stages
- Directory structure
- Output tree layout
- Buildroot versus Yocto trade-offs

### Configuration

- menuconfig and defconfigs
- Target architecture and toolchain options
- External toolchains
- Reproducible configuration management

### Packages

- Package infrastructure
- Writing a custom package
- Package dependencies
- Patching packages
- Out-of-tree packages

### Images

- Root filesystem generation
- Filesystem image formats
- Kernel integration
- Bootloader integration
- Post-build and post-image scripts
- Image customisation

---

## Practical Work

Examples:

- Build a bootable image for a target board or QEMU
- Add a custom package containing your own application
- Modify kernel configuration through Buildroot
- Customise the root filesystem with overlays and post-build scripts
- Document a reproducible build procedure

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
