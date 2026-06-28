This page covers how to setup the Custom Map SDK, how to create a basic custom map, and how to upload it to the Steam Workshop. Specific details (like custom component logic, map design, etc.) are not covered here.

# Initial SDK Setup
1. Download and install [Unity Hub](https://unity.com/download). This will require an account, which can be created / signed into via an email address, Google account, Apple account, or SSO.
2. Install [Unity 2019.4.41f1](unityhub://2019.4.41f1/fb553f8fdd6c). This install via Unity Hub.
3. Create a new 2019.4.41f1 project in Unity Hub (Projects -> + New Project -> 3D (Built-in Render Pipeline)).
4. Delete all files in the Assets folder.
5. Download the Redmatch 2 Custom Map SDK (https://redmatchgame.com/Redmatch%202%20Custom%20Map%20SDK.unitypackage).
6. Import the Custom Map SDK package into unity (Right Click in Project browser > Import Package > Custom Package...) and press "Import" on the popup window.
**NOTE:** If an "API Update Required" popup is displayed, press "I Made a Backup. Go Ahead!".
7. Have a look around the SDK, especially the "Maps/Demo Map" folder. You can double click on the "Demo Map" scene to open it. If a popup appears asking if you want to save "SampleScene", press "Don't Save".
8. Go to "Window > Package Manager"
9. Ensure you are in the "Unity Registry" section, and search for "ProBuilder"
10. Press "Install", and wait for the installation to complete. Once it is finished, close the Package Manager window.
11. Go to "Redmatch 2 > Locate Redmatch2.exe" to ensure the SDK has access to the Redmatch 2 installation.
12. Go to "Redmatch 2 > Connect to Steam" to ensure the SDK has access to Steam.

# Creating your own Map
1. Go to "Assets/Maps" in the project browser.
2. Create a new folder (Right Click in Project browser > Create > Folder) and name it whatever you want (for this guide, it will be named "Tutorial Map").
3. Go into the folder, create a new scene (Right Click in project browser > Create > Scene) and name it whatever you want (for this guide, it will again be named "Tutorial Map").
4. Double click the new scene to open it.
5. Go to "Assets/Redmatch 2 Custom Map SDK/Toolkit/Prefabs/Map Creation", and drag in "KingOfTheHillZone", "MapInfo", "PostProcessing", and "Spawnpoint".
6. Add a cube (Right click in Hierachy window > 3D Object > Cube).
7. Set the cube's position to "0, -2, 0" and the scale to "10, 1, 10"
8. Click on the "MapInfo" GameObject, and set "World Camera" to the "Main Camera" object.
9. Go to "Assets/Redmatch 2 Custom Map SDK/Toolkit/Prefabs/Map Metadata", and drag in "ScreenshotCamera" and "ThumbnailCamera".
10. Go back to the custom map's folder, and create a new map config (Right click in project browser > Create > Redmatch 2 > Map Config).
11. Fill in all relevant info (Bundle Name as "tutorial_map", Name as "Tutorial Map"), and press "Generate Thumbnail" and "Generate Screenshot".
12. Press F5, or go to "Redmatch 2 > Build and Test Map" and press it.
13. The game should open and allow you to select and play your map.

This is all for this section of the guide, congratulations! You can have a look at the different GameObjects in the scene to see what they can do, go to "Assets/Redmatch 2 Custom Map SDK/Toolkit" to see everything custom map related that you can use, and experiment with different setups to see what happens. You can also go to "Tools > ProBuilder > ProBuilder Window" to open and use ProBuiler, a very useful tool for creating map geometry quickly and easily. Good luck, and have fun!

# Uploading your Map to the Steam Workshop
If you feel your map is ready for release, you can upload it for others to play through the following steps:
1. Go to "Redmatch 2 > Upload Map to Workshop" and press it. Make sure to generate at least 2 screenshots via the config before uploading.
2. The game will launch and prompt you to upload the map. Press "Upload" to continue.
3. The map is now uploaded to the Steam Workshop. You can go to "Change Visibility > Public" to post the map publicly, once Steam has completed its automated content checks.

Congratulations! The map should now be uploaded to the Steam Workshop, and you can send the link to other players or to the discord to show other people your work.
