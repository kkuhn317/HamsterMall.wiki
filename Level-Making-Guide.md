# Level Making Guide

How to build levels for Hamsterball using Blender and HamsterMall. This guide covers both creating new levels from scratch and editing existing ones.

Based on the original Raptisoft wiki tutorial, updated for the HamsterMall workflow.

This guide assumes you have a basic understanding of Blender. If you are new to Blender, here is a good tutorial series: https://www.youtube.com/playlist?list=PLjEaoINr3zgGUwGwXlj9kBe7TrVWNjkyv

## Creating a New Level

### Starting from Scratch

1. Open Blender with a new scene
2. Delete the default cube, camera, and light
3. Start building your level geometry

### Starting from a Template

The easiest way to start a new level is to extract an existing level first:

1. Extract any level using HamsterMall (see [Getting Started](Getting-Started))
2. Open the exported GLB in Blender
3. Delete all the geometry but keep the **SceneMetadata** node, lights, and camera path structure
4. Build your new level in the same file

This gives you correct scene metadata, lighting, and camera path setup without having to set them up manually.

### Starting from a Marble Race Export

You can also use [Marble Race](https://store.steampowered.com/app/851640/Marble_Race/) (a game by Elastic Sea) to design your basic terrain:

1. Build terrain in Marble Race's level editor
2. Use the level settings menu **Export** button to get a `.gltf` file
3. Import the `.gltf` into Blender
4. Add start points, goals, kill planes, events, and other details
5. Export back to MESHWORLD using HamsterMall

This is a popular method for quickly creating the ground layout.

## Platforms and Walls

The easiest way to make the basic ground and platform structures is to use [Marble Race](https://store.steampowered.com/app/851640/Marble_Race/), a game by Elastic Sea. Marble Race has a level editor that lets you design terrain visually, and its level settings menu has an **Export** button that gives you both a `.MESHWORLD` file and a `.gltf` file. Many level makers use this method to quickly create the ground layout, then import the result into Blender to add details, events, and special objects.

### Using the Marble Race Export

1. Build your terrain in Marble Race's level editor
2. Open the level settings menu and click **Export**
3. You'll get a `.MESHWORLD` file and a `.gltf` file
4. Import the `.gltf` into Blender to continue editing (or load the `.MESHWORLD` directly into HamsterMall to extract)

### Manual Platform Creation

If you do not own Marble Race or want to build everything in Blender:

- **Floors**: Any mesh object will work. The ball rolls on top of it.
- **Walls**: Name the mesh object `WALLS(NOSHADOW)`. The `(NOSHADOW)` modifier disables shadow casting for performance.

### Important: Stay below the triangle limit!

There is a hard limit of around 21845 triangles (sometimes you can go a little over this). If you go over the limit, the game will crash when trying to load the level.

## Naming Objects

Object names in Blender become object names in the MESHWORLD file. The game uses these names to determine rendering and collision behavior.

### Name Prefixes

| Prefix | Effect |
|---|---|
| (none) | Normal geometry — standard rendering and collision |
| `O:` | Translucent — rendered with alpha blending |
| `T:` | Decal — rendered as a flat decal on top of other geometry |
| `N:` | Named event — visible geometry that also has a collision event. `N:GLASS` specifically enables glass/alpha-test rendering. |
| `E:` | Event — invisible trigger zone (no visible geometry) |

> **Note:** The original Raptisoft wiki used an `S:` prefix (e.g. `S:WALLS`), but the game does not check for `S:` at all. It has no effect and can be omitted. Only the prefixes listed above are recognized by the game.

### Name Modifiers

These can be appended to any name in parentheses:

| Modifier | Effect |
|---|---|
| `(NOSHADOW)` | Disables shadow casting |
| `(WANTZ)` | Enables Z-buffer writing |

### Blender Suffixes

When you duplicate objects in Blender, it appends `.001`, `.002`, etc. to the name. HamsterMall automatically strips these suffixes during export, so `E:LIMIT.001` becomes `E:LIMIT` in the MESHWORLD file. This is important because the game uses exact string matching for event names.

## Required Level Elements

Every playable level needs these elements:

### Start Point

Add an Empty (Shift+A > Empty > Plain Axes) and name it `START1-1`. Place it where the ball should begin.

For multiplayer levels: `START2-1`, `START3-1`, `START4-1` for players 2–4.

### Goal

Create a mesh platform for the goal area. Name the mesh object `N:GOAL`. The ball triggers the goal when it touches this mesh.

### Kill Planes

Add mesh planes below the level to catch balls that fall off. Name them `E:LIMIT`. When the ball touches a kill plane, the ball breaks and respawns at the nearest safe spot (see below).

**Important:** For `E:` event planes, the normal (blue side in Blender's Face Orientation overlay) must face the direction the ball will approach from. For kill planes below the level, the blue side should face UP.

### Safe Spots (Checkpoints)

Safe spots are single points (Empty objects), not planes. Name them `SAFESPOT` (or `SAFEPOS`). Place them on platforms where the ball should respawn after breaking or falling off the level.

When the ball hits a kill plane (`E:LIMIT`), it breaks immediately. The camera stops following the ball, so you can see it fall off the screen. The game then finds a safe spot to respawn at — it looks for the nearest one to the ball's last grounded position that is higher than the ball's current position.

## Adding Special Objects

See the [Event & Object Reference](Level-Objects-Reference) for a complete list of special objects and events.

### Mesh-based events (visible geometry):

Add a mesh object and name it according to the event you want:

- `N:GOAL` — Goal trigger
- `N:TARPIT` — Tar pit (stops the ball)
- `N:NOCONTROL` — Removes player control
- `N:BUMPER1` — Bumper (bounces the ball). Must use numbered name. Available bumper count depends on the level slot you replace.

### Plane-based events (invisible triggers):

Add a mesh plane and name it with an `E:` prefix:

- `E:LIMIT` — Kill plane (ball breaks, respawns at nearest safe spot)
- `E:JUMP` — Jump pad (launches ball upward)
- `E:BREAK` — Breaks the ball
- `E:DROPIN` — Drop-in sound trigger
- `E:PIPEBONK` — Pipe bonk sound trigger
- `E:POPOUT` — Pop-out sound trigger
- `E:ZOOP` — Zoop sound trigger
- `E:NODIZZY` — Grants temporary dizzy immunity (use XML tags: `<TIME>2000</TIME>`)
- `E:ACTION` — Custom action trigger (use XML tags: `<SCORE>500</SCORE>`, `<ONCE>TRUE</ONCE>`)
- `E:TRAJECTORY` — Trajectory modifier (use XML tags: `<X>1.0</X> <Y>0.0</Y> <Z>0.5</Z>`)
- `E:SAFESWITCH` — Switches ball to safe state

### Plane orientation

For `E:` events, the plane's normal (blue side in Blender's Face Orientation overlay) should face the direction the ball will roll INTO it. If the normal is backwards, the event may not trigger.

To check normals:
1. Enable **Viewport Overlays > Geometry > Face Orientation**
2. Blue = front face, Red = back face
3. If you see red on the side the ball approaches from, select the face and press **Shift+N** (or **Mesh > Normals > Flip**) to recalculate normals outside

## Adding Camera Paths

Adding a camera path is optional. If you do not add one, the camera follows the player from behind.

### Method 1: Bezier Curve

1. Create a Bezier curve object
2. Shape it to match the camera path (keep it horizontal — do not make it go up or down)
3. In Object mode, convert it to a mesh: **Object > Convert > Mesh**
4. In Edit mode, select all vertices and press **F** to make a solid face
5. Tilt the mesh so the highest points are near the start of the level and the lowest points are near the end
6. Rename the mesh to `C:CameraLocus`

### Method 2: Individual Points

1. Add an Empty object (Shift+A > Empty > Plain Axes)
2. Rename it to `C:CameraLocus`
3. Create additional Empty objects as children of CameraLocus
4. Place these objects where you want the camera path points
5. Name them `01`, `02`, `03`, etc. in order
6. The vertical position does not matter — only X and Z position are used

## Adding Ref Points (Entities)

Ref points are empty objects that spawn game entities. They appear in the `RefPoints` hierarchy in the glTF file.

Common ref points:

| Name | Description |
|---|---|
| `START1-1` | Player 1 start position |
| `SAFESPOT` | Respawn checkpoint — single point where the ball respawns after breaking or falling off |
| `BADBALL` | Enemy 8-ball. Works on all levels. Optional: `<CHASE>1</CHASE>`, `<HOME>x y z</HOME>`, `<SIZE>float</SIZE>`, `<SPINDISTANCE>float</SPINDISTANCE>` |
| `MOUSETRAP` | Mouse trap obstacle. Works on all levels. |
| `FLAG01`–`FLAG18` | Decorative flags |
| `BRIDGE` | Bridge object |
| `SMALLFLAG` | Small decorative flag |
| `SECRET` | Secret area trigger |
| `UNLOCKSECRET` | Unlocks a secret arena |

### Ref Point Properties

Ref points can have material properties (ambient, diffuse, specular, emissive, power, hasReflection, texture). These are stored as Blender Custom Properties on the empty object. When you extract a level, these properties are automatically populated. When you create new ref points, they use default values unless you manually add custom properties.

## Material Properties

See the [Material Properties](Material-Properties) page for details on how MESHWORLD materials map to Blender's material system.

In short:
- **Base Color** = diffuse color
- **Metallic** = specular strength (0 = no specular, 1 = full)
- **Roughness** = inverse of shine (0 = very shiny, 1 = dull)
- **Emissive** = emissive color (glowing parts)
- Attach texture images to the Base Color input

## Scene Metadata

For new levels, you need to set up scene metadata. The easiest way is to extract an existing level and reuse its `SceneMetadata` node. Alternatively, create an Empty named `SceneMetadata` and add these Custom Properties:

| Property | Type | Description |
|---|---|---|
| `backgroundColor` | Array [R, G, B] | Background/fog color |
| `ambientColor` | Array [R, G, B] | Ambient light color |
| `rootBoundMin` | Array [X, Y, Z] | Minimum bounds of the level |
| `rootBoundMax` | Array [X, Y, Z] | Maximum bounds of the level |

If you skip this, HamsterMall uses default colors from the Create MESHWORLD tab and very large bounding boxes.

## Exporting

1. In Blender, export as glTF 2.0 (.glb or .gltf). Make sure in the Include section, you check "Punctual Lights" and "Custom Properties" (if using them)
2. Open HamsterMall and go to the **Create MESHWORLD** tab
3. Load your glTF file and export to MESHWORLD
4. Copy the MESHWORLD file to your Hamsterball levels folder (see [Getting Started](Getting-Started) for level file names)
5. **Delete any `.cached` file** for that level
6. Run the game as administrator

## Run as Administrator

Hamsterball needs admin access to read level files in `Program Files`:

- Right-click `Hamsterball.exe` > **Run as administrator**
- Or: Right-click > Properties > Compatibility tab > check "Run this program as an administrator"
