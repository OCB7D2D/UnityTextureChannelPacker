# Create a packed texture

This example packs three grayscale images of a lava texture and a fixed value into a
single texture:

![The three source images and the packed texture](../.images/lava-sources.png)

## Create the asset

Select **Assets > Create > Texture Channel Packer**, and name the new asset like the
texture you want to create:

![Menu to create the asset](../.images/unity-packer-create.png)

## Set up the channels

1. Select **Texture Width** and **Texture Height** of the packed texture.
2. Select a source texture for each channel, and tick the channels to read from it. For a
   grayscale image, use **Avg** with R, G and B ticked.
3. Use **Fix** for channels that have the same value everywhere.

![Texture Channel Packer with the lava textures](../.images/example-lava.png)

See [Options](options.md) for the details.

## Fix the source textures

Source textures must be readable, uncompressed and at least as large as the packed
texture. The Inspector shows a button for each problem:

![Texture Channel Packer with buttons to fix a texture](../.images/import-fixes.png)

**Fix: Upscale** changes the image file itself, so keep a copy of the original. The other
two buttons only change the import settings.

## Create the texture

Click **Create Packed Texture**. This creates a PNG file next to the asset, with the same
name. Click the button again after each change to the options or to a source texture. This
overwrites the file, and can't be undone.

Set the import options of the PNG as for any other texture:

- If the alpha channel holds data, set **Alpha Source** to **Input Texture Alpha**.
- Disable **sRGB (Color Texture)** for data, unless the shader expects sRGB, see [Linear
  to sRGB](options.md#linear-to-srgb).
