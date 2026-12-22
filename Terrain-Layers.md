Terrain Layers lets you change the elevation of selected parts of a landscape. Each generated object has its own layer stack. You can change the base preset and keep the layers, or hide them all to inspect the base terrain.

[Install or update to 2.32.1 or later](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Getting-Started#install-and-update-in-blender). Select a generated terrain in **Object Mode**, press **N** in the 3D Viewport and open **Terrain → Terrain Layers**. Terrain created with version 2.31.8 works directly.

## Move a plateau across a hillside

1. On a terrain with an empty stack, choose **Example • 3 Layers**. The example creates ridges, rock detail and a plateau. To keep an existing stack intact, try the example on a new terrain.
2. Select **03 • Plateau** and click **Preview Mask**. White shows full influence, gray shows partial influence and black leaves the terrain unchanged.
3. Open **Layer Masks → Radial mask**. Move **Center X** and **Center Y** to position the plateau in the terrain’s local coordinates. **Radius** controls the flat area and **Fade** softens the transition.
4. Click **End Mask Preview** and adjust **Level**. Choose **Solo** to compare the plateau against the base landscape. Use **End Solo** to bring the other layers back.
5. Move the plateau above **02 • Rock detail** with the up arrow. The slope mask now reads the sides of the plateau. Move it back down to flatten the detail within the plateau mask.

The stack runs from top to bottom after the base heightmap and before thermal erosion, water and shoreline shading. Erosion can soften a plateau even when it is the last layer.

## Carve a lake basin

1. Enable **Water → Show Water**. Choose a water level just below a patch of dry land.
2. Select **Add Layer → Plateau**. Set **Blend** to **Minimum** so the layer can only lower the surface.
3. Set **Level** below **Water Level**. For example, with water at 0 m, try a level of −1 m, a radius of 3 m and a fade of 2 m on a 30 m terrain. Leave **Bias** at zero and **Opacity** at full strength.
4. Position the radial mask over the dry patch. Widen **Fade** for a gentler bank. If the basin is too shallow to reach the water, check the layer opacity and any other active masks.
5. Enable [Wet Shoreline](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Water-and-Wet-Shoreline) and switch to Material Preview to see the damp edge.

## Choose a layer and blend

**Add Layer** inserts a new row after the selection. **Noise** varies the elevation above and below zero. **Ridges** creates raised crests. **Dunes** adds directional bands. **Plateau** supplies a constant level. **Heightmap** samples an image. Use the eye to toggle a row or duplicate it to start with the same settings and masks.

| Blend | Effect at full influence |
| --- | --- |
| Add | Add the layer value to the current elevation. |
| Subtract | Subtract the layer value from the current elevation. |
| Replace | Set the elevation to the layer value. |
| Maximum | Keep the higher of the two elevations. |
| Minimum | Keep the lower of the two elevations. |

## Combine masks

Height and slope masks use the terrain entering the current layer. Enabled masks multiply together. Two masks at 50% give 25% influence. **Invert mask** flips the combined result before **Opacity** scales it.

- For image masks and heightmaps, use **Non-Color** data. The layer reads the red channel. Changing an image’s color space affects its other uses in Blender.
- For a **Paint channel**, first create a guide in [Paint & Scatter](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Roads-and-Scatter) and enable painted masks. A missing image or guide leaves the surface unchanged, even if the mask is inverted.
- In Geometry Nodes, read the active layer’s point attribute with **Named Attribute** set to **Float**. Its name begins with `tsg_relief_` and includes the layer’s unique ID.

Save the **.blend** file to keep the layers editable. [Convert a copy to a mesh](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Topology-and-Mesh-Conversion) when you need direct vertex editing.
