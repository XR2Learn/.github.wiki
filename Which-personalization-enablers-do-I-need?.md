# Which personalization enablers do I need?

Target audience: educators, XR designers, researchers, project managers, and non-technical partners.

---

## Overview

This guide helps you understand which **Personalization Enablers** you need depending on your goal.

You do **not** need technical knowledge to use this guide.  
Simply choose the description that best matches what you want to achieve.

---

## What do you want to do?

---

<details>
<summary> I want to train my own emotion recognition models</summary>

### You need:

- ✅ **Training Tools**
- ✅ *(Recommended)* Command Line Interface (CLI) for automation

### You do NOT need:

- Inference Tools (unless you want real-time predictions)
- Personalization Tool
- Unity Integration

### When to choose this:

- You have your own dataset (audio, bio-signals, body tracking)
- You want to develop or fine-tune models
- You are conducting research experiments

Next step:  
- See [Personalization Enablers: Training Tools](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Training-Tools)
</details>

---

<details>
<summary>I already have trained models and want to predict emotions in real time</summary>

### You need:

- ✅ **Inference Tools**

### Optional:

- Personalization Dashboard (to visualize outputs)

### You do NOT need:

- Training Tools (if models are already trained)
- Unity Integration (unless connecting to XR)

### When to choose this:

- You want real-time emotion prediction
- You want to test multimodal fusion
- You want to evaluate model outputs

Next step:  
- See [Personalization Enablers: Inference Tools](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Inference-Tools)

</details>

---

<details>
<summary>I want my XR / VR application to adapt in real time</summary>

### You need:

- ✅ **Inference Tools**
- ✅ **Personalization Tool**
- ✅ Unity Integration Template

### Optional:

- Personalization Dashboard (for debugging and monitoring)

### You may also need:

- Training Tools (if you do not already have trained models)

### When to choose this:

- You want dynamic difficulty adaptation
- You want emotion-aware learning experiences
- You want a fully integrated personalization pipeline

Next step:  
- See [Personalization Tool](https://github.com/XR2Learn/.github/wiki/Personalization-Tool)
- See [Unity App Personalization Integration Template](https://github.com/XR2Learn/.github/wiki/Personalization-Integration-Template)

</details>

---

<details>
<summary>I want to test personalization logic without connecting to a VR app</summary>

### You need:

- ✅ Personalization Dashboard (Version 1 or Version 2)

### You do NOT need:

- Unity Integration
- Full XR setup

### When to choose this:

- You want to experiment safely
- You want to test heuristics
- You want a controlled environment

Next step:  
- See [Personalization Dashboard: Training Tools](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Dashboard)

</details>

---

<details>
<summary>I want to test integration between components (without full XR integration)</summary>

### You need:

- ✅ Inference Tools
- ✅ Personalization Tool
- ✅ Personalization Dashboard (Version 2)

### When to choose this:

- You want to validate internal communication
- You want to test emotion classification and fusion
- You want partial integration testing

Next step:  
- See [Personalization Enablers: Inference Tools](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Inference-Tools)
- See [Personalization Tool](https://github.com/XR2Learn/.github/wiki/Personalization-Tool)
- See [Personalization Dashboard: Training Tools](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Dashboard)

</details>

---

<details>
<summary>I want to develop a new enabler</summary>

### You need:

- ✅ Personalization Components Template

### When to choose this:

- You want to add a new model
- You want to create a new processing module
- You want architectural consistency with XR2Learn

Next step:  
- See [Personalization Components Template: Training Tools](https://github.com/XR2Learn/.github/wiki/Personalization-Components-Template)

</details>

---

## Quick reference table

| Goal | Training | Inference | Personalization | Dashboard | Unity Integration |
|------|----------|-----------|-----------------|-----------|-------------------|
| Train new models | ✅ | ❌ | ❌ | ❌ | ❌ |
| Real-time prediction | ❌ | ✅ | ❌ | Optional | ❌ |
| Full XR personalization | Optional | ✅ | ✅ | Optional | ✅ |
| Debug personalization logic | ❌ | Optional | Optional | ✅ | ❌ |
| Develop new enabler | ❌ | ❌ | ❌ | ❌ | ❌ (use Template) |

---

## How the system fits together (Conceptual view)

User Data  
↓  
Inference Tools  
↓  
Personalization Tool  
↓  
XR / VR Application  

The Dashboard can observe or simulate parts of this pipeline.

---

## Not sure where to start?

If you are unsure:

- Start with the [Personalization Dashboard: Training Tools](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Dashboard) to explore the system.
- If you want real-time adaptation → you need [Inference](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Inference-Tools) + [Personalization](https://github.com/XR2Learn/.github/wiki/Personalization-Tool).
- If you want to build models → start with [Training Tools](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Training-Tools).

---

## See also
- [Command Line Interface (CLI)](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Command-Line-Interface-(CLI))

---

← Back to [Personalization Enablers Overview](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Overview)