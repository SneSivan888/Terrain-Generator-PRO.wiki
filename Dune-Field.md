![Oblique sunlight reveals fine ripples on the face of a sand dune.](https://raw.githubusercontent.com/SneSivan888/Terrain-Generator-PRO/main/images/dune-field-2.31.6.png)

## Create a field or reuse a landscape

| | New object | Existing terrain |
| --- | --- | --- |
| Command | **Add → Mesh → Dune Field** | **Terrain → Styles & Presets → Dune Field** |
| Size | 200 × 200 m | Keeps the current dimensions |
| Grid | 512 × 512 vertices | Keeps the current resolution |
| Height scale | 10 m | 5% of the shorter side |
| Adaptive topology | Off | Keeps the current setting |

For example, on a 50 × 30 m landscape, applying the preset sets the height scale to 1.5 m. Adjust **Shape → Height** if the camera needs a taller silhouette.

## Build a wind-shaped ridge

1. Start with **Fine Geometry → Ripples** and **Surface Detail** at zero. This makes the crest profile easier to judge.
2. In **Dune Field**, change **Seed** until a long ridge crosses the view. Adjust **Scale** for spacing and **Direction** to rotate the pattern.
3. Set **Bend** to 0 and then try 0.2. Compare the curve of the crest. Adjust **Stretch** to lengthen the forms and **Variation** to break up repetition.
4. Increase **Crest Smoothness** if the skyline looks too sharp. Inspect the ridge from a low camera angle.
5. Open **Fine Geometry** and raise **Ripples** from 0 to 1. Adjust **Ripple Scale** for spacing. Add **Surface Detail** last and check a close-up.

Ripples change actual mesh heights. A 512 × 512 grid contains 262,144 vertices before refinement. Doubling both dimensions to 1024 × 1024 raises the count to 1,048,576. Increase the grid only when the camera can resolve the extra detail.

## Older dune scenes

Objects made with the standalone Dune Field 1.0.0 add-on keep their original node graph and controls. For the integrated water, road and scatter tools, create a field with the current extension. For an older Terrain Generator PRO landscape, save a copy and run **Upgrade Terrain** before selecting the preset.

[Add a shoreline](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Water-and-Wet-Shoreline) · [Control mesh density](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Topology-and-Mesh-Conversion)
