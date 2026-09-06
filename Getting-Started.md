# Getting Started

This guide covers two workflows: creating a **new level from scratch** and **editing an existing level**. If you're new to level making, start with creating a new level.

## Prerequisites

- [HamsterMall](https://github.com/kkuhn317/HamsterMall/releases) (latest release)
- [Blender](https://www.blender.org/) 3.0 or later
- A Hamsterball install (to test levels)

---

## Workflow A: Create a New Level

### Step 1: Set Up the Blender Scene

1. Open Blender with a new scene
2. Delete the default cube, camera, and light
3. Create your level geometry — platforms, walls, ramps, etc.

Key rules for geometry:
- **Keep floors and walls as separate mesh objects.** The game's collision system expects each platform to be its own mesh.
- **Name your objects** according to what they should do in-game. See [Level Making Guide](Level-Making-Guide) and [Event & Object Reference](Level-Objects-Reference) for naming conventions.
- **Check your normals** — enable **Viewport Overlays > Geometry > Face Orientation**. Blue = outside, Red = inside. If red faces are visible from outside, select all and press **Shift+N**.

### Step 2: Add Required Elements

Every level needs at minimum:

1. **Start point**: Add an Empty (Shift+A > Empty > Plain Axes), name it `START1-1`, place it where the ball should begin
2. **Goal**: Create a mesh platform for the goal. Name the mesh `N:GOAL`
3. **Kill planes**: Add mesh planes below the level. Name them `E:LIMIT`. Flip normals so the blue side faces UP (toward where the ball rolls)
4. **Safe spots** (at least one required): Add Empties named `SAFESPOT` on platforms where the ball should respawn after breaking or falling off. Without one, the ball has nowhere to respawn

### Step 3: Set Up Scene Metadata

For a new level, you need to set background and ambient colors. These are stored on a special node:

1. Add an Empty, name it `SceneMetadata`
2. Add Custom Properties to it:
   - `backgroundColor` — array of 3 floats [R, G, B] (0.0–1.0)
   - `ambientColor` — array of 3 floats [R, G, B] (0.0–1.0)
   - `rootBoundMin` — array of 3 floats [X, Y, Z] (minimum bounds of your level)
   - `rootBoundMax` — array of 3 floats [X, Y, Z] (maximum bounds of your level)

If you skip this, HamsterMall will use the default colors from the Create MESHWORLD tab.

**Tip:** The easiest way to get the correct SceneMetadata is to extract an existing level first, then delete its geometry and build your own in the same file. The metadata, lights, and camera path setup will be preserved.

### Step 4: Add Lights (Optional)

1. Add a Sun light (Shift+A > Light > Sun)
2. Position and rotate it to light your level
3. The light's rotation determines its direction

### Step 5: Add a Camera Path (Optional)

Without a camera path, the camera follows the player from behind (like 2-player mode). To add a custom camera path:

1. Add an Empty, name it `C:CameraLocus`
2. Add child Empties under it, named `01`, `02`, `03`, etc.
3. Place them along the path you want the camera to follow
4. Only the X/Z position matters for camera path points

### Step 6: Export to MESHWORLD

1. In Blender, go to **File → Export → glTF 2.0 (.glb/.gltf)** and save
2. Open HamsterMall, go to the **Create MESHWORLD** tab
3. Click **Load Mesh** and select your glTF file
4. Set Ambient and Background colors (only used if the glTF has no SceneMetadata node — otherwise the SceneMetadata colors win)
5. Click **Export MeshWorld** and save the `.MESHWORLD` file

### Step 7: Test in Game

1. Navigate to your Hamsterball install's `levels` folder
2. Back up the original level file you want to replace
3. Copy your new `.MESHWORLD` file into the `levels` folder, renaming it to match a level slot (e.g. `Level3.MESHWORLD` for Dizzy Race)
4. **Delete the `.cached` file** if one exists
5. Run Hamsterball as administrator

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

### Note on Level-Specific Events

Which events work (bumpers, badballs, etc.) depends on the level slot you replace. Each level has its own collision handler that only checks for specific events. For example:

- **Bumpers** (`N:BUMPER1`): Work on Beginner, Toob, Master, Arena-Beginner, and Arena-Toob
- **Badballs (8-balls)**: Work on all levels
- **Mouse traps**: Work on all levels

If an event doesn't work, try replacing a different level slot. See [Event & Object Reference](Level-Objects-Reference) for details.

---

## Workflow B: Edit an Existing Level

### Step 1: Extract a Level

1. Open HamsterMall
2. Go to the **Extract MESHWORLD** tab
3. Click **Load MESHWORLD** and select a `.MESHWORLD` file from your Hamsterball install (usually `C:\Program Files (x86)\Raptisoft\Hamsterball\levels\`)
4. (Optional) Click **Select Textures Folder** and point to the game's `Textures` folder
5. Check **Embed Textures** if you want textures embedded in the GLB file (recommended for beginners)
6. Click **Export to glTF** and choose where to save the file

### Step 2: Edit in Blender

1. Open Blender
2. Go to **File → Import → glTF 2.0 (.glb/.gltf)** and select your exported file
3. You should see the level geometry, ref points (empties), splines, and lights
4. Make your edits — move platforms, add new geometry, change materials, etc.

### Key things in the scene:

- **Level_Root** — The root node containing all geometry
- **RefPoints** — Empty objects representing spawn points, triggers, and special objects
- **Splines** — Camera path nodes (named `C:CameraLocus`)
- **Lights** — Directional lights
- **SceneMetadata** — Empty node storing background color, ambient color, and bounding box data (as Custom Properties)

### Step 3: Export Back to MESHWORLD

1. In Blender, go to **File → Export → glTF 2.0 (.glb/.gltf)** and save
2. Open HamsterMall, go to the **Create MESHWORLD** tab
3. Click **Load Mesh** and select your edited glTF file
4. Click **Export MeshWorld** and save the `.MESHWORLD` file

### Step 4: Test in Game

Same as Workflow A Step 7 — copy the file to the levels folder, delete `.cached`, run as admin.
