# <img src="images/Global/Icons/Proxy Icon.png" alt="drawing" width="28"/> Proxies
Proxies are components that act as stand-ins for certain in-game elements. They allow you to add in standard functionality to the map, such as upgrade cabinets.

There are 4 types of proxies: KingOfTheHillProxy, TimeTrialProxy, TimeTrialNodeProxy, and UpgradeCabinetProxy.

Proxies have no shared variables or logic.

# KingOfTheHillProxy <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Object/KingOfTheHillProxy.cs)</sub></sub></sup>
This proxy acts as a stand-in for zones in the King of the Hill gamemode. One is required to be present in the map.
Multiple KingOfTheHillProxy components are allowed, and this will cause the current KOTH zone to alternate between each proxy periodically. These proxies cannot have the same GameObject names.

KingOfTheHillProxy components have no variables, but the size of the GameObject one is attached to determines the size of the KOTH zone.

It is recommended to use the "KingOfTheHillZone" prefab found within 'Redmatch 2 Custom Map SDK/Toolkit/Prefabs' for convenience.

# TimeTrialProxy <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Object/TimeTrialProxy.cs)</sub></sub></sup>
This proxy acts as a stand-in for time trials, including the starting point and score display. A maximum of 1 time trial is allowed per map.

Time trials requires at least 2 nodes in order to be valid. These nodes should be in the form of TimeTrialNodeProxy components, attached to child objects of the main TimeTrialProxy. This allows them to be automatically found by the TimeTrialProxy via the "Populate Nodes from Children" button. Additionally, the time requirement must be set for bronze, silver, gold, and platinum medals. Each medal's time requirement cannot be higher than the time requirement for the previous tier of medal (e.g. a time requirement of 3 seconds for silver would be invalid if bronze's time requirement is only 2 seconds). Bronze's time requirement also represents the longest amount of the time the player is allowed to attempt the trial, after which the trial will be forcibly cancelled.

As stated within the editor, the time trial leaderboard will be permanently tied to your map once uploaded to the workshop. If you remove this time trial and create another, the leaderboard will carry over. If you need to reset the leaderboard, you can use the /resetworkshoplb [workshop map id] in chat to reset it.

It is recommended to use the "TimeTrial" prefab found within 'Redmatch 2 Custom Map SDK/Toolkit/Prefabs' for convenience.

| Variable | Definition | Type |
| --- | --- | --- |
| `Nodes` | The list of TimeTrialNodeProxy components to be used as the time trial nodes. At least 2 are required. | TimeTrialNodeProxy list |
| `Platinum Time` | The maximum amount of time the time trial must be completed within to award a platinum medal. | decimal value |
| `Gold Time` | The maximum amount of time the time trial must be completed within to award a gold medal. | decimal value |
| `Silver Time` | The maximum amount of time the time trial must be completed within to award a silver medal. | decimal value |
| `Bronze Time` | The maximum amount of time the time trial must be completed within to award a bronze medal. Also the maximum amount of the trial can be attempted for, after which the time trial will be forcibly cancelled. | decimal value |

# TimeTrialNodeProxy <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Object/TimeTrialNodeProxy.cs)</sub></sub></sup>
This proxy acts as a stand-in for nodes within a time trial course. Each node's visual will be aligned with the forward axis of the proxy. This means that the circular visuals of each node will line up with the blue rotation handle seen within the Unity Editor's "Scene" view.

It is recommended to use the "TimeTrialNode" prefab found within 'Redmatch 2 Custom Map SDK/Toolkit/Prefabs' for convenience.

# UpgradeCabinetProxy <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Object/UpgradeCabinetProxy.cs)</sub></sub></sup>
This proxy acts as a stand-in for upgrade cabinets.

It is recommended to use the "UpgradeCabinet" prefab found within 'Redmatch 2 Custom Map SDK/Toolkit/Prefabs' for convenience.