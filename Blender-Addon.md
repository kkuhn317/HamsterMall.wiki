# Blender Add-on

The native Blender add-on ([Meshworld-Blender](https://github.com/kkuhn317/Meshworld-Blender)) replaces HamsterMall for level and model work. No glTF middle step: it reads and writes `.MESHWORLD` and `.MESH` files directly, and material values are stored exactly (no clamping).

## Installation

1. Download `io_scene_meshworld.zip`
2. In Blender, go to **Edit → Preferences → Add-ons → Install...**
3. Select the ZIP file and click **Install Add-on**
4. Enable it: **Import-Export: Hamsterball MESHWORLD**

## Editing an existing level

1. **File → Import → Hamsterball MESHWORLD (.meshworld)** and pick a `.MESHWORLD` file
2. Optional: tick `Octree Hierarchy` to put each mesh node in its own collection, or pick a custom texture directory
3. Edit in Blender — move platforms, add geometry, change materials
4. **File → Export → Hamsterball MESHWORLD (.meshworld)** and save
5. Test in-game: back up the original, copy your file into the `levels` folder under the right slot name, delete any `.cached` file, run the game

See [Getting Started](Getting-Started) for slot file names and level-specific event notes — those work the same regardless of tool.

## Making a new level

Build geometry in Blender, then make sure the level has what the game needs:

1. **Start point**: in the 3D viewport's **Hamsterball** panel, type `START` in the helper name field and click **Add Ref Point**. You get an empty named `REF:START`. The exporter warns you if it's missing.
2. **Goal and hazards**: name meshes per the [Event & Object Reference](Level-Objects-Reference) (`N:GOAL`, `E:LIMIT`, `SAFESPOT` empties, ...). **Add Spline** / **Add Light** helpers name new curves `C:...` and new lights `Light` automatically.
3. **Colors**: set background and ambient color in the scene's Hamsterball properties. Root bounds are computed from your geometry on export.
4. Export and test as above.

## Switching from HamsterMall

Already have a level as a glTF/`.blend` from the HamsterMall workflow? You don't need to rebuild anything:

1. Export it to `.MESHWORLD` from HamsterMall one last time (Create MESHWORLD tab)
2. Import that `.MESHWORLD` with the add-on (**File → Import → Hamsterball MESHWORLD**)
3. Carry on — geometry, materials, ref points, splines, lights, and colors all come through

One caveat: geometry comes back triangulated (quads/ngons become tris on the HamsterMall export leg). Looks identical in-game, slightly less convenient to edit.

## MESH prop models

The add-on also imports and exports `.MESH` model files (ball, hamster, chomper, ...). HamsterMall never supported these.

1. **File → Import → Hamsterball MESH (.mesh)** — each model part becomes one object in a collection named after the file
2. Edit, then select the objects and **File → Export → Hamsterball MESH (.mesh)** — each selected mesh becomes one model part
3. Animation is file-per-frame: export one `.MESH` per pose (like the stock `Hamster-Trot1/2/3` files)

## Materials and textures

Materials work the same idea as HamsterMall's thorough mode, without the modes: the **Hamsterball Material** panel holds the exact values (ambient, specular, emissive, power, reflection flag, texture name) and export writes them verbatim. See [Material Properties](Material-Properties).

Textures are found in `../Textures` next to the level (or a custom directory), and copied to a `textures/` folder on export. Checker/brick-style textures render pixelated like in-game; decals and everything else filter smooth.
