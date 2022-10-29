# Artificial Intelligence in games

  - Cameras and point of view (introduction)
  - Animation
  - Terrain
- Procedural generation
  - spheres assignment
- Game audio and music (Ch 6)
- Ballistics
- AI and NPCs (Ch 9)
  - State
  - Navigation and pathfinding

## Characters in Unreal

Controller (AI or Player)
Pawn
Character is a subclass of Pawn with movement implemented and a skeletal mesh.
AI Framework, Gameplay Framework
Replication (look at this in programming class).
Character movement component does most of anything you would ever want to do. (It might be too complex for lots of people or tile-based things.)

Controller/Pawn/Character
- body vs brain setup

Player Controller receives Input. Input can create Actions or Axis events.

Camera: cameras are cool. Camera Manager manages all the cameras in the world. If not using a Spring Arm, we can use CalcCam or ViewTarget.

AI: Behavior Tree. Also has BlackBoard, Perception System (See and hear), Environment Query System (experimental).

Navmesh (look in world building class). Navmesh agents. NavLink Proxies (connect areas that would normally be disconnected), NavAreas (NavModifiers), NavFilters. Movement Component, Crowd Manager.

Replication network. I can replicate any Actor that I own. (Can hook to networking framework).

Gameplay Framework: PlayerState, GameMode

Advice:
- don't fight the system -- understand it.
- can have different controllers and swap for different control schemes
- can be used for auto-testing (AI controller on main character)
- Character vs Pawn : if you have collision and skeletal mesh and movement it should almost always be a character
- Movement component is huge; deeply configurable; decoupled from decision-making; room for creating custom movement nodes. (There is a movement component specifically for projectiles.)
- Input think actions and not buttons. Avoid BluePrint consumption of actions.
- Behavior trees: more than one per character or subtrees. Quite fast. Decouple data processing from decision-making.
- Character: react animations; EventGraph; Sockets; AnimNotifies (notifications from animation system).
  - physics asset on character: capsules can be used for: Interaction and overlap; blocking; physics behavior; shadowing.

## Recommended Resources

 Madhav Ch 9

## Resources

[Artificial Intelligence for Games](https://www.oreilly.com/library/view/artificial-intelligence-for/9780123747310/), Millington and Funge.

[Artificial Intelligence and Games](http://www.gameaibook.org/book.pdf), Yannakakis and Togelius. 2018.

[Unreal Character Kickstart](https://learn.unrealengine.com/course/3537798)
