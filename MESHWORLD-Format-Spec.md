# MESHWORLD Format Spec

Technical documentation of the MESHWORLD binary format used by Hamsterball.

## Overview

A MESHWORLD file contains:
1. Section 1: Ref points (entity spawn points)
2. Section 2: Splines (camera paths)
3. Section 3: Lights
4. Section 4: Background and ambient colors
5. Section 5: Vertices
6. Section 6: Root bounding cube
7. Section 7: Mesh hierarchy (meshbuffers with materials, textures, strips)

There is also a sub-level count at the beginning of Section 7. If sub-level count > 0, the file contains child levels (used for multi-part levels). If sub-level count < 1, the file contains meshbuffer data directly.

## Binary Layout

All values are little-endian. Strings are length-prefixed (4-byte length + chars + null terminator).

### Section 1: Ref Points

```
int32  refPointCount
for each ref point:
  string  name          (length-prefixed, null-terminated)
  float32 positionX
  float32 positionY
  float32 positionZ
  float32 rotZ           (Euler degrees)
  float32 rotY
  float32 rotX
  int32   hasColor       (0 or 1)
  if hasColor == 1:
    float32[4] ambient   (RGBA)
    float32[4] diffuse   (RGBA)
    float32[4] specular  (RGBA)
    float32[4] emissive  (RGBA)
    float32    power     (shine strength)
    int32      hasReflection
    int32      hasTexture
    if hasTexture == 1:
      string  textureFilename
```

### Section 2: Splines

```
int32  splineCount
for each spline:
  string  name
  int32   pointCount
  for each point:
    float32 x
    float32 y
    float32 z
```

### Section 3: Lights

```
int32  lightCount
for each light:
  int32   type          (0 = directional)
  float32 positionX
  float32 positionY
  float32 positionZ
  float32 directionX     (point in space, not unit vector)
  float32 directionY
  float32 directionZ
  float32 colorR
  float32 colorG
  float32 colorB
```

### Section 4: Background and Ambient Colors

```
float32[3] backgroundColor  (RGB)
float32[3] ambientColor       (RGB)
```

### Section 5: Vertices

```
int32  vertexCount
for each vertex:
  float32 x, y, z        (position)
  float32 nx, ny, nz     (normal)
  float32 u, v            (texture coordinates)
```

### Section 6: Root Bounding Cube

```
float32[3] boundMin  (min x, y, z)
float32[3] boundMax  (max x, y, z)
```

### Section 7: Mesh Hierarchy

```
int32  subLevelCount
if subLevelCount >= 1:
  // File contains child levels, not direct mesh data
  for each subLevel:
    (recursively loads as a Level object via vtable[0x34])
else:
  int32  meshBufferCount
  for each meshbuffer:
    // Material array is shared across all meshbuffers
    // (allocated once at meshWorld+0x28, count at meshWorld+0x24)

    string  name            (meshbuffer name, max 256 chars)
    int32   materialRef     (index into material array)

    float32[4] ambient      (material ambient RGBA)
    float32[4] diffuse      (material diffuse RGBA)
    float32[4] specular     (material specular RGBA)
    float32[4] emissive    (material emissive RGBA)
    float32    power        (shine strength)
    int32      hasReflection
    int32      hasTexture
    if hasTexture == 1:
      string  textureFilename

    int32  stripCount
    for each strip:
      int32  triangleCount
      int32  vertexOffset    (index into global vertex array)
```

### Material Memory Layout (0x50 bytes per material)

```
Offset  Size    Field
+0x00   4       (padding/reserved)
+0x04   16      diffuse (4 floats: R, G, B, A)
+0x14   16      ambient (4 floats: R, G, B, A)
+0x24   16      specular (4 floats: R, G, B, A)
+0x34   16      emissive (4 floats: R, G, B, A)
+0x44   4       power/shine (float)
+0x48   4       texture pointer (runtime, NULL = no texture)
+0x4C   1       hasTransparency flag (bool, derived from alpha != 1.0)
+0x4D   1       hasReflection flag (bool)
```

## Name Tag Parsing

When the game loads a meshbuffer, it scans the name string for prefixes and modifiers:

| Check | Method | Flag Set |
|---|---|---|
| Starts with `O:` | `__strnicmp` | translucent render flag (+0x862) |
| Starts with `T:` | `__strnicmp` | decal render flag (+0x85F) |
| Starts with `N:GLASS` | `__strnicmp` | glass render flag (+0x218) |
| Starts with `E:` | `__strnicmp` | event trigger flag (+0x863) |
| Contains `(NOSHADOW)` | `strstr` | no-shadow flag (+0x85E) |
| Contains `(WANTZ)` | `strstr` | Z-write flag (+0x861) |

## Collision Event Matching

Collision events are matched using `__stricmp` (exact, case-insensitive) or `__strnicmp` (prefix, case-insensitive). The name stored at `sceneobj+0x864` is compared against event name strings.

### Exact match events:
- `E:LIMIT`
- `E:BREAK`
- `E:JUMP`
- `N:GOAL`
- `N:WATER`
- `N:TARPIT`
- `N:NOCONTROL`

### Prefix match events (additional text allowed after prefix):
- `N:SECRET` (8 chars)
- `N:UNLOCKSECRET` (14 chars)
- `E:NODIZZY` (9 chars)
- `E:SAFESWITCH` (12 chars)
- `E:ACTION` (8 chars)
- `E:TRAJECTORY` (12 chars)
- `E:DROPIN` (checks name+2, so 7 chars total)
- `E:PIPEBONK` (checks name+2, so 9 chars total)
- `E:POPOUT` (checks name+2, so 7 chars total)
- `E:ZOOP` (checks name+2, so 6 chars total)

## Axis Conversion

MESHWORLD uses game world coordinates. HamsterMall converts to/from Blender coordinates:

| Direction | Formula |
|---|---|
| MESHWORLD → Blender (position) | `blender = game / 50.0` |
| Blender → MESHWORLD (position) | `game = blender * 50.0` |
| MESHWORLD → Blender (Z axis) | `blenderZ = -gameZ / 50.0` |
| Blender → MESHWORLD (Z axis) | `gameZ = -blenderZ * 50.0` |

The Z axis is flipped because the game uses a left-handed coordinate system (D3D) while Blender uses right-handed (OpenGL).

## File Size

A typical MESHWORLD file ranges from a few KB (simple arena) to ~200KB (complex race level like Impossible). The largest game files are LevelImpossible (~180KB) and Level3/Dizzy (~120KB).

## Encryption

Some custom MESHWORLD files use XOR encryption. The game checks for a specific header byte and XOR-decrypts the file if needed. HamsterMall does not handle encrypted files - use the XOR decryption tool separately if needed.
