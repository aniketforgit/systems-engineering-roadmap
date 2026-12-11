# PCIe

## Objective

Understand PCIe architecture, enumeration and driver interaction well enough to develop and debug PCIe device drivers and investigate the kernel PCI subsystem from source.

---

## Topics

### Architecture

- PCIe topology and hierarchy
- Root complex, switches and endpoints
- Link training and lanes
- Transaction layer, data link layer and physical layer
- TLP structure

### Configuration and Enumeration

- Configuration space
- Capabilities and extended capabilities
- Bus enumeration
- Device identification
- BARs and address mapping
- Resource assignment

### Interrupts

- Legacy interrupts
- MSI
- MSI-X
- Interrupt vector allocation

### Data Movement

- DMA over PCIe
- Bus mastering
- IOMMU interaction
- Address translation and DMA API usage

### Power and Error Handling

- PCIe power management states
- ASPM
- AER and error reporting
- Link recovery

### Driver Interaction

- PCI driver registration
- probe and remove for PCI devices
- Resource mapping in PCI drivers
- Source investigation in drivers/pci/

---

## Practical Work

Examples:

- Explore host topology with lspci and lspci -vv
- Decode configuration space and BAR assignments by hand
- Trace the kernel PCI enumeration path in source
- Write a PCI driver skeleton with BAR mapping and MSI-X setup
- Investigate a PCIe device's interrupt and DMA configuration

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
