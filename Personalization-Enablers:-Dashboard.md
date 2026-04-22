> **Target Audience**: software developers

---

## Overview

The Personalization Dashboard is a web-based graphical interface that allows users to visualize the communication between the Personalization Enablers and a VR application. It displays outputs produced by the Inference Tools and the Personalization Tool and provides insight into how these components interact at runtime.

Although the Personalization Dashboard was not included in the initial system plan, it has become a valuable development and debugging resource. In addition to visualization, the dashboard can simulate parts of the system that are not yet integrated, enabling developers to test and validate personalization logic and inter-component communication in isolation.

## Purpose and Role in the XR2Learn Pipeline

The Personalization Dashboard serves as a monitoring and debugging layer within the XR2Learn personalization pipeline. It allows developers to:
- Observe messages exchanged between enablers and XR applications
- Inspect personalization decisions and emotion inference outputs
- Validate integration without requiring a fully connected VR application

Depending on the version used, the dashboard can either simulate or directly connect to other system components.

## Dashboard Versions

Over time, three versions of the Personalization Dashboard have been developed, each supporting a different stage of system integration.

### Version 1 (v1) – Simulated Inference and VR Outputs

In the first version, both the Inference Tools and the VR (Unity) application outputs are simulated. This version focuses on visualizing the output of the Personalization Tool and testing its personalization heuristics.

Version 1 enables developers to experiment with and validate personalization logic in a controlled and modular setup, without requiring additional integration with inference components or a VR application.

### Version 2 (v2) – Real Inference and Personalization Outputs

In Version 2, the Personalization Dashboard displays real outputs from the Personalization Tool and the Inference Tools, while the VR application outputs remain simulated.

This version demonstrates the integration of internal Personalization Enablers components, including:
- Inference preprocessing
- Emotion classification
- Multimodal fusion

Using Version 2 allows developers to test and experiment with inter-enabler communication and data flow without integrating a Unity-based VR application.

### Version 3 (v3) – Full System Visualization

In Version 3, no components are simulated. The Personalization Dashboard acts purely as a graphical display for messages exchanged between the Inference Tools, the Personalization Tool, and a VR application.

This version supports testing and visualizing a fully integrated personalization pipeline and provides insight into real-time communication between all system components, including Unity-based VR applications.

## Visualization

The figure below displays screenshots of the Personalization Dashboard, illustrating its three versions and their respective roles in the personalization pipeline.

<img src="https://github.com/XR2Learn/.github/blob/main/assets/Dashboard_v1.png"
     alt="Graphical interface of the Personalization Dashboard showing the initial supported version"
     width="70%">
<p><em>Figure – Personalization Dashboard (Version 1).</em></p>

<img src="https://github.com/XR2Learn/.github/blob/main/assets/Dashboard_v2.png"
     alt="Graphical interface of the Personalization Dashboard showing the second supported version"
     width="70%">
<p><em>Figure – Personalization Dashboard (Version 2).</em></p>

<img src="https://github.com/XR2Learn/.github/blob/main/assets/Dashboard_v3.png"
     alt="Graphical interface of the Personalization Dashboard showing the final supported version"
     width="70%">
<p><em>Figure – Personalization Dashboard (Version 3).</em></p>

## Benefits for Developers

The Personalization Dashboard enables developers to:
- Debug and validate personalization logic
- Inspect message-based communication between components
- Incrementally test system integration
- Reduce dependency on VR application availability during development

By supporting multiple integration stages, the dashboard facilitates a progressive and modular development workflow for XR personalization systems.

## See also

- [Personalization Enablers: Training Tools](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Training-Tools)
- [Personalization Enablers: Inference Tools](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Inference-Tools)
- [Personalization Tool](https://github.com/XR2Learn/.github/wiki/Personalization-Tool)
- [Command Line Interface (CLI)](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Command-Line-Interface-(CLI))

## Relevant GitHub repository
[XR2Learn Personalization Enablers - Personalization Dashboard](https://github.com/XR2Learn/Personalization-Tool)

---

← [Back to Personalization Enablers Overview](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers)