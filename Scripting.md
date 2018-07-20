# Scripting
One of the biggest limitations of existing shader implementations is that you can only execute code on the GPU. Doing work on the CPU simply isn't an option. This severly limits what shaderpack authors can do, both in terms of features and performance. Nova aims to change that.

This page describes a future feature of Nova. It isn't accurate with the existing code and does not currently work - and everything here is subject to change

# Overview
Nova uses the Lua scripting language as implemented by the LuaJIT runtime. This provides a fast, safe scripting environment so you can make all the fancy effects you want

You can write scripts that define specific functions, which Nova calls at specific times. These functions let you perform work on the CPU, including changing the state of the renderer. You can set up the rendering camera, make some passes only execute every few frames, or even issue drawcalls to render custom effects. While the frame graph makes Nova pretty awesome, the scripting system ensures that Nova and my ego have no equal

# Scripts
All this sounds awesome, but how do you tell Nova to use your scripts?

Shaderpack functions are defined in the `main.lua` file in the root directory of the shaderpack. Renderpass functions can be defined wherever you want. Each pass has a field for the filepath to the script that defined functions for that pass

# Events
## Shaderpack functions
Shaderpack functions are defined globally for the shaderpack. They are not tied to any specific objects, they simply exist

### on_load
The `on_load` function is called when the shaderpack is loaded. You can create resources that don't fit into the framegraph, initialize data structures in main memory, or really any other initialization-related tasks. You can even insert new render passes into the render graph, if you think writing Lua is better than writing JSON

### on_world_load
Called when a world has been loaded. This can be either the player loading a world from the world select screen, or the player moving between dimensions (for games like Minecraft). This function receives information about the world being loaded, allowing you to e.g. send the current dimension's sky parameters to a UBO when the player changes dimensions

### on_chunk_load
This functions is called after a chunk is loaded. It receives all kinds of information about the chunk, such as its blocks, position, geometry, etc. You can perform additional processing on the chunk, such as creating a voxel texture of the chunk or generating custom geometry using a different meshing algorithm - maybe a smoothed version of the world?

### on_texture_load
Called when a texture has been loaded by Nova. This allows you to modify the texture, such as increasing saturation and contrast

## Renderpass functions
Renderpass functions are defined per-renderpass

### should_execute
This function is called before every pass. It returns a boolean value indicating if this renderpass should be executed this frame. True means execute, false means skip. Nova provides a number of utility functions for running a renderpass every n frames or seconds. Example use cases include only updating the sky ten times a second or only updating a fluid simulation when it's visible

### before_pass
Called before the renderpass is processed by Nova. This is where you'd issues custom drawcalls, such as rendering the bounding volume of a fluid simulation. This is also where you would do things such as setting up the camera for a shadow pass or updating a UBO with information that changes during gameplay

