# Index

- [Opening a VFX](#opening-a-vfx)
- [VFX UI](#vfx-ui)
  - [VFX attributes](#vfx-attributes)
  - [Saving](#saving)
- [VFX shaders](#vfx-shaders)
  - [Declaring uniform variables](#declaring-uniform-variables)
  - [Common functionalities](#common-functionalities)
  - [Compute shader](#compute-shader)
  - [Vertex shader](#vertex-shader)
  - [Fragment shader](#fragment-shader)
- [Example](#example)

----

# Opening a VFX

1. Click on **Add VFX**. 

![](https://github.com/arnoGalvez/VkRuna/blob/master/images/wiki/add-vfx.png)

2. Using the newly opened file explorer, navigate to the desired folder. To open a VFX, select it, then click on **OK** at the bottom left of the panel. To create a VFX, type its name in the text field at the bottom of the panel, then click on **OK**.

![](https://github.com/arnoGalvez/VkRuna/blob/master/images/wiki/vfx-explorer.png)

# VFX UI

![](https://github.com/arnoGalvez/VkRuna/blob/master/images/wiki/vfx-ui.png)

## VFX attributes

_Elements marked with a ♻ need the user to use the **Reload** button to actually update the VFX._

* **Capacity** ♻:

The number of particles. Note: Will be set to the smallest multiple of 32 that is greater than the supplied value.

* **Life min/max**:

The minimum and maximum lifetime of a particle, in seconds. Whenever a particle is instantiated, its life is set to a number randomly picked in this interval.

* **Spawn rate**:

The number of particles to spawn per second. The total number of particles will not excess capacity.

***

* **Particle attributes** ♻:

Add a particle attribute of some type. Each particle attribute translate to a field in the **Particle_t** structure exposed in shaders.
Click on the type to change it. Click on the text input field to set attribute name. Click on ➖ to remove the attribute.

***

* **Pipelines** ♻:

A VFX relies on two pipelines to update particles and to render them: a compute and a graphics pipeline.

The **compute pipeline** is made of a compute shader (file extension must be .comp).  
The **graphics pipeline** is made of a vertex shader and a fragment shader (file extensions must be .vert and .frag respectively).  
To change a shader, click on its path, then choose one using the file explorer.

Every uniform variables declared in a shader custom block will be listed on the UI, they can be changed in real time, without the need to hit reload.


## Saving

To save a VFX, click the **Reload** button to make sure attributes marked with a ♻ are updated, then click on the **Save** button.

***

# VFX shaders

## Declaring uniform variables

Uniform are declared using a custom block syntax. They will be exposed in the UI.
Two types are supported: **vec4** and **color**. Under the hood, **color** is a vec4, so access its components accordingly.
```glsl
${beg
   vec4 my_vec;
   color my_color;
end}
```

_Note_: Do not comment a custom block, just remove it, or it will still be detected by the dumb parser !

## Common functionalities 

These functions and variables are accessible in all shaders:

```glsl
// Time between the last frame and this one.
float GetDeltaFrame();
// Time elapsed since application started.
float GetTime();
// Variable holding the projection matrix.
mat4 globals.p;
// Variable holding the view (or camera) matrix.
mat4 globals.v;

// This struct is filled according to what particle attributes were declared (see the VFX attributes section for an explanation on particle attributes)
struct Particle_t;

float GetCapacity();
float GetLifeMin();
float GetLifeMax();
```

## Compute shader

Two functions with the following prototypes need to be declared. **Init** is called when a particle is instantiated, **Update** is called every frame to update a particle.
```glsl
void Init(inout Particle_t particle);
void Update(inout Particle_t particle);
```

These functions are available to use in a compute shader:
```glsl
uint GetParticleID();
float GetLife();
```

## Vertex shader

A function with the following prototype needs to be declared. **VertexMain** returns a screen position that will be used to initialize _gl_Position_.

```glsl
vec4 VertexMain(Particle_t particle);
```

## Fragment shader


A function with the following prototype needs to be declared. Typically, you want to add an _out_ variable to write to the framebuffer. 

```glsl
layout (location = 0) out vec4 fragColor;

// update fragColor in this function
void FragmentMain();
```