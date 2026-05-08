# Personalization Enablers – Overview

> **Target audience**: Non-technical users, Researchers, Developers

---

## Overview

The **XR2Learn Personalization Enablers** provide a modular framework for building adaptive and emotion-aware XR learning experiences.

The ecosystem supports the full personalization pipeline:

1. Training emotion recognition models  
2. Performing real-time multimodal inference  
3. Adapting XR scenarios dynamically  
4. Visualizing and debugging system behavior  

The enablers are designed to be modular, interoperable, and scalable. Each component can operate independently or as part of a fully integrated personalization system.

---

## Conceptual architecture

<img width="797" height="473" alt="PersonalizationHighLevelOverview" src="https://github.com/user-attachments/assets/1e10f1f7-ffc4-4330-ba4d-389cd24ebbdf" />

*Figure – High-level architecture of the XR2Learn Personalization Enablers ecosystem.*

---

## Core components

### Training Tools
Used to train and fine-tune emotion recognition models from audio, bio-signals, or body-tracking data.

| Resource | Link |
|---|---|
| Repository | [XR2Learn-Training](https://github.com/um-xr2learn-enablers/XR2Learn-Training) |
| Documentation | [Training Tools Wiki](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Training-Tools) |

### Inference Tools

Use trained models to perform real-time emotion prediction and multimodal fusion.

| Resource | Link |
|---|---|
| Repository | [XR2Learn-Inference](https://github.com/XR2Learn/Personalization-Enablers-Inference-Tools) |
| Documentation | [Inference Tools Wiki](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Inference-Tools) |

### Personalization Tool

Transform emotion predictions and contextual information into adaptive decisions for XR applications.

| Resource | Link |
|---|---|
| Repository | [XR2Learn-Personalization-Tool](https://github.com/XR2Learn/Personalization-Tool) |
| Documentation | [Personalization Tool Wiki](https://github.com/XR2Learn/.github/wiki/Personalization-Tool) |

### Personalization Dashboard

Visualize communication between components and support debugging and testing workflows.

| Resource | Link |
|---|---|
| Repository | [XR2Learn-Dashboard](https://github.com/XR2Learn/Personalization-Dashboard) |
| Documentation | [Dashboard Wiki](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Dashboard) |

### Command Line Interface (CLI)

Provide unified commands to orchestrate training, inference, and integration workflows.

| Resource | Link |
|---|---|
| Repository | [XR2Learn-CLI](https://github.com/XR2Learn/Personalization-Enablers-CLI) |
| Documentation | [CLI Wiki](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Command-Line-Interface-(CLI)) |

### Templates

#### Components Template

Scaffold for creating new personalization enablers aligned with the XR2Learn architecture.

| Resource | Link |
|---|---|
| Repository | [Personalization Components Template](https://github.com/XR2Learn/Personalization-Components-Template) |
| Documentation | [Components Template Wiki](https://github.com/XR2Learn/.github/wiki/Personalization-Components-Template) |

#### Integration Template

Scaffold for integrating XR applications with the Personalization Enablers ecosystem.

| Resource | Link |
|---|---|
| Repository | [Personalization Integration Template](https://github.com/XR2Learn/Personalization-Integration-Template) |
| Documentation | [Integration Template Wiki](https://github.com/XR2Learn/.github/wiki/Personalization-Integration-Template) |
---

## How the system fits together
The XR2Learn Personalization Enablers are organized as a modular pipeline that supports the full lifecycle of adaptive XR experiences, from model training to real-time personalization.

### Offline Phase – Model Training

Before deployment, the **Training Tools** are used to preprocess datasets and train emotion recognition models using one or more modalities, such as:
- Speech/audio
- Bio-measurements
- Body tracking

These trained models are then exported and consumed by the runtime inference pipeline.

### Runtime Phase – Real-Time Inference and Adaptation

During runtime, user data generated while interacting with an XR application is processed by the **Inference Tools**.

The inference pipeline may include:
1. Modality-specific preprocessing  
2. Feature extraction  
3. Multimodal synchronization  
4. Multimodal fusion  
5. Emotion classification  

The output of this pipeline is a prediction of the user’s affective or engagement state.

This prediction is passed to the **Personalization Tool**, which combines:
- Emotion predictions
- User level
- Activity difficulty

to generate adaptive decisions for the XR application.

### XR Integration

The XR/VR application communicates with the Personalization Enablers using asynchronous messaging (Redis Pub/Sub).

This enables real-time bidirectional communication between:
- XR applications
- Inference components
- Personalization logic

without tightly coupling the different modules.

### Visualization and Debugging

The **Personalization Dashboard** can observe, visualize, or simulate parts of the pipeline depending on the selected version.

This supports:
- Debugging
- Integration testing
- Visualization of inference outputs
- Validation of personalization decisions

without requiring full XR integration.

### Conceptual Pipeline
User Data  
↓  
Inference Tools  
↓  
Personalization Tool  
↓  
XR / VR Application  

---

## Who should use what?

- Non-technical users → Start with the [Personalization Enablers User Guide](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Getting-Started)
- Researchers → [Training Tools](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Training-Tools) + [Inference Tools](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Inference-Tools)
- Developers → [Personalization Enablers Overview](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers), [Components Template](https://github.com/XR2Learn/.github/wiki/Personalization-Components-Template), and [Integration Template](https://github.com/XR2Learn/.github/wiki/Personalization-Integration-Template)

---