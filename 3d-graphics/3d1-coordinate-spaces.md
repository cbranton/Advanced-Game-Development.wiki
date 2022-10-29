# 3D.01-Coordinate spaces
## CSCI 315

## 3D objects

3D objects are typically modelled using 2D polygons. Triangles are the most common. They can tile any shape with relative ease, and are simple to draw. Each point on the corner of a polygon is a *vertex*. The coordinates and order of the vertices are all that is needed to recreate the shape. (The surface properties of the object are a different story, and are handled later in the pipeline.)

<!--![Toroid mesh][triangleMesh] -->
![The torus seen here is created using a series of circles connected by triangles. With enough triangles -- and some graphics tricks we will see later -- the shape will render as a smooth ring.](img/torusmesh.png)


#### Coordinate apaces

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


![In modeling programs, there is an origin that the model is drawn around (<em>model space</em>). Combining models into a scene requires converting their coordinates to a single, global coordinate system (<em>world space</em>)](./img/cube.png)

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
IF one axis is rotated 90 degrees into alignment with one of the others, a loss of one degree of freedom in rotation can result. This phenomenon is known as [*gimbal lock*](https://en.wikipedia.org/wiki/Gimbal_lock). It can be avoided by using *quaternions* for rotation. Quaternion rotation functions are avaiable in the major 3D game engines.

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

