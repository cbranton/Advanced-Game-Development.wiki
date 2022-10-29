# 3D Graphics: Texture Mapping and Materials

## CSCI 315

## Textures

So far we have looked at objects that are a single color. *Textures* are patterns that describe color variations within a 3D polygon. Textures can add visual detail to the surfaces of 3D objects.

## Texture mapping

To use a texture on a 3D surface we must *apply* it to the mesh. This process is known as *texture mapping*, and is typically applied during scan conversion. The process requires a conversion function (mapping) from the texture to the model's coordinate system (model space). When a point in the model is converted to image space, the corresponding texture coordinate is looked up and applied as the base color of the pixel.



<!--![Toroid mesh][triangleMesh] -->


<figure class="image">
  <img src= "./img/torusmesh.png" alt="{{ Torus mesh }}">
  <figcaption> The torus seen here is created using a series of circles connected by triangles. With enough triangles -- and some graphics tricks we will see later -- the shape will render as a smooth ring.</figcaption>
</figure>

Texture mapping happens in three stages:
- parameterization
- mapping
- filtering

### Texture parameterization

The first stage is to decide *where* on the 3D object the texture (image) colors should go. This process is known as *texture parameterization*.

- unfold the surface
- create an atlas


In model space, position and rotation are generally zero in all three dimensions, and scale is one. Vertices require only a position coordinate, expressed relative to the model's origin.

<figure class="image">
  <img src= "./img/cube.png" alt="{{ Torus mesh }}">
  <figcaption>In modeling programs, there is an origin that the model is drawn around (<em>model space</em>). Combining models into a scene requires converting their coordinates to a single, global coordinate system (<em>world space</em>).</figcaption>
</figure>

### Texture mapping

Interpolating the texture coordinates for pixel values within polygons. Lighting and shading is then applied.

### Texture filtering

We need to sample the texture to compute the color at each pixel. Perspecitve effects can lead to artifacts. Aliasing is a particular problem.

We can use mipmaps (precomputed filters) or summed area tables to reduce the runtime cost of filtering.

## Texture mapping applications

- modulation textures scale the result of the lighting calculation.
- illumination mapping maps texture values to a surface material parameter.
- bump/normal mapping applies a custom normal or offset to simulate 3rd dimension.
- environment mapping (e.g., skybox). Texture values are reflected off of surfaces.
- image-based rendering maps photgraphic textures onto polygonal models to simulate detail.
- solid textures are indexed by 3D location. Can be stored or computed on the fly (e.g., Perlin noise).

## References

[Princeton University CS 426 lecture slides](https://www.cs.princeton.edu/courses/archive/spring20/cos426/lectures/Lecture-15.pdf)
