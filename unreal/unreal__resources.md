# Unreal Engine (4)

- Unreal Engine is much stronger for 3D games than 2D

## Unreal 4 vs 5 in "First Hour" project

WASD movement (in editor). Edit menu > Editor Preferences > Level Editor > Viewports. Controls Section > Flight Camera Control Type -> Set to "Use WASD for Camera Control". Default is to use WASD only when mouse is pressed. Other minor UI differences that should not affect us.

## Unreal coordinate system

Unreal uses a left-handed, z-up coordinate system. Starting with Unreal 4, an Unreal Unit (uu) is 1 centimeter by default.


Metadata for the Unreal projects is stored in a ```.uproject``` file, but the content for the project is contained in the files and folders associated with it.

Unreal scenes are called **Levels**. Most of the objects placed within levels are known as Actors. (```Actor``` is technically a class in the engine code, similar to GameObject in Unity). The [UE4 class hierarchy](https://docs.unrealengine.com/4.27/en-US/API/ClassHierarchy/) is extensive, and some of the inheritance trees can be quite deep. 

A good place to start learning Unreal Engine is the [*Your First Hour in Unreal Engine 4*](https://www.unrealengine.com/en-US/onlinelearning-courses/your-first-hour-in-unreal-engine-4) course on the Unreal Learn page.The course gives a brief overview of the environment's main features.

The [Unreal documentation home page](https://docs.unrealengine.com/en-US/index.html) provides a starting point for Epic's online documentation.

[Unreal Online Learning](https://www.unrealengine.com/en-US/onlinelearning) organizes official Unreal tutorials and videos in one place, organized by domain, role, and level of expertise. An Epic account is required. The first time you log in, some introductory courses will be added to your home page.

[Unreal Engine code](https://github.com/EpicGames/UnrealEngine) [is available on GitHub](https://www.unrealengine.com/en-US/ue4-on-github). (This does not mean that Unreal is open source. There are significant restrictions on what can be done with the code.) Unreal documentation includes instructions for creating additional C++ classes to define new types of Actors or Objects.

[Unreal Engine tutorials and sample projects](https://docs.unrealengine.com/4.26/en-US/Resources/). From Unreal Engine 4 Documentation.


Types of Blueprints:
- Level Blueprint
- Class Blueprint


## Resources

[BluePrints -- Essential Concepts course](https://learn.unrealengine.com/course/2436619).  
[*Project files for the course*](https://epicgames.box.com/s/zz9ydnf9bfgdhk771w6z1ss5ldit2dzp).

[*Your First Hour in Unreal Engine 4*](https://www.unrealengine.com/en-US/onlinelearning-courses/your-first-hour-in-unreal-engine-4)

 [Level Designer Quick Start](https://docs.unrealengine.com/en-US/Engine/QuickStart/index.html)

 [UMG Designer Quick Start Guide](https://docs.unrealengine.com/4.27/en-US/InteractiveExperiences/UMG/QuickStart/)

[Creating a Main Menu](https://docs.unrealengine.com/4.27/en-US/InteractiveExperiences/UMG/HowTo/CreateMainMenu/)


[Creating a Pause Menu](https://docs.unrealengine.com/4.27/en-US/InteractiveExperiences/UMG/HowTo/CreatePauseMenu/)

[Unreal Console commands](https://docs.unrealengine.com/udk/Two/ConsoleCommands.html). Press the tilde (~) key in the Editor to bring up the console.