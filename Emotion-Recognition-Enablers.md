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
