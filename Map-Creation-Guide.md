This page covers how to setup the Custom Map SDK, how to create a basic custom map, and how to upload it to the Steam Workshop.

# Initial SDK Setup
1. Download and install [Unity Hub](https://unity.com/download). This will require a free account.
2. Install [Unity 2019.4.41f1](https://unity.com/releases/editor/whats-new/2019.4.41f1) through Unity Hub.

<a href="images/Map-Creation-Guide/StepA2.png"><img alt="StepA2" width="800" height="450" src="images/Map-Creation-Guide/StepA2.png" /></a>

3. Create a new 2019.4.41f1 project in Unity Hub (Projects -> + New Project -> 3D (Built-in Render Pipeline)).
4. Delete all files in the Assets folder.

<a href="images/Map-Creation-Guide/StepA4.png"><img alt="StepA4" width="800" height="500" src="images/Map-Creation-Guide/StepA4.png" /></a>
<a href="images/Map-Creation-Guide/StepA4-2.png"><img alt="StepA4-2" width="800" height="500" src="images/Map-Creation-Guide/StepA4-2.png" /></a>

5. Download the [Redmatch 2 Custom Map SDK](https://redmatchgame.com/Redmatch%202%20Custom%20Map%20SDK.unitypackage).
6. Import the Custom Map SDK package into unity (Right click in the Project panel > Import Package > Custom Package) and press "Import" on the popup window.

<a href="images/Map-Creation-Guide/StepA6.png"><img alt="StepA6" width="800" height="500" src="images/Map-Creation-Guide/StepA6.png" /></a>
<a href="images/Map-Creation-Guide/StepA6-2.png"><img alt="StepA6-2" width="800" height="500" src="images/Map-Creation-Guide/StepA6-2.png" /></a>
<a href="images/Map-Creation-Guide/StepA6-3.png"><img alt="StepA6-3" width="800" height="500" src="images/Map-Creation-Guide/StepA6-3.png" /></a>
<a href="images/Map-Creation-Guide/StepA6-4.png"><img alt="StepA6-4" width="800" height="500" src="images/Map-Creation-Guide/StepA6-4.png" /></a>

**NOTE:** If an "API Update Required" popup is displayed, press "I Made a Backup. Go Ahead!".

7. Go to "Window > Package Manager"

<a href="images/Map-Creation-Guide/StepA8.png"><img alt="StepA8" width="800" height="500" src="images/Map-Creation-Guide/StepA8.png" /></a>

8. Ensure you are in the "Unity Registry" section, and search for "ProBuilder"

<a href="images/Map-Creation-Guide/StepA9.png"><img alt="StepA9" width="800" height="500" src="images/Map-Creation-Guide/StepA9.png" /></a>
<a href="images/Map-Creation-Guide/StepA9-2.png"><img alt="StepA9-2" width="800" height="500" src="images/Map-Creation-Guide/StepA9-2.png" /></a>

9. Press "Install", and wait for the installation to complete. Once it is finished, close the Package Manager window.
10. Go to "Redmatch 2 > Locate Redmatch 2.exe" to ensure the SDK has access to the Redmatch 2 installation (It should have automatically found your installation folder).

<a href="images/Map-Creation-Guide/StepA11.png"><img alt="StepA11" width="800" height="500" src="images/Map-Creation-Guide/StepA11.png" /></a>
<a href="images/Map-Creation-Guide/StepA11-2.png"><img alt="StepA11-2" width="800" height="500" src="images/Map-Creation-Guide/StepA11-2.png" /></a>

11. Make sure Steam is open and you are signed into an account. Then, go to "Redmatch 2 > Connect to Steam" to ensure the SDK has access to Steam.

<a href="images/Map-Creation-Guide/StepA12.png"><img alt="StepA12" width="800" height="500" src="images/Map-Creation-Guide/StepA12.png" /></a>

12. Have a look around the SDK, especially the "Maps/Demo Map" folder. You can double click on the "Demo Map" scene to open it. If a popup appears asking if you want to save "SampleScene", press "Don't Save".

<a href="images/Map-Creation-Guide/StepA7.png"><img alt="StepA7" width="800" height="500" src="images/Map-Creation-Guide/StepA7.png" /></a>

*The demo map is a perfect place to look for examples on how to implement different functionality! It features many various things you can create using the SDK.*

# Creating your own Map
1. Go to "Assets/Maps" in the project browser.

<a href="images/Map-Creation-Guide/StepB1.png"><img alt="StepB1" width="800" height="500" src="images/Map-Creation-Guide/StepB1.png" /></a>

2. Create a new folder (Right Click in Project browser > Create > Folder) and name it whatever you want (for this guide, it will be named "Tutorial Map").

<a href="images/Map-Creation-Guide/StepB2.png"><img alt="StepB2" width="800" height="500" src="images/Map-Creation-Guide/StepB2.png" /></a>

3. Go into the folder, create a new scene (Right Click in project browser > Create > Scene) and name it whatever you want (for this guide, it will again be named "Tutorial Map").

<a href="images/Map-Creation-Guide/StepB3.png"><img alt="StepB3" width="800" height="500" src="images/Map-Creation-Guide/StepB3.png" /></a>

4. Double click the new scene to open it.
5. Go to "Assets/Redmatch 2 Custom Map SDK/Toolkit/Prefabs/Map Creation", and drag in "KingOfTheHillZone", "MapInfo", "PostProcessing", and "Spawnpoint".

<a href="images/Map-Creation-Guide/StepB5.png"><img alt="StepB5" width="800" height="500" src="images/Map-Creation-Guide/StepB5.png" /></a>
<a href="images/Map-Creation-Guide/StepB5-2.png"><img alt="StepB5-2" width="800" height="500" src="images/Map-Creation-Guide/StepB5-2.png" /></a>

6. Add a cube (Right click in Hierachy window > 3D Object > Cube).

<a href="images/Map-Creation-Guide/StepB6.png"><img alt="StepB6" width="800" height="500" src="images/Map-Creation-Guide/StepB6.png" /></a>

7. Set the cube's position to "0, -2, 0" and the scale to "10, 1, 10"

<a href="images/Map-Creation-Guide/StepB7.png"><img alt="StepB7" width="800" height="500" src="images/Map-Creation-Guide/StepB7.png" /></a>

8. Click on the "MapInfo" GameObject, and set "World Camera" to the "Main Camera" object.

<a href="images/Map-Creation-Guide/StepB8.png"><img alt="StepB8" width="800" height="500" src="images/Map-Creation-Guide/StepB8.png" /></a>
<a href="images/Map-Creation-Guide/StepB8-2.png"><img alt="StepB8-2" width="800" height="500" src="images/Map-Creation-Guide/StepB8-2.png" /></a>

9. Go to "Assets/Redmatch 2 Custom Map SDK/Toolkit/Prefabs/Map Metadata", and drag in "ScreenshotCamera" and "ThumbnailCamera".

<a href="images/Map-Creation-Guide/StepB9.png"><img alt="StepB9" width="800" height="500" src="images/Map-Creation-Guide/StepB9.png" /></a>
<a href="images/Map-Creation-Guide/StepB9-2.png"><img alt="StepB9-2" width="800" height="500" src="images/Map-Creation-Guide/StepB9-2.png" /></a>

10. Go back to the custom map's folder, and create a new map config (Right click in project browser > Create > Redmatch 2 > Map Config).

<a href="images/Map-Creation-Guide/StepB10.png"><img alt="StepB10" width="800" height="500" src="images/Map-Creation-Guide/StepB10.png" /></a>
<a href="images/Map-Creation-Guide/StepB10-2.png"><img alt="StepB10-2" width="800" height="500" src="images/Map-Creation-Guide/StepB10-2.png" /></a>

11. Fill in all relevant info (Bundle Name as "tutorial_map", Name as "Tutorial Map"), and press "Generate Thumbnail" and "Generate Screenshot".

<a href="images/Map-Creation-Guide/StepB11.png"><img alt="StepB11" width="800" height="500" src="images/Map-Creation-Guide/StepB11.png" /></a>

12. Press F5, or go to "Redmatch 2 > Build and Test Map" and press it.

<a href="images/Map-Creation-Guide/StepB12.png"><img alt="StepB12" width="800" height="500" src="images/Map-Creation-Guide/StepB12.png" /></a>

13. The game should open and allow you to select and play your map.

This is all for this section of the guide, congratulations! You can have a look at the different GameObjects in the scene to see what they can do. Go to "Assets/Redmatch 2 Custom Map SDK/Toolkit" to see everything custom map related that you can use, and experiment with different setups to see what happens. You can also go to "Tools > ProBuilder > ProBuilder Window" to open and use ProBuiler, a very useful tool for creating map geometry quickly and easily. Good luck, and have fun!

# Uploading your Map to the Steam Workshop
If you feel your map is ready for release, you can upload it for others to play through the following steps:
1. Choose "Redmatch 2 > Upload Map to Workshop". Make sure to generate at least 2 screenshots via the config before uploading.

<a href="images/Map-Creation-Guide/StepC1.png"><img alt="StepC1" width="800" height="500" src="images/Map-Creation-Guide/StepC1.png" /></a>

2. The game will launch and prompt you to upload the map. Press "Upload" to continue.

<a href="images/Map-Creation-Guide/StepC2.png"><img alt="StepC2" width="800" height="500" src="images/Map-Creation-Guide/StepC2.png" /></a>

3. The map is now uploaded to the Steam Workshop. By default, it is private and will not be visible to other players. You can go to "Change Visibility > Public" to post the map publicly, once Steam has completed its automated content checks.

<a href="images/Map-Creation-Guide/StepC3.png"><img alt="StepC3" width="800" height="500" src="images/Map-Creation-Guide/StepC3.png" /></a>
<a href="images/Map-Creation-Guide/StepC3-2.png"><img alt="StepC3-2" width="800" height="500" src="images/Map-Creation-Guide/StepC3-2.png" /></a>

Congratulations! The map should now be uploaded to the Steam Workshop, and you can send the link to other players or to the [Discord](https://redmatchgame.com/discord) to show other people your work.
