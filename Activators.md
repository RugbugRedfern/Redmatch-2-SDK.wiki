# <img src="images/Global/Icons/Activator Icon.png" alt="Icon" width="28"/> Activators

Activators are the main functional components in the SDK. When one is activated by a Trigger or Activator, it will first run several logic checks. 
If these checks pass, the Activator moves on to performing actions specific to the Activator.

Activators have **targets** and **sources**. The target is the GameObject that caused the original trigger event (e.g. any object entering a StayTrigger). The source is the Player that the trigger event comes from (e.g. the Player that triggered an InputTrigger).

There are 4 types of Activators: GenericActivator, TargetActivator, MathActivator, and HostActivator.

# Shared variables and logic
All activators share some basic functionality in the form of several conditional logic checks, but otherwise function very differently from each other.

| Variable | Definition | Type |
| --- | --- | --- |
| `Evaluation` | How to evaluate the conditional logic checks. `PassIfAnyAreTrue` will pass if at least one check is true, while `PassIfAllAreTrue` will only pass if every check is true. If there are no checks, this setting has no effect. | Possible values: PassIfAnyAreTrue, PassIfAllAreTrue |
| `Conditional Logic Checks` | The list of conditional logic checks to run before executing any actions. If the checks do not pass based on `Evaluation`, the rest of the Activator's logic will not run. | [ConditionalLogicCheck](#conditionallogiccheck) list |
| `Player Filter` | The type of player filter to be used. Use NonPlayerOnly to only allow objects to activate this Activator; otherwise, use the corresponding type of player filter you want.<br><br>If the object / player does not match the filter, the rest of the Activator's logic will not run. | Possible values: NoFilter, NonPlayerOnly, PlayerOnly, LocalPlayerOnly, HostPlayerOnly |
| `Player Team Requirement Type` | The type of team requirement check to be used. Note that if the activator source is not given, the team requirement check will be ignored, and the rest of the Activator's logic will run as normal. | Possible values: NoRequirement, SpecificTeam, AnyTeamExcept |
| `Required Team` | The team to be used, if a team requirement check is running. | Possible values: Red, Blue, Yellow, Green, Infected, Survivor |
| `Player Stat Requirement Type` | The type of stat requirement check to be used. Note that if the activator source is not given, the stat requirement check will be ignored, and the rest of the Activator's logic will run as normal. | Possible values: NoRequirement, MoreThan, EqualTo, LessThan |
| `Player Stat` | The stat to be used, if a stat requirement check is running. | Possible values: Kills, Deaths, Points |
| `Required Stat` | The value for a player stat to be checked against, if a stat requirement check is running. | integer (-2,147,483,648 to 2,147,483,647) |
| `Action Delay` | The delay before the Activator's logic will be run. Note that all logic checks are performed only once when the Activator is activated, and will not be re-checked after the delay. | decimal value |
| `Cooldown` | The minimum time before the activator can run again. Note that this is the cooldown between **any** activation, including ones where the Activator's logic did not run due to failing a logic check. | decimal value |

## ConditionalLogicCheck
Contains info on a conditional logic check, including the two values to compare and the type of comparison to use.

| Variable | Definition | Type |
| --- | --- | --- |
| `Conditional Logic Type` | The type of comparison to run between `First Value` and `Second Value`. | Possible values: LessThan, LessThanOrEqualTo, EqualTo, MoreThanOrEqualTo, MoreThan, NotEqualTo |
| `First Value` | The first value to be used, if conditional logic is running. | [ValueSource](#valuesource) |
| `Second Value` | The second value to be used, if conditional logic is running. | [ValueSource](#valuesource) |

> [!NOTE]
> When an Activator is disabled, it will still run as normal, unless `Action Delay` is greater than zero. If it gets re-enabled, all delayed activations will happen at their designated time - i.e., if it is re-enabled after more than `Action Delay` seconds, all delayed activations will trigger at once.

# Generic Activator <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Activators/GenericActivator.cs)</sub></sub></sup>
The general purpose Activator, which has a variety of actions that interact with Syncers and other Activators in simple ways. Use it to enable/disable objects, trigger other Activators, modify HealthSyncers / IntSyncers, or set Animator parameters.

Some triggers (e.g. the DamageableTrigger) may pass on extra info (in this case, the damage dealt) to each Activator. This extra info will also be passed on to Activators activated by a GenericActivator. However, GenericActivators will not pass the source on to other Activators, which may cause unexpected behaviour with some conditional logic.

| Variable | Definition | Type |
| --- | --- | --- |
| `Authority Requirement` | The required authority of the player running the logic. Acts as a logic check that is performed after all other logic checks. | Possible values: OnlyHost, OnlyLocalPlayer, Everyone |
| `Objects To Enable` | The list of objects to be enabled. | GameObjectSyncer list |
| `Objects To Disable` | The list of objects to be disabled. | GameObjectSyncer list |
| `Random Object To Enable` | The list of objects that may be enabled. When logic is running, a random object from this list will be enabled. | GameObjectSyncer list |
| `Random Object To Disable` | The list of objects that may be disabled. When logic is running, a random object from this list will be disabled. | GameObjectSyncer list |
| `Random Activator To Trigger` | The list of Activators that may be activated. When logic is running, a random Activator from this list will be activated. | Activator list |
| `Animator Actions` | The list of Animator actions to be performed. | [AnimatorActionData](#animatoractiondata) list |
| `Activator Actions` | The list of Activators to be activated. | Activator list |
| `HealthSyncer Actions` | The list of HealthSyncer actions to be performed. | [HealthSyncerActionData](#healthsynceractiondata) list |
| `IntSyncer Actions` | The list of IntSyncer actions to be performed. | [IntSyncerActionData](#intsynceractiondata) list |

> [!NOTE]
> GenericActivators will pass on info to any other Activators it will activate. This info includes the target and any extra data, but does not include the source, which may cause unexpected behaviour with some conditional logic.

# Target Activator <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Activators/TargetActivator.cs)</sub></sub></sup>
This Activator specifically acts on a given target. It can be set to Dynamic mode to use the Activator target, or Preset mode to use a specific object.

| Variable | Definition | Type |
| --- | --- | --- |
| `Target Mode` | The type of target to be used. Set to Dynamic to use the Activator target, or Preset to use a specific object. | Possible values: Dynamic, Preset |
| `Preset Target` | The target object to be used, if `Target Mode` is set to Preset. Target must have a RigidbodySyncer component attached. | GameObject |
| `Affect Players` | Whether or not to run special player-specific logic. This logic does not apply if `Target Mode` is set to Preset. | true or false |
| `Player Damage` | Damage to be dealt to the local player. Only applied when `Affect Players` is true, and the target is the local player. | integer (-32,768 to 32,767) |
| `Apply Force` | Whether or not to run logic to apply forces to a Rigidbody. | true or false |
| `Force` | The amount and direction of force to be applied. | 3D coordinate / directional value |
| `Relative Force Mode` | The type of orientation the force is applied in. **World** applies the force as-is, **Self** applies the force relative to the TargetActivator's direction, **Target** applies the force relative to the target's direction, and **Orbital** applies the force facing from the TargetActivator to the target, with the orbital strength being the Z value (third value) of `Force`. | Possible values: World, Self, Target, Orbital |
| `Force Mode` | The way the force is applied. **Force** applies the force over time and is affected by mass, **Acceleration** applies the force over time and is not affected by mass, **Impulse** applies the force instantly and is affected by mass, **VelocityChange** applies the force instantly and is not affected by mass, and **VelocityOverwrite** directly sets the Rigidbody's velocity to the force being applied. | Possible values: Force, Acceleration, Impulse, VelocityChange, VelocityOverwrite |
| `Teleport To Original Target` | If true, use the Activator target as a teleport destination, and use the `Preset Target` as the object to teleport. `Target Mode` must be set to "Preset" for this to function. | true or false |
| `Teleport To Player Camera` | If true, `Teleport To Original Target` is true, and the Activator target is a Player, use the Player's camera as a teleport destination. | true or false |
| `Teleport` | The teleport destination to use (if Teleport To Original Target is false). | Transform |
| `Use Teleport Location Rotation` | If true, the teleportee's rotation will be set to the rotation of the teleport destination. | true or false |
| `Keep Offset When Teleporting` | If true, the teleport destination will be offset by the relative positional offset between the teleportee and the TargetActivator. | true or false |

# Math Activator <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Activators/MathActivator.cs)</sub></sub></sup>
This Activator runs special calculations that take two input values from a ValueSource, run a specific operation, and then outputs to a HealthSyncer or IntSyncer.
| Variable | Definition | Type |
| --- | --- | --- |
| `Calculations` | The list of calculations to run when activated. Calculations are run top to bottom (higher ones run first). | [MathCalculation](#mathcalculation) list |

## MathCalculation <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Activators/MathActivator.cs)</sub></sub></sup>
Contains info on a calculation, namely the inputs, output, and what operation to run.
| Variable | Definition | Type |
| --- | --- | --- |
| `Calculation Type` | The type of operation to run. | [CalculationType](#calculationtype): Add, Subtract, Multiply, Divide, Exponent, Root, Remainder, LowestValue, HighestValue, RandomRange, BooleanAND, BooleanOR, BooleanNAND, BooleanXOR, BooleanNOR, BooleanXNOR |
| `First Value` | The first value to be used. | [ValueSource](#valuesource) |
| `Second Value` | The second value to be used. | [ValueSource](#valuesource) |
| `Output` | What to output to. Only IntSyncer and HealthSyncer values are valid for outputs. | [ValueSource](#valuesource) |

### CalculationType <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Activators/MathActivator.cs)</sub></sub></sup>
Each calculation type runs a specific operation, and they come in several different categories.
| Calculation Category | Calculation Type | Definition |
| --- | --- | --- |
| Alegbra | `Add` | Outputs first increased by second. |
| | `Subtract` | Outputs first subtracted by second. |
| | `Multiply` | Outputs first multiplied by second. |
| | `Divide` | Outputs first divided by second, rounded towards zero. |
| | `Exponent` | Outputs first to the power of second (e.g. first = 10, second = 2, output = 100) |
| | `Root` | Outputs first to the root of second, rounded to the nearest integer (e.g. first = 16, second = 2, output = 4) |
| | `Remainder` | Outputs the remainder of first divided by second, rounded to the nearest integer. The exact functionality is shown on the [Microsoft Docs](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/arithmetic-operators#integer-remainder). |
| Comparisons | `LowestValue` | Outputs the lowest value. |
| | `HighestValue` | Outputs the highest value. |
| Random | `RandomRange` | Outputs a random value within the range of first and second (e.g. first = 0, second = 5, this can return anywhere from 0 to 5) |
| Boolean | | Boolean logic operations. Most are fairly specialised, but AND and OR may be useful. Boolean operations work by comparing the two values as true/false and, based on what they both are, outputting another true/false value. In this case, a "true" input value is any non-zero value, and a "false" input value is 0. A "true" output value is always 1, and a "false" output value is always 0. |
| | `BooleanAND` | Boolean AND operation. If first and second are true, output true. Otherwise, output false.  |
| | `BooleanOR` | Boolean OR operation. If first or second are true, output true. Otherwise, output false. |
| | `BooleanNAND` | Boolean NOT AND operation. If first and second are true, output false. Otherwise, output true. |
| | `BooleanXOR` | Boolean EXCLUSIVE OR operation. If only first is true, or only second is true, output true. Otherwise, output false. |
| | `BooleanNOR` | Boolean NOT OR operation. If first or second are true, output false. Otherwise, output true. |
| | `BooleanXNOR` | Boolean EXCLUSIVE NOT OR operation. If only first is true, or only second is true, output false. Otherwise, output true. |

# Host Activator <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Activators/HostActivator.cs)</sub></sub></sup>
This Activator runs special logic that can only be executed by the host Player, and currently only includes custom win logic.
If the HostActivator is running on a non-Host Player's game, nothing will happen.
| Variable | Definition | Type |
| --- | --- | --- |
| `End Match` | Whether or not to end the match when this Activator is successfully activated. | true or false |
| `Enable Custom Win Logic` | Whether or not to run custom win logic when the match is being ended by this Activator. | true or false |
| `Win Logic Type` | How to evaluate the winner of the game (works in all modes). Types are self-explanatory, except for one: TriggerSource will set the winner as the Activator's source (or their team). If the Activator's source is empty, it will call a draw. | Possible values: MostKills, MostPoints, MostDeaths, TriggerSource |
| `Do Dynamic Team Win Logic` | Whether or not to use the `Win Logic Type` for evaluating the winner. If set to false, the `Custom Win Team` will be used. | true or false |
| `Custom Win Team` | If `Do Dynamic Team Win Logic` is false (and custom win logic is running), this will be used as the winning team. | Possible values: Red, Blue, Yellow, Green, Infected, Survivor |
| `Draw` | When running team custom win logic, whether or not to call a draw. If this value is true, it overrides all other dynamic team win logic. | true or false |

> [!NOTE]
> Custom wins from a HostActivator will not count towards any match win or match loss statistics.

# ValueSource <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Internal/Scripts/Activator.cs)</sub></sub></sup>
Used by all Activators for conditional logic, as well as the MathActivator for calculations. Used as a way to get an integer (non-decimal number) value from certain sources, including a constant value, IntSyncer, HealthSyncer, room info, and the Activator's source. It can also be used to set values (such as in MathActivator calculations), but this is less common.

| Variable | Definition | Type |
| --- | --- | --- |
| `Source Type` | The type of source to get/set a value from. RoomInfo and FromTriggerSource have extra options via `Room Info Type` and `Trigger Source Type`, respectively. | Possible values: Constant, IntSyncer, HealthSyncer, RoomInfo, FromTriggerSource |
| `Constant Int` | The integer value to use, if `Source Type` is Constant. | integer (-2,147,483,648 to 2,147,483,647) |
| `Int Syncer` | The IntSyncer to use, if `Source Type` is IntSyncer. | IntSyncer |
| `Health Syncer` | The HealthSyncer to use, if `Source Type` is HealthSyncer. | HealthSyncer |
| `Room Info` | The type of room info value to use, if `Source Type` is RoomInfo. If using certain types (e.g. `IsKOTH`), this will give a value of 1 if that gamemode is currently active, or a value of 0 if the gamemode is not active. | Possible values: CurrentPlayerCount, MaxPlayerCount, CurrentTime, TotalTime, TeamCount, IsTeamMode, IsDeathmatch, IsKOTH, IsTDM, IsOITC, IsInfection |
| `Trigger Source Type` | The type of Activator / trigger source info value to use, if `Source Type` is FromTriggerSource. Note that TruncatedSteamID gives a value that is related to the player's SteamID, and is constant for each player, but does not visually / numerically resemble the SteamID. | Possible values: Kills, Deaths, Points, TruncatedSteamID |

# Action Data

ActionData is a type of data used in GenericActivators, which tells the logic what to do for certain actions.

There are 3 types of ActionData: AnimatorActionData, HealthSyncerActionData, and IntSyncerActionData.

## AnimatorActionData <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Activators/GenericActivator.cs)</sub></sub></sup>

Contains data relating to modifying the state of AnimatorSyncers.

| Variable | Definition | Type |
| --- | --- | --- |
| `Animator Syncer` | The AnimatorSyncer that will be affected by the action. | AnimatorSyncer |
| `Action Type` | The type of action to be performed. | Possible values: SetFloat, SetRandomFloatFrom0To1, SetInteger, SetBool, SetTrigger, ResetTrigger |
| `Parameter` | The parameter to be modified on the AnimatorSyncer. | text value |
| `Float Value` | The value to be used (if modifying a float value). | decimal value |
| `Int Value` | The value to be used (if modifying an int value). | integer (-2,147,483,648 to 2,147,483,647) |
| `Bool Value` | The value to be used (if modifying a bool value). | true or false |

## HealthSyncerActionData <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Activators/GenericActivator.cs)</sub></sub></sup>

Contains data relating to modifying the state of HealthSyncers.

| Variable | Definition | Type |
| --- | --- | --- |
| `Health Syncer` | The HealthSyncer that will be affected by the action. | HealthSyncer |
| `Action Type` | The type of action to be performed. | Possible values: ChangeValue, SetValue, DynamicFromDamageableTrigger |
| `Amount` | The value to be used. | integer (-2,147,483,648 to 2,147,483,647) |

## IntSyncerActionData <sup><sub><sub>[C# Source](https://github.com/RugbugRedfern/Redmatch-2-SDK/blob/main/Assets/Redmatch%202%20Custom%20Map%20SDK/Toolkit/Scripts/Activators/GenericActivator.cs)</sub></sub></sup>

Contains data relating to modifying the state of IntSyncers.

| Variable | Definition | Type |
| --- | --- | --- |
| `Int Syncer` | The IntSyncer that will be affected by the action. | IntSyncer |
| `Action Type` | The type of action to be performed. | Possible values: ChangeValue, SetValue, DynamicFromDamageableTrigger |
| `Amount` | The value to be used. | integer (-2,147,483,648 to 2,147,483,647) |