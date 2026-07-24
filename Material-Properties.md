# Material Properties

How MESHWORLD materials map to Blender's material system and what glTF extras are used for.

## Material Structure

Each MESHWORLD material (called a "RenderContext") is 0x50 bytes in memory and contains four color channels:

| Field | Size | Description |
|---|---|---|
| Ambient | 4 floats (16 bytes) | Ambient color (RGBA) |
| Diffuse | 4 floats (16 bytes) | Diffuse color (RGBA) |
| Specular | 4 floats (16 bytes) | Specular color (RGBA) |
| Emissive | 4 floats (16 bytes) | Emissive color (RGBA) - stored separately in binary format |
| Shine/Power | 1 float (4 bytes) | Specular power (shininess) |
| HasReflection | 1 int (4 bytes) | D3D render state flag (not a real reflection) |
| HasTexture | 1 int (4 bytes) | Whether a texture is attached |
| TexturePtr | 1 pointer (4 bytes) | Runtime pointer to loaded texture (not stored in file) |

In the MESHWORLD file, each material is stored as 72 bytes (4 colors x 16 bytes + shine + hasReflection), followed by a separate 4-byte `hasTexture` flag and optional texture filename string.

## Blender Mapping

### Simple Mode (default)

Simple mode maps MESHWORLD materials to Blender's Principled BSDF for easy editing:

| MESHWORLD Field | Blender/glTF Property | Notes |
|---|---|---|
| Diffuse | `baseColorFactor` (Base Color) | Direct mapping |
| Emissive | `emissiveFactor` (Emissive) | Direct mapping |
| Specular | `metallicFactor` (Metallic) | Average of RGB channels |
| Power/Shine | `roughnessFactor` (Roughness) | Inverted: `roughness = 1.0 - min(power/100, 1.0)` |
| Ambient | glTF extra | No PBR equivalent |
| HasReflection | glTF extra | D3D render state, not a real reflection |
| Texture | `baseColorTexture` | Standard glTF texture |

To edit materials in Simple mode:
- **Base Color** = diffuse color
- **Metallic** = specular strength (0 = no specular, 1 = full specular)
- **Roughness** = inverse of shine (0 = very shiny, 1 = dull)
- **Emissive** = emissive color (glowing parts)

### Thorough Mode

Thorough mode stores ALL MESHWORLD material fields as glTF extras (Blender Custom Properties):

| MESHWORLD Field | glTF Extra Key | Type |
|---|---|---|
| Ambient | `ambient` | Array [R, G, B, A] |
| Specular | `specular` | Array [R, G, B, A] |
| Power | `power` | Float |
| HasReflection | `hasReflection` | Integer (0 or 1) |

In Thorough mode, the exporter reads these extras directly instead of deriving values from PBR sliders. This gives perfect round-trip fidelity at the cost of being harder to edit in Blender (you have to edit Custom Properties instead of sliders).

## glTF Extras

Extras are stored as JSON key-value pairs on glTF Material objects. In Blender, they appear as Custom Properties in the Object Data or Material properties panel.

### What uses extras:

| Data | Extra Key | Why extras is needed |
|---|---|---|
| Material ambient | `ambient` | PBR has no ambient color concept |
| Material hasReflection | `hasReflection` | D3D render state flag, not a real reflection |
| Material specular (thorough only) | `specular` | Already mapped to metallic in simple mode |
| Material power (thorough only) | `power` | Already mapped to roughness in simple mode |
| Ref point materials | `ambient`, `diffuse`, `specular`, `emissive`, `power`, `hasReflection`, `texture` | Ref points have no mesh, so no material to attach to |
| Light type | `type` | Game's type field doesn't map to glTF light types |
| Scene metadata | `backgroundColor`, `ambientColor`, `rootBoundMin`, `rootBoundMax` | glTF has no scene background/ambient/bounds |

### What does NOT use extras:

- **Texture filenames** - Go through the standard glTF texture pipeline (Material → BaseColor → Image)
- **Diffuse color** - Stored as `baseColorFactor` in PBR
- **Emissive color** - Stored as `emissiveFactor` in PBR
- **Geometry/vertices** - Standard glTF mesh primitives
- **Normals** - Standard glTF NORMAL attribute
- **UVs** - Standard glTF TEXCOORD_0 attribute

## Transparency

The game stores transparency as an alpha channel in the diffuse color. A value of 1.0 (0x3F800000) means fully opaque. If the alpha is not 1.0, the material is flagged as translucent.

In the glTF export, alpha is preserved through the BaseColor RGBA value. Blender's Principled BSDF Alpha property controls this.

### The hasReflection flag

Despite its name, `hasReflection` is NOT a reflection. It corresponds to the 3DS Max `*MAP_REFLECT` ASE tag and enables the D3D `COLORVERTEX` render state (0x39). This flag tells the game to use per-vertex colors instead of material colors for rendering. It is stored as a glTF extra because PBR has no equivalent.

## Editing Materials in Blender

### Simple mode workflow:

1. Select your mesh object
2. Go to the Material Properties tab
3. Edit the Principled BSDF:
   - **Base Color**: The main color of the surface
   - **Metallic**: How shiny/metallic the surface looks (maps from specular)
   - **Roughness**: How rough the surface is (maps from shine/power - lower roughness = shinier)
   - **Emissive**: For glowing surfaces
4. Attach a texture image to the Base Color input if needed

### Thorough mode workflow:

1. Same as simple mode for Base Color and Emissive
2. Edit Custom Properties for ambient, specular, power, and hasReflection:
   - In the Material properties tab, scroll down to **Custom Properties**
   - These appear as arrays (e.g. `ambient = [0.5, 0.5, 0.5, 1.0]`)
   - Edit values directly in the text fields

## Per-Mesh Bounding Boxes

Currently, HamsterMall writes the root bounding box for all meshes. The game uses per-mesh bounding boxes for frustum culling. Using root bounds means all meshes are always rendered (no culling). This is not a correctness issue but may affect performance on very large levels.
