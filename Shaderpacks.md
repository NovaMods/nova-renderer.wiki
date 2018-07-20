Note: This page describes Nova at its final state. This may or may not be the current state - I'm mostly writing this up to get my ideas out there and solicit feedback.

Shaderpacks are how users of the Nova Renderer customize how Minecraft looks. They're kinda complex, but we'll go through them bit by bit.

# Things in Shaderpacks

## Shaders
A big part of a shaderpack is the shaders. Shaders can be written in GLSL 120 or 450, depending on what you prefer. 120 retains full compatibility with the existing shaders mod, 450 gives you access to some newer features that can be super useful.

Nova supports Vertex, Fragment, Tessellation Evaluation, Tessellation Control, and Geometry shaders. A group of these with the same name defines a shader program. For example, `gbuffers_terrain.vsh` and `gbuffers_terrain.fsh` make up the gbuffers_terrain shader program. Shaders can use either three-letter or four-letter file extensions.

| Shader type             | Three-letter extension | Four-letter Extension |
| ----------------------- |:----------------------:| ---------------------:|
| Vertex                  | vsh                    | vert                  |
| Fragment                | fsh                    | frag                  |
| Tessellation Control    | tsc                    | tesc                  |
| Tessellation Evaluation | tst                    | tese                  |
| Geometry                | geo                    | geom                  |

## Nova Settings
Shaders can define a number of settings that affect how Nova renders things. These are the same as the options that you put in your shader file in the existing shaders mod, including things like sunPathRotation, the format of your framebuffer attachments, the shadow map resolution, and all those other fun things. You can embed these options into GLSL 120 shaders, like with the existing shaders mod, but you can also put these in a JSON file. If you have a GLSL 450 shader, you have to put your settings in the JSON file. Check out the Nova Settings page for more information on what settings exist and what they do.

## Shader Options
In the shaders mod, you can define a number of shader options which will be presented to the end user through the "Shader Options" menu. Nova supports the same stuff. You can define your shader options in the same format as with the existing shaders mod, or you can define them in a JSON file. Check out the Shader Options page for more information on how to format these files.

## Render Passes
(This won't be available until 2.0)

One of Nova's main goals is to provide a highly customizable renderer. It will achieve that goal through allowing the user to declare a number of Render Passes, which are executed in order.

A Render Pass is a shader program, geometry to render, textures to bind, some shader options, and probably some other stuff that we haven't figured out yet. Render Passes can be declared through the Nova Settings JSON file, in which case Nova will use as many defaults as it can and will just plug in your data when appropriate, or they can be explicitly set up through a Python script. If you opt to use the Python script, you won't have any of the defaults from Nova - you'll have to do a lot of things yourself. However, Nova will include a number of higher-level function so that you don't have to deal with all the intricacies of rendering.

# How it all fits together

## Default Render Passes

Table of shaders (modified from https://github.com/sp614x/optifine/blob/master/OptiFineDoc/doc/shaders.txt)

| Id | Name                        | Render                               | When not defined use  |
|----|-----------------------------|--------------------------------------|---------------------- |
|  0 | gui                         | gui, menus                           | \<builtin shader\>      |
|  1 | gbuffers_basic              | leash, block selection box           | \<builtin shader\>      |
|  2 | gbuffers_textured           | particles                            | gbuffers_basic        |
|  3 | gbuffers_textured_lit       | lit_particles, world border          | gbuffers_textured     |
|  4 | gbuffers_skybasic           | sky, horizon, stars, void            | gbuffers_basic        |
|  5 | gbuffers_skytextured        | sun, moon                            | gbuffers_textured     |
|  6 | gbuffers_clouds             | clouds                               | gbuffers_textured     |
|  7 | gbuffers_terrain            | blocks                               | gbuffers_textured_lit |
|  8 | gbuffers_damagedblock       | damaged_blocks                       | gbuffers_terrain      |
|  9 | gbuffers_water              | translucent                          | gbuffers_terrain      |
| 10 | gbuffers_block              | block_entities                       | gbuffers_terrain      |
| 11 | gbuffers_entities           | entities                             | gbuffers_textured_lit |
| 12 | gbuffers_armor_glint        | armor glint                          | gbuffers_textured     |
| 13 | gbuffers_spidereyes         | eyes of spider, enderman and dragon  | gbuffers_textured     |
| 14 | gbuffers_hand               | hand in first person                 | gbuffers_textured_lit |
| 15 | gbuffers_weather            | rain, snow                           | gbuffers_textured_lit |
| 16 | composite                   | \<composite\>                          | \<none\>                |
| 17 | composite1                  | \<composite\>                          | \<none\>                |
| 18 | composite2                  | \<composite\>                          | \<none\>                |
| 19 | composite3                  | \<composite\>                          | \<none\>                |
| 20 | composite4                  | \<composite\>                          | \<none\>                |
| 21 | composite5                  | \<composite\>                          | \<none\>                |
| 22 | composite6                  | \<composite\>                          | \<none\>                |
| 23 | composite7                  | \<composite\>                          | \<none\>                |
| 24 | final                       | \<final\>                              | \<none\>                |
| 25 | shadow                      | everything in shadow pass            | \<none\>                |
