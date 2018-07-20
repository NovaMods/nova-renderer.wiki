# Available textures
GUI textures are put into an atlas, like entity or terrain textures

Nova uses a number of textures. They are as follows:
- GUI
- minecraft:textures/gui/options_background.png
- Font
- Terrain Color
- Terrain Normalmap 
- Terrain Data
- Entities Color
- Entities Normalmap
- Entities Data
- Items
- World Data
- Particles
- Weather
- Sky
- minecraft:textures/environment/end_sky.png
- minecraft:textures/environment/clouds.png

Here's a list of all the texture in each texture atlas:
### GUI
- All the textures in the `assets/minecraft/textures/gui` folder, except for `options_background.png`
- `assets/minecraft/textures/misc/unknown_pack.png`
- `assets/minecraft/textures/misc/unknown_server.png`
- `assets/minecraft/textures/misc/vingette.png`
- `assets/minecraft/textures/misc/pumpkinblur.png`

### Terrain Color
- All the textures in `assets/minecraft/textures/blocks` whose names do not end in `_s` or `_n`

### Terrain Normalmap
- All the textures in `assets/minecraft/textures/blocks` whose names end in `_n`

### Terrain Data
- All the texture in `assets/minecraft/textures/blocks` whose names end in `_s`

### Entity Color
- All the textures in `assets/minecraft/textures/entity` whose names do not end in `_s` or `_n`
- All the textures in `assets/minecraft/textures/models/armor` whose names do not end in `_s` or `_n`
- All the textures in `assets/minecraft/textures/painting` whose names do not end in `_s` or `_n`

### Entity Normalmap
- All the textures in `assets/minecraft/textures/entity` whose names end in `_n`
- All the textures in `assets/minecraft/textures/models/armor` whose names end in `_n`
- All the textures in `assets/minecraft/textures/painting` whose names end in `_n`

### Entity Data
- All the texture in `assets/minecraft/textures/entity` whose names end in `_s`
- All the textures in `assets/minecraft/textures/models/armor` whose names end in `_s`
- All the textures in `assets/minecraft/textures/painting` whose names end in `_s`

### Items
- All the textures in `assets/minecraft/textures/items`
- All the textures in `assets/minecraft/textures/map`
- `assets/minecraft/textures/misc/enchanted_item_glint.png`

### World Data
- All the textures in `assets/minecraft/textures/colormap`
- All the textures in `assets/minecraft/textures/effect`
- `assets/minecraft/textures/misc/shadow.png`
- `assets/minecraft/textures/misc/underwater.png`

### Particles
- All the textures in `assets/minecraft/textures/particle

### Weather
- `assets/minecraft/textures/environment/rain.png`
- `assets/minecraft/textures/environment/snow.png`

### Sky
- `assets/minecraft/textures/environment/sun.png`
- `assets/minecraft/textures/environment/moon_phases.png`

### Font
- All the textures in `assets/minecraft/textures/font`

Textures whose name begins with `minecraft:` are simply textures loaded from the Minecraft jar, no processing applied.

# Using Textures
Textures are bound in different ways depending on your shading language.

In GLSL 120 and HLSL, the textures are bound based on their name. This is the way Optifine Shaders and Bedrock Shaders work. 

In GLSL for Vulkan, the textures are bound based on their descriptor set and their binding within that set. The texture name is irrelevant. The descriptor sets and binging points are listed below. While I have tried to keep each texture in the same descriptor set across shaders, the different requirements of each shader mean that I didn't always succeed.

## Textures bound in shadow shaders:
| Descriptor Set | Binding | Texture | 
|---|---|---|
| 0 | 0 | noisetex |
| 2 | 0 | Color |
| 2 | 1 | Normalmap (if available) |
| 2 | 2 | Data (if available) |
| 2 | 3 | Lightmap (if available) |
| 3 | 0 | Custom texture 1 |
| 3 | 1 | Custom texture 2 | 
| 3 | 2 | Custom texture 3 | 
| 3 | 3 | Custom texture 4 |

## Textures bound in opaque gbuffers shaders:
| Descriptor Set | Binding | Texture |
|---|---|---|
| 0 | 0 | noisetex |
| 2 | 0 | Color |
| 2 | 1 | Normalmap (if available) |
| 2 | 2 | Data (if available) |
| 2 | 3 | Lightmap (if available) |
| 3 | 0 | Custom texture 1 |
| 3 | 1 | Custom texture 2 | 
| 3 | 2 | Custom texture 3 | 
| 3 | 3 | Custom texture 4 |
| 4 | 0 | shadow/shadowtex1 |
| 4 | 1 | watershadow/shadowtex0 |
| 4 | 2 | shadowcolor0 |
| 4 | 3 | shadowcolor1 |

## Textures bound in transparent gbuffers shaders:
| Descriptor Set | Binding | Texture |
|---|---|---|
| 0 | 0 | noisetex |
| 2 | 0 | Color |
| 2 | 1 | Normalmap (if available) |
| 2 | 2 | Data (if available) |
| 2 | 3 | Lightmap (if available) |
| 3 | 0 | Custom texture 1 |
| 3 | 1 | Custom texture 2 | 
| 3 | 2 | Custom texture 3 | 
| 3 | 3 | Custom texture 4 |
| 4 | 0 | shadow/shadowtex1 |
| 4 | 1 | watershadow/shadowtex0 |
| 4 | 2 | shadowcolor0 |
| 4 | 3 | shadowcolor1 |
| 5 | 0 | gaux1 |
| 5 | 1 | gaux2 |
| 5 | 2 | gaux3 |
| 5 | 3 | gaux4 |
| 6 | 0 | depthtex0 |
| 6 | 1 | depthtex1 |
| 6 | 2 | depthtex2 |

## Textures bound in deferred, composite, and final shaders:
| Descriptor Set | Binding | Texture |
|---|---|---|
| 0 | 0 | noisetex |
| 2 | 0 | gcolor/colortex0 |
| 2 | 1 | gdepth/colortex1 | 
| 2 | 2 | gnormal/colortex2 |
| 2 | 3 | composite/colortex3 |
| 3 | 0 | gaux1/colortex4 |
| 3 | 1 | gaux2/colortex5 |
| 3 | 2 | gaux3/colortex6 |
| 3 | 3 | gaux4/colortex7 |
| 4 | 0 | shadow/shadowtex1 |
| 4 | 1 | watershadow/shadowtex0 |
| 4 | 2 | shadowcolor0 |
| 4 | 3 | shadowcolor1 |
| 5 | 0 | gdepthtex/depthtex0 |
| 5 | 1 | depthtex1 (if using) |
| 5 | 2 | depthtex2 (if using) |

## Textures bound in deferred light shaders:
| Descriptor Set | Binding | Texture |
|---|---|---|
| 0 | 0 | noisetex |
| 2 | 0 | gcolor/colortex0 |
| 2 | 1 | gdepth/colortex1 | 
| 2 | 2 | gnormal/colortex2 |
| 2 | 3 | composite/colortex3 |
| 3 | 0 | gaux1/colortex4 |
| 3 | 1 | gaux2/colortex5 |
| 3 | 2 | gaux3/colortex6 |
| 3 | 3 | gaux4/colortex7 |
| 4 | 0 | gdepthtex/depthtex0 |
| 4 | 1 | depthtex1 (if using) |
| 4 | 2 | depthtex2 (if using) |

## Accessing texture units
### GLSL 120
If you're using GLSL 120, you'll have to use the naming conventions laid down by the Shaders Mod. Nova will inject `layout` statements into your code when it transpiles your shader to GLSL for Vulkan

### GLSL for Vulkan
Add `layout(set = x, binding = y)` statements to your texture uniform variables, where `x` is the binding point of the texture you want to use. For example, to access the color texture, normalmap, and data texture you'd have a block like:

```glsl
layout(set = 2, location = 0) uniform sampler2D colorTexture;
layout(set = 2, location = 1) uniform sampler2D normalmap;
layout(set = 2, location = 2) uniform sampler2D dataTexture;
```

