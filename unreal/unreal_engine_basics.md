# Unreal Engine (4)

- Unreal Engine is much stronger for 3D games than 2D

## Unreal coordinate system

Unreal uses a left-handed, z-up coordinate system. Starting with Unreal 4, an Unreal Unit (uu) is 1 centimeter by default.

## Getting started

Unreal Engine has a slightly steeper learning curve than Unity (or arguably Godot Engine). What it gives in return is additional control, productivity, and what many consider to be a technically superior product. (Unity has made strides in recent years to close the latter gap, but at a cost.)

Like Unity, Unreal works with the idea of a project. Metadata for the project is stored in a ```.uproject``` file, but the content for the project is contained in the files and folders associated with it.

Unreal scenes are called **Levels**. Most of the objects placed within levels are known as Actors. (```Actor``` is technically a class in the engine code, similar to GameObject in Unity). The [UE4 class hierarchy](https://docs.unrealengine.com/4.27/en-US/API/ClassHierarchy/) is extensive, and some of the inheritance trees can be quite deep. 

A good place to start learning Unreal Engine is the [*Your First Hour in Unreal Engine 4*](https://www.unrealengine.com/en-US/onlinelearning-courses/your-first-hour-in-unreal-engine-4) course on the Unreal Learn page.The course gives a brief overview of the environment's main features.

The [Unreal documentation home page](https://docs.unrealengine.com/en-US/index.html) provides a starting point for Epic's online documentation.

[Unreal Online Learning](https://www.unrealengine.com/en-US/onlinelearning) organizes official Unreal tutorials and videos in one place, organized by domain, role, and level of expertise. An Epic account is required. The first time you log in, some introductory courses will be added to your home page.

[Unreal Engine code](https://github.com/EpicGames/UnrealEngine) [is available on GitHub](https://www.unrealengine.com/en-US/ue4-on-github). (This does not mean that Unreal is open source. There are significant restrictions on what can be done with the code.) Unreal documentation includes instructions for creating additional C++ classes to define new types of Actors or Objects.

[Unreal Engine tutorials and sample projects](https://docs.unrealengine.com/4.26/en-US/Resources/). From Unreal Engine 4 Documentation.

### Tutorial

Start with [Your First Hour in Unreal Engine](https://learn.unrealengine.com/course/3756115). This will give you a brief tour of some of the editor and sample content. You will find other useful content at the [Unreal learning site](https://www.unrealengine.com/en-US/learn) and the Learn tab in the Epic Launcher.

In the Unreal getting started documentation, go through at least the [Level Designer Quick Start](https://docs.unrealengine.com/en-US/Engine/QuickStart/index.html), and [Introduction to Blueprints](https://docs.unrealengine.com/en-US/Engine/Blueprints/GettingStarted/index.html). [Unreal Engine 4 for Unity Developers](https://docs.unrealengine.com/en-US/GettingStarted/FromUnity/index.html) may also be helpful. Some of you (and you know who you are) may wish to work through the [Artist Quick Start](https://docs.unrealengine.com/en-US/Engine/Content/QuickStart/index.html).

### Blueprints

One of the more significant new features in Unreal is the Blueprint Visual Scripting system. Blueprints allow developers to create scripts in a visual environment, reducing or eliminating the need for Unreal developers to program in C++.

Blueprints can contain Components, (optionally) scripts, or may hold only data.
Blueprints are *compiled* scripts that tie into UE4's existing framework class hierarchy.
Blueprint is built on C++ code, meaning you can open and edit Blueprints in C++. Epic says Unreal and C++ play nice together, though there are some complications to be aware of if you intend to develop using both.

Types of Blueprints:
- Level Blueprint
- Class Blueprint

Level Blueprints are specialized Blueprints that act as level-wide global event graphs. Every level in your project has a Level Blueprint created by default. You cannot create new Level Blueprints through the editor interface.

Events pertaining to the level as a whole, or specific instances of Actors within the level, are used to fire off sequences of actions in the form of Function Calls or Flow Control operations. Level Blueprints also provide a mechanism for binding events to Actors placed within the level.

### Unreal UI

User interfaces in Unreal are created from *widgets*, which share many of the properites of Unity UI Gameobjects. You may find the UI layout system to be more intuitive in some ways than the Unity system. The Unreal documentation page [The UMG (Unreal Motion Graphics) Quick Start Guide](https://docs.unrealengine.com/4.27/en-US/InteractiveExperiences/UMG/QuickStart/) is a good place to start.

## [Resources](unreal_resources.md)

[*Your First Hour in Unreal Engine 4*](https://www.unrealengine.com/en-US/onlinelearning-courses/your-first-hour-in-unreal-engine-4)

 [Level Designer Quick Start](https://docs.unrealengine.com/en-US/Engine/QuickStart/index.html)

 [UMG Designer Quick Start Guide](https://docs.unrealengine.com/4.27/en-US/InteractiveExperiences/UMG/QuickStart/)

[Creating a Main Menu](https://docs.unrealengine.com/4.27/en-US/InteractiveExperiences/UMG/HowTo/CreateMainMenu/)


[Creating a Pause Menu](https://docs.unrealengine.com/4.27/en-US/InteractiveExperiences/UMG/HowTo/CreatePauseMenu/)