# 3D Graphics 04: Physically Based Rendering
## CSCI 315

## What exactly is physically based rendering (PBR)

Physically based rendering is a rather loosely-defined set of techniques in computer graphics that seek to render a scene in a way that models the flow of light through the real world. The goal of PBR is often to achieve *photorealism* in rendered scenes, though [this is not a requirement](https://www.fxguide.com/fxfeatured/monsters-university-rendering-physically-based-monsters/). Many of the techniques used in PBR have been known for decades. Relatively recent advances in computer graphics technology and theory have led to rapid adoption of PBR techniques in commercial products.

## Diffusion and Reflection: "Everything is shiny"

The PBR approach uses a more detailed thinking about the behavior of light and surfaces. Traditional rendering techniques often differentiate between reflective and non-reflective surfaces, largely because rendering reflective surfaces requires additional processing to account for indirect (bounce) lighting.

 A reflective, or *specular* surface will bounce at least some of the light that strikes it toward the opposite side of the surface normal, like a ball thrown against a wall. PBR starts with the idea that virtually all surfaces reflect some light in this way. Even some highly reflective surfaces will not appear mirrorlike if the surface is not uniformly smooth. Variations in surface normals will cause the light to scatter. Consider wet sand as an example. The individual crystals may shine in sunlight, but their random orientations mean the surface does not appear reflective.

 Not all of the light that hits an object will be reflected from the surface. Some will penetrate into the illuminated object (more on this later). This light will either be converted to heat or scatter inside the object. This *diffuse light* is sometimes called *subsurface scattering*. Since surfaces generally absorb and scatter different frequencies of light differently, this diffuse color will generally be the apparent color of the object. In other words, diffuse light reflected or emitted from a surface doesn't travel in any particular direction. 


## Translucency and Transparency

Some materials -- like skin or  wax -- have more complicated diffusion characteristics. In these cases a the shape and thickness of the object will need to be considered. If they are thin enough, light may scatter through to the back side -- these objects/materials are considered *translucent*. For materials like glass, where diffusion is even lower, scattering is minimal and entire images can pass through intact. The optical properties of these *transparent* objects are different enough from “close to the surface” diffusion that special shaders are usually needed.

Skin is an interesting example, both because of its optical properties and because it is so important to realistic rendering of people. Human skin consists of several layers, each with different scattering properties. Achieving a realistic look may require rendering skin in 2 or 3 layers.

<!--![Rendering skin in layers](./img/skin-rendering.png)-->

<figure class="image">
  <img src= "./img/skin-rendering.png" alt="{{ Rendering skin in layers }}">
  <figcaption> Image from <em>Computer Organization and Design, ARM Edition</em>, Patterson and Hennessy.</figcaption>
</figure>

## Energy Conservation

This brings us to an important principle underlying PBR shading. We start with the idea that an object cannot emit more light than the amount that fell on it. This is referred to in the shading world as "conservation of energy". One immediate conclusion we can draw is that *reflection and diffusion are mutually exclusive*. Diffuse light is necessarily light that penetrated the surface, and therefore failed to reflect.

We can enforce this rule in a shading system by subracting reflected light before diffuse shading occurs. Highly reflective surfaces will have relatively little diffuse light, and surfaces with bright diffusion will necessarily not be very reflective.

## "Metalness"

Electrically conductive materials like metals have physical and optical properties that make them interesting as a class of materials:

- they tend to be more reflective than non-conductors (insulators). Conductors often reflect as much as 60-90% of direct light, whereas insulators are usually in the range of 0-20%.
- the reflections of some conductors may appear tinted, due to a variation in reflection across the visible specturm. This effect is evident in materials like gold, copper, and brass. Insulators as a general rule do not show this effect; their reflections are uncolored.
- electrical conductors will usually absorb rather than scatter any light that penetrates the surface. This means that in theory conductors will not show any evidence of diffusion. In practice there is often corrision or residues on the surface of metals that will scatter small amounts of light.

These differences between metals and just about everything else have led some rendering systems -- including Unreal Engine 4 -- to adopt “metalness” as a direct input. You specify the degree to which a material is metallic, rather than specifying the albedo & reflectivity explicitly. This *metalness workflow* is seen by some as a simpler means of creating materials, though is not characteristic of all physically-based rendering.

## Fresnel

It is hard to have any comprehensive discussion of light reflection without the name of [Augustin-Jean Fresnel](https://en.wikipedia.org/wiki/Augustin-Jean_Fresnel) coming up. In the computer graphics context, we are mostly concerned with how light is reflected at different angles of incidence. 

We have known for a long time that light striking a surface at a grazing angle is more likely to reflect than be absorbed. Shaders have accounted for this *Fresnel effect* for some time. PBR shaders make some important corrections to the way this effect is calculated.
- for all (sufficiently smooth) materials, reflection becomes total at extreme angles. In other words, the visible edges of any material will act as a perfect, uncolored mirror. This may not be intuitively obvious, but the physics are not ambiguous about this.
- a related observation is that the gradient (rate of change in reflectivity) doesn't change much from material to material. This means that, if I know the base reflectivity of an object, and the angle of incidence, I can calculate the Fresnel effect fairly accurately without knowing anything else about the material!

The ultimate effect of this is that artist input to calculating the Fresnel effect can be minimized in most cases. The shader can account for it using pre-existing properties.

Notice that we said "sufficiently smooth" at the beginning. The big "except for" in this whole discussion is that the Fresnel effect reduces quickly as the surface becomes less smooth. Which brings us to ...

## Microsurface 

As we have mentioned before, reflection and diffusion are dependent on the orientation of the surface. In rendering we obtain base orientation from the mesh polygons. Smaller details can be filled in using normal maps. While systems using these two components can render diffusion and reflection quite well, there is a piece missing.

Most real object surfaces have tiny imperfections -- cracks, bumps, and grooves too small to be seen without magnification, and definitely too small to capture at any reasonable resolution. Despite being invisible to the eye, these tiny features affect diffusion and refraction of light.

These *microsurface* features have the most notable effect on reflection. Diffuse light is already non-directional, so unless a microsurface includes a discernable pattern, it will not unduly affect diffusion.

Fortunately, it is not necessary for us to describe or process these features explicitly. We can get good results by specifying a general degree of roughness (aka gloss or smoothness), specified either as a texture or a constant. Gloss mapping is not a new concept, but there are some specific areas where PBR systems improve upon the previous state of the art.

Increasing roughness means that a reflective surface will spread its reflected light across a greater area, giving larger and dimmer reflective highlights. This is a direct consequence of our conservation of energy principle, since the amount of reflected light must remain the same overall.

One of the most important results is that we can now see a direct relationship between surface roughness and the apparent brightness of reflections. Placing variations directly into a gloss map will automatically create the relative intensity variations that we would see in real life.

Further, studies of real life materials show that reflectivity values do not vary widely among similar materials. The variations in apparent brightness can be mostly attributed to surface roughness. PBR systems will handle these variations automatically.


## Terminology

Very few of the properties or inputs to PBR pipelines are new to rendering. Many have been divided or characterized differently, leading to changes in terminology. For example, specularity is primarily specified through a combination of "metalness" and "roughness" parameters. Below are some common terms and concepts:

- **Energy conservation**: we begin with the assumption that an object cannot reflect more light than it receives.
- **Albedo** is the base color of a material. An albedo map defines the color of diffused light. In PBR systems, an albedo map will not usually include directional light or ambient occlusion. These will be defined elsewhere.
- **Microsurface** defines how rough or smooth a material surface is. This can be specified by a roughness map or its inverse, a gloss map. Energy conservation is used here to ensure that rougher materials show wider, but dimmer specular reflection.
- **Reflectivity** is the percentage of light that a surface reflects. Reflectivity maps define how reflective a surface is when viewed head on. Fresnel defines reflectivity at large angles.
- **Fresnel** is the percentage of light that a surface reflects at grazing angles. This is approximated automatically by the BRDF in most PBR systems.
- **Ambient Occlusion** represents large scale occluded light (e.g., shadows). It is usually baked from a 3D model.
- **Cavity** map represents small scale occluded light (e.g., pits in a surface). It is generally baked from a 3D model or normal map.
- **Photogrammetry** is the process of extracting physical data by recording and processing real photographic images (and similar electromagnetic phenomena). Motion capture is an application of photogrammetry familiar to game developers. 

For photorealistic effects it is important to get material parameters taken from real world objects under laboratory conditions. One popular source for materials is the [Quixel Megascans service](https://marmoset.co/wp-content/uploads/2014/01/materialref03.png), which is free to use in Unreal Engine 4.

## Specular vs Metalness workflows

There is a good overview of this differences in [this YouTube video](https://www.youtube.com/watch?v=mrNMpqdNchY&t=11s) from CG Cookie.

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


## References

[Basic Theories of Physically Based Rendering](https://marmoset.co/posts/basic-theory-of-physically-based-rendering/)

[Physically Based Rendering: From Theory to Implementation](https://www.pbrt.org/)

[Real Shading in Unreal 4](https://blog.selfshadow.com/publications/s2013-shading-course/karis/s2013_pbs_epic_slides.pdf)

[Wikipedia: Physically based rendering](https://en.wikipedia.org/wiki/Physically_based_rendering)
