# TinyML and Edge AI

## Objective

Learn the foundations required to deploy and optimise machine-learning inference on constrained MCUs, ahead of the major MCU + RTOS + TinyML project.

---

## Topics

### ML Foundations

- Machine learning fundamentals
- Inference versus training
- Model architectures suitable for MCUs
- Training and evaluation fundamentals
- Datasets and validation

### Model Optimisation

- Model conversion
- Quantisation
- Pruning
- Operator support and fallbacks
- Accuracy versus resource trade-offs

### Inference Runtimes

- TFLite Micro
- Alternative inference frameworks
- Operator kernels
- CMSIS-NN
- Hardware acceleration where applicable

### Deployment Constraints

- RAM and Flash budgeting
- Tensor arena sizing
- Real-time inference
- Latency and throughput measurement
- Power cost of inference

### System Integration

- Sensor data acquisition
- Preprocessing and feature extraction
- Buffering and windowing
- RTOS task integration
- Result handling and actuation

---

## Practical Work

Examples:

- Train a small model and convert it for MCU deployment
- Run inference on target and measure latency, RAM and Flash cost
- Quantise a model and quantify the accuracy and resource trade-off
- Build a sensor preprocessing and feature-extraction pipeline
- Integrate inference as an RTOS task and verify real-time behaviour

---

## Completion Criteria

Completion requires evidence of:

1. Conceptual Mastery
2. Source-Code Investigation (where applicable)
3. Practical Implementation
4. Self-Assessment

See Topic-Mastery.md for completion tracking.
