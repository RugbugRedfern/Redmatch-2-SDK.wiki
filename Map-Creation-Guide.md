This page covers how to setup the Custom Map SDK, how to create a basic custom map, and how to upload it to the Steam Workshop.

# Initial SDK Setup

1. Download and install [Unity Hub](https://unity.com/download). This will require a free account.
2. Install [Unity 2019.4.41f1](https://unity.com/releases/editor/whats-new/2019.4.41f1) through Unity Hub.

[![StepA2](images/Map-Creation-Guide/StepA2.png)](images/Map-Creation-Guide/StepA2.png)

3. Create a new 2019.4.41f1 project in Unity Hub (Projects -> + New Project -> 3D (Built-in Render Pipeline)).
4. Delete all files in the Assets folder.

[![StepA4](images/Map-Creation-Guide/StepA4.png)](images/Map-Creation-Guide/StepA4.png)
[![StepA4-2](images/Map-Creation-Guide/StepA4-2.png)](images/Map-Creation-Guide/StepA4-2.png)

5. Download the [Redmatch 2 Custom Map SDK](https://redmatchgame.com/Redmatch%202%20Custom%20Map%20SDK.unitypackage).
6. Import the Custom Map SDK package into unity (Right click in the Project panel > Import Package > Custom Package) and press "Import" on the popup window.

[![StepA6](images/Map-Creation-Guide/StepA6.png)](images/Map-Creation-Guide/StepA6.png)
[![StepA6-2](images/Map-Creation-Guide/StepA6-2.png)](images/Map-Creation-Guide/StepA6-2.png)
[![StepA6-3](images/Map-Creation-Guide/StepA6-3.png)](images/Map-Creation-Guide/StepA6-3.png)
[![StepA6-4](images/Map-Creation-Guide/StepA6-4.png)](images/Map-Creation-Guide/StepA6-4.png)

**NOTE:** If an "API Update Required" popup is displayed, press "I Made a Backup. Go Ahead!".

7. Go to "Window > Package Manager"

[![StepA8](images/Map-Creation-Guide/StepA8.png)](images/Map-Creation-Guide/StepA8.png)

8. Ensure you are in the "Unity Registry" section, and search for "ProBuilder"

[![StepA9-2](images/Map-Creation-Guide/StepA9-2.png)](images/Map-Creation-Guide/StepA9-2.png)

9. Press "Install", and wait for the installation to complete. Once it is finished, close the Package Manager window.
10. Go to "Redmatch 2 > Locate Redmatch 2.exe" to ensure the SDK has access to the Redmatch 2 installation (It should have automatically found your installation folder).

[![StepA11](images/Map-Creation-Guide/StepA11.png)](images/Map-Creation-Guide/StepA11.png)
[![StepA11-2](images/Map-Creation-Guide/StepA11-2.png)](images/Map-Creation-Guide/StepA11-2.png)

11. Make sure Steam is open and you are signed into an account. Then, go to "Redmatch 2 > Connect to Steam" to ensure the SDK has access to Steam.

[![StepA12](images/Map-Creation-Guide/StepA12.png)](images/Map-Creation-Guide/StepA12.png)

12. Have a look around the SDK, especially the "Maps/Demo Map" folder. You can double click on the "Demo Map" scene to open it. If a popup appears asking if you want to save "SampleScene", press "Don't Save".

[![StepA7](images/Map-Creation-Guide/StepA7.png)](images/Map-Creation-Guide/StepA7.png)

*The demo map is a perfect place to look for examples on how to implement different functionality! It features many various things you can create using the SDK.*

# Creating your own Map

1. Go to "Assets/Maps" in the project browser.

[![StepB1](images/Map-Creation-Guide/StepB1.png)](images/Map-Creation-Guide/StepB1.png)

2. Create a new folder (Right Click in Project browser > Create > Folder) and name it whatever you want (for this guide, it will be named "Tutorial Map").

[![StepB2](images/Map-Creation-Guide/StepB2.png)](images/Map-Creation-Guide/StepB2.png)

3. Go into the folder, create a new scene (Right Click in project browser > Create > Scene) and name it whatever you want (for this guide, it will again be named "Tutorial Map").

[![StepB3](images/Map-Creation-Guide/StepB3.png)](images/Map-Creation-Guide/StepB3.png)

4. Double click the new scene to open it.
5. Go to "Assets/Redmatch 2 Custom Map SDK/Toolkit/Prefabs/Map Creation", and drag in "KingOfTheHillZone", "MapInfo", "PostProcessing", and "Spawnpoint".

[![StepB5](images/Map-Creation-Guide/StepB5.png)](images/Map-Creation-Guide/StepB5.png)
[![StepB5-2](images/Map-Creation-Guide/StepB5-2.png)](images/Map-Creation-Guide/StepB5-2.png)

6. Add a cube (Right click in Hierachy window > 3D Object > Cube).

[![StepB6](images/Map-Creation-Guide/StepB6.png)](images/Map-Creation-Guide/StepB6.png)

7. Set the cube's position to "0, -2, 0" and the scale to "10, 1, 10"

[![StepB7](images/Map-Creation-Guide/StepB7.png)](images/Map-Creation-Guide/StepB7.png)

8. Click on the "MapInfo" GameObject, and set "World Camera" to the "Main Camera" object.

[![StepB8](images/Map-Creation-Guide/StepB8.png)](images/Map-Creation-Guide/StepB8.png)
[![StepB8-2](images/Map-Creation-Guide/StepB8-2.png)](images/Map-Creation-Guide/StepB8-2.png)

9. Go to "Assets/Redmatch 2 Custom Map SDK/Toolkit/Prefabs/Map Metadata", and drag in "ScreenshotCamera" and "ThumbnailCamera".

[![StepB9](images/Map-Creation-Guide/StepB9.png)](images/Map-Creation-Guide/StepB9.png)
[![StepB9-2](images/Map-Creation-Guide/StepB9-2.png)](images/Map-Creation-Guide/StepB9-2.png)

10. Go back to the custom map's folder, and create a new map config (Right click in project browser > Create > Redmatch 2 > Map Config).

[![StepB10](images/Map-Creation-Guide/StepB10.png)](images/Map-Creation-Guide/StepB10.png)
[![StepB10-2](images/Map-Creation-Guide/StepB10-2.png)](images/Map-Creation-Guide/StepB10-2.png)

11. Fill in all relevant info (Bundle Name as "tutorial_map", Name as "Tutorial Map"), and press "Generate Thumbnail" and "Generate Screenshot".

[![StepB11](images/Map-Creation-Guide/StepB11.png)](images/Map-Creation-Guide/StepB11.png)

12. Press F5, or go to "Redmatch 2 > Build and Test Map" and press it.

[![StepB12](images/Map-Creation-Guide/StepB12.png)](images/Map-Creation-Guide/StepB12.png)

13. The game should open and allow you to select and play your map.

This is all for this section of the guide, congratulations! You can have a look at the different GameObjects in the scene to see what they can do. Go to "Assets/Redmatch 2 Custom Map SDK/Toolkit" to see everything custom map related that you can use, and experiment with different setups to see what happens. You can also go to "Tools > ProBuilder > ProBuilder Window" to open and use ProBuiler, a very useful tool for creating map geometry quickly and easily. Good luck, and have fun!

# Uploading your Map to the Steam Workshop

If you feel your map is ready for release, you can upload it for others to play through the following steps:

1. Choose "Redmatch 2 > Upload Map to Workshop". Make sure to generate at least 2 screenshots via the config before uploading.

[![StepC1](images/Map-Creation-Guide/StepC1.png)](images/Map-Creation-Guide/StepC1.png)

2. The game will launch and prompt you to upload the map. Press "Upload" to continue.

[![StepC2](images/Map-Creation-Guide/StepC2.png)](images/Map-Creation-Guide/StepC2.png)

3. The map is now uploaded to the Steam Workshop. By default, it is private and will not be visible to other players. You can go to "Change Visibility > Public" to post the map publicly, once Steam has completed its automated content checks.

[![StepC3](images/Map-Creation-Guide/StepC3.png)](images/Map-Creation-Guide/StepC3.png)
[![StepC3-2](images/Map-Creation-Guide/StepC3-2.png)](images/Map-Creation-Guide/StepC3-2.png)

Congratulations! The map should now be uploaded to the Steam Workshop, and you can send the link to other players or to the [Discord](https://redmatchgame.com/discord) to show other people your work.
