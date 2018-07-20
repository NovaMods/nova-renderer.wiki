What data is sent? How and when is it sent?

First, we have chunk data. Chunk data is super important, since it's the entire world. Chunks are sent when two events happen: the chunk is loaded and the a block in the chunk changes. Chunks should be loaded as the player moves around the world, but I'll need to study Minecraft further to see if that's really the case. Chunks also need to be sent when one of the blocks in them changes, since that means that we need to re-build the chunk geometry. We most certainly do not need to send every chunk every frame.

Then we have GUI data. We pretty much only need to send GUI data when the GUi has changed, and not a single frame before. Pretty simple.

Next we have settings. Again, these need only be sent to the native code when they've changed. By now you've probably noticed a pattern.

As far as I can tell, the only thing that needs to be sent each frame is the camera's location and rotation, the mouse location, and the current time. I might find more things that need to be sent as development goes on, but so far that's in. The data sent per-frame should be nice and small.
