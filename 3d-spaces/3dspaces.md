# 3D Spaces

Working in 3D is more than 50% harder than working in 2D. 

## Vision

https://en.wikipedia.org/wiki/Visual_system

https://en.wikipedia.org/wiki/Visual_system#/media/File:Human_visual_pathway.svg

### Vocabulary
- Retina
- Fovea centralis

### Cues to third dimension

- binocular vision for close objects
- parallax
- relative size
- occlusion
- shadows/light
- many, many more

The first only works for stereoscopic systems (3D, VR). The next three dominate the game space. (Light changes are only recently possible with our technology.)

## Coordinate systems

A *coordinate space*  (aka coordinate system) provides a frame of reference to the scene.
Each coordinate space has its own origin and axes. 

Coordinate systems are normally classified as y-up or z-up, and right-handed or left-handed. To see why, start with the positive x axis pointing to the right, and either the positive y or z axis pointing up from the viewer's position. The remaining axis will point either toward (right-handed) or away from (left-handed)  the viewer. The "handedness" also determines the direction of positive rotation ()

Unity uses a left-handed, y-up coordinate system. Unreal uses a left-handed, z-up coordinate system. Godot Engine uses a right-handed, y-up coordinate system. (The reasons for the differences could be the basis for a course of their own. Suffice it to save that dealing with different coordinate systems will be a feature of 3D software development for the foreseeable future.) OpenGL uses a y-up left-handed coordinate system while DirectX uses a y-up right-handed system. Positive rotation in right-handed systems is normally counter-clockwise around the axis of rotation, and clockwise in left-handed systems.

## Modeling and transformation
Placing 3D objects into a scene typically transforms them from their local coordinate system -- known as *model space* -- to a scene-wide coordinate system called *world space*. This is accomplished with the aid of *transformation matrices*.

 Three coordinates are typically used to specify a model in the world, each represented by a 3D coordinate (i.e. x,y,z):
- **Position**, the coordinate of the model's origin relative to the world's origin;
- **Orienation**, the rotation of the object around each of the three primary world axes;
- **Scale**, the size of the object in world space in each of the model's three (local) dimensions.

In model space, position and rotation are generally zero in all three dimensions, and scale is one. Vertices require only a position coordinate, expressed relative to the model's origin.


## Tips for working in 3D
- orthographic projection for building scenes


Water: https://www.youtube.com/watch?v=XhSp8nFLUi4

Realistic house and forest:
https://www.youtube.com/watch?v=_-fzj3TzlWU

https://www.youtube.com/watch?v=vrDh6gEbVis

Godot vector math wiki entry: https://docs.godotengine.org/en/stable/tutorials/math/vector_math.html#doc-vector-math

## Recommended resources

Madhav Chapter 3 as background

## Resources:

Metastage Performance Library: https://metastage.com/metastage-performance-library/
 
Visual Effects Society: https://www.visualeffectssociety.com/
