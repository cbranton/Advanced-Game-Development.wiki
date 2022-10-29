# Game Engines

Game engines are as integral to video game development now as word processors are to creating documents. Studying some popular 3D engines will not only help us learn about building games. We have the opportunity to learn a lot about approaches to designing complex software.

## Game engine overview

We will look specifically at 3 engines:

- Unity
- Unreal Engine
- Godot Engine

## 3D coordinate systems

Unity uses a left-handed, y-up coordinate system. Unreal uses a left-handed, z-up coordinate system. Godot Engine uses a right-handed, y-up coordinate system. (The reasons for the differences could be the basis for a course of their own. Suffice it to save that dealing with different coordinate systems will be a feature of 3D software development for the foreseeable future.)

## Unity

We assume you have all used Unity for 2D games. Consequently, we will focus on the differences for 3D games.

[Unity Learn Platform](https://learn.unity.com)

[Unity Tanks tutorial](https://learn.unity.com/project/tanks-tutorial)

There have been two major additions to Unity that will be of interest to us. The first is scriptable render pipelines, including the Universal Render Pipeline and the High Definition Render Pipeline. The URP and HDRP are compatible with the new Shader Graph functionality that will allow you to build shaders visually instead of writing code.

The second big change is the addition of Visual Scripting. Visual Scripting is available as a free download from the Unity Store -- listed as Bolt Visual Scripting -- for 2019 and 2020 versions of Unity. Beginning with 2021.1, visual scripting is included in the Package Manager and ships with the Editor.

## Unreal

Unreal Engine has a slightly steeper learning curve than Unity (or arguably Godot Engine). What it gives in return is additional control, productivity, and what many consider to be a technically superior product. (Unity has made  strides in recent years to close the latter gap.)

Like Unity, Unreal works with the idea of a project. Metadata for the project is stored in a ```.uproject``` file, but the project contains all of the files and folders associated with it.

Unreal scenes are called *Levels*. A number of levels connected together will make up a game's *World*. Since levels are saved as ```.umap``` files, levels are often referred to as *Maps*. These terms are are often used interchangeably in the developer community, and are a common source of confusion for novice developers. Happily, the correct term is usually apparent in context.

 The [UE class hierarchy](https://unrealcommunity.wiki/basic-class-structure-0b7kv9n1) is extensive, and may not be as initially intuitive as the Unity class structure. For example, objects placed within levels are known as Actors, though the ```AActor``` class does not include a transform. Transforms are supplied by ```UActorComponent``` obects. Components typically do not appear in the world directly, but are contained in actor-derived objects.

 Actors that can be controlled by players or AI are known as Pawns (base class ```APawn```). Pawns with mesh, collision, and built-in humanoid movement are known as Characters (```ACharacter``` extends ```APawn```)

A good place to start learning Unreal Engine is the [*Your First Hour in Unreal Engine 4*](https://www.unrealengine.com/en-US/onlinelearning-courses/your-first-hour-in-unreal-engine-4) course on the Unreal Learn page.The course gives a brief overview of the environment's main features.

[Unreal documentation home page](https://docs.unrealengine.com/en-US/index.html) provides a starting point for Epic's online documentation.

[Unreal Online Learning](https://www.unrealengine.com/en-US/onlinelearning) organizes official Unreal tutorials and videos in one place, organized by domain, role, and level of expertise. An Epic account is required. The first time you log in, some indroductory courses will be added to your home page.

[Unreal Engine code](https://github.com/EpicGames/UnrealEngine) [is available on GitHub](https://www.unrealengine.com/en-US/ue4-on-github). (This does not mean that Unreal is open source. There are significant restrictions on what can be done with the code.) Unreal documentation includes instructions for creating additional C++ classes to define new types of Actors or Objects.

[Unreal Engine tutorials and sample projects](https://docs.unrealengine.com/4.26/en-US/Resources/). From Unreal Engine 4 Documentation.

### Tutorial

Start with [Your First Hour in Unreal Engine](https://learn.unrealengine.com/course/3756115). This will give you a brief tour of some of the editor and sample content. You will find other useful content at the [Unreal learning site](https://www.unrealengine.com/en-US/learn) and the Learn tab in the Epic Launcher.

In the Unreal getting started documentation, go through at least the [Level Designer Quick Start](https://docs.unrealengine.com/en-US/Engine/QuickStart/index.html), and [Introduction to Blueprints](https://docs.unrealengine.com/en-US/Engine/Blueprints/GettingStarted/index.html). [Unreal Engine 4 for Unity Developers](https://docs.unrealengine.com/en-US/GettingStarted/FromUnity/index.html) may also be helpful. Some of you (and you know who you are) may wish to work through the [Artist Quick Start](https://docs.unrealengine.com/en-US/Engine/Content/QuickStart/index.html).

### Blueprint

One of the more significant new features in Unreal is the Blueprint Visual Scripting system. Blueprint allows developers to create scripts in a visual environment, reducing or eliminating the need for Unreal developers to program in C++.

Blueprints can contain Components, (optionally) scripts, or may hold only data.
Blueprints are *compiled* scripts that tie into UE4's existing framework class hierarchy.
Blueprint is built on C++ code, meaning you can open and edit Blueprints in C++. Epic says Unreal and C++ play nice together, though there are some complications to be aware of if you intend to develop using both.

Types of Blueprints:
- Level Blueprint
- Class Blueprint



## Godot Engine

[Godot Engine](https://godotengine.org) is a free and open source engine gaining in popularity. Starting Godot Engine opens the Project Manager window.

[Godot Architecture](https://docs.godotengine.org/en/3.1/development/cpp/introduction_to_godot_development.html)  

### Godot Concepts

Godot is perhaps the most transparent of the engines we will study. The class structure is more explicit than in Unity, and more closely bound to the game development process. 

#### Scenes and Nodes

Godot contains in a single type hierarchy that Unity separates into scenes, gameobjects, and components. Nodes are the base units of the Godot hierarchy. A Node in Godot is a bit like a Unity GameObject. There are any number of node types with different functions, but all nodes have a common set of attributes:

- a name;
- a set of editable properties;
- the ability to receive a callback to process every frame (similar to MonoBehavior's Update method);
- the ability to be extended;
- the ability to be added to another node as a child.

A scene is a tree of nodes. (See the concept of a scene tree.) Scenes can be saved individually. They will have a ```.tscrn``` extension.

Saved scenes can be instanced into another scene like any other node. Multiple instances of the child scene can be added.

The system is built around the idea of instancing scenes.  Scenes in Godot act much like Unity prefabs, and lie at the heart of Godot's concept of game design. The idea is to create a scene for each visible element in a game, and then set parent-child relationships.

 Unreal also has a number of specialized hierarchies and components. Godot's developers believe the added flexibilty of this approach is worth any disadvantages it may carry. Godot developers recommend building a game using scenes as the basic building blocks of your game, in much the same way that Unity uses prefabs.

Spacial nodes are the base for 3D objects. Control is the base node for GUI elements, and Node2D for two dimensional objects. Spacial nodes have a local transform that manages, location, rotation, and scale. The local transform is relative to the node's parent, assuming the parent also inherits from Spatial.

3D models can be imported into Godot either as 3D scenes (https://docs.godotengine.org/en/stable/getting_started/workflow/assets/importing_scenes.html#doc-importing-3d-scenes) or as .OBJ files as mesh resources (i.e. assets). Meshes will use a MeshInstance node (https://docs.godotengine.org/en/stable/classes/class_meshinstance.html#class-meshinstance) for display in Godot. See more: https://docs.godotengine.org/en/stable/tutorials/3d/introduction_to_3d.html#doc-introduction-to-3d.

### Scripting

Godot currently supports four scripting languages: GDScript, VisualScript, C#, and C++. It also provides a facility for adding new languages. Only GDScript and VisualScript are integrated with the editor. Blending languages is possible.

GDScript syntax is very similar to Python (see the [GDScript Language Reference](https://docs.godotengine.org/en/3.1/getting_started/scripting/gdscript/gdscript_basics.html)).

Signals are similar to messages or events in other environments.

### Groups

Groups are like tags. YOu can add a node to any number of groups using either the Node panel or the add_to_group() function. You can notify all members of a group using SceneTree.call_group()
 example: get_tree().call_group("interface", "game_won")

 We can also get a list using

 ```get_tree().get_nodes_in_group ("enemies")```

Notifications are like signals but lower level. You will mostly not need them.

Make new nodes with .new() method.
## Important: GDScript is NOT garbage-collected. Must call free()
free() can cause the game to crash if blocked. To avoid this use Node.queue_free() to delete during idle processing.

![Godot Engine Project Manager Window](./img/project_window.png)

## Recommended Reading

Madhav Ch 1

### Tutorials

3D Plaformer Demo in example projects.

[Documentation Home Page](https://docs.godotengine.org/en/3.1/)
[Godot 101 Video Tutorial](https://www.youtube.com/watch?v=SQ7soQ-N-eQ).  A little slow at times.

https://conceptartempire.com/godot-tutorials/


