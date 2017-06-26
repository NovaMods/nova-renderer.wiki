How do we cull the faces for blocks that aren't visible? Here's how:

Blocks are a collection of faces.

## Solid Blocks

* If a face on a solid block is in the XY, YZ, or XZ plane, and the face is at the edge of the block, then that face will be rendered if and only if the block next to that face is not opaqu