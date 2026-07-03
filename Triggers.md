# <img src="images/Global/Icons/Trigger Icon.png" alt="drawing" width="28"/> Triggers

Triggers are the components that allow players and the game itself to interact with custom logic via [Activators](https://github.com/RugbugRedfern/Redmatch-2-SDK/wiki/Activators). When one is triggered by its corresponding event (e.g. something entering a StayTrigger), it will cause an "execution", activating all linked Activators from top to bottom (higher ones run first).

Triggers pass on a **target** and **source** to each Activator they activate, where the target is the GameObject that caused the original trigger execution (e.g. any object entering a StayTrigger). The source is the Player that the trigger execution comes from (e.g. the Player that executed an InputTrigger). Some triggers may leave the target and source empty (e.g. the MapLoadedTrigger), some may only give a source (e.g. the PlayerDiedTrigger), and some may only give a target (e.g. the StayTrigger, when a non-player object is staying).

Some triggers (e.g. the DamageableTrigger) may pass on extra info (in this case, the damage dealt) to each Activator. This extra info will also be passed on to Activators activated by a GenericActivator. However, GenericActivators will not pass the source on to other Activators, which may cause unexpected behaviour with some conditional logic.

There are 11 types of Triggers: EnterTrigger, StayTrigger, ExitTrigger, DamageableTrigger, PlayerGotKillTrigger, PlayerDiedTrigger, InputTrigger, MapLoadedTrigger, GameEndedTrigger, TimeTrialStartedTrigger, and TimeTrialFinishedTrigger.

# Shared Variables and Logic

| Variable | Definition | Type |
| --- | --- | --- |
| `Activators` | The list of Activators to activate whenever a trigger execution occurs. | Activator list |
| `Cooldown` | How long before the Trigger can be executed again. | decimal value |

# EnterTrigger <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Trigger/EnterTrigger.cs)</sub></sub></sup>
This Trigger will execute when a player / object enters the attached Collider. The Collider must be marked as "Is Trigger".

**Target**: The Player object / ObjectSyncer that enters this trigger.

**Source**: The Player that enters this trigger. No source is given if an object enters the trigger.


# StayTrigger <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Trigger/StayTrigger.cs)</sub></sub></sup>
This Trigger will execute when a player / object stays within the attached Collider. The Collider must be marked as "Is Trigger".
It will first execute after `Initial Delay` seconds, then execute again every `Repeat Delay` seconds, at a minimum of every 0.01 seconds.

**Target**: The Player object / ObjectSyncer that is within this trigger.

**Source**: The Player that is within this trigger. No source is given if an object is within the trigger.

> [!NOTE]
> Every `Repeat Delay` seconds, this will execute once per Player object / ObjectSyncer within the trigger.

| Variable | Definition | Type |
| --- | --- | --- |
| `Initial Delay` | Per object within the trigger, how long (in seconds) before the first execution occurs. Objects that leave the trigger before the delay is over will not cause an execution. | decimal value |
| `Repeat Delay` | How often (in seconds) executions should happen per object within the trigger. The Trigger's actual repeat delay cannot be lower than 0.01 seconds, so values below this threshold this will not work. | decimal value |


# ExitTrigger <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Trigger/ExitTrigger.cs)</sub></sub></sup>
This Trigger will execute when a player / object leaves the attached Collider. The Collider must be marked as "Is Trigger".

**Target**: The Player object / ObjectSyncer that exits this trigger.

**Source**: The Player that exits this trigger. No source is given if an object exits the trigger.


# DamageableTrigger <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Trigger/DamageableTrigger.cs)</sub></sub></sup>
This Trigger will execute when it takes damage from any player. Syncs over the network, and requires a MyceliumIdentity on the same object the Trigger is placed on.

**Target**: The Player object of the player that deals damage to this Trigger.

**Source**: The Player that deals damage to this Trigger.

**Extra Data**: The amount of damage taken.

> [!NOTE]
> Shotguns will only one execution per shot, rather than one per pellet.

| Variable | Definition | Type |
| --- | --- | --- |
| `Minimum Damage` | Minimum amount of damage needed to be dealt to cause an execution. | integer (-32,768 to 32,767) |


# PlayerGotKillTrigger <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Trigger/PlayerGotKillTrigger.cs)</sub></sub></sup>
This Trigger will execute when any Player gets a kill.

**Target**: None.

**Source**: The Player that gets the kill.


# PlayerDiedTrigger <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Trigger/PlayerDiedTrigger.cs)</sub></sub></sup>
This Trigger will execute when any Player dies.

**Target**: None.

**Source**: The Player that dies.


# InputTrigger <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Trigger/InputTrigger.cs)</sub></sub></sup>
This Trigger, by default, will execute when any Player presses/holds/releases the given key / axis. It is a unique Trigger, as it can be set to not sync (only take local inputs), or only send inputs to (and only execute on) the host Player.

**Target**: The Player object of the player that presses / holds / releases the given input.

**Source**: The Player that presses / holds / releases the given input.

| Variable | Definition | Type |
| --- | --- | --- |
| `Sync` | Whether or not to send executions to other Players. If false, only your inputs will cause executions. | true or false |
| `Host Only` | Whether or not to send executions only to the host Player; i.e., when true (and you are not the host Player), your inputs will not cause local executions, but instead will cause executions for the host Player. Only applies when `Sync` is true. | true or false |
| `Use Axis Input` | Whether or not to switch the input mode to use axis inputs rather than key inputs (axis inputs can be negative and positive, e.g. mouse scroll wheel). | true or false |
| `Input Key` | The input key that will cause an execution when pressed / held / released. Only works if `Use Axis Input` is false. | Possible values: forward, backward, left, right, jump, interact, pushToTalk, upgradeUp, upgradeDown, buyUpgrade, shoot, aim, melee, reload, flashlight, sprint, scoreboard, nextWeapon, previousWeapon, item1, item2, item3, item4, item5, hideUI, grappleLeft, grappleRight, restartTimeTrial, altEscapeMenu |
| `Input Axis` | The input axis that will cause an execution when pressed / held / released. Note that an axis going from -1 to 1 will not count as being pressed or held (e.g. Moving the mouse down, then immediately moving the mouse up will not count as pressed / released for MouseX or MouseY). Only works if `Use Axis Input` is true. | Possible values: MouseX, MouseY, MouseScrollWheel |
| `Input Type` | The type of input change that will cause an execution. Works for key and axis input modes. | Possible values: Pressed, Held, Released |
| `Repeat Delay` | The amount of time between each execution while a key / axis is held down, if `Input Type` is Held. | decimal value |


# MapLoadedTrigger <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Trigger/MapLoadedTrigger.cs)</sub></sub></sup>
This Trigger will execute when the map is fully loaded.

**Target**: None.

**Source**: None.


# GameEndedTrigger <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Trigger/GameEndedTrigger.cs)</sub></sub></sup>
This Trigger will execute when the match ends, and the match end screen and leaderboard are displayed.

**Target**: None.

**Source**: None.


# TimeTrialStartedTrigger <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Trigger/TimeTrialStartedTrigger.cs)</sub></sub></sup>
This Trigger will execute when a time trial is started.

**Target**: The Player object of the player that starts the time trial.

**Source**: The Player that starts the time trial.


# TimeTrialFinishedTrigger <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Trigger/TimeTrialFinishedTrigger.cs)</sub></sub></sup>
This Trigger will execute when a time trial is finished.

**Target**: The Player object of the player that finishes the time trial.

**Source**: The Player that finishes the time trial.

| Variable | Definition | Type |
| --- | --- | --- |
| `Minimum Time` | The minimum amount of time the time trial must be completed within in order to execute the Trigger. | decimal value |
| `Maximum Time` | The maximum amount of time the time trial must be completed within in order to execute the Trigger. | decimal value |

> [!NOTE]
> This Trigger will not execute if the Player dies / is killed during the time trial.