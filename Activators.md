Activators are the main functional components in the SDK. When one is activated by a Trigger or Activator, it will first run several logic checks. 
If these checks pass, the Activator moves on to performing actions specific to the Activator.

Activators have **targets** and **sources**. The target is the GameObject that caused the original trigger event (e.g. any object entering a StayTrigger). The source is the Player that the trigger event comes from (e.g. the Player that triggered an InputTrigger).

There are 4 types of Activators: GenericActivator, TargetActivator, MathActivator, and HostActivator. They share some basic functionality (namely the logic checks), but perform vastly different actions.

# Shared variables and logic

| Variable | Definition | Type |
| --- | --- | --- |
| `conditionalLogicType` | The type of conditional logic check to be run before executing any actions. If the logic check does not pass, the rest of the Activator's logic will not run. | ConditionalLogicType: NoRequirement, LessThan, LessThanOrEqualTo, EqualTo, MoreThanOrEqualTo, MoreThan, NotEqualTo |
| `firstValue` | The first value to be used, if conditional logic is running. | [ValueSource](#valuesource) |
| `secondValue` | The second value to be used, if conditional logic is running. | [ValueSource](#valuesource) |
| `playerFilter` | The type of player filter to be used. Use NonPlayerOnly to only allow objects to activate this Activator; otherwise, use the corresponding type of player filter you want.<br><br>If the object / player does not match the filter, the rest of the Activator's logic will not run. | PlayerFilterMode: NoFilter, NonPlayerOnly, PlayerOnly, LocalPlayerOnly, HostPlayerOnly |
| `playerTeamRequirementType` | The type of team requirement check to be used. Note that if the activator source is not given, the team requirement check will be ignored, and the rest of the Activator's logic will run as normal. | PlayerTeamRequirementType: NoRequirement, SpecificTeam, AnyTeamExcept |
| `playerStatRequirementType` | The type of stat requirement check to be used. Note that if the activator source is not given, the stat requirement check will be ignored, and the rest of the Activator's logic will run as normal. | PlayerStatRequirementType: NoRequirement, MoreThan, EqualTo, LessThan |
| `actionDelay` | The delay before the Activator's logic will be run. Note that all logic checks are performed only once when the Activator is activated, and will not be re-checked after the delay. | float (decimal value) |
| `cooldown` | The minimum time before the activator can run again. Note that this is the cooldown between **any** activation, including ones where the Activator's logic did not run due to failing a logic check. | float (decimal value) |
> [!NOTE]
> When an Activator is disabled, it will still run as normal, unless `actionDelay` is higher than zero. If it gets re-enabled, all delayed activations will happen at their designated time - i.e., if it is re-enabled after more than <`actionDelay`> seconds, all delayed activations will trigger at once.

# Generic Activator <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Activators/GenericActivator.cs)</sub></sub></sup>
The general purpose Activator, which has a variety of actions that interact with Syncers and other Activators in simple ways. Use it to enable/disable objects, trigger other Activators, modify HealthSyncers/IntSyncers, or set Animator parameters.

| Variable | Definition | Type |
| --- | --- | --- |
| `authorityRequirement` | The required authority of the player running the logic. Acts as a logic check that is performed after all other logic checks. | AuthorityRequirement: OnlyHost, OnlyLocalPlayer, Everyone |
| `objectsToEnable` | The list of objects to be enabled. | GameObjectSyncer[] (multiple values allowed) |
| `objectsToDisable` | The list of objects to be disabled. | GameObjectSyncer[] (multiple values allowed) |
| `randomObjectToEnable` | The list of objects that may be enabled. When logic is running, a random object from this list will be enabled. | GameObjectSyncer[] (multiple values allowed) |
| `randomObjectToDisable` | The list of objects that may be disabled. When logic is running, a random object from this list will be disabled. | GameObjectSyncer[] (multiple values allowed) |
| `randomActivatorToTrigger` | The list of Activators that may be activated. When logic is running, a random Activator from this list will be activated. | Activator[] (multiple values allowed) |
| `animatorActions` | The list of Animator actions to be performed. | [AnimatorActionData](#animatoractiondata)[] (multiple values allowed) |
| `activatorActions` | The list of Activators to be activated. | Activator[] (multiple values allowed) |
| `healthSyncerActions` | The list of HealthSyncer actions to be performed. | [HealthSyncerActionData](#healthsynceractiondata)[] (multiple values allowed) |
| `intSyncerActions` | The list of IntSyncer actions to be performed. | [IntSyncerActionData](#intsynceractiondata)[] (multiple values allowed) |

# Target Activator <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Activators/TargetActivator.cs)</sub></sub></sup>
This Activator specifically acts on a given target. It can be set to Dynamic mode to use the Activator target, or Preset mode to use a specific object.

| Variable | Definition | Type |
| --- | --- | --- |
| `targetMode` | The type of target to be used. Set to Dynamic for the Activator target, or Preset to use a specific object. | TargetActivatorTargetMode: Dynamic, Preset |
| `presetTarget` | The target object to be used, if targetMode is set to Preset. | GameObject |
| `affectPlayers` | Whether or not to run special player-specific logic. | bool (true or false) |
| `playerDamage` | Damage to be dealt to the local player. Only applied when affectPlayers is true, and the target is the local player. | short (whole number, -32,768 to 32,767) |
| `applyForce` | Whether or not to run logic to apply forces to a Rigidbody. | bool (true or false) |
| `force` | The amount and direction of force to be applied. | Vector3 (3D coordinate value, may be directional) |
| `relativeForceMode` | The type of orientation the force is applied in. **World** applies the force as-is, **Self** applies the force relative to the TargetActivator's direction, **Target** applies the force relative to the target's direction, and **Orbital** applies the force facing from the target to the TargetActivator. | RelativeForceMode: World, Self, Target, Orbital |
| `forceMode` | The way the force is applied. **Force** applies the force over time and is affected by mass, **Acceleration** applies the force over time and is not affected by mass, **Impulse** applies the force instantly and is affected by mass, **VelocityChange** applies the force instantly and is not affected by mass, and **VelocityOverwrite** directly sets the Rigidbody's velocity to the force being applied. | TargetActivatorForceMode: Force, Acceleration, Impulse, VelocityChange, VelocityOverwrite |
| `teleportToOriginalTarget` | If true, use the Activator target as a teleport destination, and use the presetTarget as the object to teleport. targetMode must be set to "Preset" for this to function. | bool (true or false) |
| `teleportToPlayerCamera` | If true, teleportToOriginalTarget is true, and the Activator target is a Player, use the Player's camera as a teleport destination. | bool (true or false) |
| `teleport` | The teleport destination to use (if teleportToOriginalTarget is false). | Transform |
| `useTeleportLocationRotation` | If true, the teleportee's rotation will be set to the rotation of the teleport destination. | bool (true or false) |
| `keepOffsetWhenTeleporting` | If true, the teleport destination will be offset by the relative positional offset between the teleportee and this TargetActivator. | bool (true or false) |

# Math Activator <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Activators/MathActivator.cs)</sub></sub></sup>
This Activator runs special calculations that take two input values from a ValueSource, run a specific operation, and then outputs to a HealthSyncer or IntSyncer.
| Variable | Definition | Type |
| --- | --- | --- |
| `calculations` | The list of calculations to run when activated. Calculations are run top to bottom (higher ones run first). | [MathCalculation](#mathcalculation)[] (multiple values allowed) |

## MathCalculation <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Activators/MathActivator.cs)</sub></sub></sup>
Contains info on a calculation, namely the inputs, output, and what operation to run.
| Variable | Definition | Type |
| --- | --- | --- |
| `calculationType` | The type of operation to run. | [CalculationType](#calculationtype): Add, Subtract, Multiply, Divide, Exponent, Root, Remainder, LowestValue, HighestValue, RandomRange, BooleanAND, BooleanOR, BooleanNAND, BooleanXOR, BooleanNOR, BooleanXNOR |
| `firstValue` | The first value to be used. | [ValueSource](#valuesource) |
| `secondValue` | The second value to be used. | [ValueSource](#valuesource) |
| `output` | What to output to. Only IntSyncer and HealthSyncer values are valid for outputs. | [ValueSource](#valuesource) |

### CalculationType <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Activators/MathActivator.cs)</sub></sub></sup>
Each calculation type runs a specific operation, and they come in several different categories.
| Calculation Category | Calculation Type | Definition |
| --- | --- | --- |
| Alegbra | `Add` | Returns first increased by second. |
| | `Subtract` | Returns first subtracted by second. |
| | `Multiply` | Returns first multiplied by second. |
| | `Divide` | Returns first divided by second, rounded towards zero. |
| | `Exponent` | Returns first to the power of second (e.g. first = 10, second = 2, output = 100) |
| | `Root` | Returns first to the root of second, rounded to the nearest whole number (e.g. first = 16, second = 2, output = 4) |
| | `Remainder` | Returns the remainder of first divided by second, rounded to the nearest whole number. The exact functionality is shown on the [Microsoft Docs](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/arithmetic-operators#integer-remainder). |
| Comparisons | `LowestValue` | Outputs the lowest value. |
| | `HighestValue` | Outputs the highest value. |
| Random | `RandomRange` | Outputs a random value within the range of first and second (e.g. first = 0, second = 5, this can return anywhere from 0 to 5) |
| Boolean | | Boolean logic operations. Most are fairly specialised, but AND and OR may be useful. Boolean operations work by comparing the two values as true/false and, based on what they both are, outputting another true/false value. In this case, a "true" input value is any non-zero value, and a "false" input value is 0. A "true" output value is always 1, and a "false" output value is always 0. |
| | `BooleanAND` | Boolean AND operation. If first and second are true, output true. Otherwise, output false.  |
| | `BooleanOR` | Boolean OR operation. If first or second are true, output true. Otherwise, output false. |
| | `BooleanNAND` | Boolean NOT AND operation. If first or second are true, output false. Otherwise, output true. |
| | `BooleanXOR` | Boolean EXCLUSIVE OR operation. If only first is true, or only second is true, output true. Otherwise, output false. |
| | `BooleanNOR` | Boolean NOT OR operation. If first or second are true, output false. Otherwise, output true. |
| | `BooleanXNOR` | Boolean EXCLUSIVE NOT OR operation. If only first is true, or only second is true, output false. Otherwise, output true. |

# HostActivator <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Activators/HostActivator.cs)</sub></sub></sup>
This Activator runs special logic that can only be executed by the host Player, and currently only includes custom win logic.
If the HostActivator is triggered by a non-host Player, nothing will happen.
| Variable | Definition | Type |
| --- | --- | --- |
| `endMatch` | Whether or not to end the match when this Activator is successfully activated. | bool (true or false) |
| `enableCustomWinLogic` | Whether or not to run custom win logic when the match is being ended by this Activator. | bool (true or false) |
| `winLogicType` | How to evaluate the winner of the game (works in all modes). Types are self-explanatory, except for one: TriggerSource will set the winner as the Activator's source (or their team). If the Activator's source is empty, it will call a draw. | WinLogicType: MostKills, MostPoints, MostDeaths, TriggerSource |
| `doDynamicTeamWinLogic` | Whether or not to use the winLogicType for evaluating the winner. If set to false, the customWinTeam will be used. | bool (true or false) |
| `customWinTeam` | If doDynamicTeamWinLogic is false (and custom win logic is running), this will be used as the winning team. | Team: Red, Blue, Yellow, Green, Infected, Survivor |
| `draw` | When running team custom win logic, whether or not to call a draw. If this value is true, it overrides all other dynamic team win logic. | bool (true or false) |

# ValueSource <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Internal/Scripts/Activator.cs)</sub></sub></sup>
Used by all Activators for conditional logic, as well as the MathActivator for calculations. Used as a way to get an integer (non-decimal number) value from certain sources, including a constant value, IntSyncer, HealthSyncer, room info, and the Activator's source. It can also be used to set values (such as in MathActivator calculations), but this is less common.

| Variable | Definition | Type |
| --- | --- | --- |
| `sourceType` | The type of source to get/set a value from. RoomInfo and FromTriggerSource have extra options via `roomInfoType` and `triggerSourceType`, respectively. | SourceType: Constant, IntSyncer, HealthSyncer, RoomInfo, FromTriggerSource |
| `constantInt` | The integer value to use, if `sourceType` is Constant. | integer (-2,147,483,648 to 2,147,483,647) |
| `intSyncer` | The IntSyncer to use, if `sourceType` is IntSyncer. | IntSyncer |
| `healthSyncer` | The HealthSyncer to use, if `sourceType` is HealthSyncer. | HealthSyncer |
| `roomInfo` | The type of room info value to use, if `sourceType` is RoomInfo. | RoomInfo: CurrentPlayerCount, MaxPlayerCount, CurrentTime, TotalTime, TeamCount, IsTeamMode, IsDeathmatch, IsKOTH, IsTDM, IsOITC, IsInfection |
| `triggerSourceType` | The type of Activator / trigger source info value to use, if `sourceType` is FromTriggerSource. Note that TruncatedSteamID gives a value that is related to the player's SteamID, and is constant for each player, but does not visually / numerically resemble the SteamID. | TriggerSourceType: Kills, Deaths, Points, TruncatedSteamID |

# Action Data

ActionData is a type of data used in GenericActivators, which tells the logic what to do for certain actions.

There are 3 types of ActionData: AnimatorActionData, HealthSyncerActionData, and IntSyncerActionData.

## AnimatorActionData <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Activators/GenericActivator.cs)</sub></sub></sup>

Contains data relating to modifying the state of AnimatorSyncers.

| Variable | Definition | Type |
| --- | --- | --- |
| `animatorSyncer` | The AnimatorSyncer that will be affected by the action. | AnimatorSyncer |
| `actionType` | The type of action to be performed. | AnimatorActionType: SetFloat, SetRandomFloatFrom0To1, SetInteger, SetBool, SetTrigger, ResetTrigger |
| `parameter` | The parameter to be modified on the AnimatorSyncer. | string (plain text value) |
| `floatValue` | The value to be used (if modifying a float value). | float (decimal number) |
| `intValue` | The value to be used (if modifying an int value). | integer (-2,147,483,648 to 2,147,483,647) |
| `boolValue` | The value to be used (if modifying a bool value). | bool (true or false) |

## HealthSyncerActionData <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Activators/GenericActivator.cs)</sub></sub></sup>

Contains data relating to modifying the state of HealthSyncers.

| Variable | Definition | Type |
| --- | --- | --- |
| `healthSyncer` | The HealthSyncer that will be affected by the action. | HealthSyncer |
| `actionType` | The type of action to be performed. | HealthSyncerActionType: ChangeValue, SetValue, DynamicFromDamageableTrigger |
| `amount` | The value to be used. | integer (-2,147,483,648 to 2,147,483,647) |

## IntSyncerActionData <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Activators/GenericActivator.cs)</sub></sub></sup>

Contains data relating to modifying the state of IntSyncers.

| Variable | Definition | Type |
| --- | --- | --- |
| `hintSyncer` | The IntSyncer that will be affected by the action. | IntSyncer |
| `actionType` | The type of action to be performed. | HealthSyncerActionType: ChangeValue, SetValue, DynamicFromDamageableTrigger |
| `amount` | The value to be used. | integer (-2,147,483,648 to 2,147,483,647) |

