# Roblox Material Atlas Generator

A Blender 5.0+ extension that consolidates multi-material meshes into a single, draw-call-optimized texture atlas, remaps UV islands while preserving relative scale, and exports Roblox-ready FBX files.

## Features

* **Automatic Square Texture Atlas:** Scans all active material slots on selected meshes and packs each material's base color into a clean grid region (`256×256` up to `2048×2048`).
* **Scale-Preserving UV Remapping:** Groups connected UV islands per material and scales each group into its corresponding atlas region without distorting relative island proportions.
* **Optional Region Labels:** Renders each material's name centered inside its colored tile for quick visual verification.
* **Roblox `SurfaceAppearance` PBR Support:** Optionally generates matching `_Roughness` and `_Metallic` atlas maps alongside the `_Albedo` texture.
* **Multi-Mesh Batch Mode:** Combines materials from multiple selected mesh objects into a single shared texture atlas to reduce draw calls in Roblox Studio.
* **Non-Destructive Backup & Restore:** Stores a snapshot of original material slots, polygon assignments, and UV coordinates on the mesh so you can revert or regenerate safely at any time.
* **Roblox FBX Export & Validation:** Checks Roblox's 20,000-triangle limit per `MeshPart`, optionally applies scale and recalculates normals, and exports with Roblox-compatible scale (`0.01`) and axis (`-Z` forward, `Y` up) settings.

## Installation

### From GitHub Releases (ZIP)
1. Download the latest `roblox_material_atlas_generator-x.x.x.zip` from the [Releases](https://github.com/Aryan15-r/roblox-material-atlas-generator/releases) page.
2. Open **Blender 5.0+**.
3. Go to **Edit > Preferences > Get Extensions**.
4. Click the top-right dropdown arrow (`⌄`) and select **Install from Disk...**.
5. Select the downloaded `.zip` file (do not extract it first).

## Usage

1. In the **3D Viewport**, press `N` to open the sidebar and switch to the **Roblox Atlas** tab.
2. Select one or more mesh objects with assigned materials.
3. Configure your **Resolution**, **Region Padding**, and optional **Write Material Names** or **Generate PBR Maps** settings.
4. Click **Generate Material Atlas**.
5. *(Optional)* Click **Undo Atlas / Restore Originals** at any time to revert the mesh back to its original materials and UVs.
6. Set your destination file path and click **Export FBX for Roblox**.

## Building Locally via Blender CLI

To validate `blender_manifest.toml` and build the extension archive locally:

```bash
blender --factory-startup --command extension build --source-dir ./roblox_material_atlas_generator --output-dir .
```