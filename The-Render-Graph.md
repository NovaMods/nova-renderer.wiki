# The Render Graph
Nova makes use of a data-driven render graph to organize its pipeline. This means that shader developers have a great deal of flexibility with setting up a rendering pipeline. This document will guide you through setting up a render graph for Nova.

## Renderer Architecture
The first step is choosing what you what to do. Do you want a deferred rendering pipeline? Forward? Do you want a depth pre-pass? Something hybrid? For this example we'll be setting up a forward rendering pipeline with a depth pre-pass and one post-processing step, but Nova lets you do way more than I'll be showing you

## Render Passes
A Render Graph is a graph of Render Passes. A Render Pass declares the dynamic resources that are inputs to the pass, the dynamic resources that are outputs to the pass, and any passes that you want to run before this pass

A dynamic resoruce is an image or buffer that is written to by a shader. For our example we have a couple dynamic resources: the depth buffer from the depth pre-pass and the lit image from the forward pass. A more complex rendering pipeline may have shadowmaps, gbuffers, a buffer used for order-independent transparency, or many other things as dynamic resources.

To declare a dynamic resource, create a file called `resources.json` in the root directory of your shaderpack. This file holds a single JSON object with a different attribute for each type of resource. We're going to create the `textures` attribute as an array and add our depth buffer to it:

```json
{
    "textures": [
        {
            "name": "DepthBuffer",
            "format": {
                "pixelFormat": "Depth",
                "dimensionType": "ScreenRelative",
                "width": 1,
                "height": 1
            }
        }
    ]
}
```

A texture object is pretty simple. A texture has a name and a format. The format has a pixel format (LINK TO C++ HERE) which describes how pixels are laid out in memory, a dimension type (which is either `ScreenRelative` if you want the texture's size to be some fraction of the screen, or `Absolute` if you want a fixed number of pixels), a width and a height. If you use `ScreenRelative` as the dimension type then `width` and `height` are both multipliers applied to the size of the screen, whereas if you use `Absolute` as the texture size then `width` and `height` are in pixels.

While we're here, let's also make a texture for the output of the forward pass:

```json
{
    "textures": [
        {
            "name": "DepthBuffer",
            "format": {
                "pixelFormat": "Depth",
                "dimensionType": "ScreenRelative",
                "width": 1,
                "height": 1
            }
        },
        {
            "name": "LitScene",
            "format": {
                "pixelFormat": "RGBA8",
                "dimensionType": "ScreenRelative",
                "width": 1,
                "height": 1
            }
        }
    ]
}
```

We're not using HDR or anything, so eight bits per pixel will be fine. We do want an alpha channel, though, so we can properly blend transparent objects. Other than that, the output of the forward pass is the same as the output of the depth prepass, since they're both the size of the screen

After we create our dynamic resources, it's time to create the render passes. Like with the dynamic resources, I'll show you one and walk through its attributes, then create the others.

Create a new file called `passes.json` in the root of your shaderpack:

```json
[
    {
        "name": "DepthPrePass",
        "textureOutputs": ["DepthBuffer"]
    }
]
```

The depth prepass (and a render pass in general) is pretty simple. All we've done is told Nova "There's a render pass named `DepthPrePass` and it writes to the texture called `DepthBuffer`". At this point we're not worried about what is being rendered, nor with how things get rendered - we just care about how we use dynamic resources.

The `textureOutputs` attribute is an array. This is super helpful when you have e.g. a gbuffers pass that needs a color, normal, and data attachment - put all of them in the `textureOutputs` array and you're done!

Every element in `textureOutputs` _must_ be the name of a texture in the textures array in `resources.json`. Nova will yell at you if it isn't.

The forward pass is the most complicated:
```json
[
    {
        "name": "DepthPrePass",
        "textureOutputs": ["DepthBuffer"]
    },
    {
        "name": "Forward",
        "textureInputs": ["DepthBuffer"],
        "textureOutputs": ["LitScene"]
    }
]
```

It has both inputs and outputs! How complex!

`textureInputs` has the same rules as `textureOutputs`. One describes inputs, one describes outputs.

Now for the post-processing step:

```json
[
    {
        "name": "DepthPrePass",
        "textureOutputs": ["DepthBuffer"]
    },
    {
        "name": "Forward",
        "textureInputs": ["DepthBuffer"],
        "textureOutputs": ["LitScene"]
    },
    {
        "name": "DOF",
        "textureInputs": ["DepthBuffer", "LitScene"]
    }
]
```

Just to prove to you that `textureInputs` is an array, here's a pass with multiple inputs!

Something important: Even though the depth pre-pass must execute before the forward pass, and the forward pass must execute before the depth of field pass, we didn't need to tell Nova any of that. Nova inspects the inputs and outputs of each pass and figures out the optimal order to submit them in based on their inputs and outputs.

At this point our render graph is fully set up! Nova still won't use our shaderpack, though - for that we'll need some pipelines and materials

