80

GUI textures are put into an atlas, like entity or terrain textures

Nova uses a number of textures. Here's how they might be bound:

| Texture Unit | Bound Texture |
|--------------|---------------|
| 0 | GUI |
| 1 | assets/minecraft/textures/gui/options_background.png |
| 2 | Font |
| 3 | Terrain Color |
| 4 | Terrain Normalmap | 
| 5 | Terrain Data |
| 6 | Entities Color |
| 7 | Entities Normalmap |
| 8 | Entities Data |
| 9 | Items |
| 10 | World Data |
| 11 | Particles |
| 12 | Weather |
| 13 | Sky |
| 14 | assets/minecraft/textures/environment/end_sky.png |
| 15 | assets/minecraft/textures/environment/clouds.png |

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
