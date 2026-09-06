# Texture Guide

How to use textures in your Hamsterball levels.

## Adding a Texture to a Surface

1. In Blender, select your mesh object
2. Go to the **Material Properties** tab
3. Click **New** if the material doesn't exist yet
4. Under **Principled BSDF**, click the dot next to **Base Color**
5. Select **Image Texture**
6. Click **Open** and select your texture image
7. The image filename will be used as the texture name in-game

## Where Textures Live

The game loads textures from the `Textures` folder in your Hamsterball install directory:

```
Hamsterball/
  levels/
    Level3.MESHWORLD
  Textures/
    checker1.png
    BlueChecker.bmp
```

Your texture file must exist in this folder for the game to find it. When exporting, HamsterMall writes textures to a `textures` folder next to your MESHWORLD file — you'll need to copy them to the game's `Textures` folder.

## Supported Texture Formats

- `.png` — Most common, recommended for new textures
- `.bmp` — Used for checker textures (BlueChecker, GreenChecker, etc.)
- `.tga` — Not supported (convert to PNG first)

HamsterMall converts BMP to PNG during extraction (Blender only supports PNG/JPEG). The original filename is preserved so the game still finds the right file.

## Checker Textures

These textures use the `.bmp` extension and are automatically detected by HamsterMall:

- BlueChecker
- BrightGreenChecker
- GreenChecker
- OrangeChecker
- PinkChecker
- PurpleChecker
- RedChecker

All other textures default to `.png` extension when exported.

## UV Coordinates

UV coordinates work the same as any Blender project. UV values greater than 1.0 cause texture repetition (tiling).

To control texture scale: edit UVs in Blender's UV Editor. Larger UV islands = more texture repetition, smaller UV islands = stretched texture.

## Embedded vs External Textures

HamsterMall has an **Embed Textures** checkbox on the Extract tab:

- **Checked (GLB)**: Textures are embedded in the GLB file. Everything is in one file. **Recommended.**
- **Unchecked (GLTF)**: Textures are saved as separate files. The filenames on disk may look wrong (e.g. `Dizzy_0.png` instead of `checker1.png`) — this is a known limitation. The round-trip still works correctly because HamsterMall reads texture names from the file metadata, not from disk filenames.

## Texture Not Showing In-Game?

1. Make sure the texture file exists in the game's `Textures` folder
2. Delete the `.cached` file in the `levels` folder after replacing a level
3. Check that the texture filename matches (case-insensitive)
