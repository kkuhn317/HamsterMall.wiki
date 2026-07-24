# Troubleshooting

Common issues and fixes when using HamsterMall.

## Game crashes on level load, or the level looks glitched

**Symptom:** Game crashes immediately after launch with a replaced level file.

**Causes:**
1. **Did not delete the `.cached` file** - The game caches level data. If you replace a `.MESHWORLD` file, delete the corresponding `.cached` file (e.g. `Level3.cached`).
2. **Not running as administrator** - If the game is installed in `Program Files`, it needs admin access to read files. Right-click `Hamsterball.exe` > Run as administrator.
3. **Level has too many triangles** - There is a hard limit on how many triangles your level can have. The limit is about 21845. If you are near or over the limit, try lowering the tri count of your level.

## Wrong textures in-game

**Symptom:** Textures are missing or appear wrong after replacing a level.

**Causes:**
1. **Did not delete the `.cached` file** - Same as above. Delete the `.cached` file.
2. **Wrong texture in Textures folder** - The game loads textures from `Hamsterball/Textures/`. Make sure the correct texture file exists there.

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

**Symptom:** Bumpers, Bonk the Hammer, Block Dawgs, or other special objects don't appear in the level.

**Cause:** Many objects are level-specific — they only work on certain levels. See the [Event & Object Reference](Level-Objects-Reference) for which levels support them.

## Camera not working correctly

**Symptom:** Camera doesn't follow the path you set up.

**Causes:**
1. **Camera path not named correctly** - The camera path mesh must be named `C:CameraLocus` (case-insensitive)
2. **Camera path points in wrong order** - If using individual empty objects, they must be named `01`, `02`, `03`, etc. as children of `C:CameraLocus`
3. **Camera path goes vertical** - The Bezier curve method should stay horizontal. Only tilt it after converting to mesh

## Texture names wrong in satellite files (GLTF mode)

**Symptom:** When extracting as GLTF (not GLB), the texture files in the output folder have names like `Dizzy_0.png` instead of `checker1.png`.

**Fix:** This doesn't affect round-trip — use **Embed Textures** (GLB) mode to avoid the issue entirely.

## Report Issues

If you find a bug or have a feature request, please [open an issue](https://github.com/kkuhn317/HamsterMall/issues) on the GitHub repository.
