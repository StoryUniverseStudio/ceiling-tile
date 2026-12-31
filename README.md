# Ceiling tile

Mineral ceiling panels for Blender and Cycles: cracked, pinholed or smooth, with yellowing and water stains.

This repository has materials only, with no models.

![Three ceiling panels: fissured, pinholed and smooth](images/preview.jpg)

## Files

| File | Textures |
|---|---|
| `Ceiling tile.blend` | None. It works at any distance |

## How to use it

1. Link or append the material you want:

| Material | For |
|---|---|
| **Fissured ceiling tile** | The common kind, with short cracks and small holes |
| **Pinhole ceiling tile** | Small holes only |
| **Smooth ceiling tile** | Plain |

2. Your model needs a UV map called `UVMap`, where 1 unit is 1 metre.

Water stains only show on a few panels, chosen by the `tone` attribute.

### Optional: wear and dirt

If your model has these point attributes, from 0 to 1, the material responds to them.

| Attribute | Shows |
|---|---|
| `grime` | Dirt that is spread out |
| `tone` | A slightly different shade for each tile, from 0 to 1 |

**To change it,** append the material and change the settings on its **Ceiling tile** node: colour, cracks, pinholes, yellowing and water stains.

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested.

## Where the look comes from

It was made by eye, from general knowledge of office and school ceilings. It isn't matched to any brand.

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Suspended ceiling](https://github.com/StoryUniverseStudio/suspended-ceiling) and [Powder coat](https://github.com/StoryUniverseStudio/powder-coat).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.1:** the script has moved to [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). The materials are the same
- **1.0.0:** first version
