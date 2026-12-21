A heightmap stores one elevation per pixel. The terrain grid samples the image, so the image resolution and the mesh resolution affect different stages of the result.

## Carve a river valley

1. Select a generated terrain. In **Heightmap Generator**, choose **Terrain Type → River Valley** and start with **Map size** at 512 × 512.
2. In **Valley Shape**, click **Draw Valley** and drag a route across the visible terrain. Use **Curve Pen** in top view for more precise bends. Click **Back to Terrain**.
3. Start with **Floor width** at 2 m and **Floor below local zero** at 2 m. Adjust **Bank steepness** to make the sides gentler or steeper.
4. Click **Generate Heightmap**. This assigns the generated map, enables **Replace base elevation** and sets **Map influence** to 1. Save a copy first if you need to keep an existing map assignment.
5. Open **Water**, enable **Show Water** and start with **Water Level** at 0. Lower the level if the water spreads beyond the banks. This creates a level water surface, so it can also flood low areas away from the valley.

To build a ridge instead, choose **Alpine Ridges → Ridge Shape → Draw Ridge**. Adjust **Crest height**, **Ridge width** and **Crest sharpness**. The other terrain types are **Classic** and **Rolling Hills**.

## Import an elevation map

Choose **Load Heightmap** and select a grayscale image. Use **Non-Color** for height data. The generator samples the red channel, so each RGB channel of a grayscale map should contain the same elevation.

| Setting | How to use it |
| --- | --- |
| Replace base elevation | Turn on to blend toward the map’s elevation. Turn off to add the map’s relief to the procedural shape. |
| Map influence | Use 0 to inspect the base terrain and 1 for the full contribution. |
| Zero level | Image value that represents local elevation zero. |
| Height range (m) | Elevation difference between black and white. |
| Flip Y | Reverse the image vertically if the map faces the wrong way. |

**Example** · With **Zero level** at 0.5 and **Height range** at 20 m, black gives −10 m, mid-gray at 0.5 gives 0 m and white gives +10 m. These values describe the map before blending and later terrain effects.

## Weather the slopes

- **Detail Seed** changes the finest noise layers. Change it when you like the main landforms but want different small features.
- **Runoff incision** cuts channels along drainage paths in a generated heightmap. Start with a small depth and inspect the valley floor.
- **Thermal Erosion** moves material down steep terrain. Set **Thermal steps** above zero to reveal **Talus angle** and **Transport rate**. Compare 0 and 5 steps with the same seed. Increase the step count only after checking the silhouette.

## Choose the correct PNG

| Command | Contents |
| --- | --- |
| **Export 16-bit PNG** | The assigned heightmap. Choose this to reuse the source raster. |
| **Export Final Terrain** | The evaluated viewport surface in local XY, excluding water. Choose an output size from 256 to 4096 pixels per side. |

The final export records the elevation range in the PNG metadata. Keep a note of the minimum and maximum Z values if another application strips metadata. A heightmap cannot represent an overhang and its underside at the same XY position. For that, use a [mesh copy](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Topology-and-Mesh-Conversion).

[Add water and wet banks](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Water-and-Wet-Shoreline) · [Troubleshooting](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Troubleshooting)
