# Troubleshooting

Common issues and fixes when using HamsterMall.

## Kill planes / events not working

**Symptom:** `E:LIMIT`, `E:JUMP`, or other event triggers don't fire in-game.

**Cause:** The game uses exact string matching for event names. If the meshbuffer name is `E:LIMIT.001` instead of `E:LIMIT`, it won't match.

**Fix:** HamsterMall automatically strips Blender's `.001`, `.002` suffixes during export. Make sure you are using the latest version. If the issue persists, check the meshbuffer name in the exported MESHWORLD file.

## Game crashes on startup

**Symptom:** Game crashes immediately after launch with a replaced level file.

**Causes:**
1. **Did not delete the `.cached` file** - The game caches level data. If you replace a `.MESHWORLD` file, delete the corresponding `.cached` file (e.g. `Level3.cached`).
2. **Not running as administrator** - If the game is installed in `Program Files`, it needs admin access to read files. Right-click `Hamsterball.exe` > Run as administrator.
3. **Invalid MESHWORLD file** - The exported file may be corrupt. Try extracting and re-exporting without making changes to verify the round-trip works.

## Wrong textures in-game

**Symptom:** Textures are missing or appear wrong after replacing a level.

**Causes:**
1. **Did not delete the `.cached` file** - Same as above. Delete the `.cached` file.
2. **Texture not in Textures folder** - The game loads textures from `Hamsterball/Textures/`. Make sure the texture file exists there.
3. **Wrong texture filename** - The MESHWORLD file stores the exact filename. Check that it matches the file in the Textures folder (case-insensitive, but extension must be correct).

## Mesh looks wrong or inverted

**Symptom:** A mesh appears inside-out or invisible from certain angles.

**Cause:** Incorrect face normals.

**Fix:**
1. In Blender, enable **Viewport Overlays > Geometry > Face Orientation**
2. Blue = front face, Red = back face
3. Select the mesh, go to Edit mode, select all faces
4. Press **Shift+N** (or **Mesh > Normals > Flip**) to recalculate normals outside
5. For `E:` event planes, the blue side (front face) should face the direction the ball will approach from

## Special objects not spawning

**Symptom:** BADBALL, MOUSETRAP, or other special objects don't appear in the level.

**Cause:** Some objects are level-specific. The game's collision handler and entity spawning code is per-level - it only checks for objects that exist in the original level file.

**Fix:** Try replacing a level that originally contained the object you want. For example:
- Bumpers: Replace Beginner Race (LevelCascade) or Toob (Level8)
- Badballs: Replace Dizzy (Level3) or Impossible (LevelImpossible)
- Mouse traps: Replace Tower (Level4) or Expert (Level5)

## Camera not working correctly

**Symptom:** Camera doesn't follow the path you set up.

**Causes:**
1. **Camera path not named correctly** - The camera path mesh must be named `C:CameraLocus` (case-insensitive)
2. **Camera path points in wrong order** - If using individual empty objects, they must be named `01`, `02`, `03`, etc. as children of `C:CameraLocus`
3. **Camera path goes vertical** - The Bezier curve method should stay horizontal. Only tilt it after converting to mesh

## Blender import shows errors or missing data

**Symptom:** Blender shows errors when importing the glTF file, or some data is missing.

**Causes:**
1. **Using old version of HamsterMall** - Update to the latest release
2. **Using old version of Blender** - Use Blender 3.0 or later
3. **GLB file is corrupt** - Try extracting again

## Texture names wrong in satellite files (GLTF mode)

**Symptom:** When extracting as GLTF (not GLB), the texture files in the output folder have names like `Dizzy_0.png` instead of `checker1.png`.

**Cause:** This is a known SharpGLTF limitation. When saving as GLTF, the library names satellite image files using the model name + index, ignoring the image's Name property.

**Fix:** This does not affect round-trip - the image names inside the GLTF JSON are correct, and the exporter reads from there. To avoid the issue entirely, use **Embed Textures** (GLB) mode.

## Large level files

**Symptom:** Exported MESHWORLD file is very large.

**Cause:** All meshes use the root bounding box instead of per-mesh bounding boxes. The file itself is not larger, but the game may render everything (no culling).

**Status:** This is a known limitation. The files work correctly, just with potentially lower performance on very large levels.

## Report Issues

If you find a bug or have a feature request, please [open an issue](https://github.com/kkuhn317/HamsterMall/issues) on the GitHub repository.
