# Emotion Recognition: Training Tools

Training tools include five tools, including pre-training and fine-tuning models used in XR2Learn. Each tool is a modularized component with an isolated environment and dependencies that can be used separately, in combination, or as an end-to-end system (together with
the [Command-Line Interface – CLI](https://github.com/XR2Learn/Enablers-CLI)).

The components are also separated by modalities, e.g., audio and bio measurements (BM) modalities. Each component is
deployed using Docker to ensure easy-to-use components, reproducible development and deployment environments, and
consistent results. Thus, the Training tools support cross-platform use, i.e., Windows, Linux and macOS.

- **Pre-processing**: Pre-process raw data into an organized time window of data and labels to be used by the other
  components.
- **Handcrafted Features Extraction**: Extracts features derived from the raw data type’s properties instead of using
  Machine Learning for feature extraction.
- **Self-Supervised Learning (SSL) Training (pre-train)**: Pre-train an encoder with no use of labels.
- **SSL Features Extraction**: Uses an encoder to generate features.
- **Supervised Learning Training (fine-tuning)**: Trains a classification model (Enabler 4) utilizing labels.

Pre-trained encoder and fine-tuned emotion classification models are also available.