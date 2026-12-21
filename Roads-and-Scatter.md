Use a curve for features you want to move later. Use painted weights when you want to place a patch by hand. Both approaches let you keep the original generator editable.

## Draw a road and clear the verges

1. Select the terrain in Object Mode and open **Roads**. Choose **Draw Road** and drag on the visible terrain. For a route with precise bends, choose **Curve Pen** and place points in top view.
2. Click **Back to Terrain**. You can also assign an existing Bézier, NURBS or Poly curve to **Road Curve**.
3. Adjust **Width (m)** for the road and **Edge fade (m)** for the transition into the surrounding material. Work at a resolution where several grid intervals span the road.
4. Open **Road Surface**, set **Road A** and optionally **Road B**, then click **Apply Materials**. When using two materials, adjust their patch size and blend.
5. Under **Geo-Scatter Vertex Groups**, increase **Road Clearance (m)** to push vegetation away from the edge. The control appears when a road curve is assigned.

**Check the result** · Edit a bend in the road curve. The road and the vegetation exclusion should move together. If the surface looks jagged, refine the grid before widening the fade.

## Add a rock formation

Use **Rock Outcrop → Add Rock Outcrop** for a single formation. If the material is already set up, enable **Show Rock Outcrop**. For a long formation, use **Draw Rock Ridge**, draw its centerline and click **Back to Terrain**. With **Follow Curve** enabled, adjust **Ridge Width (m)**. Use an unbeveled guide curve so it remains a centerline.

Assign separate materials for the rock face, foot and summit, then click **Apply Rock Materials**. For a geological ridge built into the elevation map, use [Alpine Ridges](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Heightmaps-and-Erosion) instead.

## Paint a patch of stones

1. Prepare a separate mesh object to use as a stone. Select the terrain and open **Paint & Scatter**.
2. Check **Use painted masks** and click **Place stones**. Paint a small area on the guide with a weight near 1. Paint with 0 to erase it.
3. Click **Back to Terrain**. Under **Native asset scatter**, choose the stone mesh as **Asset** and the painted stones mask as **Distribution**.
4. Click **Add Asset Scatter**. Blender selects a new scatter object. Adjust **Density**, **Size Min**, **Size Max** and **Seed** there. Click **Back to Terrain** to edit the landscape again.

The other paint channels are **Remove grass**, **Place plants** and **Blend material**. For a painted surface, assign **Painted Surface** and click **Apply Materials**. Enable **Painted surface clears grass** if that area should stay bare.

## Control grass near water and rocks

Under **Geo-Scatter Vertex Groups**, use **Preview Mask** to inspect **Grass** and **LowGround** independently. **Waterline Fade (m)** is available when water is visible. Enable **Smooth Transition to Rock** and use negative **Rock Overlap** for a gap or positive overlap to extend growth onto rock. **Copy from LowGround Texture** copies settings once. Later edits remain independent.

For your own Geometry Nodes scatter setup, read `GeoScatter_Grass` or `GeoScatter_LowGround` as a float with **Named Attribute**. Multiply the value by the desired density, connect it to **Distribute Points on Faces → Density**, then feed the points to **Instance on Points**.

[Water and Wet Shoreline](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Water-and-Wet-Shoreline) · [Materials and presets](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Materials-and-Presets)
