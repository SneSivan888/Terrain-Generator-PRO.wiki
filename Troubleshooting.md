## Installation and controls

**I cannot see an Update button.** Open **Get Extensions** and choose **Refresh Remote**. Compare your installed version with the [latest release](https://github.com/SneSivan888/Terrain-Generator-PRO/releases/latest). If you installed a ZIP manually, [switch to the remote repository](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Getting-Started#install-and-update-in-blender) once to receive updates.

**Blender rejects the ZIP.** Download the `Terrain_Styles_*_EN.zip` asset from [Releases](https://github.com/SneSivan888/Terrain-Generator-PRO/releases/latest). Leave it zipped and use **Install from Disk** in Blender 5.3. The extension appears as **Terrain Styles Generator Pro**.

**I can only see Generate Terrain.** Select an existing generator in Object Mode. If the panel says **Back to Terrain**, you are editing a curve, paint guide or scatter object. Use that button to return. For a converted mesh, choose **Back to Generator**.

**My older terrain has no Wet Shoreline or Dune Field.** Save a backup and click **Upgrade Terrain**. Reopen the Water panel. If the active material needs support for wetness, click **Prepare Wet Material**.

**Upgrade fails with `Missing Geometry Nodes input: Use Dune Field`.** Install [version 2.31.8 or later](https://github.com/SneSivan888/Terrain-Generator-PRO/releases/latest). Open a copy of the scene, select the existing terrain and choose **Water → Upgrade Terrain for Wet Shoreline**. Keep the current preset. Enable **Show Water** and **Wet Shoreline → Enable Wet Shoreline**, then click **Prepare Wet Material** if prompted.

## Shape and water

**Changing the seed does nothing.** Check **Heightmap Generator → Replace base elevation**. At full influence the map supplies the base elevation. Temporarily lower **Map influence** to inspect the procedural shape. In Dune Field use the seed in the dune panel.

**I see water but no damp bank.** Start with [Islands](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Getting-Started) in a separate test scene, switch to Material Preview and enable **Wet Shoreline**. Check that the plane crosses the terrain. Raise **Wet Width** and compare **Wetness** at 0 and 1. Check the [material requirements](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Water-and-Wet-Shoreline) if the test works only on the default surface.

**My heightmap is upside down or too tall.** Try **Flip Y** for orientation. Check **Zero level** and **Height range (m)** before changing the terrain size. See the [heightmap example](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Heightmaps-and-Erosion).

## Materials and performance

**The surface shows mask colors.** End the topology or scatter preview, disable **Mask Preview** and exit **Solo**. After editing a source material, click **Apply Materials**.

**Plants cross a road or shoreline.** Preview the distribution mask on the terrain. Check **Road Clearance (m)** and **Waterline Fade (m)**. A change to the appearance of wet sand does not change scatter density.

**The viewport is slow.** Save a copy, reduce **Vertices X/Y** together, then lower **Thermal steps** and **Pass Count** one at a time. If only rendering is slow, check Cycles adaptive subdivision and the displacement source. Restore detail gradually at the final camera angle.

**Conversion is unavailable.** Exit mask preview and apply pending materials. Try **Mesh** first. For **Mesh + Displacement**, check the material’s Displacement output. For **Mesh + Adaptive**, enable adaptive subdivision on the generator.

## Report a reproducible problem

Check [existing issues](https://github.com/SneSivan888/Terrain-Generator-PRO/issues) first. Include the Blender and add-on versions, operating system, render engine, terrain preset, grid dimensions and the shortest steps that reproduce the problem. State what you expected and what happened. Remove private asset paths from screenshots and error messages before sharing.
