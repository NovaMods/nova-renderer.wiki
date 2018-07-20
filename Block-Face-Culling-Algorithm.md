How do we cull the faces for blocks that aren't visible? Here's how:

Blocks are a collection of faces.

## Solid Blocks

* If a face on a solid block is in the XY, YZ, or XZ plane, and the face is at the edge of the block, then that face will be rendered if and only if the block next to that face is not opaque
    * "Not opaque" includes transparent blocks like water and glass along with blocks that don't occupy a full cube, like torches or fences or lava or stairs
* If a face on a solid block does not lie in the XY, XZ, or YZ plane, or the face is not at the edge of the block, then that face will be rendered unless that block is surrounded by opaque blocks
    * This has the unfortunate side effect that if something like a stair block is surrounded by cobblestone, but the block on top of it is soul sand, than some of the faces on the stair block will still be rendered even through they're not visible to the player. This will be addressed if it becomes a problem. 
* If a face on a transparent block is in the XY, YZ, or XZ plane, and the face is at the edge of the block, then that face will be rendered if any only if the neighboring block is a transparent of a different type
    * TODO: investigate is Minecraft draws faces at the interface between red stained glass and green stained glass
* If a face on a transparent block is not in the XY, YZ, or XZ plane, or the face is not at the edge of the block, then the face will not be drawn if the neighboring block is of the same type
    * This prevents the tops of water blocks from being drawn. Hopefully it won't interfere with anything else
    * Might need a water-specific rule, a stained-glass-specific rule, and others. Will have to investigate

Nova may need something to examine a chunk for pockets or transparents that aren't visible to the player. If there's a clump of air that's fully enclosed, there's no need to render any of its faces. This probably won't be important, but we'll have to see

