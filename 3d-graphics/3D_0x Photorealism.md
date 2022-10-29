# 3D Graphics
## CSCI 315

## Rasterization is the process of turning objects into pixels

The process of converting 3D objects in a model into pixels on a screen is called *rasterization*, aka *3D rendering*, or just *rendering*. Modern computers have a graphics processing unit (GPU) that can do most rasterization. We just have to tell the GPU what we want to draw and where.

The rasterization process includes a series of approximations, assumptions, and optimizations. Each can interact in unintended ways with the scence, creating *graphical artifacts*.

## Building the graphics pipeline

The *pipeline* design pattern applies the same set of operations to each element in a data set. The result of one operation is used as the input for the next. The *3D graphics pipeline* begins with the geometrics primitives in a scene. The output is a color for each pixel on the screen(s).

3D objects are typically modelled using 2D polygons. Triangles are the most common. They can tile any shape with relative ease, and are simple to draw. Each point on the corner of a polygon is a *vertex*. The coordinates and order of the vertices are all that is needed to recreate the shape. (The surface properties of the object are a different story, and are handled later in the pipeline.)

<!--![Toroid mesh][triangleMesh] -->


<figure class="image">
  <img src= "./img/torusmesh.png" alt="{{ Torus mesh }}">
  <figcaption> The torus seen here is created using a series of circles connected by triangles. With enough triangles -- and some graphics tricks we will see later -- the shape will render as a smooth ring.</figcaption>
</figure>

The pipeline steps are:
1. Modeling and transformation
2. Camera transformation
3. Lighting
4. Projection
5. Clipping
6. Scan conversion (rasterization)
7. Texturing and fragment shading

The result is a color value for each pixel in the rendered scene.

#### A word about coordinate apaces

A *coordinate space* provides a frame of reference to the scene.
Each coordinate space has its own origin and axes. The output of many of our pipeline steps will change the coordinate space of the input.

The most important coordinate spaces for 3D rendering are:
- Model
- World
- View/camera
- Projection

## Modeling and transformation
The first rendering step transforms geometric objects from their local coordinate system -- known as *model space* -- to a scene-wide coordinate system called *world space*. This is accomplished with the aid of *transformation matrices*.

 Three coordinates are typically used to specify a model in the world, each represented by a 3D coordinate (i.e. x,y,z):
- **Position**, the coordinate of the model's origin relative to the world's origin;
- **Orienation**, the rotation of the object around each of the three primary world axes;
- **Scale**, the size of the object in world space in each of the model's three (local) dimensions.

In model space, position and rotation are generally zero in all three dimensions, and scale is one. Vertices require only a position coordinate, expressed relative to the model's origin.

<figure class="image">
  <img src= "./img/cube.png" alt="{{ Torus mesh }}">
  <figcaption>In modeling programs, there is an origin that the model is drawn around (<em>model space</em>). Combining models into a scene requires converting their coordinates to a single, global coordinate system (<em>world space</em>).</figcaption>
</figure>


### World Space Transformation
World space is defined relative to the game world. Objects in model space are transformed to a specific position and orientation in the world. To transform into world space, we use matrices. We begin with a 3x3 matrix to store the 3D *vectors* representing position, orientation, and scale.

We will add a fourth component to our 3D vector, creating 4x4 matrices of [homogenous coordinates]("*").

The fourth component is the *w*-component, which has the following properties:

- *w* is usually either 0 or 1:
- If *w* = 1, the 3D vector is a position (i.e. a point)
- If *w* = 0, the 3D vector is a vector

####  Transform Matrices

The 4x4 matrices defined above allow us to readily transform vertex vectors from model space to world space. This is turn creates an efficient way to translate (move), rotate, and scale models in world space.

#### Scale

![Scale matrix](img/scalematrix.png)

Assume we have a 4D vector *p = [x y z w]* representing the position of a vertex, and a vector *s =[Sx Sy Sz Sw]* representing the scale in each dimension. If we create a 4x4 matrix with the *S* values on the main diagonal and multiply *p*, we get:

_x' = x\*sx + sy*0 + sz\*0_

*y’ = x\*0 + y\*sy + sz\*0*

*z’ = x\*0 + y\*0 + z\*sz*

_v’ = (x*sx, y\*sy, z\*sz)_


Note that each component of the new vector will be equal to the original component multiplied by the corresponding scale component. If sx = sy = sz, the scaling is uniform.


#### Rotate

Rotation reorients the objects local axes in world space. There is a different rotation matrix for each coordinate axis. The matrix is equal to the identity for the axis of rotation.


![Rotate matrix](img/rotatematrices.png)



### Euler Angle Problems

Difficult to do arbitrary rotations:
We can't just point in a direction; we have to figure out the correct rotation about coordinate axes.
We can't rotate about an arbitrary axis.

Difficult to interpolate between orientations.

Euler angles can have gimbal lock.
IF nne axis is rotated 90 degrees into alignment with one of the others, a loss of one degree of freedom in rotation can result. This phenomenon is known as [*gimbal lock*]("https://en.wikipedia.org/wiki/Gimbal_lock"). It can be avoided by using *quaternions* for rotation. Quaternion rotation functions are avaiable in the major 3D game engines.

Gimbal Lock
Quaternions
Can be used for lots of things, but for 3D graphics they are used to represent arbitrary rotations.
We use unit quaternions (length of 1).
Have a vector and scalar component.
Given an arbitrary axis and an angle of rotation, we can construct a quaternion:
Quaternion Advantages
Can perform an arbitrary rotation

Only use four floating point values (as opposed to 16 with a matrix)

Smoothly interpolate
Other Quaternion Properties
To rotate by quaternion q and then quaternion p, multiply p * q, using the Grassman product:




To invert a unit quaternion, negate the vector component.
Identity quaternion:



**Example**

#### Translate

Translation moves each point in 3-space by a set amount. Does not work if *w = 0* because vectors have no position.

![Translate matrix](img/translatematrix.png)


#### Order of Transforms
The order in which you apply the transformations matters. In general, when using row-major vectors, you want:

*WorldTransform = Scale × Rotation × Translation*

in that order.


If we translate and then rotate, we will orbit around the origin:

![Tranlate then rotate](img/translatethenrotate.png)


## Camera transformation
If we wish to move our point of view in the scene, we need a point of reference for the 3D to 2D projection. In most cases we will also want to apply *perspective* to the scene. The coordinate space associated with this transformation is known as *eye space*. Its origin and orientation are represented by an abstraction called a *camera*. 

![Camera Space](img/cameraspace.png) Photo © York/fotolia


Mapping world space to eye space is a matter of reorienting the coordinate axes using the position and orientation of the camera.

One way to construct the camera transformation matrix is a *look-at* matrix, using four vectors to place and orient the camera in space:

![Look-at matrix](img/lookatmatrix.png)



__L = Left
| U = Up
| F = Front
| T = Translation__


### CreateLookAt

```Javascript
function CreateLookAt (Vector3 eye, Vector3 target, Vector3 Up)
   Vector3 F = Normalize (target – eye)
   Vector3 L = Normalize (CrossProduct(Up, F))
   Vector3 U = CrossProduct (F, L)
   Vector3 T
   T.x = -DotProduct(L, eye)
   T.y = -DotProduct(U, eye)
   T.z = -DotProduct(F, eye)

   // Create and return look-at matrix from F, L, U, and T   ...
end
```

## Lighting
Apply local lighting and color to vertices according to material.
We will come back to this one.

## Projection transformation
Once the coordinate space is aligned with the camera (view) and lighting is applied, we flatten the 3D space into a 2D space. The resulting *projection space* forms the basis of our screen view.

There are any number of ways to convert a 3D space to 2D. The two most common ways (by far) are:
- Orthographic: to depth perception. (Objects further away from the camera are the same size.)
- Perspective: true 3D depth perception.

### Orthographic Projection

In an orthographic projection, all objects are at the same apparenty distance. Near and far planes limit the objects that are rendered.

<figure class="image">
  <img src= "./img/orthographicprojection.png" alt="{{ Orthographic projection }}">
  <figcaption>Top-down view of an orthographic projection (a), and the resulting 2D image
onscreen (b).</figcaption>
</figure>



### Perspective Projection
In a perspective projection, the view begins at a point and expands at an angle theta, known as the *field of view* (FOV). Nearer objects subtend a relatively greater proportion of the FOV, making them appear larger. FOV is the angle around the camera that is visible in the projection. It defines the width of the plane (screen) at a specific distance

<figure class="image">
  <img src= "./img/perspectiveprojection.png" alt="{{ Orthographic projection }}">
  <figcaption>Top-down view of a perspective projection (a), and the resulting 2D image onscreen (b).</figcaption>
</figure>




### Orthographic Projection Matrix


![Orthographic Projection Matrix](img/orthographicprojectionmatrix.png)


__width = Width of view  
height = Height of view  
near = Distance from camera to near plane  
far = Distance from camera to far plane__


### Perspective Projection Matrix

![Perspective Projection Matrix](img/perspectiveprojectionmatrix.png)


Note that the w-component of a vertex multiplied by this matrix will no longer be one. The perspective divide takes each component of the transformed vertex and divides it by the w-component.

fov = Field of view angle


## Clipping

Now that we have our objects projected into two dimesions, we will remove vertices that will not have an impact on the scene. This includes shapes that are outside of the viewport in the *x* or *y* direction, as well as any that are beyond the far clip plane or closer than the near clip plane in the camera's *z* axis. This process is known as *clipping*.

### Culling 

*Culling*, also known as *backface culling*, eliminates faces from the scene facing away from the viewer (i.e. camera). Each triangle of a closed shape -- a cube, for example -- has outside faces and inside faces. If one of the faces can be seen, the other necessarily cannot. Culling removes the unseen face of the polygon.

## Scan conversion (rasterization)
Rasterize 2D objects into pixels
interpolate values as we go

## Texturing and fragment shading
Pixel fragment shader computes RGBA value for each pixel
result is output to the frame buffer. What is the frame buffer, you ask?


## Shading
Determines:
Where we compute the bidirectional reflectance distribution function(BRDF). The BRDF is a function that characterizes how color reflects from a surface at different angles. 
We use the BRDF to fill in the polygon surfaces between the vertices.

### Flat Shading

Color entire triangle the same

Calculate BDRF at a single point
usually the center of the triangle

Easy, but does not look particularly good

### Gouraud Shading
Compute BRDF at each vertex
Interpolate colors between the vertices

<figure class="image">
  <img src= "./img/gouraudshading.png" alt="{{ Gouraud Shading }}">
  <figcaption>Object drawn with Gouraud shading.</figcaption>
</figure>



### Phong Shading (not the same thing as Phong reflection model!)
Interpolate vertex normals between vertices
Compute BRDF at every pixel

<figure class="image">
  <img src= "./img/phongshading.png" alt="{{ Gouraud Shading }}">
  <figcaption>Object drawn with Phong shading.</figcaption>
</figure>



### Depth Testing: Determining Visibility

Clipping and culling are based on the scene geometry and the properties of individual objects. *Depth testing* ensures that objects closer to the viewer are drawn in front of those farther away.

Perhaps the simplest way to achieve this is to use the *painter's algorithm*. The painter's algorithm sorts scene objects by distance from the viewer, and draws them in descending order. Nearer objects are drawn over objects that are farther away.

The painter's algorithm has a lot of overdraw — redrawing the same pixel multiple times per frame. To use it in 3D scenes, we would have to sort every triangle back to front.
To make things worse, the camera is dynamic, so we would have to re-sort every frame!

Worse yet, the painter's algorithm can fail to draw the scene correctly. For example, there is a possibility in 3D that no one triangle is the furthest back.

<figure class="image">
  <img src= "./img/paintersalgorithmfailure.png" alt="{ Painter's algorithm failure with overlapping polygons }">
  <figcaption>The painter's algorithm can fail in 3D scenes when polygons overap. </figcaption>
</figure>

[Image by Wojciech Muta](https://commons.wikimedia.org/w/index.php?curid=3651919)

One popular way to avoid the pitfalls of the painter's algorithm is to use **z-buffering**.

We create a new screen-sized buffer called the z-buffer. It stores the depth of every pixel that is drawn.

As we draw pixels in the scene, we only draw it if the depth stored in the z-buffer is greater than the depth of the current pixel.

<figure class="image">
  <img src= "./img/zbuffer.png" alt="{ Sample scene and zbuffer }">
  <figcaption>A sample scene and its corresponding z-buffer..</figcaption>
</figure>



#### Z-Buffering Pseudocode

``` javascript
// zBuffer[x][y] grabs depth at that pixel

foreach Object o in scene
   foreach Pixel p in o
      float depth = calculate depth at p
      if zBuffer[p.x][p.y] > depth
         draw p
         zBuffer[p.x][p.y] = depth
      end
   end
end
```


Some objects may not be written to the z-buffer. For example, we will want to render objects that appear behind transparent objects, so we might choose not write the latter to the z-buffer.




## Example 3D Game Object Representation

``` java
class 3DGameObject
   Quaternion rotation
   Vector3 position
   float scale
   function GetWorldTransform()
      // Order matters! Scale, rotate, translate.
      Matrix temp = CreateScale(scale) *
                    CreateFromQuaternion(rotation) *
                    CreateTranslation(position)
      return temp
   end
end
```

## GPU Architecture

[triangleMesh]: img/torusmesh.png

## Photorealism

Why? 75% of images in Ikea catalog are renders. Money and time and things one cannot do otherwise. Movies, tv, architecture, marketing, fashion, games ... all want photorealism.

Four building blocks:
- modelling 
- materials
- lighting
- post-processing

Materials and lighting most often carry the weight. Modelling often has a greater impact when dealing with humanoid characters.

### Modelling

Matching the proportions and form of the real object.
1. Keep it in real world scale. Look up sizes
2. Sharp edges don't exist in the real world. Use the bevel tool to round corners.
3. User real world reference -- especially when modelling. Photos aren't usually enough.
4. Know your anatomy. Skeletons, muscles, all of it. (Watch out for photos of people with makeup.) (Scott Eaton facial anatomy course.)

### Materials

When the shading and textures match the real world. 

1. Use physically accurate shaders. (Plastic: gloss, diffuse, fresnel)
2. Consider (local) variance in materials. Often especially pronounced at high angles. Also variance in color. Conclusion: use PBR maps. (Used for "physically based rendering" shaders.)
3. Surface imperfections. Every surface has them. Overlays represent imperfections -- dust, dirt, fingerprints, fading ...

### Photorealistic Lighting

Light that matches the color, direction, and intensity seen in real life.

1. Use real world direction, even if off camera.
2. Use the correct color (temperature). Use Blackbody temperature node in rendering graph instead of just picking a color.
3. Don't forget the reflections. Include objects behind the camera (including the sky). HDR environment lights are cool.

### Post-Processing

Recreating imperfections from real life cameras. Know a little something about photography.

1. Glare. (Lens flare, e.g.) There is a node in the Blender compositor.
2. Motion blur. Most obvious in low light conditions because shutter has to stay open longer. (Check a box in the Blender render panel.)
3. Depth of field. Camera settings with good cameras. Should always be on in Blender. Eyedropper lets you set focus.
4. Chromatic aberration. Artifact of uneven diffraction. Shows up most often with light through a dark object. More pronounced in cheap lenses. Modern coatings can alleviate this. *Easy to abuse*
5. Barrel distortion. Everything captured with a camera has a slight bend to it. Comes from lens curvature. Wider the lens the greater the distortion.

Everything beyond this is about following referents.



## References
[Unity Manual: Culling and Depth Testing](https://docs.unity3d.com/Manual/SL-CullAndDepth.html)

[Photorealism Explained](https://www.youtube.com/watch?v=R1-Ef54uTeU)
