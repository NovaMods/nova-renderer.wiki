Note: This page talks about the final state of Nova. It may or may not reflect the current state

Nova allows you to customize many parts of how it acts

## Buffer Formats

Nova allows you to set the format of the buffers that each shader program renders to. You set the format for each shader program, but the rules are a little complex. When Nova finds a shader program which defines some buffer formats, all subsequent shader programs will use those buffer formats. Additionally, the buffer formats defined in the composite pass are used for the gbuffers unless you explicitly define a format for a gbuffer texture.

Here's a breakdown of all the buffer formatting options available:

| Name | Type | Default Value | Effect | GLSL 120 only? |
|---|---|---|---|---|
| gcolorFormat | BufferFormat | RGB8 | Sets the format of colortex0 | Yes |
| colortex0Format | BufferFormat | RGB8 | Sets the format of colortex0 | No |
| gdepthFormat | BufferFormat | RGB8 | Sets the format of colortex1 | Yes |
| colortex1Format | BufferFormat | RGB8 | Sets the format of colortex1 | No |
| gnormalFormat | BufferFormat | RGB8 | Sets the format of colortex2 | Yes |
| colortex2Format | BufferFormat | RGB8 | Sets the format of colortex2 | No |
| compositeFormat | BufferFormat | RGB8 | Sets the format of colortex3 | Yes |
| colortex3Format | BufferFormat | RGB8 | Sets the format of colortex3 | No |
| gaux1Format | BufferFormat | RGB8 | Sets the format of colortex4 | Yes |
| colortex4Format | BufferFormat | RGB8 | Sets the format of colortex4 | No |
| gaux2Format | BufferFormat | RGB8 | Sets the format of colortex5 | Yes |
| colortex5Format | BufferFormat | RGB8 | Sets the format of colortex5 | No |
| gaux3Format | BufferFormat | RGB8 | Sets the format of colortex6 | Yes |
| colortex6Format | BufferFormat | RGB8 | Sets the format of colortex6 | No |
| gaux4Format | BufferFormat | RGB8 | Sets the format of colortex7 | Yes |
| colortex7Format | BufferFormat | RGB8 | Sets the format of colortex7 | No |

Note that some values are only available in GLSL 120

BufferFormat means that you can use any of these values:

Buffer Formats
===============
1. 8-bit normalized  
 R8  
 RG8  
 RGB8  
 RGBA8  
2. 8-bit signed normalized  
 R8_SNORM  
 RG8_SNORM  
 RGB8_SNORM  
 RGBA8_SNORM  
3. 16-bit normalized  
 R16  
 RG16  
 RGB16  
 RGBA16  
4. 16-bit signed normalized   
 R16_SNORM  
 RG16_SNORM  
 RGB16_SNORM  
 RGBA16_SNORM  
5. 32-bit float       
 R32F  
 RG32F   
 RGB32F  
 RGBA32F  
6. 32-bit integer  
 R32I  
 RG32I  
 RGB32I  
 RGBA32I  
7. 32-bit unsigned integer   
 R32UI  
 RG32UI  
 RGB32UI  
 RGBA32UI  
8. Mixed  
 R3_G3_B2  
 RGB5_A1  
 RGB10_A2  
 R11F_G11F_B10F

By default, every shader program can write to every buffer. Data in the buffers is not preserved between frames. This can be a huge problem if you're not expecting it. Thus, Nova allows you to define your "draw buffers". Defining draw buffers tells Nova that you only want to write to specific buffers, which allows the data in the buffers you're not writing to to be preserved. You can specify draw buffers through a comment in the source code of your shader or in the JSON settings file. If you use a comment, it'd look something like `/* DRAWBUFFERS:025 */` whereas if you used JSON, it's look like `"drawBuffers": [0, 2, 5]`.

## Shadow

| Name | Type | Default Value | Effect | GLSL 120 only? |
|---|---|---|---|---|
| shadowMapResolution | int | 1024 | Determines the resolution of the shadow map | No |
| shadowFOV | float | 90.0 | The field of view to use when rendering the shadow map | No |
| shadowIntervalSize | float | 2.0 | Not really sure. Mostly seems to do nothing. I'll investigate | No |
| generateShadowMipmap | bool | true | Generate mipmaps for all shadow depth textures | No |
| generateShadowColorMipmap | bool | true | Generate mipmaps for all shadow color textures | No |
| shadowHardwareFiltering | bool | true | Enable hardware shadow filtering for the shadow depth textures | No |
| shadowHardwareFiltering0 | bool | true | Enable hardware shadow filtering for the first shadow depth texture | No |
| shadowHardwareFiltering1 | bool | true | Enable hardware shadow filtering for the second shadow depth texture | No |
| shadowtexMipmap | bool | true | Enable mipmapping for the first shadow depth texture | Yes |
| shadowtex0Mipmap | bool | true | Enable mipmapping for the first shadow depth texture | No |
| shadowtex1Mipmap | bool | true | Enable mipmapping for the second shadow depth texture | No |
| shadowcolor0Mipmap | bool | true | Enable mipmapping for the first shadow color texture | No |
| shadowColor0Mipmap | bool | true | Enable mipmapping for the first shadow color texture | Yes |
| shadowcolor1Mipmap | bool | true | Enable mipmapping for the second shadow color texture | No |
| shadowColor1Mipmap | bool | true | Enable mipmapping for the second shadow color texture | Yes |
| shadowcolor2Mipmap | bool | true | Enable mipmapping for the third shadow color texture | No |
| shadowcolor3Mipmap | bool | true | Enable mipmapping for the fourth shadow color texture | No |
| shadowtexNearest | bool | true | Use a point filter for the first shadow depth texture | Yes |
| shadowtex0Nearest | bool | true | Use a point filter for the first shadow depth texture | No |
| shadow0MinMagNearest | bool | true | Use a point filter for the first shadow depth texture | Yes |
| shadowtex1Nearest | bool | true | Use a point filter for the second shadow depth texture | No | 
| shadow1MinMagNearest | bool | true | Use a point filter for the second shadow depth texture | Yes |
| shadowcolor0Nearest | bool | true | Use a point filter for the first shadow color texture | No |
| shadowColor0Nearest | bool | true | Use a point filter for the first shadow color texture | Yes |
| shadowColor0MinMagNearest | bool | true | Use a point filter for the first shadow color texture | Yes |
| shadowcolor1Nearest | bool | true | Use a point filter for the second shadow color texture | No |
| shadowColor1Nearest | bool | true | Use a point filter for the second shadow color texture | Yes |
| shadowColor1MinMagNearest | bool | true | Use a point filter for the second shadow color texture | Yes |
| shadowcolor2Nearest | bool | true | Use a point filter for the third shadow color texture | No |
| shadowcolor3Nearest | bool | true | Use a point filter for the fourth shadow color texture | No |

You'll notice that there are a number of redundant shadow options. If you use GLSL 120, I keep these options active in order to maintain compatibility. If you use GLSL 450, however, I eliminate the redundant options. Don't worry, Nova will warn you if you try to use a removed option in GLSL 450

## Other Options

| Name | Type | Default Value | Effect | GLSL 120 only? |
|---|---|---|---|---|
| centerDepthHalflife | float | 1.0 | Smooths the value of centerDepthSmooth | No |
| wetnessHalfLife | float | 600.0 | The number of ticks that it takes for the wetness uniform to reach 0 (I think?)| No |
| drynessHalfLife | float | 200.0 | The number of ticks that it takes for the wetness uniform to reach 1 (maybe) | No |
| eyeBrightnessHalfLife | float | 10.0 | The number of ticks it takes for... Actually, I really don't know. I mostly know that this is an option that the current shaders mod supports, which means I have to support it to | No |
| sunPathRotation | float | 0.0 | The number of degrees away from the top of the sky that the sun is at noon | No |
| ambientOcclutionLevel | float | 1.0 | The strength of ambient occlusion. 0 = AO disables, 1 = vanilla AO | No |
| superSamplingLevel | int | 1 | The ratio between the size of the framebuffer that Nova renders and the size of the Minecraft window | No |
| noiseTextureResolution | int | 256 | The resolution of the noise texture. Not sure why this is important, actually | No |

I don't actually know what all these do. Looks like there's an opportunity to learn!

References
==========
https://raw.githubusercontent.com/sp614x/optifine/master/OptiFineDoc/doc/shaders.txt