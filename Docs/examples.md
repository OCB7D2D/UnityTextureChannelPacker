# Examples

See [Create a packed texture](create-a-packed-texture.md) for the lava example.

## Smoothness from roughness

The Unity Standard shader expects the metallic value in red and the smoothness in alpha.
This example inverts a roughness map to get the smoothness:

![Texture Channel Packer with an inverted alpha channel](../.images/example-invert.png)

## Textures with a single color

Set all channels to **Fix** to create a texture without any source. This is a MOER map
for a dull surface in 7 Days to Die:

![Texture Channel Packer with four fixed values](../.images/example-fixed.png)

And this is a flat normal map:

![Texture Channel Packer for a flat normal map](../.images/example-normal.png)
