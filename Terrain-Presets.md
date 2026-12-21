Select a generated terrain and open **Terrain → Styles & Presets**. Picking a preset changes the selected landscape immediately. The terrain keeps its size and grid resolution. A preset can change the seed, relief, material and water settings. Save a copy first if you need to keep an earlier composition.

## Choose a starting point

| Preset | Look | Try first |
| --- | --- | --- |
| Mountains | Tall ridges and deep valleys | Adjust **Shape → Height** and **Noise → Ridges**. |
| Hills | Broad, rolling ground | Change **Noise → Scale** to vary the spacing. |
| Islands | Land separated by water | Raise **Water Level** to flood low ground. |
| Mesas | Stepped desert hills | Tune **Terraces** and **Terrace Step** together. |
| Alpine Scree | Broken crests and loose deposits | Compare the slopes with **Thermal steps** at 0 and 14. |
| Ochre Badlands | Warm, eroded terraces | Change **Warp** to bend the terraces. |
| Basalt Coast | Dark coastal cliffs | Start at the preset water level of 1.25 and lower it to expose the base. |
| Dune Field | Wind-shaped sand | Adjust **Direction** and **Bend** in the [Dune Field panel](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Dune-Field). |

![Warm light catches steep ledges and deposits of loose rock.](https://raw.githubusercontent.com/SneSivan888/Terrain-Generator-PRO/main/images/terrain.png)

## Shape the landscape in three passes

1. **Set the footprint.** In **Shape**, use **Size X/Y** for the land area and **Vertices X/Y** for the number of grid samples. Increasing the area with the same vertex count spreads the samples farther apart.
2. **Choose the silhouette.** Use **Seed** to explore layouts and **Scale** to change the size of the features. Once a ridge is in the right place, leave the seed alone and tune **Height**, **Offset** and **Ridges**.
3. **Add finer features.** Adjust **Noise → Detail** in small steps. Use **Adjustments → Smooth** if the surface looks too busy. Compare the result from the intended camera angle before increasing the grid resolution.

## Match the grid to the shot

For a 30 m tile with 151 vertices across, the grid spacing is 30 ÷ 150 = 0.20 m. A one-meter path spans about five grid intervals. On a 60 m tile, use 301 vertices across to keep that spacing. For steep cliffs, [adaptive topology](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Topology-and-Mesh-Conversion) can concentrate additional geometry where the slope changes.

If **Noise** disappears after switching to sand, open **Dune Field** instead. If changes to the seed seem to do nothing, check whether a [heightmap](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Heightmaps-and-Erosion) is replacing the base elevation.

[Water and Wet Shoreline](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Water-and-Wet-Shoreline) · [Materials and presets](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Materials-and-Presets)
