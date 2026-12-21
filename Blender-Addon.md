# Blender Add-on

[Meshworld-Blender](https://github.com/kkuhn317/Meshworld-Blender) reads and writes Hamsterball levels and models directly in Blender. You can work without converting through glTF.

| Format | What gets exported |
| --- | --- |
| `.MESHWORLD` level | Eligible geometry, reference points, splines and lights across the active scene, regardless of selection |
| `.MESH` prop model | Selected mesh objects only, with a separate part for each material slot used by their faces |

## Installation

1. Open the [latest release](https://github.com/kkuhn317/Meshworld-Blender/releases/latest) and download **io_scene_meshworld.zip** under **Assets**. Leave the ZIP compressed.
2. In Blender, open **Edit → Preferences → Add-ons**. Open the menu at the upper right and choose **Install from Disk**. Older versions may show **Install…** directly.
3. Choose the downloaded ZIP and confirm the installation.
4. Search for **Hamsterball MESHWORLD** in Add-ons and make sure it is enabled. Check **File → Import** for the two Hamsterball entries.

## Upgrading to 1.0.2

Back up your `.blend` file, install [version 1.0.2](https://github.com/kkuhn317/Meshworld-Blender/releases/tag/v1.0.2) and restart Blender. Updating the add-on keeps the transforms and shader nodes already saved in your project.

- **Reference rotations.** Version 1.0.2 fixes the rotation axes and order for `REF:` empties. Import the original `.MESHWORLD` into a fresh scene and compare the references with your edited copy before exporting. The add-on uses Blender's ZXY Euler order and exports world orientation, including parent rotations. If a source angle is invalid, the importer replaces just that angle with zero.
- **Older materials.** Reapply **Diffuse** and **Emissive** in the [Hamsterball Material panel](#materials-and-textures) to refresh an older preview, or reimport the original file.
- **Projects imported with 1.0.0.** Check arrow decals for reversed textures. Reimporting the original file also restores material values that the older importer may have clipped, such as high specular intensities.

## Editing an existing level

1. Start with an empty scene. Remove the default cube and any unrelated meshes so they stay out of the export.
2. Choose **File → Import → Hamsterball MESHWORLD (.meshworld)** and select a level file.
3. Optionally enable **Octree Hierarchy** to organize imported nodes into Blender collections. This helps with editing. Export builds a new structure and does not recreate the original octree. For custom textures, see [Materials and textures](#materials-and-textures).
4. Edit the level, then choose **File → Export → Hamsterball MESHWORLD (.meshworld)**. Save a working copy outside the game folder.
5. Follow [Testing in-game](#testing-in-game) below.

## Making a new level

Build your platforms, then press **N** in the 3D Viewport to open the sidebar. Select the **Hamsterball** tab. The helpers place objects at the 3D cursor and mark them for export. Renaming a regular Blender empty, curve or light alone will not set the required export flag.

1. **Set the start position.** Place the 3D cursor where the ball should spawn. Enter `START1-1` in **Helper Name** and click **Add Ref Point**. Blender creates `REF:START1-1`. For two-player races, add `START2-1` and `START2-2` at separate spawn positions.
2. **Add a respawn point.** Place the cursor on a safe platform, enter `SAFESPOT` and click **Add Ref Point**. Repeat for additional checkpoints.
3. **Add the goal and fall limits.** Name the goal platform `N:GOAL`. Place planes named `E:LIMIT` beneath the course with their normals facing up. See the [Event & Object Reference](Level-Objects-Reference) for more events and hazards.
4. **Add any splines or lights.** **Add Spline** creates a curve with a `C:` prefix. **Add Light** creates a sun light using the helper name. Clear the field to use the default name `Light`.
5. **Set the scene colors.** In **Scene Properties → Hamsterball Scene**, set the background and ambient colors. The exporter calculates root bounds from the exported geometry.
6. Export the scene as a `.MESHWORLD` file and test it in-game.

> **Check the full start name.** The exporter checks for a name beginning with `REF:START`. A bare `REF:START` passes that check, but the game looks up numbered starts such as `START1-1`.

## Testing in-game

1. Close the game and back up the original level before replacing it.
2. Copy the exported file into the game's `Levels` folder using the exact slot filename. See [Getting Started](Getting-Started) for slot names and level-specific events.
3. If you added custom textures, copy them from the export's `textures` folder into the game's `Textures` folder. Back up any files you plan to replace.
4. Delete only the matching cache file if it exists. For example, after replacing `Level1.MESHWORLD`, remove `Levels/level1.cached`. Leave other levels' caches alone.
5. Launch Hamsterball and play the corresponding level.

## Switching from HamsterMall

If your level is in a `.blend` file from the HamsterMall workflow, export your latest edits to glTF first. Use HamsterMall's **Create MESHWORLD** tab to convert the glTF to `.MESHWORLD`, then import that file into a fresh Blender scene with the add-on.

This conversion triangulates quads and n-gons. Keep your original project if you want to edit the original topology later.

## MESH prop models

1. Choose **File → Import → Hamsterball MESH (.mesh)**. Each model part becomes an object in a collection named after the file.
2. Edit the model and select all the mesh objects you want to include. Choose **File → Export → Hamsterball MESH (.mesh)**.
3. Check material assignments if the part count matters. A selected mesh with faces assigned to two different material slots exports as two parts. Unused slots do not create parts.

For animation, export one `.MESH` file per pose, as in `Hamster-Trot1.MESH`, `Hamster-Trot2.MESH` and `Hamster-Trot3.MESH`.

## Materials and textures

Select a mesh, choose its material slot and open **Material Properties → Hamsterball Material**. The panel shows the game values for both `.MESHWORLD` and `.MESH` exports.

In **Solid** shading, set **Color** to **Material** to see the diffuse color. Switch to **Material Preview** or **Rendered** to check textures, transparency, highlights and emission. Lighting can make the same color look different across these views.

| Setting | How to use it |
| --- | --- |
| **Diffuse** and **Alpha** | On imported materials, these controls update the viewport color and Principled BSDF. For a plain Principled material, you can also edit **Base Color** and **Alpha** directly. For a new material, set **Diffuse** in the panel to start syncing the viewport. |
| **Textured surfaces** | Diffuse tints the image and Alpha multiplies its opacity. Use white and Alpha 1 to preserve the original image. A pixel with opacity 0.5 and panel Alpha 0.5 has opacity 0.25. |
| **Specular** and **Power** | Set the highlight color and intensity with Specular. Increase Power for a sharper highlight. Blender approximates these settings using specular tint, level and roughness. Use the panel to change the exported game values. |
| **Emissive** | Adds color even in darkness. On a Principled BSDF or Emission shader connected directly to Material Output, the exporter multiplies the linear emission color by strength. A red channel of 0.5 at strength 4 exports as 2. Editing Emissive in the panel sets the shader color and resets strength to 1. |
| **Ambient** and **Has Reflection** | These control the game's ambient lighting response and reflection flag. The Blender preview does not simulate them. |

Ambient, Specular and Emissive components can exceed 1.0. Type a higher value directly if the slider stops at 1.0. Power ranges from 0 to 1000.

If emission color or strength comes from a linked node, set **Emissive** in the panel for export. The add-on preserves those links. The game stores a single emissive color, so complex shaders may look different in-game.

### Texture files

- **Automatic search** looks in `../Textures`, `../textures` and then `./textures` relative to the imported file's folder.
- **Use Custom Texture Directory** lets you choose a folder during import. A valid custom folder replaces the automatic search, so include all required images there.
- **Texture Name** sets the requested filename. To change the image, select it in the Image Texture node feeding **Base Color**. The exporter prefers that image over unused nodes.
- **Export** copies available images into a `textures` folder beside the exported file and keeps the source extension, including `.jpg`. A filename alone cannot supply a missing image.
- **Duplicate filenames** are resolved automatically. Two different images named `floor.png` can export as `floor.png` and `floor_2.png`. The exporter updates the file references, reuses matching copies and skips names already in use. Copy the exported files into the game with those names intact.
- **Viewport filtering** uses nearest-neighbor sampling for texture names containing `checker` or `brick` and linear filtering for other textures.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| A reference points the wrong way in an older project | Compare it with the same reference in a fresh import of the original level. Updating the add-on leaves saved rotations unchanged. |
| Emissive looks dark or has no halo | Check Material Preview or Rendered shading and use a nonzero emission color and strength. Emission brightens the surface. A surrounding halo requires a separate effect. |
| Textures are missing | Verify the image files exist in the search folders above. If you chose a custom folder, check it for every required image or disable the override and reimport. |
| The ball spawns in the wrong place | Check the position of `REF:START1-1` and the numbered two-player starts. If you created an ordinary empty, recreate it with **Add Ref Point**. |
| The game still shows the old level | Confirm the game is closed, check the level slot and filename, then remove only that level's matching `.cached` file before restarting. |
| An extra cube appears in the level | Remove unrelated meshes from the active scene before exporting. Deselecting them does not exclude them from a level export. |
