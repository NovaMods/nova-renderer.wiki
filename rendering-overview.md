In the default configuration, Nova renders a number of passes over the scene:

## Main Shadow
* Program used: `shadow`
* Number of color attachments: 2
* Bound textures:
  * Block color
  * Block normal
  * Block data
  * Noise texture
  * Light map
  * Up to four custom textures

First, Nova renders the shadow from the sun/moon (depending on which is in the sky). This pass can write to two color attachments, for the purposes of something like GI or building a voxel structure of the world

## Block Shadow
* Program used: `block_shadow`
* Number of color attachments: 0
* Bound textures:
  * Block color
  * Block normal
  * Block data
  * Noise texture
  * Light map
  * Up to four custom textures

Next, Nova renders a cubemap shadow for each shadow-casting block light. The user can configure how many block light shadows are available at any given time, along with setting which types of blocks cast shadows. This pass can't write to any color attachments because I'm concerned about VRAM usage. Once Nova is farther along, I may allow color attachments in this pass if your GPU has enough VRAM to hold them

## Solid/cutout textured lit gbuffers
* Programs used:
  * `gbuffers_textured_lit`
  * `gbuffers_terrain`
  * `gbuffers_block`
  * `gbuffers_hand`
  * `gbuffers_entities`
* Number of color attachments: 8
* Bound textures:
  * Block color
  * Block normals
  * Block data
  * Noise texture
  * Lightmap
  * Shadowmap with everything
  * Shadowmap without transparent objects
  * Shadow color attachment 1
  * Shadow color attachment 2
  * Up to four custom textures

After that, Nova begins rendering to the gbuffers. It first renders the objects that are most likely to take up most of the scene: chunks, the player's hand, and things with similar resource needs. The original intent of this pass during the original `shadersmod` was to provide forward shading, so the shadowmap and sky light parameters are available here. When `shadersmod 2` transitioned to a deferred pipeline, the original lighting information was retained, leaving open the option of performing foreard shading during the gbuffers pass

## Textures gbuffers
* Programs used:
  * `gbuffers_textured`
  * `gbuffers_skybasic`
  * `gbuffers_skytextured`
  * `gbuffers_beaconbeam`
  * `gbufers_armor_glint`
  * `gbuffers_spidereyes`
  * `gbuffers_weather`
  * `gbuffers_damaged_block`
* Number of color attachments: 8
* Bound textures:
  * Block color
  * Noise texture
  * Lightmap
  * Shadowmap with everything
  * Shadowmap without transparent objects
  * Shadow color attachment 1
  * Shadow color attachment 2
  * Up to four custom textures

Then Nova renders things which are textured, but don't have a normalmap. Attempting to sample the normalmap or data texture in these shaders will produce an undefined result

## Other gbuffers
* Programs used:
  * `gbuffers_basic`
  * `gbuffers_clouds`
* Number of color attachments: 8
* Bound textures:
  * Noise texture
  * Lightmap
  * Shadowmap with everything
  * Shadowmap without transparent objects
  * Shadow color attachment 1
  * Shadow color attachment 2
  * Up to four custom textures

Finally, Nova renders things which have no texture at all. Even through the original intention wasn't to have these lit, and even though there might not be normal information available, lighting information is still provided here so you can use it if you want

## Deferred pass
* Programs used:
  * `deferred`
* Number of color attachments: 8
* Bound textures:
  * Noise texture
  * Shadowmap with everything
  * Shadowmap without transparent objects
  * Shadow color attachment 1
  * Shadow color attachment 2
  * Framebuffer attachments from previous passes

The deferred pass is rendered between solid and transparent gbuffers objects. The intended use case of this pass is to let people use deferred shading with opaque objects, then forward shading with transparents. Lighting is a bit easier this way. You are, of course, free to do whatever you want here. The deferred pass has information about the main light, but nothing about block lights

There are 0 - 8 deferred shaders, named `deferred`, `deferred1`, `deferred2`, etc. You can use as many or as few as you'd like

In these passess (and in the composite passes), you have access to the color attachments from the shader that most recently wrote to that attachment. For example, if you;re in `deferred3` and `deferred2` wrote to attachments 0 and 1, `deferred1` wrote to attachment 2, and `deferred` wrote to all attachments, then `colortex0` and `colortex1` would have data from `deferred2`, `colortex2` would have data from `deferred1`, and the other color textures would have data from `deferred`. If a shader doesn't write to an attachment, then that attachment's contents are preserved

While the deferred programs can write to any of the eight framebuffer attachments, only the data in `colortex4`, `colortex5`, `colortex6`, and `colortex7` are available to the transparent gbuffers pass. Be sure to write any information you want carried over into those attachments in your last deferred pass

## Transparent gbuffers
* Programs used:
  * `gbuffers_water`
* Number of color attachments: 8
* Bound textures:
  * Block color
  * Noise texture
  * Lightmap
  * Shadowmap with everything
  * Shadowmap without transparent objects
  * Shadow color attachment 1
  * Shadow color attachment 2
  * Up to four custom textures or the output of the deferred pass

This pass renders all the transparent things in the scene. The shader is called `gbuffers_water` because someone long ago (daxnitro probably) called it that, then by the time is had expanded to render stained glass it was too late to change

If you use any custom textures, those will be bound in this pass. If you use the deferred pass, the output of that will be bound in this pass. If you use both custom textures and the deferred pass, the custom textures take presidence

## Deferred lights
* Programs used:
  * `light`
* Number of color attachments: 8
* Bound textures
  * Noise texture
  * Light's shadow map
  * All 8 framebuffer attachments

Nova introduces the ability to render a deferred light for block lights. The end user can configure how many block lights are rendered, whether a light is rendered per block or per texel, and a few other things. Because coding is hard, these are rendered after the transparents (this may change panding user feedback)

In this pass, shaders have the world-space position of the light, the block ID of the light casting block, the shadowmap for the block (or a pure white cubemap if there is not shadowmap), and possibly the block's textures (pending user feedback)

The deferred lights are rendered additively, meaning whatever gets computed in them 

## Composite passes
* Programs used:
  * `composite`
* Number of color attachments: 8
* Bound textures
  * Noise texture
  * Shadowmap with everything
  * Shadowmap without transparent objects
  * Shadow color attachment 1
  * Shadow color attachment 2
  * All 8 framebuffer attachments

The composite passes are the way `shadersmod` originally implemented deferred shading, and they can still be used for that today. They have full access to the main light's lighting information

There are 0 - 8 composite shaders, named `composite`, `composite1`, `composite2`, etc. You can use as many or as few as you'd like

In these passess you have access to the color attachments from the shader that most recently wrote to that attachment. For example, if you;re in `composite3` and `composite2` wrote to attachments 0 and 1, `composite1` wrote to attachment 2, and `composite` wrote to all attachments, then `colortex0` and `colortex1` would have data from `composite2`, `colortex2` would have data from `composite1`, and the other color textures would have data from `composite`. If a shader doesn't write to an attachment, then that attachment's contents are preserved

## Final pass
* Programs used:
  * `final`
* Number of color attachments: 1
* Bound textures
  * Noise texture
  * Shadowmap with everything
  * Shadowmap without transparent objects
  * Shadow color attachment 1
  * Shadow color attachment 2
  * All 8 framebuffer attachments

This pass is similar to the composite pass, except that it outputs to the swapchain rather than to one of Nova's framebuffers. This pass is commonly used for color grading, tonemapping, film grain, and other postprocessing effects

