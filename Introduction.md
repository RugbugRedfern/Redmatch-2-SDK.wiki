# Introduction

This page covers how to setup the Custom Map SDK, how to create a basic custom map, and how to upload it to the Steam Workshop.

# Initial SDK Setup

1. Download and install [Unity Hub](https://unity.com/download). This will require a free account.
2. Install [Unity 2019.4.41f1](https://unity.com/releases/editor/whats-new/2019.4.41f1) through Unity Hub.

[![StepA2](images/Introduction/StepA2.png)](images/Introduction/StepA2.png)

3. Create a new 2019.4.41f1 project in Unity Hub (Projects -> + New Project -> 3D (Built-in Render Pipeline)).
4. In the Project panel, delete all files in the Assets folder.

[![StepA4](images/Introduction/StepA4.png)](images/Introduction/StepA4.png)

5. Download the [Redmatch 2 Custom Map SDK](https://redmatchgame.com/Redmatch%202%20Custom%20Map%20SDK.unitypackage).
6. Import the Custom Map SDK package into unity (Right click in the Project panel > Import Package > Custom Package) and press "Import" on the popup window.

[![StepA6](images/Introduction/StepA6.png)](images/Introduction/StepA6.png)
[![StepA6-2](images/Introduction/StepA6-2.png)](images/Introduction/StepA6-2.png)
[![StepA6-3](images/Introduction/StepA6-3.png)](images/Introduction/StepA6-3.png)

If an "API Update Required" popup is displayed, press "I Made a Backup. Go Ahead!".

[![StepA6-4](images/Introduction/StepA6-4.png)](images/Introduction/StepA6-4.png)

7. Go to "Window > Package Manager"

[![StepA8](images/Introduction/StepA8.png)](images/Introduction/StepA8.png)

8. Ensure you are in the "Unity Registry" section, and search for "ProBuilder"

[![StepA9-2](images/Introduction/StepA9-2.png)](images/Introduction/StepA9-2.png)

9. Press "Install", and wait for the installation to complete. Once it is finished, close the Package Manager window.
10. Go to "Redmatch 2 > Locate Redmatch 2.exe" to ensure the SDK has access to the Redmatch 2 installation (It should have automatically found your installation folder).

[![StepA11](images/Introduction/StepA11.png)](images/Introduction/StepA11.png)
[![StepA11-2](images/Introduction/StepA11-2.png)](images/Introduction/StepA11-2.png)

11. Make sure Steam is open and you are signed into an account. Then, go to "Redmatch 2 > Connect to Steam" to ensure the SDK has access to Steam.

[![StepA12](images/Introduction/StepA12.png)](images/Introduction/StepA12.png)

12. Have a look around the SDK, especially the "Maps/Demo Map" folder. You can double click on the "Demo Map" scene to open it. If a popup appears asking if you want to save "SampleScene", press "Don't Save".

[![StepA7](images/Introduction/StepA7.png)](images/Introduction/StepA7.png)

*The demo map is a perfect place to look for examples on how to implement different functionality! It features many various things you can create using the SDK.*

[![Demo Map](images/Introduction/demo-map.png)](images/Introduction/demo-map.png)

# Creating your own Map

1. Choose "Redmatch 2/New Map"

[![StepB1](images/Introduction/StepB1.png)](images/Introduction/StepB1.png)

2. Enter a name for your map, then click "OK"

[![StepB2](images/Introduction/StepB2.png)](images/Introduction/StepB2.png)

3. Press F5, or go to "Redmatch 2 > Build and Test Map".

[![StepB3](images/Introduction/StepB3.png)](images/Introduction/StepB3.png)

4. Here you can assign any match settings you want. When you are ready to start, vote for your map!

[![StepB4](images/Introduction/StepB4.png)](images/Introduction/StepB4.png)
[![StepB4](images/Introduction/StepB4-2.png)](images/Introduction/StepB4-2.png)

> [!NOTE]
> You don't need to restart Redmatch 2 to test changes in your map! After making a change and saving the scene, simply save the map and press F4 (or go Redmatch 2 > Build Map). The game will automatically reload the map with your changes.

5. You may notice that the lighting in this level is quite dark. That's because the lighting isn't baked! To bake the lighting, first go to Window > Rendering > Lighting Settings, to open the Lighting panel.

[![StepB5](images/Introduction/StepB5.png)](images/Introduction/StepB5.png)

6. Click "Generate Lighting." This will perform raytracing and save the results as lightmaps in a folder with the same name as your map. Every map in Redmatch 2 has lighting baked in this way.

[![StepB6](images/Introduction/StepB6.png)](images/Introduction/StepB6.png)

7. As you can see, the lighting looks much less harsh. Save your map with Ctrl + S, and then build it again with F4 (or Redmatch 2 > Build Map).

[![StepB7](images/Introduction/StepB7.png)](images/Introduction/StepB7.png)

8. Looks better! Baking your lighting is very important to your map looking good. You'll need to click "Generate Lighting" manually whenever you want to bake the lighting. Any geometry changes will usually cause the lighting to need to be re-generated.

[![StepB8](images/Introduction/StepB8.png)](images/Introduction/StepB8.png)


That is all for this section of the guide, congratulations! You can have a look at the different GameObjects in the scene to see what they can do. Go to "Assets/Redmatch 2 Custom Map SDK/Toolkit" in the Project panel to see everything custom map related that you can use, and experiment with different objects to see what happens. You can also go to "Tools > ProBuilder > ProBuilder Window" to open and use ProBuilder, a very useful modeling tool for creating map geometry quickly and easily. Good luck, and have fun!

\- Rug and microman

# Uploading your Map to the Steam Workshop

If you feel your map is ready for release, you can upload it for others to play through the following steps. Please read the [rules](https://github.com/RugbugRedfern/Redmatch-2-SDK/wiki/Mapping-Rules-and-Guidelines) before uploading:

1. Choose "Redmatch 2 > Upload Map to Workshop". Make sure to generate at least 2 screenshots via the config before uploading.

[![StepC1](images/Introduction/StepC1.png)](images/Introduction/StepC1.png)

2. The game will launch and prompt you to upload the map. Press "Upload" to continue.

[![StepC2](images/Introduction/StepC2.png)](images/Introduction/StepC2.png)

3. The map is now uploaded to the Steam Workshop. By default, it is private and will not be visible to other players. You can go to "Change Visibility > Public" to post the map publicly, once Steam has completed its automated content checks.

[![StepC3](images/Introduction/StepC3.png)](images/Introduction/StepC3.png)
[![StepC3-2](images/Introduction/StepC3-2.png)](images/Introduction/StepC3-2.png)

Congratulations! The map should now be uploaded to the Steam Workshop, and you can send the link to other players or to the [Discord](https://redmatchgame.com/discord) to show other people your work.
