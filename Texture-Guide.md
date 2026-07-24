# Texture Guide

How textures work in MESHWORLD files and how they round-trip through Blender via glTF.

## MESHWORLD Texture Format

In a MESHWORLD file, each material entry has:

1. A 72-byte material block (ambient, diffuse, specular, emissive colors + shine + hasReflection)
2. A 4-byte `hasTexture` flag
3. If `hasTexture=1`: a null-terminated string with the texture filename (e.g. `checker1.png`)

The game reads the filename, strips the extension, prepends `textures\`, and tries `.bmp`, `.png`, `.tga` in that order.

### Texture File Locations

Textures are stored in the `Textures` folder inside the Hamsterball install directory:

```
Hamsterball/
  levels/
    Level3.MESHWORLD
  Textures/
    checker1.png
    BlueChecker.bmp
    ...
```

### Supported Formats

- `.png` - Most common
- `.bmp` - Used for checker textures (BlueChecker, GreenChecker, etc.)
- `.tga` - Less common, supported but rarely used

### D3D8 Texture Loading

The game uses `D3DXCreateTextureFromFileEx` with:
- Up to 20 mip levels
- Format detection: A8R8G8B8, A4R4G4B4, A1R5G5B5 → alpha enabled
- Other formats → alpha disabled

## glTF Texture Handling

HamsterMall uses the standard glTF texture pipeline for textures:

```
MESHWORLD material (hasTexture=1, filename="checker1.png")
    ↓ Extract
glTF Material → BaseColor channel → Image (name="checker1")
    ↓ Blender import
Image data block (filepath retained)
    ↓ Blender export
glTF image (name="checker1")
    ↓ Export to MESHWORLD
hasTexture=1, filename="checker1.png"
```

### Embedded vs External Textures

HamsterMall has an **Embed Textures** checkbox on the Extract tab:

- **Checked (GLB)**: Textures are embedded in the GLB file. Image names are preserved inside the GLB and visible in Blender. This is recommended for most users.
- **Unchecked (GLTF)**: Textures are saved as separate satellite files. The image names are preserved in the GLTF JSON, but the satellite files on disk may have auto-generated names (a known SharpGLTF limitation). The exporter reads image names from the GLTF JSON, not from disk filenames, so round-trip still works correctly.

### Non-PNG Textures

When extracting, if a texture is a `.bmp` or `.tga` file, HamsterMall converts it to PNG in memory (since glTF only supports PNG/JPEG). The original filename is preserved as the glTF image name.

### Texture Filename Round-Trip

1. MESHWORLD has `checker1.png` → glTF image name = `checker1`
2. Blender shows image with name `checker1`
3. On export, HamsterMall reads `texture.PrimaryImage.Name` → `checker1`
4. Appends `.png` (or `.bmp` for known checker textures) → `checker1.png`
5. Writes to MESHWORLD as the texture filename

### Checker Texture Names

These textures use `.bmp` extension and are automatically detected by the exporter:

- BlueChecker
- BrightGreenChecker
- GreenChecker
- OrangeChecker
- PinkChecker
- PurpleChecker
- RedChecker

All other textures default to `.png` extension.

## UV Coordinates

MESHWORLD uses standard UV coordinates. The game's V convention has V=0 at the top of the texture (standard D3D). HamsterMall preserves UVs as-is through the glTF round-trip.

### UV Tiling

UV values greater than 1.0 cause texture repetition. Standard tile scale is approximately 90 world units per UV unit. To increase texture repetition, scale UVs beyond 1.0 in Blender's UV editor.

## Exporter Texture Writing

When exporting from glTF to MESHWORLD, the exporter:

1. Collects all unique textures from mesh primitives' BaseColor channels
2. Writes them as PNG files to a `textures` folder next to the output MESHWORLD file
3. Uses the glTF image name (without extension) as the filename

The exporter also writes textures for ref points that have attached meshes (FLAG, BRIDGE, SMALLFLAG objects).

## Troubleshooting Textures

### Texture appears white/missing in-game

- Make sure the texture file exists in the game's `Textures` folder
- Check that the filename in the MESHWORLD file matches exactly (case-insensitive)
- Delete the `.cached` file after replacing a level

### Texture appears wrong in Blender but correct in-game

- This is normal for non-PNG textures (BMP/TGA are converted to PNG during extraction)
- The visual difference is only in the editor - the game loads the original file

### GLB satellite files have wrong names

- This is a known SharpGLTF limitation when saving as GLTF (non-embedded)
- The image names inside the GLTF JSON are correct
- Use **Embed Textures** (GLB) to avoid this issue entirely
