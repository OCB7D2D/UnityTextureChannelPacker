# Unity3D Texture Channel Packer Exporter

Unity package to create a texture from the channels of other textures. Use it for packed
maps like metallic/occlusion/smoothness, and any other combination.

## Installation

Add this Git URL using the Unity Package Manager:

https://github.com/OCB7D2D/UnityTextureChannelPacker.git#upm@master

![Add a package by its Git URL](.images/unity-package-manager-add.png)

![The installed package](.images/unity-package-manager.png)

### Use a specific version

Use a release branch to install a specific version, for example:

https://github.com/OCB7D2D/UnityTextureChannelPacker.git#upm@0.2.2

See the [available branches](https://github.com/OCB7D2D/UnityTextureChannelPacker/branches).

### Add as a dependency to your Unity project

Add the Git URL using the Unity Package Manager, or add it to
`Packages/manifest.json`:

```json
{
  "dependencies": {
    "ch.ocbnet.texturechannelpacker": "https://github.com/OCB7D2D/UnityTextureChannelPacker.git#upm@master"
  }
}
```

## Quick start

1. Create an asset via **Assets > Create > Texture Channel Packer**, and name it like the
   texture you want to create.
2. Select the size of the packed texture.
3. Select a texture and its channels, or a fixed value, for each of the four channels.
4. Click the buttons that start with **Fix**, if there are any.
5. Click **Create Packed Texture**.

![Texture Channel Packer with the lava textures](.images/example-lava.png)

## Documentation

- [Create a packed texture](Docs/create-a-packed-texture.md): all steps with an example
- [Options](Docs/options.md): modes, **Invert Channel** and **Linear to sRGB**
- [Examples](Docs/examples.md): smoothness from roughness, and textures with a single
  color
- [Troubleshooting](Docs/troubleshooting.md): common problems

## Changelog

### Version 0.2.2

- Fix average mode if no channel of the source texture is selected
- Add the Unity modules that are required by the package as dependencies
- Exclude the editor scripts from player builds, as they can't be used

### Version 0.2.1

- Add option to convert linear values to sRGB
- Ignore channels that are not selected in **Min** mode

### Version 0.2.0

- Switch package version for master to 9999.0.0

### Version 0.1.3

- Add support for other aspect ratios than 1:1

### Version 0.1.2

- Fix changes to the asset not being saved

### Version 0.1.1

- Initial version
