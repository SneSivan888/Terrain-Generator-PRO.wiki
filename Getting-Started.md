Install **Terrain Styles Generator Pro** in Blender 5.3 and create a small island scene. The installed extension uses this name in Preferences. Its sidebar tab is **Terrain**.

## Install from a release

1. Open [GitHub Releases](https://github.com/SneSivan888/Terrain-Generator-PRO/releases/latest) and expand **Assets**. Choose the file named `Terrain_Styles_*_EN.zip`. For [version 2.31.7](https://github.com/SneSivan888/Terrain-Generator-PRO/releases/tag/v2.31.7), choose `Terrain_Styles_2.31.7_EN.zip`. Leave it zipped.
2. In Blender, open **Edit → Preferences → Add-ons**. Open the menu in the upper right and select **Install from Disk**.
3. Select the ZIP, finish installation and check that **Terrain Styles Generator Pro** is enabled.

The two archives labelled **Source code** contain the project files. Blender expects the packaged extension ZIP.

## Make your first islands

<img src="https://raw.githubusercontent.com/SneSivan888/Terrain-Generator-PRO/main/images/panel1.png" alt="The Terrain sidebar with Generate Terrain above the shape, water and material controls." width="320">

1. Switch to **Object Mode**. Place the 3D cursor where the center of the landscape should be.
2. Move the pointer over the 3D Viewport, press **N** and open **Terrain**. Click **Generate Terrain** once. Blender selects a new mountain landscape.
3. With that object selected, open **Styles & Presets** and choose **Islands**. The preset applies immediately. Clicking **Generate Terrain** again creates a second object.
4. Switch to **Material Preview**. In **Water**, check **Show Water** and adjust **Water Level**. Islands starts at 0.18 in terrain units. Try 0.35 and watch which channels widen.
5. Change **Noise → Seed** to try a different island layout. Return to the previous seed to restore the pattern with the other settings unchanged.
6. Save the scene as a **.blend** file. Select the generated object again whenever you want to edit the terrain.

**Checkpoint** · The shoreline should move when you change the water level. If the terrain fills the viewport, use **View → Frame Selected** to see its full extent.

## Update an older scene

Save a copy of the scene before upgrading. With the old terrain selected, click **Upgrade Terrain** if it appears. The upgrade keeps matching inputs, but a change to the generation algorithm can affect the result. Check the silhouette and material before saving over an existing file.

[Choose another preset](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Terrain-Presets) · [Add damp sand](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Water-and-Wet-Shoreline) · [Troubleshooting](https://github.com/SneSivan888/Terrain-Generator-PRO/wiki/Troubleshooting)
