<h1 align="center">World Creator 2026 - Procedural Terrain and Landscape Generator for Windows 10/11</h1>

<p align="center"><i>World Creator 2026 is a real-time terrain and landscape generator for Windows 10 and 11. Environment artists, level designers, and technical artists use it to build heightmaps, sculpt terrain on the GPU, layer biome materials, and export finished landscapes into game engines and rendering tools.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0969da?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="World Creator 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://joaquin-ortiz-4.github.io/world-creator-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About World Creator 2026

World Creator 2026 is a terrain generation application from BiteTheBytes that builds procedural landscapes in a live viewport instead of baking them ahead of time. Unlike sculpting apps that treat terrain as a mesh, it keeps the landscape as a stack of non-destructive filters and layers, so erosion, noise, and material rules can be re-ordered or re-tuned at any point. It sits between a dedicated modeling tool and a full game engine world builder, and it is aimed squarely at people who need believable outdoor ground fast.

The program is built for the Windows workflow around game development and pre-visualization: heightmaps and splat maps go out as 16-bit images, meshes export to standard interchange formats, and landscape assets drop straight into Unreal Engine or Unity through their terrain importers. Because outputs are ordinary files, World Creator 2026 runs comfortably alongside your engine, your DCC package, and your texture tooling without owning the pipeline. Version 2026 continues the series' GPU-first design, so heavier erosion and sculpting passes run on the graphics card rather than the CPU.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1909, 64-bit | Windows 11, 64-bit |
| CPU | 4-core Intel Core i5 or AMD Ryzen 5 | 8-core Intel Core i7 or AMD Ryzen 7 |
| RAM | 16 GB | 32 GB or more |
| GPU | DirectX 11 card with 4 GB VRAM | DirectX 12 card with 8 GB+ VRAM |
| Storage | 20 GB free space | 50 GB free space on an SSD |
| Export resolution | 4K heightmap (4096 px) | 8K to 16K heightmap with 16-bit precision |

## What It Does

* Generates procedural terrain in real time from noise, curves, and shape layers held in a live preview.
* Applies erosion filters such as hydraulic, thermal, and coastal weathering to a landscape without baking the result.
* Sculpts heightmaps directly on the GPU with brushes and masks, leaving the base procedural stack editable underneath.
* Stacks biome material layers that assign sand, rock, grass, and snow based on height, slope, and curvature rules.
* Distributes objects like trees, boulders, and buildings with a node-based scatter graph tied to terrain attributes.
* Exports heightmaps, splat maps, and meshes to Unreal Engine, Unity, Blender, and common image formats.
* Renders preview images and flythrough turntables for client review before a single asset enters the engine.

## Why It's Useful

Building an outdoor landscape from scratch in a 3D modeler is slow, and once you have eroded terrain, editing it means starting the sculpt over. World Creator 2026 keeps the recipe: you change the erosion strength or a noise layer and the whole terrain regenerates a second later. That is the difference between spending an afternoon on one mountain range and trying out ten variations of it before lunch.

The material and scatter layers solve the second half of the problem, which is populating the ground you just made. Hand-painting a splat map across a 16K terrain is technically possible and practically miserable, and scattering trees by hand over thousands of hectares is worse. A node graph that says "place conifers where slope is under 30 degrees and elevation is between 400 and 900 meters" gets you close in seconds and lets you refine from there.

It also removes a common export headache. Heightmaps come out as 16-bit images sized exactly to your engine's landscape grid, splat maps match the layer convention of their target, and the mesh export keeps your scale consistent. Instead of resolving an import mismatch at 11 p.m. before a review, you drop the files in and they line up.

## Getting Started

1. Run the installer, accept the license, and choose a drive with at least 50 GB free for scratch files and export caches.
2. Launch World Creator 2026 and pick a starter world size and grid resolution on the New Terrain dialog, for example 8K by 8K at 2048 px.
3. Add a Procedural layer from the left toolbar and drag a Mountain or Canyon shape into the layer list to see terrain appear in the viewport.
4. Open the Filters panel and drop a Hydraulic Erosion filter above the material layers, then drag its strength slider until channels and valleys form.
5. Export with File > Export > Heightmap, set bit depth to 16-bit, and confirm the file opens correctly in your engine's landscape import dialog.

## Common Tasks

**Build a mountain range for an Unreal landscape.** Create a new 8K terrain, add a Mountain shape layer and a Noise layer for breakup, then apply Hydraulic Erosion with a moderate strength. Export the heightmap as a 16-bit PNG and import it into your Unreal landscape actor.

**Scatter trees across a valley floor.** Add a Distribution layer, connect a slope and an elevation filter into the scatter graph, and assign your tree mesh as the instance. Adjust the density input until the forest thins out naturally near the ridgelines.

**Prepare a terrain for a client review.** Switch the viewport to the render preview, add a sky HDRI in the Environment panel, and use Export > Render Image to save a high-resolution still. A short turntable can be rendered from the same panel with the camera animation preset.

**Iterate on a landscape without re-exporting.** Keep the project file open in the viewport, disable individual filter layers with the checkbox beside each one, and compare variations side by side. Once the stack is settled, re-export the heightmap and splat maps in one batch.

## FAQ

### Does World Creator 2026 load heightmaps made in other tools?
Yes. Use File > Import > Heightmap to bring in a 16-bit image and it becomes a sculpt layer you can paint on, erode, or blend with procedural terrain above it.

### Can I export to Unreal Engine and Unity without extra plugins?
The built-in exporters write heightmaps, splat maps, and meshes in formats both engines import natively. You run the exporter, then use the engine's own landscape import dialog on the resulting files.

### What file format does World Creator 2026 save projects in?
Projects are saved in the native .wcproj format, which stores the full layer stack, material graphs, and scatter setups. Export files are separate and are written when you choose an export option.

### Does the erosion simulation run on the CPU or the GPU?
Erosion and most sculpting operations run on the GPU, which is why the recommended spec asks for a DirectX 12 card. Larger grids and higher erosion iteration counts lean harder on VRAM.

## Notes

World Creator is a product of BiteTheBytes GmbH. Unreal Engine is a trademark of Epic Games, Unity is a trademark of Unity Technologies, and Windows is a trademark of Microsoft Corporation. Referenced names belong to their respective owners.