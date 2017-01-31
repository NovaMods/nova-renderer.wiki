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
- All the textures in `assets/minecraft/textures/models/armor` whose names end in `_n`
- All the textures in `assets/minecraft/textures/painting` whose names end in `_n`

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
The textures in Nova are bound to texture units. In gbuffers shaders, the color texture is always bound to texture unit 0, the normalmap to texture unit 1, and the data texture to texture unit 2. For shaders which do not support normalmapping, such as `gbuffers_basic` and `gui_text` to name a couple in the default shader setup, no garuntees are made about the contents of texture units 1 and 2.

In composite and final shaders, the framebuffer attachments are bound in order to texture units 0 - 7. `colortex0` is in texture unit 0, `colortex1` is in texture unit 1, etc. The depth textures are bound to texture unit 8 (`gdepthtex`/`depthtex0`), texture unit 9 (`depthtex1`), and texture unit 10 (`depthtex2`)

The shadow textures, which are available when you're not drawing GUI elements, are bound to texture units 16 - 23. The solids shadowmap is bound to texture unit 16, the transparent shadow map (if used) is bound to texture unit 17, then the shadow color attachments are bound in order to texture units 18 - 23.

Custom textures will be bound to texture units 24 - 79. The exact texture unit they're bound to depends on the order that they're declared in your shader (in GLSL 120) or the binding point you specify (in GLSL 450)

## Textures bound in gbuffers shaders:
| Texture Unit | Texture |
|---|---|
| 0 | Color |
| 1 | Normalmap (if available) |
| 2 | Data (if available) |
| 3 | Noise texture |
| 4 | Lightmap |
| 16 | shadow/shadowtex1 |
| 17 | watershadow/shadowtex0 (if using) |
| 18 | shadowcolor0 |
| 19 | shadowcolor1 |
| 20 | shadowcolor2 |
| 21 | shadowcolor3 |
| 22 | shadowcolor4 |
| 23 | shadowcolor5 |

## Textures bound in composite and final shaders:
| Texture Unit | Texture |
|---|---|
| 0 | gcolor/colortex0 |
| 1 | gdepth/colortex1 | 
| 2 | gnormal/colortex2 |
| 3 | composite/colortex3 |
| 4 | gaux1/colortex4 |
| 5 | gaux2/colortex5 |
| 6 | gaux3/colortex6 |
| 7 | gaux4/colortex7 |
| 8 | gdepthtex/depthtex0 |
| 9 | depthtex1 (if using) |
| 10 | depthtex2 (if using) |
| 16 | shadow/shadowtex1 |
| 17 | watershadow/shadowtex0 (if using) |
| 18 | shadowcolor0 |
| 19 | shadowcolor1 |
| 20 | shadowcolor2 |
| 21 | shadowcolor3 |
| 22 | shadowcolor4 |
| 23 | shadowcolor5 |

## Accessing texture units
### GLSL 120
If you're using GLSL 120, you'll have to use the naming conventions laid down by the Shaders Mod. Nova will inject `layout` statements into your code when it transpiles your shader to GLSL 450 and everything should be beautful

### GLSL 450
Add `layout(binding = x)` statements to your texture uniform variables, where `x` is the binding point of the texture you want to use. For example, to access the color texture, normalmap, and data texture you'd have a block like:

```glsl
layout(location = 0) uniform sampler2D colorTexture;
layout(location = 1) uniform sampler2D normalmap;
layout(location = 2) uniform sampler2D dataTexture;
```
