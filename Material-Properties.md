# Material Properties

How to set up materials for your Hamsterball levels in Blender.

## The Basics

Each mesh in your level can have a material. In Blender, this uses the **Principled BSDF** shader. When you export to MESHWORLD, HamsterMall converts the Blender properties back to the game's material format.

## Slider Mapping

| Blender Slider | Hamsterball Property | How It Works |
|---|---|---|
| **Base Color** | Diffuse color | The main color of the surface |
| **Roughness** | Power (specular sharpness) | Lower roughness = sharper, tighter highlight. Higher roughness = wider, softer highlight |
| **IOR** | Specular intensity | Higher IOR = brighter, more visible highlight. Lower IOR = dimmer highlight. Range 1.0–5.0 covers all game values |
| **Emissive** | Not exported | Can be used for preview in Blender, but has no effect in-game |

### IOR (Specular Intensity)

The IOR slider controls how bright the specular highlight is. HamsterMall maps it to the game's specular value:

- IOR 1.0 = no specular highlight (game specular 0.0)
- IOR 3.0 = medium highlight (game specular 0.5)
- IOR 5.0 = strong highlight (game specular 1.0)

The useful range is 1.0–5.0. Anything above 5.0 looks similar to 5.0.

### Roughness (Specular Sharpness)

The Roughness slider controls how sharp or soft the highlight is. It maps to the game's power value:

- Roughness 0.0 = maximum sharpness (game power 100)
- Roughness 0.5 = medium (game power 50)
- Roughness 1.0 = maximum softness (game power 0)

### Metallic

The Metallic slider is not used for specular — leave it at 0. Specular is controlled entirely by IOR.

## Transparent Surfaces

To make a surface semi-transparent:

1. Set **Base Color** alpha to less than 1.0
2. Set the material's **Blend Mode** to **Alpha Blend** (in the material properties, under Settings)
3. The surface will be translucent in-game

## Thorough Mode

By default, HamsterMall uses a simplified material mapping. If you need exact round-trip fidelity (every value preserved), check **Thorough Extraction** when importing a MESHWORLD file.

In thorough mode, all material values are stored as Custom Properties on the material. You can edit them in Blender's Material Properties panel under **Custom Properties**. These are preserved on export.

| Custom Property | Description |
|---|---|
| **ambient** | Ambient color (RGBA) — not editable via Blender sliders |
| **specular** | Specular color (RGBA) — overrides IOR if present |
| **power** | Specular sharpness — overrides roughness if present |
| **hasReflection** | Environment reflection flag (0 or 1) |

## Tips

- For matte surfaces: set IOR to 1.0 and Roughness to 1.0
- For shiny plastic: set IOR to 3.0 and Roughness to 0.3
- For mirror-like: set IOR to 5.0 and Roughness to 0.0
- The game uses these values for the specular highlight only — diffuse color comes from Base Color
