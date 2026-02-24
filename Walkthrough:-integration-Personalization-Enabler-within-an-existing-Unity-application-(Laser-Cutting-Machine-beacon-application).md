# _**Page under construction**_

_Prerequisite: Please check beforehand how to set up the Personalization Tool on your machine [repository](https://github.com/XR2Learn/Personalization-Tool) and documentation._

We describe here a step-by-step approach of integrating the Personalization Tool into a 2019.4 Unity application using Interact and SteamVR. As the tools don’t interfere with each other, you can also follow these steps even if you don’t have Interact in your project.

The Personalization Tool is an enabler from XR2Learn, a European initiative to help and promote VR and AR applications for formation. The goal of the Personalization Tool is to evaluate the stress level of the user using an AI, using a 3-state metric, frustrated, engaged and bored taken from the Flow theory of Csíkszentmihályi. 
This 3-state metric is used by the Personalization Tool, to switch between 3 levels of activity: easy, medium and hard.
It also takes in a user level divided between 3 levels: Novice, Confirmed, Expert.
Evaluation of the stress level is based on the user level and on data collected from the VR headset, and plugin devices like the Heart tracker shimmer, Eye trackers and Face trackers.
You can find the implementation described in this document in [this github repo](https://github.com/XR2Learn/beaconapp-laser-cutting-machine).
We will first see the Requirements, then the Setup of your unity project, after this, establishing the communication to the Personalization Tool, and how its messages are interpreted in our Interact based application.

## Used in this example

Existing Unity project, made with Unity 2019.4.40f 
Steam VR scripts and OpenVR be installed.

## Setting up Unity 2019.4

First, install on the project NuGet for Unity. It will allow us to install the libraries needed to set up the Personalization Tool.
In the Package Manager, click on “Add Package from git URL”

<img width="684" height="272" alt="image" src="https://github.com/user-attachments/assets/3a5d720a-07c8-4b0a-b298-cfacf2ede5e9" />

In the opened input field, enter the following URL and click on the Add button: 
https://github.com/GlitchEnzo/NuGetForUnity.git?path=/src/NuGetForUnity

Then close Unity and restart your project to load the package in the Editor.

Next, in the Project Settings -> Player, go to Assembly Version Validation toggle, and uncheck it.

<img width="991" height="689" alt="image" src="https://github.com/user-attachments/assets/e5aac03b-c236-4c29-8577-7b4730734afb" />

## Establishing communication with the Personalization Tool

To evaluate the stress level of the user, the Personalization Tool needs 2 things:
* the data to evaluate the user level, called data collection.
* when an activity starts and ends, that we will call Personalization Tool Communication

## Data Collection for the Personalization Tool

The data collection will take data from your application and write CSV files that will be read by the Personalization Tool to interpret the user stress level. It is important to note that the Personalization Tool must be trained on a user to get meaningful results.

First, you must install Google.Protobuf:
* open NuGet-> Manage NuGet Packages

<img width="624" height="392" alt="image" src="https://github.com/user-attachments/assets/af92e861-c538-4c23-a95a-3634955ea99d" />

* install Google.Protobuf

<img width="1581" height="712" alt="image" src="https://github.com/user-attachments/assets/e7e1da1a-c8ee-4484-afa5-ff02a8f2952a" />

* and install System.IO.Ports

<img width="1579" height="394" alt="image" src="https://github.com/user-attachments/assets/640563fc-9e86-49a3-8083-55c68945ee09" />

Using this [GitHub repo](https://github.com/XR2Learn/data-collection-module-steamvr), download the UnityPackage file [DataCollectionModule-SteamVR-v0.1.unitypackage](https://github.com/XR2Learn/data-collection-module-steamvr/blob/main/DataCollectionModule-SteamVR-v0.1.unitypackage).

In this UnityPackage, you will find a sample scene and all the files needed to implement the Data Collection. Import everything.

<img width="1488" height="740" alt="image" src="https://github.com/user-attachments/assets/6f98b454-40e8-4477-8040-14f35be10bef" />

And this point, you might encounter some errors:
* the package uses the “??=” operator which doesn’t exist in this version of C#
=> you must replace “return myVariable ??= new Variable();” by “return myVariable ?? (myVariable = new Variable());”
* the package uses shorthand declaration “Variable myVariable = new();”
=> that must be replaced by “Variable myVariable = new Variable();”
* transform interface IData to a public abstract class
* remove OpenVR.Shutdown(); in VRManager.OnDestroy as it makes the Unity Editor crash when VRManager is destroyed.
* change line 96 of IOManager.cs replace Scenario by UserEvents.Scenario


Next, we can start setting up the data collection.
In your Project tab, Find Assets->StreamingAssets->UserSettings.xml
Open the file and edit it to allow the data collection from devices you possess.
In our case, we plan on getting the data only from VR, so every other tracker is set to false.

<img width="1478" height="787" alt="image" src="https://github.com/user-attachments/assets/a70f1491-2219-4c0e-bb3b-9bb0c6619d87" />

_Note that this file contains the variable where you can specify which folder to save your data collection to. It must be used to save the files where the Personalization Tool will read the data._

Next, add the data collection prefabs in the Scene.
<img width="1261" height="456" alt="image" src="https://github.com/user-attachments/assets/db3eab7b-614d-4ae3-81bf-fd40100f53c5" />

For the SoundManager, we need to create an empty GameObject with the SoundManager.cs script and give him as a source in the Sounds list the DataCollectionToggleSound prefab, with the key “DataCollectionToggle”.
In our application, we deactivated the DeviceMonitor object, that display status of the data collection using a world space UI, and created our own popup to give the user information when the data collection starts, with a script called “DataCollectionMessageManager.cs”, and we added an event on “MainDataCollection.cs”, triggered when IsRunning is set.

<img width="1581" height="321" alt="image" src="https://github.com/user-attachments/assets/d315a148-7ab1-4a08-9d8b-049bf239e656" />

<img width="792" height="613" alt="image" src="https://github.com/user-attachments/assets/424bcae9-ca60-4eb9-9209-e8f30c8102b3" />

To start and stop the data collection, you must have a script referencing the “MainDataCollection.cs” script, to call “StartDataCollection()” or “StopDataCollection()” when your application is starting.
To avoid unnecessary data collection, we recommend that you start and stop the data collection only when your user truly starts the exercise. For us, it is when he has indicated his level, and the Interact Scenario starts.


