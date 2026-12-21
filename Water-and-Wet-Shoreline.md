Use **Water Level** to place the water surface, **Custom Material Beach** to decide where sand appears, and **Wet Shoreline** to change how damp the existing material looks. Each control solves a different part of the shot.

## Add a damp bank

1. Select your terrain. All eight presets and heightmap landscapes support wet banks. For an older scene, save a copy and click **Water → Upgrade Terrain for Wet Shoreline** if it appears. Keep your current preset.
2. Open **Water**, enable **Show Water** and set **Water Level** so part of the terrain is above the surface and part is below it.
3. Switch to **Material Preview** or **Rendered** shading. Look across the beach at a low angle so reflections are easy to see.
4. Expand **Water → Wet Shoreline** and check **Enable Wet Shoreline**. If **Prepare Wet Material** appears, click it to add the effect to a copy of the active material.
5. Increase **Wet Width** until the damp strip is visible. Set **Edge Variation** to zero while adjusting the width, then raise it to break up the drying edge.
6. Move **Water Level** slightly. The damp band should follow the new shoreline, including the shallow side of the waterline.

### Wet Shoreline off

![Pale sand at the water's edge with Enable Wet Shoreline unchecked.](https://raw.githubusercontent.com/SneSivan888/Terrain-Generator-PRO/main/images/shoreline-dry.png)

### Wet Shoreline on

![A darker band of wet sand follows the waterline and fades unevenly up the beach.](https://raw.githubusercontent.com/SneSivan888/Terrain-Generator-PRO/main/images/shoreline-wet.png)

## Tune the effect

The feature starts disabled. These are the initial values in version 2.31.8.

| Control | Default | What to look for |
| --- | ---: | --- |
| Wetness | 0.88 | Overall strength. Use 0 to compare against the original surface. |
| Wet Width | 0.85 m | Distance from the waterline before edge variation, measured in local terrain units. |
| Softness | 0.92 | Fraction of the strip that fades out. Lower it for a wider fully wet area. |
| Edge Variation | 0.74 | Changes the width along the bank while keeping the contact line wet. |
| Patch Size | 1.10 m | Increase it for larger irregular patches. At zero edge variation this has no visible effect. |
| Darkening | 0.69 | Reduces the original surface brightness while keeping the texture visible. |
| Sheen | 0.82 | Reduces roughness near the water. Use a Principled BSDF for visible reflections. |

**For a soft sandy shore**, try the defaults first. If the sand looks too dark, reduce **Darkening** while keeping **Sheen** fixed. If it looks varnished, reduce **Sheen** instead.

**For a narrow rock edge**, try **Wet Width** at 0.25 m, **Softness** at 0.75 and **Edge Variation** at 0.45. Increase **Vertices X/Y** if the band breaks into angular segments.

## Fix a shoreline that looks wrong

- **No wet strip.** The water plane must cross terrain edges within its footprint. Check **Water Scale X/Y** if you reduced the plane. A fully submerged or fully dry tile has no shoreline.
- **The sand extends too far inland.** Adjust **Custom Material Beach → Coverage & Transitions → Width on land (m)**. This controls the material region independently of wetness.
- **The wet line misses displaced stones.** The generator samples the mesh before render-time displacement. Compare with displacement reduced, then refine the terrain grid if necessary.
- **A custom material does not react.** Check that the source uses Principled BSDF or Diffuse BSDF. Refresh edited layer copies with **Apply Materials**. Other shader types keep their own shading.

Wet Shoreline changes surface color and roughness. To move plants away from the water, use [Waterline Fade](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Roads-and-Scatter) instead.

[Layer beach and seabed materials](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Materials-and-Presets) · [Shape a river valley](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Heightmaps-and-Erosion)
