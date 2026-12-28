# Options

## Channels

Each channel of the packed texture has its own source:

| Mode | Result |
| --- | --- |
| Avg | Average of the ticked channels of the source texture. |
| Max | Highest value of the ticked channels. |
| Min | Lowest value of the ticked channels. |
| Fix | The same value from 0 to 255 for all pixels, without a texture. |

For a grayscale image, use **Avg** with R, G and B ticked, or tick only one of
them. To take a single channel out of a packed texture, tick only that channel. A
channel without a texture is filled with 0.

Source textures need sides that are powers of two and the same aspect ratio as the
packed texture. Larger ones are scaled down.

## Invert Channel

Stores the opposite value. Use it to turn roughness into smoothness, or the other
way around, see the [example](examples.md#smoothness-from-roughness).

## Linear to sRGB

Enable this for channels with data, if the shader reads the packed texture as sRGB.
The graphics card then converts the values when reading them, and a stored 0.5
arrives as 0.21. With this option, the packer stores 0.74 instead, which arrives
as 0.5.

| Wanted value | Stored without the option | Arrives as | Stored with the option |
| --- | --- | --- | --- |
| 0.1 | 0.1 | 0.01 | 0.35 |
| 0.25 | 0.25 | 0.05 | 0.54 |
| 0.5 | 0.5 | 0.21 | 0.74 |
| 0.75 | 0.75 | 0.52 | 0.88 |
| 1.0 | 1.0 | 1.0 | 1.0 |

The conversion is applied last, after **Invert Channel**, and also to fixed values.
Leave it disabled:

- if the packed texture is imported with **sRGB (Color Texture)** disabled, which
  is the usual choice for data
- for sources that contain colors, as they are stored as sRGB already
- for the alpha channel, unless your shader converts it. The graphics card never
  converts alpha.

It is meant for cases where you can't choose the format, like the MOER maps
(Metallic, Occlusion, Emission, Roughness) for block paints in 7 Days to Die with
[OcbCustomTextures](https://github.com/OCB7D2D/OcbCustomTextures). Enable it for
all four channels there. The lava on the right is as rough as its source image, and
its finer cracks glow too:

![Lava paint in the game, without and with the option, by day and at
night](../.images/lava-srgb.jpg)
