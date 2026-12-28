# Unity3D Texture Channel Packer Exporter

This package adds a new asset type to create texture from other
existing textures by mixing in different channels. It allows to create
packed Metallic/AO/Smoothness and any other kind of packed textures.

![Create Unity3D Bundle Asset](.images/unity-packer-create.png)

## Use in Unity

Use the following url to add it to unity via package manager:

https://github.com/OCB7D2D/UnityTextureChannelPacker.git#upm@master

![Unity Package Manager Add](.images/unity-package-manager-add.png)

![Unity Package Manager Added](.images/unity-package-manager.png)

### Use specific version

You may also use a specific version by specifying a release:

https://github.com/OCB7D2D/UnityTextureChannelPacker.git#upm@0.1.3

See https://github.com/OCB7D2D/UnityTextureChannelPacker/branches

### Add as dependency to your unity project

If you want to add this exporter as a dependency to your project,
you can either do that by using the package manager, or you could
also just edit/create `Packages/manifest.json` with the following:

```json
{
  "dependencies": {
    "ch.ocbnet.texturechannelpacker": "https://github.com/OCB7D2D/UnityTextureChannelPacker.git#upm@master"
  }
}
```

## Create a packed texture

1. Select **Assets > Create > Texture Channel Packer** and name the new asset like
   the texture you want to create.
2. Select the size of the packed texture.
3. Configure the four channels, see below.
4. Click the buttons that start with **Fix**, if there are any. They make a source
   texture readable, uncompressed or large enough.
5. Press **Create Packed Texture**.

This creates a PNG file next to the asset, with the same name. Press the button
again after each change to the options or to a source texture. Set the import
options of the PNG as for any other texture. If the alpha channel holds data, set
**Alpha Source** to **Input Texture Alpha**.

This example packs three grayscale images of a lava texture and a fixed value:

![The three source images and the packed texture](.images/lava-sources.png)

![Texture Channel Packer with the lava textures](.images/example-lava.png)

## Options

### Channels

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

### Invert Channel

Stores the opposite value. Use it to turn roughness into smoothness, or the other
way around. This example packs a roughness map as smoothness into the alpha
channel, as the Unity Standard shader expects it:

![Texture Channel Packer with an inverted alpha channel](.images/example-invert.png)

### Linear to sRGB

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
night](.images/lava-srgb.jpg)

## Uniform textures

Set all channels to **Fix** to create a texture with a single color. This is a
MOER map for a dull surface:

![Texture Channel Packer with four fixed values](.images/example-fixed.png)

And this is a flat normal map:

![Texture Channel Packer for a flat normal map](.images/example-normal.png)
