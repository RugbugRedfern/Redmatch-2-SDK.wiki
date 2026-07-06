# <img src="images/Global/Icons/Proxy Icon.png" alt="drawing" width="28"/> Spawnpoint <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Object/Spawnpoint.cs)</sub></sub></sup>
Spawnpoints are components that act as the locations where players will spawn. When a player is spawning at one, they will use the position of the Spawnpoint, but not the rotation. They can also be configured to work for any gamemode, team modes only, or FFA only.

| Variable | Definition | Type |
| --- | --- | --- |
| `Spawnpoint Type` | Represents how this spawnpoint should function, namely in what gamemodes it should be active. | Possible values: AnyMode, OnlyFreeForAll, OnlyTeams |
| `Spawnpoint Team` | If a team mode is active, Team Spawns are enabled for the room, and `Spawnpoint Type` is AnyMode / OnlyTeams, which team should be able to spawn from this Spawnpoint. | Possible values: Red, Blue, Yellow, Green, Infected |


