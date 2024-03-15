# Emotion Recognition Enablers

The emotion recognition (ER) enablers proposed in the XR2Learn ecosystem aim to personalize education scenarios in XR by enabling adaptive learning components that dynamically adjust to users based on their proficiency level, affective state (emotions), and challenge level of an educational scenario. 

The five ER enablers that were designed and implemented in the context of the XR2Learn project:
* Enabler 2: Emotion representation learning tool, including Self-Supervised Learning (SSL) pre-text task and handcrafted features extraction;
* Enabler 3: Tools for generating pre-trained emotion representations or handcrafted features for one of the modalities exploited in the project consortium.
* Enabler 4: Tools for building emotion classifiers, in this version, for one of the modalities in the consortium;
* Enabler 5: Tools for fusing multiple modalities (decision-level fusion);
* Enabler 6: Personalization tool based on the Theory of Flow.

Enablers 2-6 have been implemented and tested for speech signals available in open-source data and bio-measurement (BM) modality with Magic XRoom data format. 

Whereas each enabler clearly defines a separate functionality to be implemented, from the software engineering perspective, the enablers can be organized into four main domains based on their functionalities. A high-level diagram of the proposed components is illustrated in the Figure below. All the components within the different domains are cross-platform applications that can be hosted on a local or remote machine. 

![Enablers_Architecture](https://github.com/XR2Learn/.github/assets/309744/29af3f39-4379-4635-ba9e-da3a19c3f1a9)

A modularized software engineering architecture approach was utilized to deploy enablers to foster scalability, flexibility, and dynamic network topology. Different components can be deployed in separate machines, allowing for a heterogeneous and dynamic deployment of the components. This is essential to provide the necessary computation resources for each component. For instance, deep learning training components need heavy computational resources. With the proposed enabler’s architecture, these heavy components can be deployed in a more robust computational machine. On the other hand, other components that do not require as many resources can be deployed in other machines and they can all communicate with each other. 

In the proposed architecture, four domains have been implemented to cover the ER enablers' functionalities:
1. [Training Tools](#Training-Tools)
2. [Inference Tools]() 
3. [Personalization Tool]()
4. [Command Line Interface (CLI)]()

## Training Tools 

