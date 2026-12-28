# Troubleshooting

| Problem | Solution |
| --- | --- |
| The console shows an error that a texture is not readable | Click **Fix: Mark readable**. |
| A channel is black | Select a source texture, and tick at least one of its channels. |
| A channel is white or wrong | Tick only channels that hold the data. Alpha is white for most images without transparency. |
| The console shows `Size mismatch` | The source texture is too small, or has another aspect ratio than the packed texture. |
| The console shows `... is not a power of two` | Change the image to sides like 512, 1024 or 2048 pixels. |
| The packed texture is blurry | A source texture was too small. Use a larger one, as upscaling can't add details. |
| Surfaces are shiny instead of dull | Enable **Invert Channel** if the shader expects smoothness and you have roughness, or the other way around. |
| Values are too dark in the shader | Disable **sRGB (Color Texture)** of the PNG, or enable [Linear to sRGB](options.md#linear-to-srgb). |
| The alpha channel has no effect | Set **Alpha Source** of the PNG to **Input Texture Alpha**. |
| Changes are not visible | Click **Update Packed Texture** again after changing a source texture. |
