# Table of Contents

# Material Slots

There are 3 types of materials that accept textures, water, lava and glass. There can be up to 4 varieties of each, to assign these textures you simply use the material suffixed with a numbr from 1 to 4. eg `water1`, `water2`, `water3`, and `water4` would let you set textures for the water types.

## Water

	texture water "Diffuse"
	texture 1     "normals"
	texture 1     "waterfall"
	texture 1     "waterfall normals"

The normals are used for refractions and for generating additional wave distortions on the water alongside vertex animation.

## Lava

	texture lava "Diffuse"
	texture 1    "normals"
	texture 1    "waterfall"
	texture 1    "waterfall normals"

## Glass

	texture glass "normal"

# Texture Slots
## Texture Types

* 0 - Creates a new texture slot
* 1 - Adds undefined extra textures
* n - The normal map.
* z - Heightmap (grayscale), this replaces the alpha channel of the normal map!
* g - glow texture.
* e - This is used to explicitly set an envmap. The path is identical to a skybox's.
* s - specularity map (grayscale) - defines the shininess of textures.

Note that type e textures,

## Shaders
When configuring textures, you can utilise assorted shaders with the `setshader` command, and further configure it with `shaderparam` commands. You could use this for example to alter pulse glow frequency.

### Available Parameters

#### glowcolor
Defines a colour multiplier for glowmap textures, allowing for easy adjustment of the colour. The values are not clamped.

#### pulseglowcolor
For pulse shaders, defines the colour the glowmap will gradually shift to (and back). The colour  isn't clamped.

#### pulseglowspeed
A value in hertz of how often pulseglow shaders will transition from the original colour to the pulsecolour and back. High values lead to flickering.

#### envscale
Multiplies the colours of environment maps.

#### triplanarbias
????

#### specscale
Multiplies the shininess of the texture in correspondence to light sources.

#### parallaxscale
Adjusts the 3D effect of a texture with a valid heightmap. The first parameter defines how much the surface looks like it's coming out of the ground, and the second how deep it looks to go.

### List of Shaders

#### stdworld
stdworld is the base shader for rendering textures onto geometry.

Textures
* 0 - Diffuse

Parameters
* None

#### glowworld
glowworld renders a simple diffuse texture with a glowmap.

Textures
* 0 - Diffuse
* g - Glowmap

Parameters
* glowcolor (1, 1, 1)

#### pulseglowworld


#### envworld
Used for drawing reflective on a simple diffuse texture.

Textures
* 0 - Diffuse
* e - Environment Map

Parameters
* envscale (1, 1, 1)

#### envglowworld

Textures
* 0 - Diffuse
* g - glowmap
* e - Environment Map

Parameters
* envscale (1, 1, 1)
* glowcolor (1, 1, 1)

#### envpulseglowworld

Textures
* 0 - Diffuse
* g - glowmap
* e - Environment Map

Parameters
* envscale (1, 1, 1)
* glowcolor (1, 1, 1)
* pulseglowspeed (1)
* pulseglowcolor (0, 0, 0)

#### triplanerworld
????

Textures
* None?

Parameters
* triplanarbias (0.3, 0.3, 0.3)

#### triplanerdecalworld
????

Textures
* d? - decal overlay?

Parameters
* triplanarbias (0.3, 0.3, 0.3)

#### bumpvariant shaders

The bumpmap enabled shaders have many variants, The variants can be summarised via the pattern, in which each `[]` pair is treated as an optional component.

	[triplaner[decal]]bump[env][spec[map]][parallax[[pulse]glow]world

Triplanar Textures
* None?

Triplaner Parameters
* triplanarbias (0.3, 0.3, 0.3)

Triplanardecal Textures
* 1? - Decal overlay?

Triplanardecal Parameters
* triplanarbias (0.3, 0.3, 0.3)

Bump Textures
* n - RGB normalmap

Bump Parameters
* None

Env Textures
* e - Optional environment map

Env Paramaters
* envscale (1, 1, 1)

Spec Textures
* s - specularity map

Spec Paramaters
* specscale (6, 6, 6)

Specmap Textures
* s - specularity map

Specmap Paramaters
* specscale (6, 6, 6)

Parallax Textures
* n - RGBA normal map; or
* z - grayscale heightmap to replace normal map's alpha channel.

Parallax Paramaters
* parallaxscale (0.06, -0.03)

Glow Textures
* g - glowmap

Glow Paramaters
* glowcolor (1, 1, 1)

Pulseglow Textures
* g - glowmap

Pulseglow Parameters
* glowcolor (1, 1, 1)
* pulseglowspeed (1)
* pulseglowcolor (0, 0, 0)

## Properties

### grass
### scroll
### offset
### rotation
### scale
### layer
### decal
### alpha
### color
### refraction
### smoothgroups
Set via `texsmooth`, the command takes two parameters, the first defines the smooth group this texture is to be a part of, the second defines the smoothing angle. This affects normal generation for shadowing. Lower angles generally correspond with coarser/sharper shading.

A value of less than 0 will use ther current value of the smoothgroup. `smoothangle` can also be used with the same synta to explicitly set the smoothgroup's smoothing angle; this will not associate it witth any textures though.

# Virtual Slots
Virtual slots are variants created dynamically during editmode as the user invokes assorted vcommands. These are garbage collected and saved with the map, and are therefore not transferable.

Note that all these commands behave differently when vdelta is in effect. You can use vdelta by nesting the commands inside a vdelta block, eg `vdelta [vcolor .5 1 1]`.

You can also reset a texture to its vanilla state with `vreset`

## Properties

### rotation
### offset
### scroll
### scale
### layer
### decal
### alpha
### color
### refraction
### Shader parameters
For a general guide on what shader parameters are available and what the do, see the Shaders section up above.

`vshaderparam` lets you override a single shader parameters for a texture, for example you could adjust the glowcolor of a suitable texture like so `vshaderparam glowcolor 1 0 0`. When combined with `vdelta`, `vshaderparam` can override multiple shader attributes. eg `vdelta [vshaderparam glowcolor 1 0 0; vshaderparam pulseglowcolor 0 1 0]`.


