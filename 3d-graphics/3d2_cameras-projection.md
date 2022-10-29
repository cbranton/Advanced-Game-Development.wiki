# 3D Graphics Part 2: Cameras and Projections
## CSCI 315

## What we know so far

- Rasterization (aka *rendering*) is the process of converting 3D objects in a model into pixels on a screen.
- Rendering operations are organized using the *pipeline* design pattern. The pipeline steps are:
  1. Modeling and transformation
  2. Camera transformation
  3. Lighting
  4. Projection
  5. Clipping
  6. Scan conversion (rasterization)
  7. Texturing and fragment shading

- The first rendering step transforms geometric objects from their local coordinate system -- known as *model space* -- to a scene-wide coordinate system called *world space*. This is accomplished with the aid of position, scale, and rotation *transformation matrices*.

## Camera transformation

Once we have our model(s) positioned in world space, we need to establish our point of view in the scene to make the 3D to 2D projection. In most cases we will also want to apply *perspective* to the scene. The coordinate space associated with this transformation is known as *eye space*. Its origin and orientation are represented by an abstraction called a *camera*.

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



## References
[Unity Manual: Culling and Depth Testing](https://docs.unity3d.com/Manual/SL-CullAndDepth.html)

