# Personalization Components Template

Target audience: software developers

-----

The Personalization Enablers software system architecture consists of multiple components working together. This intricate architecture can present challenges for developers when they are tasked with creating new enablers. To address this, we designed an additional enabler that serves as a template, making it easier to create new enabler components and facilitate the development process. 

The Personalization Components Template is available as an open-source project on GitHub. Developers can use a single command to create a placeholder skeleton for a new enabler, which comes pre-configured to communicate with the other Personalization Enablers. This setup includes files and folder structure, Docker configuration, unit tests, versioning, and documentation. 

By utilizing the Personalization Components Template, a developer can generate the entire structure of a new enabler with just one command. They will only need to modify the code file to implement the desired functionality for the new enabler, significantly reducing the effort required on the software architecture side.

## Prerequisite Installation 

[Cookiecutter](https://cookiecutter.readthedocs.io/en/latest/installation.html)

`pip install --user cookiecutter`


## Basic User Manual

1. Run the command: 

`cookiecutter git@github.com:XR2Learn/Personalization-Components-Template.git`

2. Answer the prompt questions: 


"project_name": Name of the Component, following the format: "SSL Features Extraction BM Modality",

"description": Description of the component,

"project_slug": e.g., "ssl_features_extraction_bm_modality",

"component_folder": e.g., "SSL_Features_Extraction_BM_Modality",

"parent_component": Parent Component Name e.g., "Pre_precessing",

"main_python_file": Python entry-point script name without .py format, e.g., generate_features.py

"service_name": e.g., "ssl-features-generation-bm",

"current_version": Repository current version in the format: "0.1.0"


