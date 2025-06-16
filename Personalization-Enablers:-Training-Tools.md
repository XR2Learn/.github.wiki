# Personalization Enablers: Training Tools

Target audience: software developers

-----

Training tools include five tools, including pre-training and fine-tuning models used in XR2Learn. Each tool is a modularized component with an isolated environment and dependencies that can be used separately, in combination, or as an end-to-end system (together with
the [Command-Line Interface – CLI](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Command-Line-Interface-(CLI))).

The components are also separated by modalities, e.g., audio (speeche) bio measurements (BM), and body tracking modalities. Each component is
deployed using Docker to ensure easy-to-use components, reproducible development and deployment environments, and
consistent results. Thus, the Training tools support cross-platform use, i.e., Windows, Linux and macOS.

All enablers are implemented using industry-standard Deep Learning frameworks ([PyTorch](https://pytorch.org/), [PyTorch Lightning](https://lightning.ai/docs/pytorch/stable/)) that support accelerated computing on GPUs. It is worth mentioning that all the enables are delivered as standalone units for each modality via modern containerization tools ([Docker](https://www.docker.com/)). Such a modular architecture has been selected to facilitate and encourage open-source developers to propose and implement novel emotion recognition enablers that could be easily integrated into the proposed framework.

<img src="https://raw.githubusercontent.com/XR2Learn/Personalization-Enablers-CLI/refs/heads/master/images/training_tools_updated.png" alt="Testing" width="1200">


- [**Pre-processing**](#pre-processing): Pre-process raw data into an organized time window of data and labels to be used by the other
  components.
- **Handcrafted Features Extraction**: Extracts features derived from the raw data type’s properties instead of using
  Machine Learning for feature extraction.
- **Self-Supervised Learning (SSL) Training (pre-train)**: Pre-train an encoder with no use of labels.
- **SSL Features Extraction**: Uses an encoder to generate features.
- **Supervised Learning Training (fine-tuning)**: Trains a classification model (Enabler 4) utilizing labels.

Pre-trained encoder and fine-tuned emotion classification models are also available.

A `configuration.json` file [Configuration File](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Configuration-File) is required to provide the components with the necessary specifications for running. An example `example.configuration.json` file is provided and can be copied and changed by the user. Alternatevely, [CLI](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Command-Line-Interface-(CLI)) comes with a `configuration.json` already in place for an easy to use setup. 

## Modalities
Personalization Enablers: Training Tools include by deafault three different modalities. 

* **Audio (speech)**: Using the data format of an **open-source dataset (RAVDESS)**. All the five Training Tools components have an implementation for the audio ([RAVDESS](https://www.kaggle.com/datasets/uwrfkaggler/ravdess-emotional-speech-audio)) modality.
* **Bio measurements**: Using the data format of [Magic XRoom](https://github.com/XR2Learn/magic-xroom), which include bio-signals data recorded using a Shimmer devide. For this modalities the following components have been implemented: pre-processing, self-supervised traning and supervised training. The other two modalities were not necessary for the current modality. 
* **Boday Tracking**: Using the data format of [Magic XRoom](https://github.com/XR2Learn/magic-xroom), which include positional data recorded using VR headset and controlers. For this modalities the following components have been implemented: pre-processing, self-supervised traning and supervised training. The other two modalities were not necessary for the current modality. 

## Pre-processing
Component to pre-process raw data into an organized time window of data and labels to be used by the other components.

### Input: Raw files from a dataset.  

Dataset Input files should be in the folder `/datasets/<DATASET_NAME>`, organized in different folders for each person in the dataset.

For example, for the RAVDESS dataset, the folder structure should be:

```
.
└── datasets/
    └── RAVDESS/
        ├── Actor_01/
        │   ├── 03-01-01-01-01-01-01.wav
        │   └── (...)
        ├── Actor_02
        ├── (...)
        └── Actor_24
```
**Note**: For the audio modality, the Training Tools automatically downloads the RAVDESS dataset into the correct folder structure if `RAVDESS` folder is not found inside the `datasets` folder.

An additional example, for the Magic XRoom dataset, the folder structure should be:

```
.
└── datasets/
    └── XRoom/
        ├── P1/
        │   ├── data_collection_638409268837520607_PROGRESS_EVENT_.csv
        │   ├── data_collection_638409268837520607_SHIMMER_.csv
        │   ├── data_collection_638409268837520607_VR_.csv
        │   └── (...)
        ├── P2
        ├── (...)
        └── P3
```

### Output: CSV files (`train.csv`, `val.csv`, and `test.csv`) and .npy files with numerical representation of each raw data input file. 

Produced outputs are saved according to the following directory structure: 

```
.
└── outputs/
    └── <dataset>/
        └── <modality>/
            ├── standardize/
            │   └── <numerical-representation-file>.npy
            ├── └── (...)
            ├── test.csv
            ├── train.csv
            └── val.csv
```

Example of output directory structure for the audio modality (RAVDESS dataset).

```
.
└── outputs/
    └── RAVIDESS/
        ├── audio/
            ├── standardize/
            │   └── <numerical-representation-file>.npy
            ├── └── (...)
            ├── test.csv
            ├── train.csv
            └── val.csv
```

Example of output directory structure for the bio-measurements modality (XRoom dataset).

```
.
└── outputs/
    └── XRoom/
        ├── shimmer/
            ├── standardize/
            │   └── <numerical-representation-file>.npy
            ├── └── (...)
            ├── test.csv
            ├── train.csv
            └── val.csv
            └── stats_biomeasurements.csv
```

### Modalities Notes
**Biomeasurements (shimmer) modality**: the proprocessing component also produces a CSV file with stats about the data used, including information about the participants included and the engagement states present in it. 

## Handcrafted Features Extraction

### Inputs: Dataset raw files (inside folder ``dataset``) and CSV files (`train.csv`, `val.csv`, and `test.csv`)

### Outputs: .npy files with numerical representation of each handcrafted feature type, separated into different folders.

Example of output directory structure for the audio modality (RAVDESS dataset) using the feature eGEMAPs.

```
.
└── outputs/
    └── RAVIDESS/
        ├── audio/
            ├── eGeMAPs/
            │   └── <numerical-representation-file>.npy
            ├── └── (...)
            ├── standardize/
            │   └── <numerical-representation-file>.npy
            ├── └── (...)
            ├── test.csv
            ├── train.csv
            └── val.csv
```

**Note**: Please note that all components will save their outputs to the ``/output`` directory within a subfolder with the approprieted name. 

## Self-Supervised Learning (SSL) Training

### Inputs: Preprocessed files (.npy files) and CSV files (`train.csv`, `val.csv`, and `test.csv`)
Depending on the feature type used, e.g., eGEMAPs or standardize, defined in the ``configuration.json`` file, this component will use the appropriate input from the ``output`` folder.

### Outputs: The pre-trained models using SSL saved under the `outputs` directory.

Example of output directory structure for the audio modality (RAVDESS dataset).


```
.
└── outputs/
    └── RAVDESS/
        ├── audio/
            ├── standardize/
            │   └── <numerical-representation-file>.npy
            ├── └── (...)
            ├── ssl_training/
            │   └── lightning_logs/
            │       └── development-model_RAVDESS_audio_standardize_CNN1D_encoder.pt
            │       └── development-model_RAVDESS_audio_standardize_CNN1Dssl_model.ckpt
            │       └── development-model_RAVDESS_audio_standardize_CNN1Dssl_model_last.ckpt
            ├── test.csv
            ├── train.csv
            └── val.csv
            └── stats_biomeasurements.csv
```

## Supervised Learning Training

### Inputs:  Preprocessed files (.npy files) and CSV files (`train.csv`, `val.csv`, and `test.csv`). 
Depending on the feature type used, e.g., eGEMAPs or standardize, defined in the ``configuration.json`` file, this component will use the appropriate input from the ``output`` folder. Also, depending on what is defined in the ``configuration.json`` file, the SSL trained models can be used as input. 

### Outputs: Trained model using supervised learning saved under the `outputs` directory.

Example of output directory structure for the audio modality (RAVDESS dataset).


```
.
└── outputs/
    └── RAVDESS/
        ├── audio/
            ├── standardize/
            │   └── <numerical-representation-file>.npy
            ├── └── (...)
            ├── ssl_training/
            │   └── lightning_logs/
            │       └── development-model_RAVDESS_audio_standardize_CNN1D_encoder.pt
            │       └── development-model_RAVDESS_audio_standardize_CNN1Dssl_model.ckpt
            │       └── development-model_RAVDESS_audio_standardize_CNN1Dssl_model_last.ckpt
            ├── supervised_training/
            │   └── lightning_logs/
            │       └── development-model_RAVDESS_audio_standardize_CNN1D_classifier.pt
            │       └── development-model_RAVDESS_audio_standardize_CNN1D_model.ckpt
            ├── test.csv
            ├── train.csv
            └── val.csv
            └── stats_biomeasurements.csv
```

Note that after running all the components from the Training Tools pipeline, all the produced outputs can be accessed in the `outputs` folder. 
