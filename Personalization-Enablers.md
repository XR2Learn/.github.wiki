# Personalization Enablers

Target audience: software developers

----

_Personalization Enablers_ proposed in the XR2Learn ecosystem aim to provide tools for personalizing education scenarios in XR by enabling adaptive learning components that dynamically adjust to users based on their proficiency level, affective state (emotions), and challenge level of an educational scenario. 

![Personalization-overview](https://raw.githubusercontent.com/XR2Learn/Personalization-Enablers-CLI/refs/heads/master/images/adaptation-overview.png)


_Personalization Enablers_ are organized into **five** main domains based on their functionalities. The figure below illustrates a high-level diagram of the proposed components. All the components within the different domains are cross-platform applications that can be hosted on a local or remote machine. 

![Enablers_Architecture](https://raw.githubusercontent.com/XR2Learn/Personalization-Enablers-CLI/refs/heads/master/images/overview-personalization-enablers.png)

## Personalization Enablers Architecture

A modularized software engineering architecture approach was utilized to deploy enablers to foster scalability, flexibility, and dynamic network topology. Different components can be deployed on separate machines, allowing for a heterogeneous and dynamic deployment of the components. This is essential to provide the necessary computational resources for each component. For instance, deep learning training components need heavy computational resources. With the proposed enabler’s architecture, these heavy components can be deployed in a more robust computational machine. On the other hand, other components that do not require as many resources can be deployed on other machines, and they can all communicate with each other. Below is a diagram with the key features of Personalization Enablers Architecture. 

![Personalization Enablers Archtecture](https://raw.githubusercontent.com/XR2Learn/Personalization-Enablers-CLI/refs/heads/master/images/Personalization-enablers-architecture.jpg)


In the proposed architecture, five domains have been implemented to cover the Personalization enablers' functionalities:
1. [Training Tools](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Training-Tools)
2. [Inference Tools](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Inference-Tools)
3. [Personalization Tool](#Personalization-Tool)
4. [Command Line Interface (CLI)](#Command-Line-Interface)
5. [Personalization Dashboard](#Dashboard)

## Training Tools 

The Training domain covers all enablers associated with Deep Learning model training. Specifically, under the context of the Training domain, Enabler 2 was implemented to provide tools for pre-processing, handcrafted feature extraction, and learning emotion representations using self-supervised learning techniques. The emotion representations are lower-dimensional descriptive features extracted from data in an automated manner by optimized Neural Networks. Moreover, Enabler 3 is delivered as a set of tools to be used to extract features (pre-trained or handcrafted) from raw data. Finally, pre-trained models can later be used to build emotion classifiers given annotated data with emotions as required by Enabler 4. 


## Personalization Tool 
The Personalization Tool exploits the outputs of Training and Inference tools to provide personalization of XR scenarios to the users interacting with them. Utilizing the user’s predicted emotions as the output of the Training and Inference domain, together with contextual information, e.g., a user and activity difficulty (challenge) levels, the personalization tool provides personalized suggestions on the recommended activity level for the user in educational XR applications.

The Personalization Tool exploits the Publisher/Subscriber messaging protocol implemented using [Redis](https://redis.io/docs/interact/pubsub/) to provide asynchronous, real-time communication between the Personalization Tool, Inference domain and an XR educational software implemented using Unity. 

![Personalization-tool](https://github.com/XR2Learn/.github/assets/309744/543cf75b-6e9c-459e-a85a-7e4bcae1c36c)

## Command Line Interface

Command-line interface (CLI) is an automated interface that facilitates access to the enablers’ functionalities. It allows users to quickly and easily access the enablers’ use cases. CLI includes simplified installation and commands, pre-configured scripts for common use cases, and benchmarks to evaluate the end-to-end workings of the whole pipeline, working as an integration test for the system. 

![CLI](https://github.com/XR2Learn/.github/assets/309744/9a778d13-b5b8-4e18-83be-181c567316be)
