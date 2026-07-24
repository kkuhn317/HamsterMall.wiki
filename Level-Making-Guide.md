# Level Making Guide

Based on the original Raptisoft wiki tutorial, updated for the HamsterMall workflow.

This guide assumes you have a basic understanding of Blender. If you are new to Blender, here is a good tutorial series: https://www.youtube.com/watch?v=nIoXOplUvAw

## Basic Steps

1. Extract an existing level using HamsterMall (see [Getting Started](Getting-Started))
2. Open the exported glTF file in Blender
3. Make your edits (platforms, walls, special objects, etc.)
4. Export back to glTF and convert to MESHWORLD using HamsterMall

## Platforms and Walls

The easiest way to make platforms is to create separate mesh objects for floors and walls.

- **Floors**: Any mesh object will work. The ball rolls on top of it.
- **Walls**: Name the mesh object `S:WALLS(NOSHADOW)` to mark it as a wall that doesn't cast shadows. The `S:` prefix tells the game to render it as a solid mesh, and `(NOSHADOW)` disables shadow casting for performance.

### Important: Keep floors and walls as separate objects

If you combine floors and walls into a single mesh, the game's collision system may not work correctly. Each platform should be its own mesh object.

## Naming Objects

Object names in Blender become meshbuffer names in the MESHWORLD file. The game uses these names to determine rendering and collision behavior.

### Name Prefixes

| Prefix | Meaning | Effect |
|---|---|---|
| (none) | Normal geometry | Standard rendering and collision |
| `S:` | Solid mesh | Rendered normally (used for walls) |
| `O:` | Translucent | Rendered with alpha blending |
| `T:` | Decal | Rendered as a decal on top of other geometry |
| `N:GLASS` | Glass | Rendered with alpha testing |
| `E:` | Event | Invisible trigger zone (no visible geometry) |
| `N:` | Named event | Visible geometry with a collision event |

### Name Modifiers

These can be appended to any name in parentheses:

| Modifier | Effect |
|---|---|
| `(NOSHADOW)` | Disables shadow casting |
| `(WANTZ)` | Enables Z-buffer writing |

### Blender Suffixes

When you duplicate objects in Blender, it appends `.001`, `.002`, etc. to the name. HamsterMall automatically strips these suffixes during export, so `E:LIMIT.001` becomes `E:LIMIT` in the MESHWORLD file. This is important because the game uses exact string matching for event names.

## Adding the Start, Goal, and Checkpoints

These are added as **empty objects** (Add > Empty > Plain Axes) in the RefPoints hierarchy.

- **Start**: Place an empty named `START1-1` at the start location. For multiplayer, use `START2-1`, `START3-1`, `START4-1`.
- **Goal**: Name a mesh object `N:GOAL` on your goal platform. The ball triggers the goal when it touches this mesh.
- **Checkpoints**: Add empty objects named `SAFESPOT` where you want the ball to respawn if it falls or breaks.

## Adding Special Objects

See the [Event Reference](Event-Reference) for a complete list of special objects and events.

### Mesh-based events (visible geometry):

Add a mesh object and name it according to the event you want:

- `N:GOAL` - Goal trigger
- `N:WATER` - Water (slows the ball)
- `N:TARPIT` - Tar pit (stops the ball)
- `N:NOCONTROL` - Removes player control
- `N:BUMPER1` - Bumper (bounces the ball). Must use numbered name. Available bumper count depends on the level.

### Plane-based events (invisible triggers):

Add a mesh > Plane and name it with an `E:` prefix:

- `E:LIMIT` - Kill plane (respawns the ball at last checkpoint)
- `E:JUMP` - Jump pad (launches the ball upward)
- `E:BREAK` - Breaks the ball
- `E:DROPIN` - Drop-in sound trigger
- `E:PIPEBONK` - Pipe bonk sound trigger
- `E:POPOUT` - Pop-out sound trigger
- `E:ZOOP` - Zoop sound trigger
- `E:NODIZZY` - Grants temporary dizzy immunity (use XML tags for TIME parameter)
- `E:ACTION` - Custom action trigger (use XML tags for SCORE, ONCE parameters)
- `E:TRAJECTORY` - Trajectory modifier (use XML tags for X, Y, Z parameters)
- `E:SAFESWITCH` - Switches the ball to a safe state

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
2. Shape it to match the camera path (keep it horizontal - do not make it go up or down)
3. In Object mode, convert it to a mesh: **Object > Convert > Mesh**
4. In Edit mode, select all vertices and press **F** to make a solid face
5. Tilt the mesh so the highest points are near the start of the level and the lowest points are near the end
6. Rename the mesh to `C:CameraLocus`

### Method 2: Individual Points

1. Add an empty object (Add > Empty > Plain Axes)
2. Rename it to `C:CameraLocus`
3. Create additional empty objects as children of CameraLocus
4. Place these objects where you want the camera path points
5. Name them `01`, `02`, `03`, etc. in order
6. The vertical position does not matter - only X and Z position

## Adding Ref Points (Entities)

Ref points are empty objects that spawn game entities. They are stored in the `RefPoints` hierarchy in the glTF file.

Common ref points:

| Name | Description |
|---|---|
| `START1-1` | Player 1 start position |
| `SAFESPOT` | Respawn checkpoint |
| `BADBALL` | Enemy ball. Optional params: `<CHASE>1</CHASE>`, `<HOME>x y z</HOME>`, `<SIZE>float</SIZE>`, `<SPINDISTANCE>float</SPINDISTANCE>` |
| `MOUSETRAP` | Mouse trap obstacle |
| `FLAG01` through `FLAG18` | Decorative flags |
| `BRIDGE` | Bridge object |
| `SMALLFLAG` | Small decorative flag |
| `SECRET` | Secret area trigger |
| `UNLOCKSECRET` | Unlocks a secret arena |

### Ref Point Properties

Ref points can have material properties (ambient, diffuse, specular, emissive, power, hasReflection, texture). These are stored as Blender Custom Properties on the empty object. When you extract a level, these properties are automatically populated. When you create new ref points, they use default values unless you manually add custom properties.

## Material Properties

See the [Material Properties](Material-Properties) page for details on how MESHWORLD materials map to Blender's material system.

## Exporting

1. In Blender, export as glTF 2.0 (.glb or .gltf)
2. Open HamsterMall and go to the **Create MESHWORLD** tab
3. Load your glTF file and export to MESHWORLD
4. Copy the MESHWORLD file to your Hamsterball levels folder
5. **Delete any `.cached` file** for that level
6. Run the game as administrator

## Run as Administrator

Hamsterball needs admin access to read level files in `Program Files`:

- Right-click `Hamsterball.exe` > **Run as administrator**
- Or: Right-click > Properties > Compatibility tab > check "Run this program as an administrator"
