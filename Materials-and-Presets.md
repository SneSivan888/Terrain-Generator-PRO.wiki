Use **Styles & Presets** to change the landform. Use **Material Presets** to transfer a surface while keeping the target terrain’s dimensions, seed, water level and curves.

![Pale rock around a sheltered stretch of water.](https://raw.githubusercontent.com/SneSivan888/Terrain-Generator-PRO/main/images/terrain1.png)

## Put rock on slopes and sand near water

1. Select the terrain and switch to **Material Preview**. Set the water level before choosing where the beach should end.
2. Open **Custom Material Rock**, add a layer and choose a node material. Use **Continuous Rock Base** when the first enabled layer should cover the entire rock region. Additional layers still use their own masks.
3. Try **Rock Start** at 30° and **Transition Width** at 10°. The rock transition reaches full strength at 40° on eligible dry slopes.
4. In **Custom Material Beach**, add a sand layer. Open **Coverage & Transitions**. Use **Width on land** for horizontal reach and **Rise above water** to keep sand from climbing steep cliffs. Adjust **Shallow depth** on the submerged side.
5. Use **Mask Preview** to inspect coverage. Use **Solo** to inspect the material itself. Exit both previews and click **Apply Materials**.
6. Add [Wet Shoreline](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Water-and-Wet-Shoreline) if the sand should darken close to the water. To change the bottom separately, open **Underwater Bed**.

## Fix a layer that covers too much

Later layers cover earlier layers where their masks overlap. Select the layer in question and inspect its mask before changing the texture.

| Combine mode | Example |
| --- | --- |
| Intersect | Keep a noisy patch only where the terrain mask also allows it. |
| Subtract | Exclude a painted area from a rock layer. |
| Union | Extend an existing region with an additional mask. |

If a low valley looks bare, open **Custom Material LowGround** and try **Fit to Terrain**. Adjust **Full Coverage Up To** and **Uphill Fade**, then limit coverage on steep slopes. For stretched textures on cliffs, try triplanar projection with tileable maps. Keep the original mapping for materials that require specific UVs.

## Reuse a material set

1. Click **Apply Materials**. Open **Material Presets → Save as New** and give the set a unique name.
2. Select another generated terrain. Under **Select Set**, choose the saved set. Choose **Entire Set** or just one region.
3. Turn off **Include Region Boundaries** if you want to keep the target terrain’s thresholds. Click **Apply Preset**.
4. For a regular mesh, select it in Object Mode and open **Material Presets • Mesh**. Choose **Auto Landscape**, **Single Region** or **Single Material**, then click **Apply to Selected Mesh**. The virtual water level in Auto Landscape defines a beach region without creating water.

**Keep a portable copy.** Save edited image files and pack textures before saving the set. Use **Open Folder** to locate the `.tsg.blend` files for backup. Scene undo cannot reverse file operations. A removed set goes to **Archive**.

Edit source materials and reapply them to refresh the terrain. Direct edits inside a generated composite can disappear when the add-on rebuilds it.

[Paint a material mask](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Roads-and-Scatter) · [Work with displacement](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Topology-and-Mesh-Conversion)
