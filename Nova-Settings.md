Note: This page talks about the final state of Nova. It may or may not reflect the current state

Nova allows you to customize many parts of how it acts

## Shadow

| Name | Type | Default Value | Effect | GLSL 120 only? |
|---|:---:|---|--|--|
| shadowMapResolution | int | 1024 | Determines the resolution of the shadow map | No |
| shadowFOV | float | 90.0 | The field of view to use when rendering the shadow map | No |
| shadowIntervalSize | float | 2.0 | Not really sure. Mostly seems to do nothing. I'll investigate | No |
| genearteShadowMipmap | bool | true | Generate mipmaps for all shadow depth textures | No |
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