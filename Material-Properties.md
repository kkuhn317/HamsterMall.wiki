# Material Properties

How to set up materials for your Hamsterball levels in Blender.

> Using the [Blender Add-on](Blender-Addon)? Skip to [Add-on materials](#add-on-materials) — same ideas, no modes, no clamping.

## The Basics

Each surface in your level has a material. In Blender, you edit it with the Principled BSDF shader. When you export to MESHWORLD, HamsterMall converts the Blender settings back to the game's material format.

For new surfaces you create yourself, there are only 4 settings to care about:

| Blender setting | What it does in-game | How to use it |
| --- | --- | --- |
| Base Color | Main surface color | Pick any color. Alpha below 1.0 = semi-transparent (see below) |
| Metallic | Shininess strength | 0 = matte (no highlight). Higher = brighter highlight. Leave at 0 unless you want shine |
| Roughness | Highlight sharpness (reversed) | 0 = tight sharp dot. 1 = wide soft glow |
| Emission | Self-glow | Black = no glow. Any color = glowing surface |

## Slider details

### Base Color (surface color)

The main color of the surface. For new surfaces, this also sets the ambient color automatically, so you only need to pick it once.

### Metallic (shininess strength)

Controls how bright the specular highlight is:

- 0.0 = no highlight (correct for most walls, floors, matte surfaces)
- 0.3–0.5 = shiny plastic
- 1.0 = maximum shine

New materials write this as a gray shininess (same value on all three color channels). Multi-colored shine from original game levels is preserved only in thorough mode (see below).

### Roughness (highlight sharpness, reversed)

Controls how tight or soft the highlight is. Note it runs opposite to the game's value — lower roughness means a sharper highlight:

- 0.0 = sharpest highlight
- 0.5 = medium
- 0.9 = soft (typical for rails and walls in the original levels)
- 1.0 = softest

### Emission (glow)

Black means no glow. Any other color makes the surface glow with that color. Works in both simple and thorough mode, and survives round-trips.

## Transparent Surfaces

To make a surface semi-transparent:

1. Set Base Color alpha to less than 1.0
2. Set the material's Blend Mode to Alpha Blend (in the material properties, under Settings)
3. The surface will be translucent in-game

## Thorough Mode

When extracting a MESHWORLD file, the "Thorough Extraction (preserve all data)" checkbox controls how exact the conversion is:

- **Simple (default, checkbox off):** shininess comes from the Metallic / Roughness sliders, so you can tweak the look freely in Blender. The original ambient color is kept automatically.
- **Thorough (checkbox on):** the exact original values (ambient color, specular color, sharpness, reflection flag) are stored as Custom Properties on each material. On export, those exact values are written back, overriding the Metallic / Roughness sliders.

Use thorough mode when editing an original game level and you want untouched surfaces to stay exactly as they were. You can view and edit the stored values in Blender under Material Properties → Custom Properties:

| Custom Property | Description |
| --- | --- |
| ambient | Ambient color — kept automatically even in simple mode |
| specular | Shininess color — thorough mode only, overrides the Metallic slider |
| power | Highlight sharpness — thorough mode only, overrides the Roughness slider |
| hasReflection | Reflection flag (0 or 1) — leave alone unless you know the level used it |

Note: in thorough mode the Metallic / Roughness sliders are only for preview — the Custom Property values are what actually get exported. To switch a thorough material back to slider control, delete its `specular` and `power` Custom Properties.

## Tips

- For matte surfaces: Metallic 0.0, Roughness 1.0
- For shiny plastic: Metallic 0.3–0.5, Roughness 0.3
- For mirror-like: Metallic 1.0, Roughness 0.0
- Diffuse color always comes from Base Color; the other sliders only affect the highlight and glow

## Add-on materials

If you use the [Blender Add-on](Blender-Addon) directly, open **Material Properties → Hamsterball Material**. The Simple and Thorough modes described above belong to HamsterMall.

- **Diffuse and Alpha** work with Principled Base Color and Alpha. On textured materials, use the panel to tint the image and adjust opacity.
- **Emissive** uses emission color multiplied by strength for a directly connected Principled BSDF or Emission shader with constant inputs. If either input is linked, set the game color in the panel.
- **Specular and Power** control the exported highlights. The Blender preview approximates them. The add-on preserves specular intensities above 1.0.
- **Ambient and Has Reflection** are game-specific settings. Set them in the panel.

See [Materials and textures](Blender-Addon#materials-and-textures) for preview settings, texture filenames and export behavior.
