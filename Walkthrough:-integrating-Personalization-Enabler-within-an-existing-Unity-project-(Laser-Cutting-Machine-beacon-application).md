# _**Page under construction**_

**Target audience**: XR / Software developers

_Prerequisite: Please check beforehand how to set up the Personalization Tool on your machine [repository](https://github.com/XR2Learn/Personalization-Tool) and documentation._

We describe here a step-by-step approach of integrating the Personalization Tool into an existing 2019.4.40f1 Unity application using Interact and SteamVR. As the tools don’t interfere with each other, you can also follow these steps even if you don’t have Interact in your project.

## Personalization Tool Setup

In our case, it was on the Windows OS. We cannot provide detailed instructions for other OS.

To do so, you must first clone the following repositories:

* [Personalization Tool Repo](https://github.com/XR2Learn/Personalization-Tool.git)
* [Personalization Inference Tools Repo](https://github.com/XR2Learn/Personalization-Enablers-Inference-Tools.git)

In those 2 Repos, add at the root a folder named "configurations" in which you will put the configuration.json file.

In the Personalization_Dashboard folder of the Personalization Tool Repo, you must also extract “static.zip” in its current folder, to have a static folder containing js, css and vendor folder inside Personalization_Dashboard.

Then, you must edit all of the references to configurations/configuration.json. You can find them in the conf.py files. After that, in the docker-compose.yml you must change:

- "${CONFIG_FILE_PATH:-./configuration.json}:/app/configuration.json"

to:

- "${CONFIG_FILE_PATH:-./configurations}:/app/configurations"

This is needed or else Docker will mount the configuration.json file as a folder. This will cause issues when Python wants to read the file and find a folder.

You must then, using the docker-compose.yml of the Personalization Tool Repo, compose up the “dashboard” image. (Because of its dependencies, it will construct the Redis and personalization images)

Next, using the corresponding Docker command, compose up the docker-compose.yml of the Personalization Inference Tools Repo. This will allow you to compose up the rest of the docker-compose.yml of the Personalization Tool Repo. Namely, the Inference Tool.

Stop all containers and relaunch the personalization-tool container.

To see if everything is working properly, you should be able to go to this address: http://localhost:8000/, where you can test the “Personalization Tool” using the V1 page.


## Unity Setup

To setup your project, you must install the pub/sub message protocol implementation used by the “Personalization Tool”. In our case, this is Redis: [https://redis.io/](https://redis.io/).

To do that, first, add the package NuGet for Unity: [https://github.com/GlitchEnzo/NuGetForUnity](https://github.com/GlitchEnzo/NuGetForUnity) 

Using this package, you must install “NRedisStack”.

If after the installation, Unity is throwing errors about dlls that do not match the expected version and cannot be loaded, you must uncheck “Assembly Version Validation” In Project Settings -> Player -> Other Settings -> Configuration.

Congratulations, your project is set up! Next is establishing communication!



## Communication Setup

### Get Emotional State from the Personalization Tool

The Personalization Tool doesn’t send continuously the emotional state of the user. It works via a system of activities.

An activity is started at a given level of difficulty with the player’s level of expertise. Then it is ended by the software. To get a good estimation of the user state, an activity must be of at least 10 seconds, at the bare minimum.

After computation, we receive from the “Personalization Tool” at which level of difficulty the next activity should be and a recap in percentages of the user emotional state between boredom, engagement and frustration (based on the flow theory).

You can only start one activity at a time. The activity levels are as follows: 
* 0: Easy 
* 1: Medium 
* 2: Hard

The user levels are also on a scale of 3: 
* 0: Beginner 
* 1: Confirmed 
* 2: Expert

As stated above, to communicate with “Personalization Tool”, a Pub/Sub message protocol is used. It allows us to connect to a local or a distant server.

To connect, you must have the IP address and the port which will be used to discuss with the “Personalization Tool”. If it is the same computer that runs the Unity Game, the IP will be localhost or 127.0.0.1, the default used port will be 6379.

The Pub/Sub message protocol means the creation of different channels to subscribe or to publish messages to.

In our case, it means 3 channels, that will send or receive Json strings.
* start_activity: where our Unity game will be published when an activity is started.
* end_activity: where our Unity game will publish when an activity has ended
* next_activity_level: where our Unity game will subscribe to get the next activity level.

Here are the JSON strings that are sent or receive: 

```json
start_activity:
{  
    "id" = 0, //integer  
    "user_level" = 0, //integer between 0 and 2  
    "activity_level" = 0 //integer between 0 and 2
}
end_activity:
{  
    "id" = 0, //integer  
    "timestamp" = 202518031555300870 // format: yyyyMMddHHmmssffff
}
next_activity_level:
{  
    "id" = 0, //integer  
    "next_activity_level" = 0, //integer between 0 and 2  
    "emotion_information" = // Each following number is a percent, total is 100. If no emotion was received, total is 0
    {
        "0" = "34.00", //Boredom, float as a string
        "1" = "33.00", //Engagement, float as a string
        "2" = "33.00", //frustration, float as a string
    }
}
```

To simplify our integration, we created a class to manage the Redis connection. The file is named RedisManager.cs. 

Link to the repo: [text](https://github.com/XR2Learn/beaconapp-laser-cutting-machine)

The next_activity data is sent after receiving a end_activity message.


_Note: The reception of the message won’t be part of the Unity main thread. To modify Unity objects at reception of a new activity level, the best way is to raise a flag that should be checked in the update loop of Monobehaviour._

### Send VR Data to the Inference Tool

Communication between the data collector and the Inference Tools can either be:
* Through CSV files stocked on disk.
* Using Redis and the Pub/Sub message protocol like above.

The data collection can be made from multiple sources:
* VR data: head and controller position
* Shimmer: User cardiac rhythm and skin electricity
* Eyes: User eyes movements
* Lips: User lips movements

Each method, except the VR data, can be enabled or activated using the file UserSettings.xml in the folder “StreamingAssets”.

### Install the data collection

Install GoogleProtobuf from Nuget for Unity (to avoid dll conflicts).

Some fix were needed to match our .Net version:

* Replace the ??= operator by if statements
* Changed line 96 of IOManager.cs to replace Scenario to UserEvents.Scenario
* Removed OpenVR.Shutdown(); in VRManager.OnDestroy as it made the Unity Editor crash when VRManager was destroyed.

Place the prefabs “DataCollection.prefab”, “SRapinal.prefab” and the SoundManager with “DataCollectionToggleSound.prefab” in the scene.

Change Personalization Manager to start collecting at the start of the first task, and to stop it at the end of the scenario.

Currently, the data is collected in csv files stored in a “DataCollection” folder at the root of the repo.


## Changes made to the Laser Cutting Machine Beacon App to add the Personalization Tool

The Laser Cutting Machine formation was first made without the Personalization Tool. To work and help the user progress, it was made with a scoring system. The goal was to make the user replay the game to get a sufficient score.

### Score system inner workings

The score is based on 3 measures:
* Efficiency Metric: if the user respected the estimated time for each task. 
* Autonomy Metric: if the user needed any help for each task.
* Safety Metric: if the user respected all safety rules. In this project, it is not implemented.

At the end of the game, the score is calculated by measuring getting a percentage of the score of the user compared to the maximum score possible.

### Calculation of the Efficiency Metric

To calculate the Efficiency Metric, each task has a chronometer child object.
In it, there is the point value and the estimated duration of the task. 
If the player respects the estimated duration, he scores the point value, else he gets nothing.

### Calculation of the Autonomy Metric

This part is a bit more complex. 

There are 2 types of help that the user can receive:
* a ghost of the things he must change.
* a Todo list of all the remaining tasks.

When the ghost is shown, to be decreased, the current task autonomy point value is multiplied by the ghost coefficient. In our project it is 0.8. After using the help, the value of 1 point will be 0.8.

When the Todo list is shown, to be decreased, each shown task’s autonomy point value is multiplied by the Todo list coefficient. In our project it is 0.2. After using the help, the value of 1 point will be 0.2.


### Changes made to the system


As the goal is to form users to a given standard, we elected to keep the Scoring whole, and to not make the difficulty adjustment to intervene on the points calculations or on the Efficiency Metric’s estimated times.

What we did change is how the different helps are triggered. They were at first triggerable by the user. Now, they are triggered to the level of difficulty determined by the “Personalization Tool”.
* Easy: The Todo list and the visual guides are shown.
* Medium: The Todo list is shown. 
* Hard: No help is shown.

As the difficulty is adapted during the gameplay, for this help system to work better and to be fairer, we elected to only show the active task on the Todo list. So only the points related to that task will be reduced and not for all the remaining tasks.

### Integration of the Personalization Tool

This basic implementation still has a flaw: if the user is blocked in a Task, he can’t receive any help to get him out of trouble until he completes the task that he is given, as we only take into account the user flow state at the end of a task.

So, we changed to have the activities needed for the “Personalization Tool” tied to a time interval. Now, the activity level of the game will refresh after a certain time or if the user enters a new task.

Additionally, we created a second implementation where the activity level changes don’t trigger the helps, but mask or show the help buttons, for a comportment like the original app (still showing the activated task on the Todo list).


## List of modifications to the User Journey

Some specific user messages and feedback interfaces had to be added to explain to make the state of the system more explicit.

Connection to Redis (shown if redis server isn’t launched)

<img width="932" height="494" alt="image" src="https://github.com/user-attachments/assets/fb473960-d7bd-4574-b189-04e45bb7d31c" />


Start of the application, popup shown: 

<img width="935" height="489" alt="image" src="https://github.com/user-attachments/assets/e3c18c0a-8b12-4dce-b471-5104e142b889" />


Only one task is now shown in the TODO list

<img width="935" height="391" alt="image" src="https://github.com/user-attachments/assets/d2677720-e85c-4cce-af94-99f1d21fa273" />


In function of the user state, the difficulty changes. When the difficulty change, the user will get a sound notification.

<img width="936" height="489" alt="image" src="https://github.com/user-attachments/assets/76bc043a-6e5e-428c-8a81-154c9ad1906f" />


In easy mode, you can get the skip button

<img width="934" height="489" alt="image" src="https://github.com/user-attachments/assets/fbaab7bd-39d3-4a8a-9aa4-80b77547a667" />


## Modifications to the Scene

In green, the new objects. In orange, the modified objects.

<img width="537" height="590" alt="image" src="https://github.com/user-attachments/assets/c7fd9785-a641-44d5-bacd-cd70d75cdb46" />


The data collection part is copy-pasted from the enabler, we just added a sound in the sound manager to notify the user on 

<img width="588" height="647" alt="image" src="https://github.com/user-attachments/assets/294a7792-10fd-44c8-b825-5ee1531ebc68" />


The different UI popups are messages to help the user understand what is currently running, and give him the state of the app.

<img width="419" height="471" alt="image" src="https://github.com/user-attachments/assets/709a4577-9505-4e69-a105-8dfa5ed9b733" />


The StartConfirmationCanvas was modified to add buttons so the user can input his level of experience

<img width="461" height="521" alt="image" src="https://github.com/user-attachments/assets/14b059ce-0a29-4abd-9518-40c735e482a9" />


The InteractableEnv was modified to remove the display todolist and display hints buttons.

<img width="508" height="573" alt="image" src="https://github.com/user-attachments/assets/ad51a986-c160-4b9c-847a-17ee293f3a09" />


=============================================================================


# OLD Article (to be deleted ?)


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
