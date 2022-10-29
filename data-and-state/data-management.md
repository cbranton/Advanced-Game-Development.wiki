# Data management

Building a larger game requires careful planning and management of several types of information. You must consider the size of the data elements, their volatility (time between changes), ownership, and a host of other factors. The process begins with data used to develop the game.

## Assets and tools
- size
- ownership, licensing, and storage/distrbution restrictions
- tool chains are important for 2D games. They are *critical* for 3D games.

### Code
- source control
- branches
- labeled versions
- patches
- naming and style conventions

## In-game data
- prefabs and scriptable objects
- procedural data
- game state
- inventory, e.g.

### Example: Checkpoints

Checkpointing is one of the simplest ways to preserve game state. Checkpoints essentially reduce a game to one current saved state. If the player character dies, or the game program is shut down and restarted, play resumes at the checkpoint last passed by the player character.

In practice, checkpoints are typically implemented as triggers. There may be some visible indication or the checkpoint may be completely invisible. When the player touches the trigger it becomes the current checkpoint. If the game is interrupted, play resumes at that checkpoint.

One of the most consequential design decisions with checkpoints concerns exactly which game states will be reset when the player dies. Will defeated enemies respawn? Are collected items replaced or do they stay in the player's inventory? Do mechanics (for example, puzzles or hazards) reset? These decisions are important because every element that will reset must be associated with the checkpoint in some way. We will see why below.

Linear games can often get away with checkpoints that are strictly location-based. When they are used in more open games, it is necessary to limit the elements reset by the checkpoint or associate the checkpoint with story elements as well as location. For example, suppose I need to collect a special weapon to defeat a boss. In a linear game, meeting the boss implies that I have the weapon I need. In an open world game, this is not necessarily the case. 

### Simple checkpoint design

1. Create a CheckPoint prefab with colliders. Mark them as triggers.  
2. Define a singleton CheckPointManager class that keeps a list of checkpoints and a reference to the current checkpoint.
3. Create a RespawnController class. This will be attached to every GameObject that needs to be reset. It should have a reference to the checkpoint to which it is attached.
4. Create events for the following occurences:  
  a. when the player character triggers a checkpoint  
  b. when the player character dies (or the game is reset for another reason.   
  c. when a checkpoint respawns.
5. Subscribe the CheckPointManager to the first two events. These will be used to track the current checkpoint and trigger a respawn. Subscribe the RespawnController to the last event. This should reset the affected objects.

This design requires you to add a checkpoint to each respawnable object manually. Since the objects (loot boxes, enemies, traps, etc.) are responsible for respawning themselves, it is important *not to destroy them* while they might still be needed. Instead. deactivate them using the SetActive function. 

This method will work for small games, but it is not particularly scalable. It does not lend itself easily to procedural generation of assets, and it could leave large numbers of unneeded objects in your game. For larger or more complex games, we will want a different method.

References  
[Unity: how to design a simple check-point system](http://spacelizardstudio.com/devblog/index.php/2016/02/26/unity-how-to-design-a-simple-checkpoint-system/) from Space Lizard Studios.

## Now the hard part -- what to save and how to track it

Now that we have (for example) checkpoints, it is relatively simple to restore GameObjects when resetting a scene without reloading it. But if we want to save data between scenes, or between executions, there is more we need to know.

Assume I have entered a new environment (let's say a building) that is structured as a separate scene. Perhaps there is a single exit that returns me to the previous scene. When I return to that scene I need to restore the state that existed when I entered the building. In particular, the checkpoints I have already passed should not be reloaded into their previous state.

In a strictly linear game this is not much of an issue. If every checkpoint has an integer index (to use a simple example), and passing one checkpoint means you have passed all of the lower numbered ones, you can use that index to determine which checkpoints' assets are reset and which are deactivated or not loaded. If the game is not linear we will need to track which checkpoints have been visited and which have not.

Of course, we could always just make our whole game and eliminate the problem. Unfortunately, we will likely introduce another issue, namely that we may end up with a very large number of dynamic objects -- enemies, loot boxes, puzzles, etc. To ensure adequate performance we will need to keep some of these objects either unloaded or inactivated. Luckily, the same type of solution we just discussed will work for this option, too.

To generalize this idea we can view our game as a set of environments. Environments contain -- among other things -- dynamic objects that are associated with them. There may be other associations, like story elements, that have associations with the objects as well, but the idea is the same. Saving the game means saving the state of each environment that has been changed since the game began. Loading the game restores each environment to its saved state.

### Data formats

Binary vs text:

How data, such as level information, game objects in the world, and so on, is stored

Can use a binary format
Contains data that's mostly unreadable by a human
Example: PNG

Or can use a text-based file that contains standard characters
Example: XML


Text based:
- Easy to tell what changed between versions
- Much more “source control friendly”
- Slow to parse/load

Binary:
- Difficult to tell what changed between versions, especially if used for something such as level data
- Efficient to load

One approach is to support both. During development, files are saved as text. There is a baking process that converts this text-based data to binary. The shipped/released version of the game reads in binary data.

Text-based formats:
- ini: Headings and settings
- XML: good for hierarchies. Can use schemas to specify/validate files
- JSON: faster to parse than XML. Easy translation to Javascript, Python, others.
- YAML
- custom

Binary:
- databases
- images


References  
(https://videlais.com/2021/02/25/using-jsonutility-in-unity-to-save-and-load-game-data/)  
(https://medium.com/@madisonkarrh/serialize-entire-gameobjects-in-unity-803a1c942cfa  )

## Engine

- data caching 
- data structures (containers)
- data-oriented design: design that actively considers data organization in memory; designing data and code to maximize use of GPU parallelization; other overloads


User data
- gameplay
- preferences
- personalized gaming (it's coming)

Sources:
Madhav Ch 11

[Old (2014) Unity tutorial on data persistence.](https://www.youtube.com/watch?v=J6FfcJpbPXE). Some content still relevant, as are some of the comments.

https://www.gamasutra.com/blogs/MichaelKissner/20151120/259561/Writing_a_Game_Engine_from_Scratch__Part_3_Data__Cache.php

[Unity Manual entry for JSON serialization](https://docs.unity3d.com/Manual/JSONSerialization.html). 

https://gamedevelopment.tutsplus.com/articles/what-is-data-oriented-game-engine-design--cms-21052 

https://danielsefton.com/2016/05/developing-a-data-oriented-game-engine-part-1/

[Stack Overflow question on simple text encryption](https://stackoverflow.com/questions/9031537/really-simple-encryption-with-c-sharp-and-symmetricalgorithm)

[Using Windows Data Protection API for simple encryption](https://docs.microsoft.com/en-us/dotnet/standard/security/how-to-use-data-protection). Works only on Windows. The status of [encryption on Mono](https://www.mono-project.com/archived/cryptography/) is currently not clear. There is not a single perfect answer here. One option is to create a (e.g.) JSON save function and pass the result through a binary serializer/deserializer or encryption algorithm. The last piece would likely need to be platform-dependent or third party. For initial development it could be an empty stub.
