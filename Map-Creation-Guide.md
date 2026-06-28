This page covers how to setup the Custom Map SDK, how to create a basic custom map, and how to upload it to the Steam Workshop. Specific details (like custom component logic, map design, etc.) are not covered here.

# Initial SDK Setup, Section A
1. Download and install [Unity Hub](https://unity.com/download). This will require an account, which can be created / signed into via an email address, Google account, Apple account, or SSO.
2. Install [Unity 2019.4.41f1](unityhub://2019.4.41f1/fb553f8fdd6c). This install via Unity Hub.
3. Create a new 2019.4.41f1 project in Unity Hub (Projects -> + New Project -> 3D (Built-in Render Pipeline)).
4. Delete all files in the Assets folder.

<a href="https://github.com/user-attachments/assets/96512e78-7bc3-4070-82cb-e1dc09b8ad9f"><img alt="StepA4" width="320" height="200" src="https://github.com/user-attachments/assets/96512e78-7bc3-4070-82cb-e1dc09b8ad9f" /></a>
<a href="https://github.com/user-attachments/assets/c352f227-183f-4264-8ffb-71e73d9f52ed"><img alt="StepA4-2" width="320" height="200" src="https://github.com/user-attachments/assets/c352f227-183f-4264-8ffb-71e73d9f52ed" /></a>

5. Download the Redmatch 2 Custom Map SDK (https://redmatchgame.com/Redmatch%202%20Custom%20Map%20SDK.unitypackage).
6. Import the Custom Map SDK package into unity (Right Click in Project browser > Import Package > Custom Package...) and press "Import" on the popup window.

<a href="https://github.com/user-attachments/assets/4f769636-188f-4199-a3cb-ebe914ddd9d0"><img alt="StepA6" width="320" height="200" src="https://github.com/user-attachments/assets/4f769636-188f-4199-a3cb-ebe914ddd9d0" /></a>
<a href="https://github.com/user-attachments/assets/ab5894e4-f343-4069-8b70-d22a2db9704e"><img alt="StepA6-2" width="320" height="200" src="https://github.com/user-attachments/assets/ab5894e4-f343-4069-8b70-d22a2db9704e" /></a>
<a href="https://github.com/user-attachments/assets/6163e8ca-112c-4660-b7e6-cc36cc6f3db2"><img alt="StepA6-3" width="320" height="200" src="https://github.com/user-attachments/assets/6163e8ca-112c-4660-b7e6-cc36cc6f3db2" /></a>
<a href="https://github.com/user-attachments/assets/5ecc4a52-e4ad-4cc6-8f15-6c75c60063c0"><img alt="StepA6-4" width="320" height="200" src="https://github.com/user-attachments/assets/5ecc4a52-e4ad-4cc6-8f15-6c75c60063c0" /></a>

**NOTE:** If an "API Update Required" popup is displayed, press "I Made a Backup. Go Ahead!".

7. Have a look around the SDK, especially the "Maps/Demo Map" folder. You can double click on the "Demo Map" scene to open it. If a popup appears asking if you want to save "SampleScene", press "Don't Save".

<a href="https://github.com/user-attachments/assets/9a6207d0-8266-4dff-915e-69da0d834e04"><img alt="StepA7" width="320" height="200" src="https://github.com/user-attachments/assets/9a6207d0-8266-4dff-915e-69da0d834e04" /></a>

8. Go to "Window > Package Manager"

<a href="https://github.com/user-attachments/assets/71336c05-18a0-405b-9395-399bab51eaab"><img alt="StepA8" width="320" height="200" src="https://github.com/user-attachments/assets/71336c05-18a0-405b-9395-399bab51eaab" /></a>

9. Ensure you are in the "Unity Registry" section, and search for "ProBuilder"

<a href="https://github.com/user-attachments/assets/df528d92-e162-47fd-a081-1f980f01dd83"><img alt="StepA9" width="320" height="200" src="https://github.com/user-attachments/assets/df528d92-e162-47fd-a081-1f980f01dd83" /></a>
<a href="https://github.com/user-attachments/assets/90a06f68-1127-415f-97f3-27c8509cd602"><img alt="StepA9-2" width="320" height="200" src="https://github.com/user-attachments/assets/90a06f68-1127-415f-97f3-27c8509cd602" /></a>

10. Press "Install", and wait for the installation to complete. Once it is finished, close the Package Manager window.
11. Go to "Redmatch 2 > Locate Redmatch2.exe" to ensure the SDK has access to the Redmatch 2 installation.

<a href="https://github.com/user-attachments/assets/46c26442-439b-44ea-ab79-8733afa82bc2"><img alt="StepA11" width="320" height="200" src="https://github.com/user-attachments/assets/46c26442-439b-44ea-ab79-8733afa82bc2" /></a>
<a href="https://github.com/user-attachments/assets/342cd487-0882-49c3-bd6d-191d3945614d"><img alt="StepA11-2" width="320" height="200" src="https://github.com/user-attachments/assets/342cd487-0882-49c3-bd6d-191d3945614d" /></a>

12. Go to "Redmatch 2 > Connect to Steam" to ensure the SDK has access to Steam.

<a href="https://github.com/user-attachments/assets/a918d7f6-5917-44b7-a79d-3124044584ff"><img alt="StepA12" width="320" height="200" src="https://github.com/user-attachments/assets/a918d7f6-5917-44b7-a79d-3124044584ff" /></a>

# Creating your own Map, Section B
1. Go to "Assets/Maps" in the project browser.

<a href="https://github.com/user-attachments/assets/8807641a-9010-4915-97db-3171bd8aa6ba"><img alt="StepB1" width="320" height="200" src="https://github.com/user-attachments/assets/8807641a-9010-4915-97db-3171bd8aa6ba" /></a>

2. Create a new folder (Right Click in Project browser > Create > Folder) and name it whatever you want (for this guide, it will be named "Tutorial Map").

<a href="https://github.com/user-attachments/assets/cc017bba-d48f-4640-a257-5b96be8c5e78"><img alt="StepB2" width="320" height="200" src="https://github.com/user-attachments/assets/cc017bba-d48f-4640-a257-5b96be8c5e78" /></a>

3. Go into the folder, create a new scene (Right Click in project browser > Create > Scene) and name it whatever you want (for this guide, it will again be named "Tutorial Map").

<a href="https://github.com/user-attachments/assets/3d693216-9294-43c8-b953-93849ef01b62"><img alt="StepB3" width="320" height="200" src="https://github.com/user-attachments/assets/3d693216-9294-43c8-b953-93849ef01b62" /></a>

4. Double click the new scene to open it.
5. Go to "Assets/Redmatch 2 Custom Map SDK/Toolkit/Prefabs/Map Creation", and drag in "KingOfTheHillZone", "MapInfo", "PostProcessing", and "Spawnpoint".

<a href="https://github.com/user-attachments/assets/fadf81b6-055b-488b-849f-e53b61d8f02c"><img alt="StepB5" width="320" height="200" src="https://github.com/user-attachments/assets/fadf81b6-055b-488b-849f-e53b61d8f02c" /></a>
<a href="https://github.com/user-attachments/assets/a4e08e54-ad6b-4058-a905-55ea95db095e"><img alt="StepB5-2" width="320" height="200" src="https://github.com/user-attachments/assets/a4e08e54-ad6b-4058-a905-55ea95db095e" /></a>

6. Add a cube (Right click in Hierachy window > 3D Object > Cube).

<a href="https://github.com/user-attachments/assets/2eb48d35-fa0d-4481-b546-cf43d489c89a"><img alt="StepB6" width="320" height="200" src="https://github.com/user-attachments/assets/2eb48d35-fa0d-4481-b546-cf43d489c89a" /></a>

7. Set the cube's position to "0, -2, 0" and the scale to "10, 1, 10"

<a href="https://github.com/user-attachments/assets/b4f7a977-b28d-4293-929f-475181d619ea"><img alt="StepB7" width="320" height="200" src="https://github.com/user-attachments/assets/b4f7a977-b28d-4293-929f-475181d619ea" /></a>

8. Click on the "MapInfo" GameObject, and set "World Camera" to the "Main Camera" object.

<a href="https://github.com/user-attachments/assets/ba1c9d25-066f-4dcd-b8c5-ed06a0c9daad"><img alt="StepB8" width="320" height="200" src="https://github.com/user-attachments/assets/ba1c9d25-066f-4dcd-b8c5-ed06a0c9daad" /></a>
<a href="https://github.com/user-attachments/assets/179d0f97-a083-4aa8-b4ba-a35906b8596f"><img alt="StepB8-2" width="320" height="200" src="https://github.com/user-attachments/assets/179d0f97-a083-4aa8-b4ba-a35906b8596f" /></a>

9. Go to "Assets/Redmatch 2 Custom Map SDK/Toolkit/Prefabs/Map Metadata", and drag in "ScreenshotCamera" and "ThumbnailCamera".

<a href="https://github.com/user-attachments/assets/766cf29e-3a35-446a-8a9d-97c7176932bb"><img alt="StepB9" width="320" height="200" src="https://github.com/user-attachments/assets/766cf29e-3a35-446a-8a9d-97c7176932bb" /></a>
<a href="https://github.com/user-attachments/assets/9f99d66f-77d8-470d-9910-125b31512b8a"><img alt="StepB9-2" width="320" height="200" src="https://github.com/user-attachments/assets/9f99d66f-77d8-470d-9910-125b31512b8a" /></a>

10. Go back to the custom map's folder, and create a new map config (Right click in project browser > Create > Redmatch 2 > Map Config).

<a href="https://github.com/user-attachments/assets/af72d8e8-2a25-4a68-8a68-51e6fd53489b"><img alt="StepB10" width="320" height="200" src="https://github.com/user-attachments/assets/af72d8e8-2a25-4a68-8a68-51e6fd53489b" /></a>
<a href="https://github.com/user-attachments/assets/d5840bf5-7b2d-4df0-bf93-fe7d3dcbfac3"><img alt="StepB10-2" width="320" height="200" src="https://github.com/user-attachments/assets/d5840bf5-7b2d-4df0-bf93-fe7d3dcbfac3" /></a>

11. Fill in all relevant info (Bundle Name as "tutorial_map", Name as "Tutorial Map"), and press "Generate Thumbnail" and "Generate Screenshot".

<a href="https://github.com/user-attachments/assets/c45d7c12-5f8c-43c5-a2b0-9fe3114e7df8"><img alt="StepB11" width="320" height="200" src="https://github.com/user-attachments/assets/c45d7c12-5f8c-43c5-a2b0-9fe3114e7df8" /></a>

12. Press F5, or go to "Redmatch 2 > Build and Test Map" and press it.

<a href="https://github.com/user-attachments/assets/d74cb3f9-35ea-4a74-9e00-e1dafcbba899"><img alt="StepB12" width="320" height="200" src="https://github.com/user-attachments/assets/d74cb3f9-35ea-4a74-9e00-e1dafcbba899" /></a>

13. The game should open and allow you to select and play your map.

This is all for this section of the guide, congratulations! You can have a look at the different GameObjects in the scene to see what they can do, go to "Assets/Redmatch 2 Custom Map SDK/Toolkit" to see everything custom map related that you can use, and experiment with different setups to see what happens. You can also go to "Tools > ProBuilder > ProBuilder Window" to open and use ProBuiler, a very useful tool for creating map geometry quickly and easily. Good luck, and have fun!

# Uploading your Map to the Steam Workshop, Section C
If you feel your map is ready for release, you can upload it for others to play through the following steps:
1. Go to "Redmatch 2 > Upload Map to Workshop" and press it. Make sure to generate at least 2 screenshots via the config before uploading.

<a href="https://github.com/user-attachments/assets/d09c4d61-5ea1-4e43-9e6d-69af1f18a573"><img alt="StepC1" width="320" height="200" src="https://github.com/user-attachments/assets/d09c4d61-5ea1-4e43-9e6d-69af1f18a573" /></a>

2. The game will launch and prompt you to upload the map. Press "Upload" to continue.

<a href="https://github.com/user-attachments/assets/c7af6b40-f2e7-462c-9a08-ffe3769de938"><img alt="StepC2" width="320" height="200" src="https://github.com/user-attachments/assets/c7af6b40-f2e7-462c-9a08-ffe3769de938" /></a>

3. The map is now uploaded to the Steam Workshop. You can go to "Change Visibility > Public" to post the map publicly, once Steam has completed its automated content checks.

<a href="https://github.com/user-attachments/assets/8fb65a06-3029-4ea4-b2e5-d6db943503df"><img alt="StepC3" width="320" height="200" src="https://github.com/user-attachments/assets/8fb65a06-3029-4ea4-b2e5-d6db943503df" /></a>
<a href="https://github.com/user-attachments/assets/f5fd2713-514e-4680-8010-099ba232a960"><img alt="StepC3-2" width="320" height="200" src="https://github.com/user-attachments/assets/f5fd2713-514e-4680-8010-099ba232a960" /></a>

Congratulations! The map should now be uploaded to the Steam Workshop, and you can send the link to other players or to the discord to show other people your work.
