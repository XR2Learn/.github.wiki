# Personalization Enablers: Inference Tools

> **Target Audience**: software developers

-----

## Overview

The Inference domain is a set of components that a user will need to exploit and evaluate emotion representations and classifiers implemented within the Training domain. These tools operate on models produced by the Training Tools to perform inference, multimodal fusion, and emotion recognition in XR applications.

![Diagram of inference tools showing multimodal fusion, emotion prediction, and model evaluation pipeline](https://github.com/XR2Learn/.github/assets/309744/7fc1c737-5b59-43c1-bdac-4a4a61cbfe4d)

*Figure: Inference tools overview diagram illustrating fusion and evaluation of emotion recognition models.*

## Fusion Functionality (Enabler 5)

This component corresponds to **Enabler 5 (Fusion Component)** and provides functionality to combine multiple modality-specific emotion recognition models. It supports flexible fusion of models trained on different data sources (e.g., audio, bio-signals, body tracking), enabling multimodal emotion inference.

## Model Evaluation and Emotion Classification

In addition to fusion, the Inference Tools provide components for evaluating trained emotion recognition models and performing emotion classification. These components allow developers to assess model performance and generate emotion predictions that can be consumed by downstream personalization services.

## Typical Usage Scenario

A typical usage scenario involves loading multiple pre-trained emotion recognition models (e.g., audio- and bio-based) produced by the Training Tools, running inference on incoming user data, and applying the fusion component (Enabler 5) to combine modality-specific predictions into a single emotion estimate. The resulting predictions can then be evaluated, logged, or forwarded to the Personalization Tool to adapt XR learning experiences in real-time.

## See also
- [Training Tools](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Training-Tools)
- [Command Line Interface (CLI)](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Command-Line-Interface-(CLI))
- [Personalization Dashboard](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Dashboard)

## Relevant GitHub repository
[XR2Learn Personalization Enablers - Inference Tools](https://github.com/XR2Learn/Personalization-Enablers-Inference-Tools)
