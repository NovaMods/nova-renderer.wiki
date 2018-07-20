# Overview

Nova adds a way for shaderpack authors to specify which bits of geometry are rendered by which shader. You can have one shader just for water, one just for metallic blocks, one for emissive blocks, etc. The current way to specify this is through a JSON file in your shaderpack, although that may very well change in the future.

# shaders.json

The `shaders.json` file is where you specify what objects each shader renders and how each shader renders (this will likely be replaced by .material files soon). Let's examine a block from the default `shaders.json` file:

```json
{
     "shaders": [
        {
            "name": "composite",
            "filters": "geometry_type::fullscreen_quad"
        },
        {
            "name": "gbuffers_basic",
            "filters": "sky_object"
        },
        {
            "name": "gbuffers_skybasic",
            "filters": "sky_object",
            "fallback": "gbuffers_basic"
        },
        {
            "name": "gbuffers_terrain",
            "filters": "geometry_type::block AND not_transparent",
            "fallback": "gbuffers_textures_lit"
        }
    ]
}
```

As you can see, this file contains an array of objects. Each object specifies the name of a shader, the filters that are used when collecting geometry for that shader, and which shader to use as a fallback.

## Name

The shader name tells Nova which files to load from disk. Nova will look in the `shaders` folder of your shaderpack for shader files. For example, the object with `"name": "composite"` will tell Nova to look for `shaders/composite.fsh` and `shaders/composite.frag` for the fragment shader, and `shaders/composite.vsh` and `shaders/composite.vert` for the vertex shader. Nova first tries the `frag`/`vert` extension pair, then the `fsh`/`vsh` pair, so if you have `shaders/composite.frag` and `shaders/composite.fsh` then only `shaders/composite.frag` will be loaded.

## Filters

The geometry filters are in my opinion the coolest thing about Nova's shader system. They allow you to decide exactly which bits of geometry are rendered by each shader. There's a simple DSL in place for defining them:

- AND and OR tokens combine the tokens on either side as you would expect
- A token that starts with `geometry_type::` will match objects with a certain geometry type. A list of geometry types can be found [in this file](https://github.com/NovaMods/nova-renderer/blob/chunks/src/main/java/com/continuum/nova/chunks/IGeometryFilter.java#L12).
- A token that starts with `name::` will match objects with the given name. Names are typically the name of an entity or block. The token `name::minecraft:water` will match anything with the name `minecraft:water`
- A token that starts with `name_part::` will match objects whose name contains the string after the ::. The token `name_part::stone` will match cobblestone, smooth stone, stone fences, etc.
- `transparent` will match objects that are in Minecraft's translucend render layer
- `not_transparent` will match objects that are not in Minecraft's translucend render layer
- `emissive` will match objects that emit light. Note that geometry filters don't take textures into account, so if you create a texture that makes dirt emissive then it won't be matched by this token
- `not_emissive` will match objects that do not emit light. Since geometry filters ignore textures, if you create a texture that makes glowstone not emit any light then Nova will still reject glowstone for a `not_emissive` filter

Currently these filters can only be combined in simple ways. More than one `AND` or `OR` token per filter is not yet supported.

If you specify the filter `geometry_type::block AND transparent` then Nova will render all transparent blocks with the shader named in the object with that filter.

## Fallback

Nova lets you specify a fallback shader to use if your specified shader isn't available. This was mostly added to support Legacy Mode, but it might be useful to you.

# Caveats

There's one major caveat to this system: GUI geometry is always rendered with the shader named `gui`. It doesn't have a fallback and you can't change its filters. This is because of the way that Nova handles the GUI. Handling the GUI differently will take a lot of work and isn't off the table, but right now there's higher-priority features that I need to work on.
