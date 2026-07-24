# Material Properties

How to set up materials for your Hamsterball levels in Blender.

## The Basics

Each mesh in your level can have a material. In Blender, this uses the **Principled BSDF** shader. The game converts these values back to its own format when you export.

## Material Settings

| Blender Slider | What It Does | Notes |
|---|---|---|
| **Base Color** | The main color of the surface | This is the diffuse color in-game |
| **Metallic** | Specular highlight intensity | 0 = no shine, 1 = full shine. Used as a specular proxy — not actual metal. |
| **Roughness** | How smooth or rough the surface is | Lower = shinier (polished), higher = duller (matte). This is inverted from the game's "power" value. |
| **Emissive** | Glowing color | For surfaces that should appear lit/glowing |
| **Alpha** | Transparency | 1.0 = fully opaque, lower = more transparent. Transparent materials will render with alpha blending in-game. |

## How to Edit a Material

1. Select your mesh object
2. Go to the **Material Properties** tab (sphere icon)
3. Click **New** if no material exists
4. Adjust the sliders:
   - **Base Color** — pick the surface color
   - **Metallic** — drag right for shinier highlights
   - **Roughness** — drag left for polished, right for matte
   - **Emissive** — set a color if the surface should glow
5. To add a texture, click the dot next to **Base Color** → **Image Texture** → Open your texture file

## Textures

See the [Texture Guide](Texture-Guide) for how to add and manage textures.

## Transparent Surfaces

To make a surface transparent (like glass or water):

1. Set **Alpha** below 1.0 on the material
2. Name the mesh with `O:` prefix (e.g. `O:GlassWindow`) so the game renders it with alpha blending
3. For actual glass collision, use `N:GLASS` as the name instead

## Simple vs Thorough Mode

HamsterMall has two material modes:

- **Simple mode** (default): Maps materials to Blender's Principled BSDF sliders. Easy to edit. Use this for most levels.
- **Thorough mode**: Stores all original game values as Custom Properties. Gives perfect round-trip fidelity but you have to edit raw values instead of sliders.

For most level makers, **Simple mode** is all you need. Switch to Thorough only if you need to preserve exact material values from an original level.

## Tips

- Don't worry about the Metallic slider being "wrong" for non-metal surfaces — it's just how HamsterMall maps the game's specular value to something you can edit in Blender
- If a material looks too shiny in-game, lower the Metallic slider
- If a material looks too dull, lower the Roughness slider
- You can reuse the same material across multiple meshes to keep things organized
