# Level Design

Like other design (so far) it is about psychology/people.

Theory of affordances
https://80.lv/articles/defining-environment-language-for-video-games/

Level determines what and how many things a character can do — and how many they may try to do.

Look at real world spaces and count the possibilities.

Art and design should match.

## Level Design Document (LDD)

- Pitch a sequence of gameplay experiences
- Choose a setting (narrative dependencies)
- Determine scope (interiors, exteriors, custom assets, duration of play)
- Reference images (e.g. Pinterest board)
- 2D design of the playable space (very important)

Establish landmarks, player guides
Narrative (e.g. story chapter in a game story arc)
Conveying narrative moments though scripted event or cinematics

Gameplay "beats" -- areas and moments of play with differentiating player activities
Sometimes standardized by Rational Level Design (RLD): Reach, Find, Defeat, etc.

### 2D design
Maybe use greyscale values to differentiate heights. Simple colors for water, structures, etc. Arrow for player start. Star for ultimate goal.
Mark doors for enterable buildings, etc. Colors for locked vs. unlocked.
Beats (example). Look around and explore to first building. 2. explore and find locked door. 3. look for key. 4. explore some other place. beats may be combat, exploration, hazards. etc.

## Example

Suppose I decide to develop a 3D historical fantasy RPG platform puzzle combat-adventure game. (No comments about the wisdom of this decision.) My genre selection has a number of impacts on the design of my levels:

- the adventure aspect implies -- but does not require -- that my character will progresss from one location to another. Each location may host a "chapter" of the protagonist's story.
- combat requires suitable sites for the various attacks, ambushes, set-piece battles and other encounters planned for my story. Depending on the styles of play I wish to allow, it may also mean cover, paths for sneaking, sniping, and other stealth attacks, fortifications, etc.
- the platform aspect means that I will (usually) need obstacles, mechanics, and a level of verticality greater than other games might require.
- for the puzzles, I will need to ensure that I can reach the necessary elements to solve the puzzles and progress through the game. This requires harmony between my level design and puzzle dependency chart (a topic for another day). I may also wish to block physical progress through the story until specific challenges are solved or progress made. Depending on my strategy, I may wish to either spread the necessary elements along the path in order, or require players to backtrack and explore.
- the fantasy and historical aspects will affect everthing from architecture to transportation to weaponry. These will also have an impact on the organizational structure of any society that may exist in my game, which will in turn impact the level design. For example, feudal civilizations tend to be organized quite differently than modern democracies.

### The beginning

There are any number of places to start. Two popular choices are the story or the map. Story-based games tend to create levels that reflect the elements of the character's journey. The physical relationship betweent the elements can be tenous or contrived (e.g. existing on different levels connected by plane flights, train rides, or gaps in time.) Beginning with a map is often appropriate for open world games, especially those based on real world locations. Real world locations may also be used to supply structure to imagined environments. We will see this approach used in our example. In puzzle games the levels are often driven by the mechanics and challenges that the player must face.

There are a number of decision that should be made early, such as size and scale of the levels, number of levels needed, whether weather or other natural phenomena will play a role, and many others. We will skip over these at the moment in the interest of progress. (This is not an unusual appproach.)

We will start with Springfield MO to generate our map. Since we have a conflict-filled historical context (as yet undefined), we begin in an era of conflict for the area, the American Civil War. We will combine a map of the first battle of Springfield (credit the image) with a modern map showing elevation data for the area.

## Level Blockouts
### Creating a "gym"
A gym is a term used by level designers to describe a level used for exploring game mechanics or content. Generally uses simple geometry, materials, and characters.

Unreal:
World settings: default pawn
Useful keyboard shortcuts - edit preferences
- cycle transforms
- show only selected
- mesh edges

Snap settings - enable grdd snapping; add grid sizes if you want (e.g. 25).

### Developer materials
Based on game mechanics
- grid materials that match snap settings
- instances show design intent.
Show clarity of designer intention
Colors can indicate game mechanics
- red for fall death
- yellow for vaultable cover
- colors for exploding barrels, locked doors, etc.

Local material depends on mesh local space. Maintains size on each side regardless of size.

World material projects at constant world location. Useful for floors -- avoid "z-fighting."

Base material - locked UV coordinates. Will scale with mesh.

### Geometry brushes
Come in basic shapes -- additive and subtractive
Edit and add developer materials
Really good for blockouts -- rapid prototyping, simple filler geometry for gaps in meshes.
Good method for creating proxy static meshes.

Brush editing mode
change vertices
extrude

For static mesh proxies
- building for metrics and scale
- easily reusable modular pieces
- apply materials
- adjust UV properties on brush surfaces
- export geometry as static mesh
- set up collision on mesh

Proxy is a placeholder determining dimensions and geometry. Later replaced by assets created by an environement artist.

Proxies
- don't require 3D modeling software
- exported as FBX and opened in modeling package as a reference for final modeling
- built to match game mechanics and architectural scale

Start with character scale
- collision capsule height is the important metric
  - 196uu, 90uu tall, jump 140uu, crouch 110uu
  - character jump x distance 4m

Architectural scale
- height of a building story 4m
- floor depth between stories 1 m
- wall depth .25m
- door height 

Box brush 4x4 wall

## Tips for 3D levels
- orthographic projection for building scenes


## Tutorials and resources
[Exploring Level Design for Game Development (Unreal course)](https://learn.unrealengine.com/course/3754334?r=False&ts=637694630050979350)

[Creating a Level Blockout for Game Development](https://learn.unrealengine.com/course/3754335?r=False&ts=637694927395061934)

### Environments: more than level design
[Reading the Game: In 'Mass Effect,' The Story Starts With The Spaceship](https://www.npr.org/2021/05/28/1000580256/reading-the-game-in-mass-effect-the-story-starts-with-the-spaceship)


Roguelike level generation: https://learn.unity.com/tutorial/level-generation?projectId=5c514a00edbc2a0020694718

Marching Squares cave generation with cellular automata: https://learn.unity.com/tutorial/generating-content?projectId=5c514ac8edbc2a0020694815# 


Water: https://www.youtube.com/watch?v=XhSp8nFLUi4

Realistic house and forest:
https://www.youtube.com/watch?v=_-fzj3TzlWU

https://www.youtube.com/watch?v=vrDh6gEbVis