# Yocto

## Objective

Understand the Yocto architecture, metadata model and build process in depth, and be able to create custom layers, images and kernel configurations for a real target.

---

## Topics

### Architecture

- Poky
- BitBake execution model
- Tasks and task dependencies
- Shared state cache
- Build directory structure

### Metadata

- Recipes: .bb and .bbappend
- Classes and inheritance
- Variables and overrides
- Metadata layers
- Layer priorities
- local.conf and bblayers.conf

### Configuration

- Machine configuration
- Distribution configuration
- Image recipes
- Package groups
- Package management backends

### Kernel and BSP

- Kernel recipes
- Kernel configuration fragments
- Kernel patches
- BSP layers
- Device Tree in Yocto

### Development Workflow

- SDK generation
- devtool workflow
- Cross-compilation with the SDK
- Build debugging
- Build performance and sstate reuse

---

## Practical Work

Examples:

- Build a custom Yocto image for Raspberry Pi 4/5
- Create a custom layer, distribution and image recipe
- Modify kernel configuration using a fragment and verify it on the target
- Write a recipe for your own application and integrate it
- Generate and use an SDK to cross-compile outside the build system

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
