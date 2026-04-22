# Personalization Enablers – Overview

> **Target audience**: technical and non-technical users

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
Used to train and fine-tune emotion recognition models from audio, bio-signals, or body tracking data.

### Inference Tools
Use trained models to perform real-time emotion prediction and multimodal fusion.

### Personalization Tool
Transforms emotion predictions and contextual information into adaptive decisions for XR applications.

### Personalization Dashboard
Web-based interface to visualize communication between components and support debugging and testing.

### Command Line Interface (CLI)
Provides unified commands to orchestrate training, inference, and integration workflows.

### Templates
- **Components Template** – Scaffold for creating new enablers  
- **Integration Template** – Scaffold for integrating enablers with XR applications  

---

## How the system fits together

User Data  
↓  
Inference Tools  
↓  
Personalization Tool  
↓  
XR / VR Application  

Training Tools are used beforehand to produce the models consumed by Inference Tools.

The Dashboard can observe or simulate parts of this pipeline for testing and validation.

---

## Who should use what?

- Non-technical users → Start with the [Personalization Enablers User Guide](https://github.com/XR2Learn/.github/wiki/Which-personalization-enablers-do-I-need%3F)
- Researchers → Training + Inference Tools
- Developers → Full pipeline + Templates

---