# Game state management: checkpoints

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


