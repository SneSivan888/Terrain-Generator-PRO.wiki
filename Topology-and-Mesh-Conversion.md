Choose the tool that affects the part of the landscape you can see in the shot.

| Problem | Start here |
| --- | --- |
| A beach or road looks angular on flat ground | Increase **Shape → Vertices X/Y**. |
| A steep face has long, stretched polygons | Use **Adaptive Terrain Topology**. |
| The geometry is fine but the shading looks faceted | Enable **Shade Smooth**. |
| Fine texture should catch light without moving the silhouette | Use **Bump Strength** and **Bump Distance** where available. |
| Surface relief should change the silhouette | Supply a displacement source and use Cycles displacement. |

![A steep light-colored cliff with exposed layers of rock.](https://raw.githubusercontent.com/SneSivan888/Terrain-Generator-PRO/main/images/terrain2.png)

## Refine steep faces

1. Open **Adaptive Terrain Topology** and enable it. Click **Preview Topology**.
2. Inspect the colors. Blue shows the original mesh. Turquoise, green and yellow show one to three refinement passes. Red and purple indicate four or five.
3. Adjust **Minimum Edge Slope** to select steeper or gentler areas. Leave **Target Length** at 0 for automatic sizing. Use a smaller positive target for finer edges.
4. Increase **Pass Count** gradually. An entire pass is skipped if it exceeds **Max New Vertices**. If increasing the count has no effect, check the budget and the slope threshold.
5. Click **End Topology Preview**. Compare **Slope Rounding** at 0 and its previous value. Rounding moves vertices. **Shade Smooth** changes the shading only.

For render-time detail, look under **Surface Detail & Mesh → Enable Adaptive Subdivision • Cycles**. In pixel mode, try 2–4 px before going below 1 px. Smaller pixels can increase memory use quickly. Settings under **Cycles • entire scene** affect other objects too.

## Convert a copy

Save the scene, exit mask previews and apply any pending material changes. In Object Mode, select the generator and open **Surface Detail & Mesh → Convert Terrain to Mesh**.

| Output | What the copy contains |
| --- | --- |
| Mesh | A static mesh with relief left in the material. |
| Mesh + Displacement | Cycles bakes material displacement into the vertices. A connected displacement output is required. |
| Mesh + Adaptive | The copy retains the last active adaptive subdivision modifier. Enable adaptive subdivision first. |

Keep **Hide Original Terrain** enabled to avoid overlapping surfaces. Start with **Mesh Subdivisions** at 0 when baking relief. Each extra level turns one quad into four.

Click **Convert Terrain to Mesh** and inspect the copy in wireframe. Select the copy and use **Back to Generator** to hide it and return to the editable source. Vertex edits made on the copy stay on the copy.

[Export a heightmap instead](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Heightmaps-and-Erosion) · [Troubleshooting](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Troubleshooting)
