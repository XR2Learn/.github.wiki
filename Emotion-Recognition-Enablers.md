# Emotion Recognition Enablers

The emotion recognition (ER) enablers proposed in the XR2Learn ecosystem aim to personalize education scenarios in XR by enabling adaptive learning components that dynamically adjust to users based on their proficiency level, affective state (emotions), and challenge level of an educational scenario. 

The five ER enablers that were designed and implemented in the context of the XR2Learn project:
* **Enabler 2**: Emotion representation learning tool, including Self-Supervised Learning (SSL) pre-text task and handcrafted features extraction;
* **Enabler 3**: Tools for generating pre-trained emotion representations or handcrafted features for one of the modalities exploited in the project consortium.
* **Enabler 4**: Tools for building emotion classifiers, in this version, for one of the modalities in the consortium;
* **Enabler 5**: Tools for fusing multiple modalities (decision-level fusion);
* **Enabler 6**: Personalization tool based on the Theory of Flow.

Enablers 2-6 have been implemented and tested for speech signals available in open-source data and bio-measurement (BM) modality with Magic XRoom data format. 

Whereas each enabler clearly defines a separate functionality to be implemented, from the software engineering perspective, the enablers can be organized into four main domains based on their functionalities. A high-level diagram of the proposed components is illustrated in the Figure below. All the components within the different domains are cross-platform applications that can be hosted on a local or remote machine. 

![Enablers_Architecture](https://github.com/XR2Learn/.github/assets/309744/29af3f39-4379-4635-ba9e-da3a19c3f1a9)

A modularized software engineering architecture approach was utilized to deploy enablers to foster scalability, flexibility, and dynamic network topology. Different components can be deployed in separate machines, allowing for a heterogeneous and dynamic deployment of the components. This is essential to provide the necessary computation resources for each component. For instance, deep learning training components need heavy computational resources. With the proposed enabler’s architecture, these heavy components can be deployed in a more robust computational machine. On the other hand, other components that do not require as many resources can be deployed in other machines and they can all communicate with each other. 

In the proposed architecture, four domains have been implemented to cover the ER enablers' functionalities:
1. [Training Tools](#Training-Tools)
2. [Inference Tools](#Inference-Tools) 
3. [Personalization Tool](#Personalization-Tool)
4. [Command Line Interface (CLI)](#Command-Line-Interface)

## Training Tools 

The Training domain covers all enablers associated with Deep Learning model training. Specifically, under the context of the Training domain, Enabler 2 was implemented to provide tools for pre-processing, handcrafted feature extraction, and learning emotion representations using self-supervised learning techniques. The emotion representations are lower-dimensional descriptive features extracted from data in an automated manner by optimized Neural Networks. Moreover, Enabler 3 is delivered as a set of tools to be used to extract features (pre-trained or handcrafted) from raw data. Finally, pre-trained models can later be used to build emotion classifiers given annotated data with emotions as required by Enabler 4. 

All enablers are implemented using industry-standard Deep Learning frameworks ([PyTorch](https://pytorch.org/), [PyTorch Lightning](https://lightning.ai/docs/pytorch/stable/)) that support accelerated computing on GPUs. It is worth mentioning that all the enables are delivered as standalone units for each modality via modern containerization tools ([Docker](https://www.docker.com/)). Such a modular architecture has been proposed to facilitate and encourage open-source developers to propose and implement novel emotion recognition enablers that could be easily integrated into the proposed framework.

![Training](https://github.com/XR2Learn/.github/assets/309744/2bbc4eb9-1409-4702-b704-eb19c2cfaef5)


## Inference Tools 
The Inference domain is a set of components a user will need to exploit and evaluate emotion representations and classifiers implemented within the Training domain. Most importantly, the Inference domain implements Enabler 5 by providing a fusion functionality to combine models for a flexible number of modalities previously trained in the Training domain. Moreover, additional model evaluation and emotion classification components are proposed to assess the ER models effortlessly.

![Inference](https://github.com/XR2Learn/.github/assets/309744/7fc1c737-5b59-43c1-bdac-4a4a61cbfe4d)

## Personalization Tool 
The Personalization Tool exploits the outputs of Training and Inference tools to provide personalization of XR scenarios to the users interacting with them. Utilizing the user’s predicted emotions as the output of the Training and Inference domain, together with contextual information, e.g., a user and activity difficulty (challenge) levels, the personalization tool provides personalized suggestions on the recommended activity level for the user in educational XR applications.

The Personalization Tool exploits the Publisher/Subscriber messaging protocol implemented using [Redis](https://redis.io/docs/interact/pubsub/) to provide asynchronous, real-time communication between the Personalization Tool, Inference domain and an XR educational software implemented using Unity. 

![Personalization-tool](https://github.com/XR2Learn/.github/assets/309744/543cf75b-6e9c-459e-a85a-7e4bcae1c36c)

## Command Line Interface

Command-line interface (CLI) is an automated interface that facilitates access to the enablers’ functionalities. It allows users to quickly and easily access the enablers’ use cases. CLI includes simplified installation and commands, pre-configured scripts for common use cases, and benchmarks to evaluate the end-to-end workings of the whole pipeline, working as an integration test for the system. 

![CLI](https://github.com/XR2Learn/.github/assets/309744/9a778d13-b5b8-4e18-83be-181c567316be)
