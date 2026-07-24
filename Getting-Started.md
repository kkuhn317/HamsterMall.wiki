# Getting Started

This guide walks you through extracting a level, editing it in Blender, and exporting it back to MESHWORLD.

## Prerequisites

- [HamsterMall](https://github.com/kkuhn317/HamsterMall/releases) (latest release)
- [Blender](https://www.blender.org/) 3.0 or later
- A Hamsterball install (to test levels)

## Step 1: Extract a Level

1. Open HamsterMall
2. Go to the **Extract MESHWORLD** tab
3. Click **Load MESHWORLD** and select a `.MESHWORLD` file from your Hamsterball install (usually `C:\Program Files (x86)\Raptisoft\Hamsterball\levels\`)
4. (Optional) Click **Select Textures Folder** and point to the game's `Textures` folder
5. Check **Embed Textures** if you want textures embedded in the GLB file (recommended for beginners)
6. Click **Export to glTF** and choose where to save the file

## Step 2: Edit in Blender

1. Open Blender
2. Go to **File → Import → glTF 2.0 (.glb/.gltf)** and select your exported file
3. You should see the level geometry, ref points (empties), splines, and lights
4. Make your edits. See the [Level Making Guide](Level-Making-Guide) for details

### Key things in the scene:

- **Level_Root** - The root node containing all geometry
- **RefPoints** - Empty objects representing spawn points, triggers, and special objects
- **Splines** - Camera path nodes (named `C:CameraLocus`)
- **Lights** - Directional lights
- **SceneMetadata** - Empty node storing background color, ambient color, and bounding box data

## Step 3: Export Back to MESHWORLD

1. In Blender, go to **File → Export → glTF 2.0 (.glb/.gltf)** and save
2. Open HamsterMall, go to the **Create MESHWORLD** tab
3. Click **Load Mesh** and select your edited glTF/GLB file
4. Set the Ambient and Background colors (or leave as defaults - these are read from SceneMetadata if present)
5. Click **Export MeshWorld** and save the `.MESHWORLD` file

## Step 4: Test in Game

1. Navigate to your Hamsterball install's `levels` folder
2. Back up the original level file you want to replace
3. Copy your new `.MESHWORLD` file into the `levels` folder, renaming it to match the level you want to replace (e.g. `Level3.MESHWORLD` for Dizzy Race)
4. **Delete the `.cached` file** if one exists (e.g. `Level3.cached`) - the game will crash or show wrong textures if you don't
5. Run Hamsterball and test the level

### Level file names:

| Race | File name |
|---|---|
| Warm-up | Level1 |
| Beginner | LevelCascade |
| Intermediate | Level2 |
| Dizzy | Level3 |
| Tower | Level4 |
| Up | LevelUp |
| Neon | LevelDark |
| Expert | Level5 |
| Odd | Level6 |
| Wobbly | Level7 |
| Toob | Level8 |
| Glass | LevelGlass |
| Sky | Level9 |
| Master | Level10 |
| Impossible | LevelImpossible |
