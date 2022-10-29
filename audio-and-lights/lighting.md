# Lighting for 3D Graphics
## CSCI 315

[Refer back to the 3D graphics notes](https://drury.instructure.com/courses/3660/files/773435?module_item_id=268976)

Compute lighting value at each vertex

Depends on color, material, local lights
RGBA Color Space
Separate channels for red, green, blue, and alpha (or transparency).

Common implementation is 1 byte per channel, or 4 bytes per pixel.

Often expressed as values from 0.0f to 1.0f.
RGBA Color Space
Vertex Attributes
Information that is stored for every vertex

Common attributes:
- Color
- Texture coordinates
- Vertex normal

Texture Mapping uses (u,v) coordinates to represent position of texture on polygon.

Vertex Normals can be the average of the normal of all adjacent polygons, or can be different depending on which polygon the vertex is a part of
Winding Order determines which way the normal faces. Drawing with the wrong winding order can cause polygons to disappear!

Lights add visual interest to the scene.

Some lights affect the scene as a whole:

- Ambient Light: a uniform amount of light applied evenly to every side of every object in the scene
- Directional Light: has no position, but is emitted from a specific direction. Directional light Effects every object in the scene, but only illuminates one side of each object.

Some lights affect only parts of the scene:

- Point light: set at a specific point and emanates in all directions. Often the intensity of the light has a fall-off as the camera gets further from it.
- Spot light: like a point light, but has a limited angle of effect.

## Lighting in Unreal

### Light Actors
- Directional Light
- Point Light
- Spot Light
- Sky Light (Sky light is ambient lighting)

- Common properties (metadata)
  - Intensity, Color, Intensity Units, Attenuation Radius
  - can also use temperature
  - cast shadows, effects world, visible

- Light Intensity Units
- Static and dynamic lighting
  - Light mobility
    - Static, Stationary, Movable : real time or baked lighting
