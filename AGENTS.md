# Ceiling tile: notes for AI agents

Mineral ceiling panels for Blender and Cycles: cracked, pinholed or smooth, with yellowing and water stains. There are no models here. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Ceiling tile.blend", link=True, relative=False) as (src, dst):
    dst.materials = ['Fissured ceiling tile', 'Pinhole ceiling tile', 'Smooth ceiling tile']
material = dst.materials[0]
```

## What to rely on

- **Materials:** **Fissured ceiling tile**, **Pinhole ceiling tile**, **Smooth ceiling tile**.
- **UVs:** `UVMap`, where 1 unit is 1 metre.
- **Optional point attributes, 0 to 1:** `grime`, `tone`.

## Change it

The script is `ceiling-tile/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Look at it close up and from a few metres away.
