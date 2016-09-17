Here's a description of the architecture of the Nova Renderer.

The Nova Renderer's C++ code follows a Model-Adapter-View pattern. Raw data, like chunk definitions, entity transforms, and block geometry is stored in the Model. The View, running in a separate thread, polls the Adapter for things to render. The Adapter generates the command to render the frame, then returns said command tot he View. Here's some more detail, expressed from the point of view of the data flowing through Nova:

## Minecraft
Nova is a Minecraft mod, so we're going to have to start with Minecraft. Nova will (eventually) feature an installer, which can modify the Miencraft Jar (or create a whole new jar? Not really sure how this will work yet). Those modifications will rip out all the OpenGL code in Minecraft, along with any traces of the original renderer, so that Minecraft doesn't end up with two renderers. The modifications will also insert some hooks into Minecraft such that whenever render data is changed, the data is sent on to Nova's Model.

Render Data is anything that can impact the renderer. This includes textures, chunks, entities, video settings, the player's transform, block and entity geometry, and anything else that impacts how the game looks. One of the big ideas here is to send as little data as possible. For this reason, Minecraft won't send chunk geometry, but a chunk definition. Chunk definitions are three-dimensional arrays of blocks which have a marker for what kind of block they are and any block attributes, like redstone light level or if the block is on fire.

## Model
The model stores all the data that the Nova Renderer might need. It stores Render Data - it knows about the currently loaded resourcepack, the player's field of view, where all the loaded entities are, etc. It's mostly just a data store, but it is able to load some data from disk and parse it into a Nova-specific format.

One example of this is what happens when the player changes video settings. Changing video settings can cause the Model to load data. For example, the currently loaded shaderpack is treated as a setting. When the currently loaded shaderpack changes, the Model's shaderpack loading code will load the new shaderpack and make the shaders available for use.

Shaderpacks will be the main way that Nova's renderer is customized, and thus will be super complex. Check out the shaderpacks page for a better description of them.

## View
The View is where the rendering algorithms are. The View will ask the Adapter for the current World and the current rendering pipeline (the pipeline will be able to be changed drastically by shaderpacks). It will then render all that data. To ensure that the framerate is always nice and snappy, even when Minecraft needs to calculate a couple hundred exploding TNT blocks, the view runs entirely in a separate thread.

The biggest thing about the view is that it is completely stateless. All state, and even the flow of how to render a frame, is stored in the Model. The shaderpacks page goes into a good bit more detail on this, and you really should read it. Before that, though, I really need to write it.

I'll talk more about the view later.

## Adapter
The main purpose of the Adapter is to adapt the data in the Model into a form that will be cherished by the View. This mostly involves linking up block definitions and geometry, then uploading that data to the GPU. I probably want this to run in its own thread. There's something about using one OpenGL context to upload data to the GPU, and another to actually render, that I need to read up on. There's also the chance that the Adapter could build geometry on-demand, uploading it whenever it was first demanded, and just storing a reference to the uploaded geometry for use in future frames. I'm leaning towards the first because obviously more threads = more performance. Will test when the time arrives.

## Summary
Nova injects some code into Minecraft to send any changes in data to Nova. The Model receives and stores the changed data, and optionally reloads resources if needed. The View requests resources from the Adapter, which either prepares the resources automatically or prepares them on demand. The whole system is designed to keep the View thread running as fast as possible.