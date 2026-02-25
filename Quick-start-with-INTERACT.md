**Target audience**: XR / Software developers / Technical Educators

## Prerequisites

To use the Enabler INTERACT, you must have:
* A VR-ready computer (appropriate graphics card: see [INTERACT FAQ](https://documentation.ls-group.fr/interact/faq/#what-is-the-recommended-hardware-and-software-configuration))
* Latest version of SteamVR installed (minimum recommended version 2.1)
* Unity version 2022.3 LTS or Unity 6 LTS (minimum and recommended) installed with a valid Unity Pro license

See more details within the [INTERACT documentation](https://documentation.ls-group.fr/interact/requirements/#software).

## Create a Project with INTERACT

_The following step-by-step is using Unity 2022.3.19f1 and Unity Hub 3.8.0 for illustration purposes. Using newer versions of Unity should look similar._

### With Unity Hub

When using Unity Hub you can create a new INTERACT project easily by creating a new project and selecting the INTERACT template.
1. In Unity Hub, click on New project
2. Select the INTERACT Template
3. Click on Create project
<img width="1020" height="598" alt="image" src="https://github.com/user-attachments/assets/3e662043-9ba0-4e52-9549-de519f23ae38" />

## Activate your License (if not done already)

<img width="221" height="365" alt="image" src="https://github.com/user-attachments/assets/b7724cc6-a05b-4fcf-84b7-da2914a672de" />

In Unity, open the INTERACT embedded license manager by clicking the INTERACT > License Manager menu item.

If your license is already activated and valid, you will see the information of your license (such as end of validity date). Otherwise, you will see a page inviting you to select the type of license you want to activate.

<img width="596" height="517" alt="image" src="https://github.com/user-attachments/assets/891d920e-2042-413d-93f3-0a3cd2d63edf" />

In case of any issue with licensing, please contact us at [interact-support@ls-group.fr](mailto:interact-support@ls-group.fr)

## Use INTERACT from an existing Unity project

You can also use INTERACT on an existing Unity project, by importing manually INTERACT unitypackage. 


### Creating a new simulation

The first thing to do when creating a new simulation is:

Make sure that you start from an empty Unity scene (File/New scene)
In the INTERACT menu, click on "Create New Simulation"
You can choose between two preconfigured environments (White Lab or Factory).

<img width="1100" height="529" alt="image" src="https://github.com/user-attachments/assets/ce028111-d848-43b9-a0b7-9c3ede257ed2" />

Select your setup (Display Device, Hand Tracking, Body Tracking). In this step, you can configure your hardware combination for any VR experience.

<img width="1277" height="858" alt="image" src="https://github.com/user-attachments/assets/07a50679-b798-4752-be6d-56f29b60eea6" />

Now look at the 'Hierarchy' tab, 3 objects have been created:

<img width="298" height="180" alt="image" src="https://github.com/user-attachments/assets/9fcf14bd-0ff3-4166-a5f9-b70ae5ca7c2d" />

* **[PhysicsManager]** is the object managing the physics simulation (linked with the physics server). Its properties should not be modified unless you are an advanced user.
* **[Player_1]** is the object managing the VR camera and controllers, the hand tracking device and the avatar. You can modify its position in the scene (your initial position in VR when the simulation is launched) by clicking on it and changing its coordinates (position and rotation) in the 'Inspector' tab.
* **WhiteLab** is the default environment. You can delete it if you want to replace it with an environment of your own.

<img width="571" height="496" alt="image" src="https://github.com/user-attachments/assets/1ecd3ce1-d963-49f1-bf38-4e80401a818e" />


## Using desktop player

If you don't have a VR device, you can use desktop player in order to visualize your scene. After selecting the desktop player on "Add player" menu, you can customize the desktop camera commands to match the movements of popular CAD software (CATIA, Solidworks, Sketchup).

Go to the camera controller component (below) and here you can choose: - CATIA - Solidworks - Sketchup - Unity

<img width="472" height="90" alt="image" src="https://github.com/user-attachments/assets/06e0f240-d96a-4a52-8c87-62749a521266" />

You can move grabbable objects like in VR by using the left click button. Your gameobject need to have an [Unity Mesh Collider](https://docs.unity3d.com/Manual/class-MeshCollider.html) in order to be detected by the desktop manipulator tool.

## Playing the simulation

INTERACT allows to quickly switch from your working session to the VR simulation. To do so :

In the Unity toolbar, click on the Play button
<img width="167" height="29" alt="image" src="https://github.com/user-attachments/assets/99fb3ffb-284b-4198-b620-65070a6f278d" />

Put on your headset, you should now visualize the environment at scale 1:1.
Now you can **enjoy discovering the powerful features within INTERACT**!

Check [our documentation](https://documentation.ls-group.fr/interact/installation/) for more details.