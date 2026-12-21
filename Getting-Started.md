Install **Terrain Styles Generator Pro** in Blender 5.3 and create a small island scene. The installed extension uses this name in Preferences. Its sidebar tab is **Terrain**.

## Install and update in Blender

Use Blender’s built-in extension manager to install Terrain Styles Generator Pro and receive future releases. The package comes from the project’s public GitHub repository.

**Switching from Install from Disk?** Save your scene and disable the manually installed copy in **Edit → Preferences → Add-ons**. Adding a repository leaves the local installation separate. Install from the new repository once and keep only that copy enabled.

### Connect the repository

1. Open **Edit → Preferences → Get Extensions**. Click **Allow Online Access** if prompted. You can also enable this in **Preferences → System**.
2. Open **Repositories**, click **+**, then choose **Add Remote Repository**.
3. Copy the full URL below into the URL field and add the repository.

```text
https://github.com/SneSivan888/Terrain-Generator-PRO/releases/latest/download/index.json
```

4. Select the new repository in **Repositories** and enable **Check for Updates on Startup**. Leave the access token empty.
5. In **Get Extensions**, search for **Terrain Styles Generator Pro**. Click **Install** on the entry from the new repository.
6. Confirm that the extension is enabled under **Add-ons**. In the 3D Viewport, press **N** and look for the **Terrain** tab.

### Update an existing repository installation

Save your work. Open **Get Extensions** and click **Update** next to **Terrain Styles Generator Pro** when a newer release is available. Startup checks look for updates automatically. You decide when to install them.

To check immediately, choose **Refresh Remote** in the **Get Extensions** menu. If the extension is missing, verify that the repository is enabled, clear search filters and check that its URL ends in `/releases/latest/download/index.json`. A URL containing a specific version will keep showing that release.

[Read the release notes](https://github.com/SneSivan888/Terrain-Generator-PRO/releases/latest) before updating an important project. Updating the extension and upgrading the Geometry Nodes in a saved scene are separate steps. See [Update an older scene](#update-an-older-scene).

## Install from a ZIP offline

1. Download `Terrain_Styles_*_EN.zip` from **Assets** on the [latest release](https://github.com/SneSivan888/Terrain-Generator-PRO/releases/latest). Keep the ZIP intact. The **Source code** archives contain the developer files.
2. In **Edit → Preferences → Add-ons**, open the menu in the upper right and select **Install from Disk**.
3. Select the ZIP and check that **Terrain Styles Generator Pro** is enabled. Repeat with a newer ZIP for manual updates.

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
