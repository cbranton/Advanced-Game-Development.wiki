# Sound design

Producing audio data is beyond the scope of this class. We can talk a little about it if there is interest.

## Source data

- consider copyright status of sounds and derivative works
- playback: common to preload sound effects and stream longer sounds (like dialog and music).
- in addition to source data, a 3D sound system needs to store *metadata* like falloff and priority.

## Sound cues

- more than a little confusion about the meaning of "cue" (see signaling theory, behavioral science, theater). For our purposes, a cue is an event that causes an action to happen. In this case, it causes one or more sounds to play. We use cues instead of playing sounds directly to allow (for example) one of five random footfalls to play when the "footstep" cue is generated.
- cues and their corresponding sounds my be held in JSON files or similar semi-structured storage.
- there may be situations where sound cues may cause different sounds to play based on game state. For example, footfalls may sound different on different surfaces, or when the player is sneaking. A system of *switchable cues* can allow the system to map a single cue to multiple sounds (or sets of sounds) based on value of a given state variable.

## 3D sound

- 2D sound is more often than not positionless. 3D sound is not.
- at any one time, a game will have one *listener*. It may have any number of *emitters*. All have a position and orientation in space. Placement of the listener is an important consideration. This is generally straightforward for first person shooters, but often not so for third person games or games with multiple characters.

## Digital Signal Processing
Way beyond the scope of this class, but we can talk about a couple of the more common effects:

- **reverb**: echo for indoor spaces
- **pitch shift**: commonly used for doppler shift and distance
- **compression**: make loud things softer and soft things louder
- **low pass filter**: also may be used for distant sounds, but definitely good for the "explosion hurt my ears" effect.

## Regions
We often localize effects to simulate acoustics of different areas. Convex regions are best.

## Common sound effects

- Doppler shift: frequency change as objects move toward or away from the listener.
- sound occlusion: no direct path. sound is muffled.
- sound obstruction (diffraction): no direct path, but can bounce. Sound may arrive at ears at different times.
- can detect these conditions with a set of vectors. (See Fresnel acoustic diffraction).

## Audio in Unreal

Assets (Ambient and Procedural from Marketplace)

Much to do with the content browser. Column view especially valuable. 16 bit sounds required. Reference Viewer tells us where sounds are used. Sound cues. Use naming system to allow isolation of certain types of sounds (like a solo button). Console: 'audiosolosoundwave'

## Audio Volumes and Reverb

6 takes us to the cave. Acoustics that simulate a good approximation of sound in space is important. Audio volumes help define reverb and occlusion.
console: 'AudioSoloSoundClass'
Reverb send in sound class and attenuation.

Engine Content: 
1. Locate the View Options button in the lower right corner of the Content Browser, and click it to expand the submenu.
2. Make sure the checkbox in front of “Show Engine Content” is checked.
3. An Engine Content folder should now appear in the Browser view.

Audio Volume priority determines which is used when they overlap. Higher number takes precedence.

What if spaces change (e.g. wall is destroyed.) Swap reverb effect when change is made. In blueprint:
Get reference to Audio Volume, Make Reverb Setting -> Set Reverb Setting. Only problem is that it is immediate. Other method would be to stack multiple audio volumes and Enable/Disable them as needed. You can use Fade Time of Audio Volume to crossfade.

## Dynamic Occlusion

Ambient Zone function of audio volumes. Exterior Settings tell us what to do with sounds that come from outside. Interior Settings tell us what to do with sounds that are inside. Can also add filtering (e.g. LPF). 

Make sure sound class has Apply Ambient Volumes enabled in class Details.
You may want to not apply this functionality to important sounds.

Can dynamically change Audio Zones settings at runtime similar to the way we do reverb. Make Interior Settings in Blueprint.

GetInteriorSettings ->Break -> Make -> Set

Can also do occlusion with raycasting -- better for occlusion by specific objects (pillars, cars, etc.). Attenuation occlusion. Occlusion Trace Channel determines what will be used for the raycast.

---- Line Trace by Channel node in Blueprint
Let's us look at things. 

You can set some things to be excluded from occlusion. For example, small object that would occlude visibility but not sound. Look at mesh actor collision settings. Can break things with custom settings. Better to create custom trace channel. (Look in Engine Collision settings.)

## Dynamic mixing

- Create a "listen mode"
- Sound classes - can be set with cues or waves
- Mix groups or bus
- "Epic audio heirarchy" from the sample
- Sound classes are assets
- Sound class mix -- can adjust multiple classes at once. Can set duration and fade out. Tripgger mix with Push Sound Mix Modifier
- "Mushroom detective" lets me highlight things when I get close or something else happens.
- Audio volumes control reverb and some occlusion -- settings are in sound class.


## Ambient sounds and

### Area loops

Crucial for immersion and emotional context (i.e., mood). They are the audio background, so it is often good to work them in first.
- Sound Attenuation assets. Can override sound or cue attenuation for individual instances.
- Attenuation shapes: sphere, box, capsule, cone.
console: 'statsoundsdebug'
Spatialization: "to pan or not to pan." Usually don't use in area loops. Can be distracting. To get it in surround sound, enable spatialization and set falloff distance something.
Using sound cues: make them less loopy. Asset. Edited with node-based approach. Mixer node; wave player; Mixing sounds of different lengths will change the overall sound. Can also play one sound at different pitch -- asynchronous loops. Modulator node.

### Source loops

Spatialized looping sounds. Can use blueprints that include sounds with visual asset.
Play when silent -- keeps sound from starting over when it gets in range. It costs a voice, so don't use it too much.
Virtual loops update rate determines how often the engine checks to see if the player is in range.

### Random one shots

Sound cue editor: select a bunch and preattach to a random selector. Looping, Random delay. Can make several copies and run them through a mixer to hide the delay. Keep in mind how many voices you take up. 32 is the typical max.

### Switching sounds for fake occlusion

Things don't really stop sounds from travelling. Audio volumes can do this. Another approach is to switch sounds. 
- create a trigger; Create a fade out when player hits it. Flip/flop goes back and forth.
- activation -- set it to something else. 

### Sequenced approaches

Procedural approach -- procedural sound design different from procedural audio. Concatenator chains together sounds. Pick random components and group them into sound events. Animals and systems of objects will occasionally make small patterns  of sounds.

Random node  
Random with/without replacement. Can set weights (probabilities) of choice.

### Layered approaches

Combine separate elements of single sounds and combine them randomly. Example, rifle shot. Can leave some inputs blank if I want some not to play all the time (ricochet). Can also decomposite a sound (like with filters).

### Modulation approaches

Modulation of pitch and volume. Enveloper node can vary volume and pitch over time.

### Audio triggers

Good way: create a blueprint actor. Slow way -- put stuff in the level blueprint. Do Once with Delay reset.
- add collision.
- add event in event graph
- location is GetActorLocation
- Random Bool with Weight to only play part of the time

Adaptable Audio Triggers:

- create variables to swap out sound and random weights. make them public and they will be in the Details panel.
- change extents in the construction script so that you can see them update.
- maybe change collider type. add different collisions and switch between them with a variable.
TODO: this should be in the sample.

### Player oriented sound blueprint

Spawn the sounds around the player instead of some set location in the world.

- start with the adaptable above
- start a timer by function name (clear when we leave)
- spawn one shots in a random place near the player
- POS test visualizer

Can also use Actor Forward, Right, and Up vectors to spawn sounds that accommodate rotation.
- enum blueprint
- variable categories to help organize them in Details panel.

## Next steps

Download some game levels and populate them with sound. Good practice and portfolio pieces.

## Sources

[Ambient and Procedural Sound Design](https://learn.unrealengine.com/course/3547811)

## Additional Resources

[Game Audio Implementation Links and Resources](http://gameaudioimplementation.com/biblinks.php)