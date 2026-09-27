# HamsterMall

HamsterMall is a tool for converting between Hamsterball's binary `.MESHWORLD` level files and the standard glTF format (`.glb`/`.gltf`), allowing you to edit levels in Blender.

## NOTICE

This wiki was largely written by Hamsterbot, an AI. There are likely some things wrong in this documentation, and over time I will try to fix them. If you have any issues, you can ask questions in the Hamsterball discord server here: https://discord.gg/hpsd4FX

## Features

- **Extract** `.MESHWORLD` files to glTF for editing in Blender
- **Export** glTF files back to `.MESHWORLD` for use in the game
- Supports all MESHWORLD data: geometry, materials, textures, ref points, splines, lights
- Preserves event names (`E:LIMIT`, `N:GOAL`, `E:JUMP`, etc.) for in-game triggers
- Two material modes: Simple (Blender Principled BSDF) and Thorough (preserve all data)
- Embed textures in GLB or keep them as external files

## Getting Started

1. Download the latest release from the [Releases page](https://github.com/kkuhn317/HamsterMall/releases)
2. See the [Getting Started Guide](Getting-Started) for a quick walkthrough
3. Check the [Level Making Guide](Level-Making-Guide) for how to build levels in Blender

New: the [Blender Add-on](Blender-Addon) works directly on `.MESHWORLD` and `.MESH` files with no glTF step, and replaces HamsterMall for most work.

## Wiki Pages

- [Blender Add-on](Blender-Addon) - Native add-on: direct MESHWORLD/MESH import-export, no glTF step
- [Getting Started](Getting-Started) - Quick walkthrough of the extract → edit → export workflow
- [Level Making Guide](Level-Making-Guide) - How to build levels in Blender (based on the original Raptisoft wiki tutorial)
- [Event & Object Reference](Level-Objects-Reference) - Complete list of all event names, collision events, and level-specific objects
- [Texture Guide](Texture-Guide) - How textures work in MESHWORLD and glTF
- [Material Properties](Material-Properties) - How materials map between MESHWORLD and Blender
- [Troubleshooting](Troubleshooting) - Common issues and fixes
- [MESHWORLD Format Spec](MESHWORLD-Format-Spec) - Technical binary format documentation
