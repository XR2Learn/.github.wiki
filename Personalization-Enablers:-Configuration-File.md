> **Target Audience**: software developers

----

### Pre-processing configuration

```json

  "dataset_config": {
    "dataset_name": "RAVDESS",
    "number_of_labels": 8
  },

  "pre_processing_config": {
    "process": "standardize",
    "create_splits": true,
    "target_sr": 16000,
    "padding": true,
    "max_length": 5
  },

```
