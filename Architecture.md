The Nova Renderer's C++ code is loosely organized into two modules: Data Loading and View. The Data Loading module recieves data form Minecraft and gets that data ready for uploading to the GPU. The View then uploads all that data to the GPU and renders Minecraft on screen

## Minecraft
Nova is a Minecraft mod, so we're going to have to start with Minecraft. Nova will (eventually) feature an installer, which can modify the Minecraft Jar (or create a whole new jar? Not really sure how this will work yet). Those modifications will rip out all the OpenGL code in Minecraft, along with any traces of the original renderer, so that Minecraft doesn't end up with two renderers. The modifications will also insert some hooks into Minecraft such that whenever Render Data is changed, the data is sent on to Nova's Data Loading module.

Render Data is anything that can impact the renderer. This includes textures, chunks, entities, video settings, the player's transform, block and entity geometry, and anything else that impacts how the game looks. It's worth noting that Minecraft won't send any actual geometry, just definitions of objects. For example, rather than sending chunk geometry, Minecraft will send a three-dimensional array of blocks. This allows Nova to use whatever geometry it wants for blocks (and opens up the option of users creating custom geometry) and upload a voxel representation of Minecraft to the GPU so compute shaders can do whatever they want with it.

## Data Loading
The Data Loading module, which may be renamed in the future, takes in the raw object definitions from Minecraft and prepares the data to be uploaded to the GPU. It does things like building vertex buffers for chunks and entities, processing shaders to resolve #include statements, and other such things. Although data does persist in the Data Loading module, it currently isn't referenced after it's uploaded to the GPU

The Data Loading module also facilitates render setting updates. When the user changes a setting, that new setting value is sent to the Data Loading module, which then send an update to any object which is registered as an observer of the render settings. This lets the settings propogate out to all interested bits of code.

Although textures are passed through the data loading module, their construction happens in the Java code because the texture atlas creation code I found was written in Java, so they aren't processed very much in Data Loading.

## View
The View is where the rendering algorithms are. The View will ask the Data Loading module for the current World and the current rendering pipeline (the pipeline will be able to be changed drastically by shaderpacks). It will then render all that data. To ensure that the framerate is always nice and snappy, even when Minecraft needs to calculate a couple hundred exploding TNT blocks, the view runs entirely in a separate thread.

The View also uploads data to the GPU. This is so I don't have to try and manage multiple OpenGL contexts. Once the data is uploaded, the OpenGL names for the uploaded objects are kept in the View.

## Summary
Nova injects some code into Minecraft to send any changes in data to Nova. The Data Model receives and stores the changed data, and optionally reloads resources if needed. The View requests resources from the Data Model, then uploads those resources to the GPU and uses then when rendering.
