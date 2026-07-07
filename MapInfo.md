# <img src="images/Global/Icons/Settings Icon.png" alt="drawing" width="28"/> MapInfo <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Data/MapInfo.cs)</sub></sub></sup>
MapInfo is where special gameplay & other functional information about the map is stored. It mainly includes information about the map bounds and height, sun, world camera, and some extra settings.

Unlike MapConfig, MapInfo is a component that can be added to a GameObject, just like any Trigger, Activator, etc. and there should be only one MapInfo in the scene.

| Variable | Definition | Type |
| --- | --- | --- |
| `Bounds` | The bounds of the map, where `Center` is where the bounds are centered around, and `Extent` is the size of the bounds (specifically, half the size of the actual bounding box). These bounds define certain killzones: If `Kill If Out Of Bounds` is true, any player out of bounds will be killed. Additionally, if gravity is negative, players will die below the lowest y point of the bounds, and if gravity is 0 or greater, players will die above the highest y point of the bounds.   | Center: 3D coordinate / directional value, Extent: 3D coordinate / directional value |
| `Max Height` | The maximum height players can go. Above this height, players will be killed. | decimal value |
| `Sun` | The light source that represents the sun. Used for some lighting settings, and is disabled in night mode. This variable is optional, and does not need to be set. | Light |
| `World Camera` | The world camera, which is used in certain situations (such as dying from falling). This variable is optional, and does not need to be set. | Camera |
| `Kill If Out Of Bounds` | Whether or not to kill players when they go out of bounds | true or false |
| `Flashlight Setting` | Determines when the flashlight should be usable. | Possible values: AvailableIfNight, AlwaysAvailable, NeverAvailable |