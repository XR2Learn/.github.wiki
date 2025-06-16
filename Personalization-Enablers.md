Target audience: software developers

----

_Personalization Enablers_ proposed in the XR2Learn ecosystem aim to provide tools for personalizing education scenarios in XR by enabling adaptive learning components that dynamically adjust to users based on their proficiency level, affective state (emotions), and challenge level of an educational scenario. 

<img src="https://raw.githubusercontent.com/XR2Learn/Personalization-Enablers-CLI/refs/heads/master/images/adaptation-overview.png" alt="Testing" width="450">


_Personalization Enablers_ are organized into **five** main domains based on their functionalities. The figure below illustrates a high-level diagram of the proposed components. All the components within the different domains are cross-platform applications that can be hosted on a local or remote machine. 

![Enablers_Architecture](https://raw.githubusercontent.com/XR2Learn/Personalization-Enablers-CLI/refs/heads/master/images/overview-personalization-enablers.png)

## Personalization Enablers Architecture

A modularized software engineering architecture approach was utilized to deploy enablers to foster scalability, flexibility, and dynamic network topology. Different components can be deployed on separate machines, allowing for a heterogeneous and dynamic deployment of the components. This is essential to provide the necessary computational resources for each component. For instance, deep learning training components need heavy computational resources. With the proposed enabler’s architecture, these heavy components can be deployed in a more robust computational machine. On the other hand, other components that do not require as many resources can be deployed on other machines, and they can all communicate with each other. Below is a diagram with the key features of Personalization Enablers Architecture. 

![Personalization Enablers Archtecture](https://raw.githubusercontent.com/XR2Learn/Personalization-Enablers-CLI/refs/heads/master/images/Personalization-enablers-architecture.jpg)


In the proposed architecture, five domains have been implemented to cover the Personalization enablers' functionalities:
1. [Training Tools](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Training-Tools)
2. [Inference Tools](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Inference-Tools)
3. [Personalization Tool](https://github.com/XR2Learn/.github/wiki/Personalization-Tool)
4. [Command Line Interface (CLI)](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Command-Line-Interface-(CLI))
5. [Personalization Dashboard](https://github.com/XR2Learn/.github/wiki/Personalization-Enablers:-Dashboard)


