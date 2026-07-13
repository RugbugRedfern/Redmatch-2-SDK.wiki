# <img src="images/Global/Icons/Settings Icon.png" alt="Icon" width="28"/> MapConfig <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Internal/Exclusive/Editor/MapConfig.cs)</sub></sub></sup>
The MapConfig is where metadata information about the map is stored. It includes technical info (`Bundle Name`), workshop info (`Name`, `Thumbnail`, `Screenshots`), and match setting overrides. This information can all be adjusted to give your map the best appearance on the workshop, as well as forcing match settings to make sure players get the intended map experience.

A MapConfig can be created manually by right clicking on the project browser in Unity, and pressing Create > Redmatch 2 > Map Config. It will also be automatically created when making a new map via the top menu, and pressing Redmatch 2 > New Map.

| Variable | Definition | Type |
| --- | --- | --- |
| `Bundle Name` | The bundle name that will be used internally when the map is built. | text value |
| `Name` | The name of the map displayed on the Steam workshop, and in-game. | text value |
| `Thumbnail` | The thumbnail displayed on the Steam workshop, and in-game. To automatically generate a thumbnail, ensure there is a ThumbnailCamera in the scene, and press the "Generate Thumbnail" button. | Texture |
| `Screenshots` | The screenshots displayed on the Steam workshop. To automatically generate a screenshot, ensure there is a ScreenshotCamera in the scene, and press the "Generate Screenshot" button. Note that this will add a new screenshot to the list, and will not delete any previous screenshots. | Texture list |
| `Match Setting Override` | The list of match settings that the map will override. For values that are checkboxes in game, write 'True' or 'False'. Otherwise, write a number. | [MatchSettingOverride](#matchsettingoverride) list |

> [!NOTE]
> There is a limit to how many `Match Setting Override`s there can be at once. However, this limit is fairly high, so it should not be a problem for any reasonable amount of overrides.

## MatchSettingOverride
Holds information on a specific match setting to be overridden.

| Variable | Definition | Type |
| --- | --- | --- |
| `Setting` | The match setting to be overridden. Each setting is elaborated on below. | Possible values: Time, TeamSpawns, GrappleGear, Night, DamageMultiplier, SpeedMultiplier, JumpMultiplier, StartingAmmoMultiplier, MagazineSizeMultiplier, UpgradeCabinets, RifleDamage, ShotgunDamage, SniperDamage, PlayerSize, Gravity,  MeleeDamage, TeamCount, RevolverDamage, Infection_SurvivorGrappleGear, Infection_InfectedBonusHealth, AllowSpectating, SMGDamage, DoubleBarrelDamage, KnockbackMultiplier, InfiniteAmmo |
| `Value` | The value to be used for the given `Setting`. | text value |

`Setting` values are each of different types (usually a True or False, integer, or decimal number).
These values are shown below, and organised together for convenience:

| Setting | Description | Default Value | Minimum | Maximum | Type |
| --- | --- | --- | --- | --- | --- |
| `Time` | How long the match will last for, in minutes. | 5 | 1 | 60 | integer |
| `Team Spawns` | Whether or not to enable team-specific spawns, when playing on a team gamemode. | True | | | True or False |
| `Team Count` | How many teams there should be, when playing on a team gamemode. | 2 | 2 | 4 | integer |
| `Infection_SurvivorGrappleGear` | Whether or not survivors should have grapple gear enabled while playing the Infection gamemode. | False | | | True or False |
| `Infection_InfectedBonusHealth` | How much extra damage infected should have while playing the Infection gamemode. | 0 | 0 | 100 | integer |
| `Grapple Gear` | Whether or not to enable grapple gear. | True | | | True or False |
| `Night` | Whether or not to enable night mode. | False | | | True or False |
| `Damage Multiplier` | How much all weapon and melee damage should be multiplied by. | 1 | 0.25 | 10 | decimal value |
| `Speed Multiplier` | How much the player's speed should be multiplied by. | 1 | 0.25 | 4 | decimal value |
| `Jump Multiplier` | How much the player's jump force should be multiplied by. | 1 | 0.25 | 4 | decimal value |
| `Infinite Ammo` | Whether or not weapons should have infinite ammo. | True | | | True or False |
| `Starting Ammo Multiplier` | How much each weapon's starting ammo should by multiplied by. Only applies if the 'Infinite Ammo' match setting is disabled. | 2 | 0 | 2 | decimal value |
| `Magazine Size Multiplier` | How much each weapon's magazine size should by multiplied by. | 1 | 0.1 | 5 | decimal value |
| `Upgrade Cabinets` | Whether or not upgrade cabinets should be functional. | True | | | True or False |
| `Rifle Damage` | How much base damage the Rifle should deal. | 30 | 0 | 200 | integer |
| `Shotgun Damage` | How much base damage the Shotgun should deal. | 150 | 0 | 800 | integer |
| `Sniper Damage` | How much base damage the Sniper should deal. | 100 | 0 | 200 | integer |
| `Revolver Damage` | How much base damage the Revolver should deal. | 75 | 0 | 200 | integer |
| `SMG Damage` | How much base damage the SMG should deal. | 20 | 0 | 50 | integer |
| `Double Barrel Damage` | How much base damage the Double Barrel Shotgun should deal. | 90 | 0 | 800 | integer |
| `Melee Damage` | How much base damage melee attacks should deal. | 50 | 0 | 200 | integer |
| `Knockback Multiplier` | How much knockback should by multiplied by. | 1 | -3 | 3 | decimal value |
| `Player Size` | How much the player's size should be multiplied by. | 1 | 0.5 | 2.5 | decimal value |
| `Gravity` | How strong the force of gravity should be. | -9.81 | -20 | 20 | decimal value |
| `Allow Spectating` | Whether or not to allow dead players to spectate other players. | True | | | True or False |